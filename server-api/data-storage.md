# Data Storage

Key-value storage for persistent server-wide data (not player-specific).

---

## vRP.getSData

Retrieves a stored value by key. Async — result delivered via callback.

```lua
vRP.getSData("my_resource:config", function(data)
    if data then
        local parsed = json.decode(data)
        print(parsed.someValue)
    end
end)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `key` | `string` | Data key |
| `callback` | `function` | `function(data: string)` |

---

## vRP.setSData

Stores a value by key. Values should be JSON-encoded strings.

```lua
vRP.setSData("my_resource:config", json.encode({ someValue = 42 }))
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `key` | `string` | Data key |
| `data` | `string` | Data value (JSON string) |

---

> For player-specific persistent data, use `xPlayer` methods or the ESX database directly.
