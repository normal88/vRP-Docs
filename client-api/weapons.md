# Weapons (Client)

---

## vRPClient.getWeaponTypes

Returns a list of all available weapon names (hashes as strings).

```lua
local types = vRPclient.getWeaponTypes()
for _, name in ipairs(types) do
    print(name)
end
```

**Returns:** `string[]`

---

## vRPClient.getWeapons

Returns the local player's current weapons and ammo counts.

```lua
local weapons = vRPclient.getWeapons()
-- weapons["WEAPON_PISTOL"] = { ammo = 50 }
```

**Returns:** `table<string, WeaponData>`

**WeaponData:**

| Field | Type | Description |
|-------|------|-------------|
| `ammo` | `number` | Current ammo count |

---

## vRPClient.giveWeapons

Gives weapons to the local player.

```lua
vRPclient.giveWeapons({
    ["WEAPON_PISTOL"] = { ammo = 100 },
    ["WEAPON_KNIFE"]  = { ammo = 0 }
}, false)  -- false = keep existing weapons
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `weapons` | `table<string, WeaponData>` | Weapons to give |
| `clear_before` | `boolean` | Remove all existing weapons first |
