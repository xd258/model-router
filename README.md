# Model Router — Multi-Model Auto-Routing Skill for Hermes Agent

## Overview

A Hermes Agent skill that automatically routes complex writing and analysis tasks to a dedicated model via Profile Spawn, while keeping simple conversations on the main model. Users can also manually specify which model to use.

**Key Architectural Decision**: Uses **Profile Spawn** (`{alias} chat -q 'prompt'`) instead of modifying config.yaml at runtime. The `delegation.provider` config is only read at session initialization and cannot be changed mid-session — this is a confirmed Hermes technical limitation.

## Features

- **Auto-routing**: Audit reports, risk analysis, compliance documents → routed to dedicated model
- **Manual override**: User explicitly specifies model → skips routing check
- **Timeout fallback**: Three-tier degradation (30s no-response → empty result → 120s timeout)
- **No system changes**: Current session config is never modified
- **Reusable**: All model/provider/endpoint names replaced with `{placeholder}` templates

## Architecture

```
User Request
    │
    ├─ Main Model (default) → Daily chat, simple queries
    │
    ├─ Writing/Analysis Model → Reports, complex analysis
    │   (Profile Spawn, session-agnostic)
    │
    └─ Backup Model → Manual invocation only
```

## File Structure

```
model-router/
├── SKILL.md                              # Routing logic & deployment guide
├── README.md                             # This file
└── references/
    ├── provider-verification.md          # API connectivity check templates
    └── kimi-provider-setup.md            # Provider & Profile configuration guide
```

## Prerequisites

- Hermes Agent >= 0.12.0
- API keys for three LLM providers (configured in `~/.hermes/.env` or `config.yaml`)
- Two Hermes profiles created (one for writing model, one optional for backup)

## Quick Start

### 1. Configure API Keys

```bash
# ~/.hermes/.env (example)
API_KEY_MAIN="your-api-key-for-main-model"
API_KEY_WRITER="your-api-key-for-writing-model"
API_KEY_BACKUP="your-api-key-for-backup-model"
```

### 2. Create Profiles

```bash
# Writing/analysis model profile
hermes profile create {writing-profile} --clone
# Edit ~/.hermes/profiles/{writing-profile}/config.yaml:
#   model.default: {writing-model}
#   model.provider: {writing-provider}

# Backup model profile (use alias if command conflicts exist)
hermes profile create {backup-profile} --clone
hermes profile alias {backup-profile} --name {backup-alias}
# Edit ~/.hermes/profiles/{backup-profile}/config.yaml:
#   model.default: {backup-model}
#   model.provider: {backup-provider}
```

### 3. Load the Skill

```bash
/skill model-router
```

## Routing Rules

### Auto-routing Triggers

| Category | Examples |
|----------|---------|
| Complex writing | Audit reports, compliance docs, risk analysis (>500 chars) |
| Complex analysis | Multi-step reasoning, comparative analysis, deep-dive |
| Large context | 50K+ token tasks, long document processing |

### Excluded (stays on main model)

- Short Q&A (<100 chars)
- Simple queries, weather, translations
- File operations, shell commands

## Known Technical Limitation

**`delegation.provider` runtime changes do NOT work mid-session.** This config is read once at session initialization. Writing to config.yaml has no effect on the current session. Always use Profile Spawn for model routing.

## License

MIT
