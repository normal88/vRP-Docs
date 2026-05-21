# Health & Status

Functions for managing player health, hunger, thirst, and state checks.

---

## Health

### vRP.getHealth

Gets the player's current health value.

```lua
local health = vRP.getHealth(source)
-- or with callback:
vRP.getHealth(source, function(h) print(h) end)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `source` | `number` | Player server ID |
| `callback` | `function?` | Optional async callback |

**Returns:** `number`

---

### vRP.setHealth

```lua
vRP.setHealth(source, 200)
```

---

### vRP.varyHealth

Adds (or subtracts) from the player's health.

```lua
vRP.varyHealth(source, -50)  -- deal 50 damage
vRP.varyHealth(source, 100)  -- heal 100
```

---

### vRP.isInComa

Checks if the player is in a downed/coma state.

```lua
local coma = vRP.isInComa(source)
```

**Returns:** `boolean`

---

## Hunger & Thirst

### vRP.getHunger / vRP.getThirst

```lua
local hunger = vRP.getHunger(user_id)  -- 0–100
local thirst = vRP.getThirst(user_id)  -- 0–100
```

**Returns:** `number` (percentage 0–100)

---

### vRP.setHunger / vRP.setThirst

```lua
vRP.setHunger(user_id, 80)
vRP.setThirst(user_id, 60)
```

---

### vRP.varyHunger / vRP.varyThirst

Add to or subtract from the current value.

```lua
vRP.varyHunger(user_id, 20)   -- add 20% hunger
vRP.varyThirst(user_id, -10)  -- reduce thirst by 10%
```

---

## Interior

### vRP.isInside

Checks if a player is currently inside a building/interior.

```lua
local inside = vRP.isInside(source)
```

**Returns:** `boolean`
