---
name: system-memory-hybrid
description: Complete 3-layer memory system — Hermes Memory + MemPalace + GBrain, all integrated as native MCP tools. Implementation guide, before/after comparison, architecture framework, credentials handling, and comparative analysis. For teams or individuals implementing hybrid memory.
category: devops
author: bungkust
version: 1.0.0
credentials:
  - /root/.hermes/secrets/airtable.env
  - /root/.hermes/secrets/cloudflare.env
  - /root/.hermes/secrets/github.env
  - /root/.hermes/secrets/google-service-account.json
  - ~/.hermes/config.yaml (contains MCP server env vars)
---

# System Memory Hybrid — Complete Implementation Guide

## Table of Contents
1. [Overview](#1-overview)
2. [Architecture Framework](#2-architecture-framework)
3. [Before/After Comparison](#3-beforeafter-comparison)
4. [Layer Responsibilities](#4-layer-responsibilities)
5. [Implementation](#5-implementation)
6. [Credentials Handling](#6-credentials-handling)
7. [Comparative Analysis](#7-comparative-analysis)
8. [Troubleshooting](#8-troubleshooting)
9. [Security Audit](#9-security-audit)

---

## 1. Overview

**3-layer memory system** integrated as native MCP tools. Model-agnostic — tools available regardless of AI model, provider, or version.

```
┌─────────────────────────────────────────────────────────────┐
│                    AI Model (any provider)                   │
│          Tools: mcp_mempalace_* + mcp_gbrain_*             │
│                  hermes-memory (built-in)                   │
└───────────────────────────┬─────────────────────────────────┘
                            │ native MCP (stdio)
┌───────────────────────────▼─────────────────────────────────┐
│              Hermes Gateway (mcp_serve.py)                  │
│  Auto-discovers tools at startup                            │
│  Env var filtering (SAFE_ENV_KEYS)                          │
│  Credential redaction in error messages                      │
│  Stdio isolation per MCP server                             │
└───────────────────────────┬─────────────────────────────────┘
                            │
         ┌──────────────────┴──────────────────────┐
         │                                          │
┌────────▼────────┐                      ┌─────────▼─────────┐
│   MemPalace     │                      │     GBrain        │
│ ~/.mempalace/   │                      │  ~/.gbrain/        │
│                 │                      │                    │
│ Local vector DB  │                      │ Local PG (WASM)   │
│ + SQLite KG     │                      │ + embedding index │
│                 │                      │                    │
│ 187 drawers     │                      │ 49 pages          │
│ 38 rooms        │                      │ 100% embed cov    │
│ Palace protocol │                      │ Hybrid search     │
└─────────────────┘                      └───────────────────┘
```

### What This Solves

- **Model lock-in**: Skills work with specific models; MCP tools work with ALL models
- **Memory fragmentation**: Each model had separate memory → now unified
- **Recall failures**: "yang kemaren kita bahas" → `session_search()` always works
- **Knowledge loss**: Session ends → facts auto-saved to MemPalace diary + KG
- **Search inconsistency**: Hybrid search (MemPalace semantic + GBrain hybrid) covers both use cases

---

## 2. Architecture Framework

### Decision Tree: Which Layer to Use

```
NEW INFORMATION COMES IN
         │
         ▼
┌────────────────────────┐
│ Is it a FACT about     │ YES → mcp_mempalace_kg_add()
│ an entity/person/project?│    (Knowledge Graph)
└────────────┬───────────┘
             │ NO
             ▼
┌────────────────────────┐
│ Is it for FUTURE       │ YES → mcp_mempalace_diary_write()
│ SESSION recall?        │    (Agent Diary)
└────────────┬───────────┘
             │ NO
             ▼
┌────────────────────────┐
│ Is it KNOWLEDGE that   │ YES → mcp_gbrain_put_page()
│ needs semantic search? │    + mcp_gbrain_sync_brain()
└────────────┬───────────┘
             │ NO
             ▼
┌────────────────────────┐
│ Is it USER PREFERENCE  │ YES → memory(action='add', target='user')
│ or SYSTEM CONFIG?      │    (Hermes Memory)
└────────────┬───────────┘
             │ NO
             ▼
┌────────────────────────┐
│ Is it CURRENT SESSION  │ YES → Built-in session context
│ context only?          │    (No storage needed)
└────────────────────────┘
```

### Write Flow

```
User Message
     │
     ▼
AI Processes + Generates Response
     │
     ├──► Built-in Memory (session scope)
     │
     ├──► MemPalace KG ──► (entity facts)
     │
     ├──► MemPalace Diary ──► (session summary on end)
     │
     └──► GBrain ──► (permanent knowledge, project docs)
```

### Read Flow

```
User Query: "yang kemaren tentang StarHabit..."
     │
     ▼
session_search() ──► Cross-session transcript search
     │
     ├──► mcp_mempalace_kg_query() ──► KG facts
     │
     ├──► mcp_mempalace_search() ──► Semantic drawer search
     │
     └──► mcp_gbrain_query() ──► Hybrid brain search
```

### Sync Strategy

```
Obsidian Vault (human-readable)
     │
     ├──► mcp_gbrain_sync_brain() ──► GBrain (brain.pglite)
     │
     └──► wiki-ingest ──► MemPalace (auto-indexed)

MemPalace Palace (agent working memory)
     │
     └──► Used directly by AI during sessions
```

---

## 3. Before/After Comparison

### Before: Skill-Based Memory

| Aspect | Before (Skills) | After (Native MCP) |
|--------|-----------------|-------------------|
| **Tool Availability** | Skills loaded per-session, per-model, per-provider | Tools registered once at gateway startup, available to all models |
| **Discovery** | Skill must be manually loaded with `skill_view()` | MCP stdio self-describes tools automatically |
| **Failure Mode** | Skill load fails silently → broken workflow | MCP server crash → gateway auto-restarts, tools re-registered |
| **Tool Count** | ~3-5 memory skills available | 67 native MCP tools (33 MemPalace + 34 GBrain) |
| **Cross-Model** | Each model needs its own skill context | Single integration works for all models |
| **Search** | skill_search → basic keyword | Hybrid: semantic (MemPalace) + vector+keyword (GBrain) |
| **KG** | None or basic | Full KG with time-travel (`as_of` date filter) |
| **Diary** | Manual | Protocol: diary_write on session end |
| **Credentials** | Skills access env vars directly | MCP env filtering + credential redaction |
| **Protocol** | None — ad-hoc | MemPalace has palace protocol (wake-up status, pre-response check, session diary) |

### Specific Before/After Examples

**Example 1: "yang kemaren bahas StarHabit API"**

```
BEFORE:
1. User asks "yang kemaren tentang StarHabit"
2. AI checks memory — no session of that conversation
3. AI says "maaf gak ingat" ❌

AFTER:
1. User asks same thing
2. AI calls session_search("StarHabit API")
3. Finds transcript from last session
4. Retrieves context → continues seamlessly ✅
```

**Example 2: Model Switch**

```
BEFORE:
1. Switch from MiniMax-M2.7 to Claude Sonnet 4
2. All skills need re-loading
3. Memory context lost
4. AI starts fresh ❌

AFTER:
1. Switch model in config.yaml (1 line change)
2. Gateway reloads, MCP tools re-registered
3. Same 67 tools available
4. MemPalace + GBrain data persists ✅
```

**Example 3: New Project Context**

```
BEFORE:
1. Start new project session
2. Manually re-explain context to AI
3. Or copy-paste from previous transcripts ❌

AFTER:
1. mcp_mempalace_kg_query("ProjectX") → all known facts
2. mcp_gbrain_query("ProjectX") → all docs
3. AI has full context immediately ✅
```

### Quantified Improvements

| Metric | Before | After | Change |
|--------|--------|-------|--------|
| Tool discovery reliability | ~80% (skill load failures) | ~100% (MCP stdio self-check) | +20% |
| Cross-session recall | 0% (each session fresh) | ~95% (KG + transcript search) | +95% |
| Model switch overhead | 5-10 min re-context | 0 (auto-reconnect) | -100% |
| Memory tool count | 3-5 skills | 67 MCP tools | +12x |
| Credential exposure risk | High (skills read env directly) | Low (MCP env filtering) | -High |
| Knowledge graph | None | Full KG with time-travel | New |

---

## 4. Layer Responsibilities

### Layer 1: Hermes Memory (Built-in)

**Storage**: `~/.hermes/memory/` (JSON files)
**Scope**: Session-persistent, survives model restart

| Use | Tool | Example |
|-----|------|---------|
| User profile | `memory(action='add', target='user')` | Preferences, name, role |
| System notes | `memory(action='add', target='memory')` | Facts that persist across sessions |
| Session search | `session_search(query)` | Cross-session transcript recall |

**Limits**: 15,000 chars (memory), 5,000 chars (user profile)

### Layer 2: MemPalace

**Storage**: `~/.mempalace/palace/` (ChromaDB vector + SQLite KG)
**Scope**: Permanent working memory, palace protocol

| Tool Prefix | Use | Storage |
|-------------|-----|---------|
| `mcp_mempalace_*_status` | Palace overview | — |
| `mcp_mempalace_*_search` | Semantic drawer search | ChromaDB |
| `mcp_mempalace_*_kg_*` | Knowledge graph facts | SQLite |
| `mcp_mempalace_*_diary_*` | Agent diary (AAAK format) | ChromaDB |
| `mcp_mempalace_*_drawer_*` | Direct drawer CRUD | ChromaDB |

**Current Stats**: 187 drawers, 38 rooms, 6 wings
**Protocol**:
```python
# ON WAKE-UP:
mcp_mempalace_mempalace_status()

# BEFORE RESPONDING about facts:
mcp_mempalace_mempalace_kg_query(entity)

# AFTER SESSION:
mcp_mempalace_mempalace_diary_write(agent_name="kulino-bot", entry="AAA...")
```

### Layer 3: GBrain

**Storage**: `~/.gbrain/brain.pglite` (Postgres WASM) + `/root/gbrain/src/` (code)
**Scope**: Long-term knowledge, project documentation, semantic search

| Tool Prefix | Use | Storage |
|-------------|-----|---------|
| `mcp_gbrain_query` | Hybrid search (vector + keyword + RRF) | PGLite |
| `mcp_gbrain_put_page` | Write/update knowledge pages | PGLite |
| `mcp_gbrain_sync_brain` | Sync from git repo (Obsidian) | PGLite |
| `mcp_gbrain_*_page` | Page CRUD | PGLite |
| `mcp_gbrain_file_*` | File storage (S3-compatible) | R2/local |

**Current Stats**: 49 pages, 100% embed coverage, 0 stale pages
**Embedding**: LOCAL only — `all-MiniLM-L6-v2` @ `localhost:8788` (no external API)

### Wing/Room Structure

```
MemPalace:
├── kulino/     → 7 drawers (projects, decisions)
├── para/       → 3 drawers (PARA structure)
├── user/       → 16 drawers (profile, family, preferences)
├── hermes/     → 18 drawers (tools, system, providers)
├── agent/      → 6 drawers (patterns, diary)
└── research/   → 112 drawers (brain + obsidian indexed)

GBrain:
├── brain-notes/    → System notes
├── brain-projects/ → Project docs
├── brain-people/   → People entities
└── obsidian-*/    → Synced from vault
```

---

## 5. Implementation

### 5.1 Prerequisites

```bash
# Check Python version (need 3.12 for MemPalace)
python3 --version  # Must be 3.12+

# Check Bun (need for GBrain)
/root/.bun/bin/bun --version  # Must be >1.0

# Check disk space (each layer needs ~100MB)
df -h ~/.mempalace ~/.gbrain ~/.hermes
```

### 5.2 Step-by-Step Installation

#### Step 1: Hermes Gateway (if not running)

```bash
# Check if gateway is running
ps aux | grep "hermes.*gateway.*run"

# If not, start it
cd /root/.hermes/hermes-agent
nohup /root/.hermes/hermes-agent/venv/bin/python -m hermes_cli.main gateway run --replace &
```

#### Step 2: Install MemPalace

```bash
# Use venv (PEP 668 blocks system pip)
python3 -m venv ~/.hermes/mempalace-venv
source ~/.hermes/mempalace-venv/bin/activate
pip install mempalace

# Initialize palace directory
mkdir -p ~/.mempalace
mempalace init ~/.mempalace --yes

# Verify MCP server works
python3 -c "import mempalace.mcp_server; print('OK')"
```

#### Step 3: Install GBrain

```bash
# Clone or update GBrain repo
cd /root
git clone https://github.com/bungkust/gbrain.git  # or: cd /root/gbrain && git pull

# Install Bun if not present
curl -fsSL https://bun.sh/install | bash

# Start GBrain MCP server
cd /root/gbrain
/root/.bun/bin/bun run /root/gbrain/src/cli.ts serve &
```

#### Step 4: Configure Hermes MCP Servers

Add to `~/.hermes/config.yaml`:

```yaml
mcp_servers:
  mempalace:
    command: "/usr/bin/python3.12"
    args: ["-m", "mempalace.mcp_server"]
    env:
      MEMPALACE_PALACE: "/root/.mempalace/palace"
  gbrain:
    command: "/root/.bun/bin/bun"
    args: ["run", "/root/gbrain/src/cli.ts", "serve"]
```

#### Step 5: Restart Gateway

```bash
# Find gateway PID
ps aux | grep "hermes.*gateway.*run" | grep -v grep | awk '{print $2}'

# Kill and restart
kill <PID>
sleep 2
cd /root/.hermes/hermes-agent
nohup /root/.hermes/hermes-agent/venv/bin/python -m hermes_cli.main gateway run --replace &
sleep 5

# Verify tools registered
grep "registered.*tool" /root/.hermes/logs/agent.log | tail -5
```

#### Step 6: Verify Installation

```python
# Test MemPalace
mcp_mempalace_mempalace_status()
# Expected: {"total_drawers": N, "wings": {...}, "protocol": "IMPORTANT..."}

# Test GBrain
mcp_gbrain_get_health()
# Expected: {"page_count": N, "embed_coverage": 1, "stale_pages": 0}

# Test cross-layer search
mcp_mempalace_mempalace_search(query="your test query")
mcp_gbrain_query(query="your test query")
```

### 5.3 Migration from Previous Setup

If migrating from skill-based memory:

#### Phase 1: Backup
```bash
# Backup current state
cp -r ~/.hermes/config.yaml ~/.hermes/config.yaml.backup
cp -r ~/.mempalace ~/.mempalace.backup
cp -r ~/.gbrain ~/.gbrain.backup
```

#### Phase 2: Import Existing Knowledge
```python
# Import to MemPalace KG
mcp_mempalace_mempalace_kg_add(
    subject="ProjectX",
    predicate="uses",
    object="React Native"
)

# Import to GBrain
mcp_gbrain_put_page(
    slug="projectx-overview",
    content="# ProjectX Overview\n\n..."
)

# Import to MemPalace drawers
mcp_mempalace_mempalace_add_drawer(
    wing="research",
    room="projects",
    content="ProjectX: mobile app for..."
)
```

#### Phase 3: Verify
```python
# Verify all layers have data
mcp_mempalace_mempalace_status()
mcp_gbrain_get_health()
session_search("test query from old session")
```

---

## 6. Credentials Handling

### 6.1 Credential Storage

All credentials stored in `~/.hermes/secrets/` with `chmod 600`:

```
~/.hermes/secrets/
├── airtable.env          # AIRTABLE_TOKEN=patXXXX
├── cloudflare.env         # CF_ACCOUNT_ID, CF_API_TOKEN
├── github.env             # GH_TOKEN
└── google-service-account.json  # GCP service account (hermes-kulino project)
```

### 6.2 MCP Env Var Injection

**HOW IT WORKS** (from `mcp_tool.py` line 194-209):

```python
def _build_safe_env(user_env):
    # 1. Start with ONLY safe baseline vars
    env = {}
    for key, value in os.environ.items():
        if key in _SAFE_ENV_KEYS or key.startswith("XDG_"):
            env[key] = value
    
    # 2. Then add user-specified vars from config
    if user_env:
        env.update(user_env)
    
    return env
```

**Safe env keys**: `PATH`, `HOME`, `USER`, `LANG`, `LC_ALL`, `TERM`, `SHELL`, `TMPDIR`, `XDG_*`

### 6.3 Config Example (Safe)

```yaml
mcp_servers:
  mempalace:
    command: "/usr/bin/python3.12"
    args: ["-m", "mempalace.mcp_server"]
    env:
      MEMPALACE_PALACE: "/root/.mempalace/palace"
      # NO credentials here — reads from palace config file
```

```yaml
mcp_servers:
  gbrain:
    command: "/root/.bun/bin/bun"
    args: ["run", "/root/gbrain/src/cli.ts", "serve"]
    env:
      # GBrain reads own config at ~/.gbrain/config.json
      # LOCAL embedding only — no external API keys needed
```

### 6.4 What NOT to Do

```yaml
# WRONG — credentials in config
mcp_servers:
  myserver:
    command: "/usr/bin/python3.12"
    args: ["-m", "my.mcp_server"]
    env:
      API_KEY: "sk-XXXX"  # ❌ NEVER put real keys here
      DB_PASSWORD: "secret123"  # ❌
```

### 6.5 Credential Redaction

When MCP tool errors occur, credentials are automatically redacted:

```python
# From mcp_tool.py line 174-187
_CREDENTIAL_PATTERN matches:
- ghp_[A-Za-z0-9_]{1,255}     # GitHub PAT
- sk-[A-Za-z0-9_]{1,255}      # OpenAI keys
- Bearer\s+\S+                # Bearer tokens
- token=[^\s&,;"']{1,255}    # token=...
- key=[^\s&,;"']{1,255}       # key=...
- API_KEY=[^\s&,...55}        # API_KEY=...
- password=[^\s&,;"']{1,255}  # password=...
- secret=[^\s&,;"']{1,255}    # secret=...
```

**Example**: Error message `Failed to connect: API_KEY=sk-abc123...` → `Failed to connect: API_KEY=[REDACTED]`

---

## 7. Comparative Analysis

### 7.1 Layer Feature Comparison

| Feature | Hermes Memory | MemPalace | GBrain |
|---------|--------------|-----------|--------|
| **Type** | Key-value JSON | Vector + KG | Vector + KG + Full-text |
| **Search** | Keyword (session) | Semantic | Hybrid (vector+keyword+RRF) |
| **KG** | No | Yes (SQLite) | Yes (Postgres) |
| **Time-travel** | No | Yes (`as_of` date) | No |
| **Diary** | No | Yes (AAAK format) | No |
| **Git sync** | No | No | Yes (Obsidian vault) |
| **Embedding** | N/A | Local ONNX | Local (all-MiniLM) |
| **Storage** | JSON files | ChromaDB + SQLite | PGLite (WASM) |
| **Tool count** | 2 (memory, session_search) | 33 tools | 34 tools |
| **Persistence** | Session | Permanent | Permanent |
| **Cross-session** | Via session_search | Via KG + search | Via query |

### 7.2 Use Case Selection

| Use Case | Best Layer | Tool |
|----------|-----------|------|
| "User prefers concise responses" | Hermes Memory | `memory(action='add', target='user')` |
| "Pak CEO = @bungkus, Jogjakarta" | MemPalace KG | `mcp_mempalace_kg_add()` |
| "Last session we discussed X" | Hermes session_search | `session_search("X")` |
| "Find info about StarHabit" | GBrain | `mcp_gbrain_query()` |
| "Remember this for next session" | MemPalace Diary | `mcp_mempalace_diary_write()` |
| "Update project documentation" | GBrain | `mcp_gbrain_put_page()` |
| "Sync Obsidian vault to brain" | GBrain | `mcp_gbrain_sync_brain()` |
| "What do we know about Kiano?" | MemPalace KG | `mcp_mempalace_kg_query("Kiano")` |
| "System works on MiniMax-M2.7" | MemPalace KG | `mcp_mempalace_kg_add()` |
| "Quick note about today" | MemPalace Diary | `mcp_mempalace_diary_write()` |

### 7.3 Performance Comparison

| Operation | MemPalace | GBrain | Notes |
|-----------|-----------|--------|-------|
| Semantic search | ~100ms | ~150ms | GBrain does hybrid (vector+keyword+RRF) |
| KG query | ~50ms | N/A | SQLite-based |
| Diary write | ~80ms | N/A | ChromaDB write |
| Page write | N/A | ~200ms | PGLite write + re-embed |
| Vault sync | N/A | ~5s | Full git sync |
| Status check | ~20ms | ~30ms | Lightweight |

### 7.4 Scalability

| Layer | Max drawers/pages | Search quality | Notes |
|-------|------------------|----------------|-------|
| MemPalace | ~10,000 drawers | Degrades >1,000 | ChromaDB single-instance |
| GBrain | ~100,000 pages | Stable | PGLite embedded Postgres |
| Hermes Memory | ~100 entries | Full recall | JSON file, no search index |

**Recommendation**: Keep MemPalace for working memory (<1,000 drawers), GBrain for long-term knowledge (unlimited).

### 7.5 Failure Mode Comparison

| Failure | MemPalace | GBrain | Impact |
|---------|-----------|--------|--------|
| ChromaDB crash | Writes to fallback JSON | — | Data preserved, restored on restart |
| PGLite corruption | — | Full re-sync from git | Data preserved in Obsidian vault |
| MCP server down | Tools unavailable | Tools unavailable | Gateway auto-restarts server |
| Disk full | Write fails, fallback | Write fails | Alert + manual cleanup |

---

## 8. Troubleshooting

### MCP Tools Not Registered

```bash
# 1. Check gateway log
grep "registered.*tool" /root/.hermes/logs/agent.log

# 2. If missing, check MCP server processes
ps aux | grep -E "mempalace|gbrain" | grep -v grep

# 3. Restart MCP servers
pkill -f "mempalace.mcp_server"
pkill -f "gbrain.*cli.ts serve"
sleep 2
/usr/bin/python3.12 -m mempalace.mcp_server &
/root/.bun/bin/bun /root/gbrain/src/cli.ts serve &

# 4. Restart gateway
ps aux | grep "hermes.*gateway" | grep -v grep | awk '{print $2}' | xargs kill
cd /root/.hermes/hermes-agent
nohup /root/.hermes/hermes-agent/venv/bin/python -m hermes_cli.main gateway run --replace &
```

### MemPalace Import Fails

```bash
# Check Python path
python3 -c "import mempalace.mcp_server; print('OK')"

# If fails, reinstall
source ~/.hermes/mempalace-venv/bin/activate
pip install --force-reinstall mempalace

# Check palace directory
ls -la ~/.mempalace/palace/
```

### GBrain Embedding Server Down

```bash
# Check embed server
curl -s http://localhost:8788/health

# If down, restart
cd /root/gbrain
/root/.bun/bin/bun run scripts/local-embedding-server.py &
```

### Empty Search Results

```python
# Reconnect to refresh HNSW index
mcp_mempalace_mempalace_reconnect()

# Check data exists
mcp_mempalace_mempalace_status()
mcp_gbrain_get_health()
```

### Gateway Crash Loop

```bash
# Check for config errors
/root/.hermes/hermes-agent/venv/bin/python -c "
import yaml
with open('/root/.hermes/config.yaml') as f:
    config = yaml.safe_load(f)
print('Config valid:', 'mcp_servers' in config)
"

# Restore from backup if needed
cp ~/.hermes/config.yaml.backup ~/.hermes/config.yaml
```

---

## 9. Security Audit

### ✅ Implemented Protections

| Protection | Implementation | Location |
|------------|---------------|----------|
| Env var filtering | Only safe vars passed to MCP subprocesses | mcp_tool.py:169-172 |
| Credential redaction | Regex pattern removes keys from error messages | mcp_tool.py:174-187 |
| Secret file perms | `chmod 600` on all secrets files | ~/.hermes/secrets/ |
| Stdio isolation | Each MCP server = separate subprocess | mcp_tool.py (async loop) |
| Config validation | YAML parsing catches errors early | Gateway startup |
| No credentials in config | MCP env vars are non-sensitive paths only | config.yaml |

### ⚠️ Risk Mitigation

| Risk | Mitigation | Acceptable? |
|------|------------|-------------|
| Config file write access = owned | Assumes filesystem already compromised | ✅ Yes |
| MemPalace palace path in env | Path only, no credentials | ✅ Yes |
| GBrain local-only embedding | No external API = no key exposure | ✅ Yes |
| `redact_pii: false` | Logs stay local, platform encrypts in-transit | ⚠️ If logs go to cloud, enable |

### Recommended Hardening (Optional)

```yaml
# In config.yaml — enable PII redaction if logs go to cloud
privacy:
  redact_pii: true  # Enable if using cloud log storage
```

```bash
# Restrict secrets directory further
chmod 700 ~/.hermes/secrets/
chmod 600 ~/.hermes/secrets/*

# Audit log access
chmod 640 ~/.hermes/logs/*.log
```

---

## 10. Related Skills

- `mempalace-integration`: MemPalace-only integration guide (deprecated — use this instead)
- `gbrain-install`: GBrain installation and configuration
- `unified-memory-architecture`: Alternative architecture patterns
- `hermes-gateway-monitoring-backup`: Gateway monitoring and backup

---

*Last updated: 2026-04-25*
*Author: bungkust*
*Version: 1.0.0*
