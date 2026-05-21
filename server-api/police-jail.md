# Police & Jail

---

## vRP.jail

Sends a player to jail for a specified duration.

```lua
vRP.jail(source, {}, 30)  -- jail for 30 minutes
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `source` | `number` | Player server ID |
| `data` | `table` | Jail configuration options |
| `duration` | `number` | Jail duration in **minutes** |

---

## Example

```lua
-- Police officer arrests a suspect
RegisterNetEvent("myPoliceResource:arrest")
AddEventHandler("myPoliceResource:arrest", function(targetSource, minutes)
    local user_id = vRP.getUserId(source)
    if vRP.hasPermission(user_id, "police.arrest") then
        vRP.jail(targetSource, {}, minutes)
        vRP.notify(targetSource, "You have been arrested for " .. minutes .. " minutes.", "error")
    end
end)
```
