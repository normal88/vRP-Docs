# Groups & Permissions

Functions for managing player groups (jobs, factions) and permission checks.

---

## Groups

### vRP.getUserGroups

Gets all groups assigned to a user.

```lua
local groups = vRP.getUserGroups(user_id)
-- e.g. { "police", "admin" }
```

**Returns:** `string[]`

---

### vRP.addUserGroup

```lua
vRP.addUserGroup(user_id, "mechanic")
```

---

### vRP.removeUserGroup

```lua
vRP.removeUserGroup(user_id, "mechanic")
```

---

### vRP.hasGroup

```lua
if vRP.hasGroup(user_id, "police") then
    -- player is a cop
end
```

**Returns:** `boolean`

---

### vRP.getUserGroupByType

Gets the user's group of a specific type (e.g., their job).

```lua
local job = vRP.getUserGroupByType(user_id, "job")
-- e.g. "police", "taxi", ""
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `user_id` | `number` | The user's unique ID |
| `gtype` | `string` | Group type (e.g. `"job"`) |

**Returns:** `string` — Group name, or empty string if none.

---

### vRP.getUsersByGroup

Gets all online `user_id`s that have a specific group.

```lua
local cops = vRP.getUsersByGroup("police")
for _, uid in ipairs(cops) do
    -- ...
end
```

**Returns:** `number[]`

---

## Permissions

### vRP.getUserPermissions

Gets all permissions for a user (derived from their groups).

```lua
local perms = vRP.getUserPermissions(user_id)
```

**Returns:** `string[]`

---

### vRP.hasPermission

```lua
if vRP.hasPermission(user_id, "police.arrest") then
    -- allowed
end
```

**Returns:** `boolean`

---

### vRP.hasPermissions

Checks that a user has **all** of the listed permissions.

```lua
local ok = vRP.hasPermissions(user_id, {"police.arrest", "police.cuff"})
```

**Returns:** `boolean`

---

### vRP.hasSourcePermission

Same as `hasPermission` but takes a server `source` instead of `user_id`.

```lua
if vRP.hasSourcePermission(source, "admin.noclip") then
    -- ...
end
```

**Returns:** `boolean`

---

### vRP.getUsersByPermission

Gets all online users that have a specific permission.

```lua
local admins = vRP.getUsersByPermission("admin.ban")
```

**Returns:** `number[]`
