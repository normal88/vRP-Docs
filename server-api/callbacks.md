# Callbacks

The callback system allows the server to call functions on the client and receive a return value.

---

## Registering

### vRP.RegisterServerCallback / vRP.RegisterCallback

Registers a server-side handler that clients can trigger.

```lua
vRP.RegisterCallback("myResource:getPlayerData", function(source, ...)
    local user_id = vRP.getUserId(source)
    return { money = vRP.getMoney(user_id) }
end)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | `string` | Callback name |
| `handler` | `function` | `function(source, ...) → any` |

> `RegisterServerCallback` and `RegisterCallback` are aliases.

---

## Triggering Client Callbacks

### vRP.TriggerCallback

Calls a callback registered on the **client** side. Blocks until the client responds (sync).

```lua
local weapons = vRP.TriggerCallback("vRP:getWeapons", source)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | `string` | Callback name |
| `source` | `number` | Player server ID |
| `...` | `any` | Additional arguments |

**Returns:** `any` — The value returned by the client handler.

---

### vRP.Callback

Async version — calls the client callback without blocking the server thread.

```lua
vRP.Callback("vRP:getWeapons", source, function(weapons)
    print("Got weapons:", json.encode(weapons))
end)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | `string` | Callback name |
| `source` | `number` | Player server ID |
| `callback` | `function` | Called with the result |
| `...` | `any` | Additional arguments |

---

## Client Side (registering the handler)

On the **client**, register callback handlers via `vRPClient.RegisterCallback`:

```lua
vRPClient.RegisterCallback("vRP:getWeapons", function()
    return vRPClient.getWeapons()
end)
```
