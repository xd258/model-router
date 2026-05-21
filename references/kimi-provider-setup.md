# Multi-Model Provider Setup Guide

## Provider Configuration Template

```yaml
# ~/.hermes/config.yaml — providers section
providers:
  {provider-a-name}:
    api_mode: chat_completions
    model: {model-name-a}
    model_display_name: {display-name-a}
  {provider-b-name}:
    api_mode: chat_completions
    model: {model-name-b}
    model_display_name: {display-name-b}
```

## Known Technical Limitation

### delegation.provider Runtime Changes Don't Work

`hermes config set delegation.provider {provider-name}` writes to config.yaml successfully, but the **current session's sub-agents will NOT use the new config**.

**Root Cause**: Delegation configuration is read only at session initialization and cached in the context.

**Impact**: Any routing approach depending on runtime delegation config modification is not feasible.

## Correct Approach: Profile Spawn

```bash
# Writing/Analysis model
{alias-a} chat -q 'prompt'

# Backup model (use alias if system command conflicts)
{alias-b} chat -q 'prompt'
```

### Profile Creation Steps

```bash
# 1. Create profile (clone default config)
hermes profile create {profile-name} --clone

# 2. Configure model
# Edit ~/.hermes/profiles/{profile-name}/config.yaml:
#   model.default: {model-name}
#   model.provider: {provider-name}
#   model.base_url: ''
#   model.api_key: ''

# 3. Create alias (if needed to avoid system command conflicts)
hermes profile alias {profile-name} --name {alias-name}
```

## Model Name Reference

| Scenario | Usage | Notes |
|----------|-------|-------|
| Direct API | Profile Spawn | `{alias} chat -q '...'` ✅ |
| `hermes chat -m {model}` | ❌ Does not work | Current session default model unchanged |
| `hermes chat --provider {provider} -m {model}` | ✅ Works | Less convenient than Profile Spawn |

## Fallback Chain Configuration

```yaml
fallback_providers:
  - {provider-a}
  - {provider-b}
```

Automatic fallback when main model is unavailable → Writing model → Backup model.

## API Connectivity Tests

```bash
# Writing model
curl -s {api-endpoint-a}/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${API_KEY_A}" \
  -d '{"model":"{model-name-a}","messages":[{"role":"user","content":"test"}],"max_tokens":50}'

# Backup model
curl -s {api-endpoint-b}/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${API_KEY_B}" \
  -d '{"model":"{model-name-b}","messages":[{"role":"user","content":"test"}],"max_tokens":50}'
```
