---
name: model-router
description: Multi-model auto-routing skill — main model handles daily queries, complex tasks are automatically spawned to a dedicated model via Profile Spawn
version: 1.0.0
author: Hermes Agent
license: MIT
category: productivity
metadata:
  hermes:
    tags: [model-routing, multi-model, task-delegation]
    description: Automatically routes complex writing and analysis tasks to a dedicated model while keeping simple conversations on the main model
---

# Multi-Model Auto-Routing Skill

## Overview

When a user submits a task, the main agent evaluates its complexity and decides whether to route it to a dedicated model via Profile Spawn. This spawns a new Hermes instance with the target model pre-configured, without modifying the current session's configuration.

**Routing mechanism**: Profile Spawn (`{alias} chat -q 'prompt'`). Profile aliases already embed the profile reference — no need for `--profile` flag.

---

## Routing Decision Flow

```
Receive request
    │
    ├─ User explicitly specifies a model ("Use [model] to write this")?
    │   └─ Yes → Route directly (skip evaluation)
    │
    ├─ Task matches trigger conditions?
    │   └─ Yes → Route to dedicated model
    │       ├─ Notify user: "I'm delegating this to the writing model"
    │       ├─ Spawn sub-process with full context
    │       └─ Wait for result and present to user
    │
    └─ No → Stay on main model (handle directly)
```

### Trigger Conditions

**A. Complex Writing**
- Audit reports, workpapers, remediation opinions
- "Write a report", "draft", "compose" + long content
- Regulatory compliance documents, risk analysis reports
- Structured output exceeding 500 characters

**B. Complex Analysis**
- "Analyze the following", "evaluate risks", "compare"
- Multi-step reasoning, comparative analysis
- Domain-specific methodology content
- Large context window required (50K+ tokens)

**C. Multi-modal Tasks**
- Image/video analysis
- Long document interpretation (multi-page PDF/DOCX)

### Not Routed

- Short Q&A (<100 chars)
- Small talk, greetings
- Simple lookups ("weather", "search for X")
- Translation/summary (brief content)
- Formatting, simple calculations
- File operations, system commands

---

## Execution Flow

### Flow A: Auto-routing (user did not specify a model)

```
1. Receive user request
2. Evaluate → does not match → handle directly → done
3. Evaluate → matches →
   a. Notify user
   b. Build sub-process prompt (with full context)
   c. terminal("{alias} chat -q 'prompt'", timeout=120)
   d. Wait for result
   e. Present to user
```

### Flow B: User explicitly specifies

```
1. User says "Use [model] to write this" or similar
2. Skip evaluation → execute Flow A step a-e
```

### Timeout & Degradation

| Scenario | Action |
|----------|--------|
| No response for 30s | Notify user, fall back to main model |
| Empty/error response | Notify user, fall back to main model |
| terminal timeout (120s) | Suggest splitting into smaller chunks |

---

## Model Architecture Template

| Role | Profile | Command | Routing |
|------|---------|---------|---------|
| 🏠 Main Model | default | Current session | Daily conversation, simple queries |
| ✍️ Writing/Analysis | `{profile-name-a}` | `{alias-a} chat -q '...'` | Auto-routed: complex writing/analysis |
| 🛡️ Backup | `{profile-name-b}` | `{alias-b} chat -q '...'` | Manual invocation only |

### Profile Creation (for users to adapt)

```bash
# 1. Create profile (clone default config)
hermes profile create {profile-name} --clone

# 2. Configure model
# Edit ~/.hermes/profiles/{profile-name}/config.yaml:
#   model.default: {model-name}
#   model.provider: {provider-name}

# 3. Create alias (if system command conflicts exist)
hermes profile alias {profile-name} --name {alias-name}
```

---

## Deployment

### Prerequisites

- Hermes Agent >= 0.12.0
- API keys for three LLM providers (in `~/.hermes/.env` or `config.yaml` `providers` section)
- Profiles created per the steps above

### API Key Configuration

```bash
# ~/.hermes/.env (example)
API_KEY_MAIN="your-api-key-for-main-model"
API_KEY_WRITER="your-api-key-for-writing-model"
API_KEY_BACKUP="your-api-key-for-backup-model"
```

### Provider Config Template

```yaml
# ~/.hermes/config.yaml — providers section
providers:
  {provider-a}:
    api_mode: chat_completions
    model: {model-name-a}
    model_display_name: {display-name-a}
  {provider-b}:
    api_mode: chat_completions
    model: {model-name-b}
    model_display_name: {display-name-b}
```

### Loading the Skill

```bash
/skill model-router
```

No additional steps needed once loaded — routing is automatic.

---

## Pitfalls

1. **Do NOT modify current session config**: Always use Profile Spawn. `hermes config set delegation.provider` does not take effect in the current session.
2. **Context isolation**: Sub-processes start a fresh session. Pass full context via the `-q` parameter.
3. **Timeout**: Set terminal timeout to 120s+ for long tasks.
4. **Sub-process limitations**: Writing/analysis only — no file or system operations in sub-processes.
5. **No redundant notification**: Inform the user once about routing, do not repeat.

---

## References

- `references/provider-verification.md` — API connectivity check templates
- `references/kimi-provider-setup.md` — Full provider and profile configuration guide

## License

MIT
