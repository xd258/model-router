# Provider Verification Commands (Template)

Quick API connectivity checks for all three providers.

## Main Model

```bash
curl -s {api-endpoint}/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${API_KEY_VAR}" \
  -d '{"model":"{model-name}","messages":[{"role":"user","content":"Connectivity test"}],"max_tokens":50}' | jq .
```

## Writing/Analysis Model

```bash
curl -s {api-endpoint}/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${API_KEY_VAR}" \
  -d '{"model":"{model-name}","messages":[{"role":"user","content":"Connectivity test"}],"max_tokens":50}' | jq .
```

## Backup Model

```bash
curl -s {api-endpoint}/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${API_KEY_VAR}" \
  -d '{"model":"{model-name}","messages":[{"role":"user","content":"Connectivity test"}],"max_tokens":50}' | jq .
```

## Known Limitation: Runtime delegation.provider Changes Don't Work

`hermes config set delegation.provider {provider-name}` writes to config.yaml but the change is **NOT picked up** by the current session. This config is only read at session initialization.

**Solution**: Use Profile Spawn instead:
- Writing model: `{alias} chat -q 'prompt'`
- Backup model: `{alias} chat -q 'prompt'`

### Creating Profiles

```bash
hermes profile create {profile-name} --clone
# Edit ~/.hermes/profiles/{profile-name}/config.yaml → model.default={model-name}, model.provider={provider-name}
```

## Fallback Chain (Optional)

```yaml
fallback_providers:
  - {provider-a}
  - {provider-b}
```
