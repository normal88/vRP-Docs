# Notifications

---

## vRP.notify

Sends an in-game notification to a player.

```lua
vRP.notify(source, "Welcome to the server!", "success")
vRP.notify(source, "You don't have permission.", "error")
vRP.notify(source, "Checkpoint reached.", "info")
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `source` | `number` | Player server ID |
| `message` | `string` | Notification text |
| `type` | `string?` | `"success"`, `"info"`, or `"error"` (default: `"success"`) |

> To notify all players, loop over `GetPlayers()` and call `vRP.notify` for each source.
