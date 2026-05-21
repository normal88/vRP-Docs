# Health (Client)

---

## vRPClient.getHealth

Gets the local player's current health.

```lua
local hp = vRPclient.getHealth()
```

**Returns:** `number`

---

## vRPClient.setHealth

Sets the local player's health to an exact value.

```lua
vRPclient.setHealth(200)
```

---

## vRPClient.varyHealth

Adds (or subtracts) from the local player's health.

```lua
vRPclient.varyHealth(-25)  -- deal 25 damage
vRPclient.varyHealth(50)   -- heal 50
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `variation` | `number` | Amount to add (negative to subtract) |
