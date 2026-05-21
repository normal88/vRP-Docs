# Events & Callbacks

---

## vRPClient.SecureNetEvent

Registers a secure network event handler on the client. Use this instead of the raw `AddEventHandler` for vRP+ events — it validates the sender.

```lua
vRPclient.SecureNetEvent("myResource:doSomething", function(data)
    print("received", data)
end)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `eventName` | `string` | Event name |
| `handler` | `function` | Handler function |

---

## vRPClient.RegisterCallback

Registers a client-side callback that the server can invoke with `vRP.TriggerCallback` or `vRP.Callback`.

```lua
vRPclient.RegisterCallback("myResource:getData", function()
    return { health = vRPclient.getHealth() }
end)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | `string` | Callback name |
| `handler` | `function` | Returns the value sent back to server |

---

## Built-in Client Events

These events are fired by vRP+ on the client. Listen to them with `AddEventHandler`.

### vRP:playerSpawn

Fires when the player spawns (or respawns).

```lua
AddEventHandler("vRP:playerSpawn", function(user_id, first_spawn)
    if first_spawn then
        print("First time spawning!")
    end
end)
```

| Argument | Type | Description |
|----------|------|-------------|
| `user_id` | `number` | The player's vRP user ID |
| `first_spawn` | `boolean` | `true` only on first spawn after joining |

---

### vRP:client:playerJoinGroup

Fires when the local player is added to a group.

```lua
AddEventHandler("vRP:client:playerJoinGroup", function(group)
    print("Joined group:", group)
end)
```

---

### vRP:client:playerLeaveGroup

Fires when the local player is removed from a group.

```lua
AddEventHandler("vRP:client:playerLeaveGroup", function(group)
    print("Left group:", group)
end)
```

---

### vRP:addBlip / vRP:removeBlip / vRP:syncBlips

Internal blip sync events. Triggered by the server — handled automatically by vRP+ internals.

---

### vRP:syncMarkers / vRP:removeMarkerAtCoords

Internal marker sync events. Handled automatically by vRP+ internals.
