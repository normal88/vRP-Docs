# Webhooks

Send messages to Discord webhooks for logging and notifications.

---

## vRP.Webhook

```lua
local success, status, body, usedFallback = vRP.Webhook(urlOrName, msgOrTable, opts)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `urlOrName` | `string` | Webhook URL or a registered webhook name |
| `msgOrTable` | `string\|table` | Plain message string, or a full Discord payload table |
| `opts` | `WebhookOptions?` | Optional settings |

**Returns:**
- `success` — `boolean`
- `status` — HTTP status code
- `body` — Response body
- `usedFallback` — `boolean`, whether the fallback webhook was used

---

## WebhookOptions

| Field | Type | Description |
|-------|------|-------------|
| `username` | `string?` | Override bot username |
| `avatar_url` | `string?` | Override bot avatar URL |
| `embeds` | `table[]?` | Discord embed objects |
| `allowed_mentions` | `table?` | Allowed mentions config |
| `try_fallback_on_fail` | `boolean?` | Use fallback webhook on failure |

---

## Examples

**Simple message:**
```lua
vRP.Webhook("https://discord.com/api/webhooks/...", "Player joined the server!")
```

**With embed:**
```lua
vRP.Webhook("logs_webhook", {
    embeds = {
        {
            title = "Player Banned",
            description = "User ID: " .. user_id,
            color = 16711680  -- red
        }
    }
}, { username = "Ban Logger" })
```
