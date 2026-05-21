# User Identification

Functions for resolving player identifiers, sources, and session data.

---

## vRP.getUserId

Gets the `user_id` for a connected player.

```lua
local user_id = vRP.getUserId(source)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `source` | `number` | Player server ID |

**Returns:** `number|nil` — The user's unique ID, or `nil` if not found.

---

## vRP.getUserSource

Gets the player's server source from their `user_id`.

```lua
local source = vRP.getUserSource(user_id)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `user_id` | `number` | The user's unique ID |

**Returns:** `number|nil` — The player's server source, or `nil` if offline.

> **Alias:** `vRP.getSourceByUserId(user_id)`

---

## vRP.getUserIdByIdentifiers

Gets a `user_id` by license identifier (works for offline players).

```lua
local user_id = vRP.getUserIdByIdentifiers("license:xxxxx")
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `identifier` | `string` | License identifier (e.g. `"license:abc123"`) |

**Returns:** `number|nil`

---

## vRP.isConnected

Checks if a user is currently online.

```lua
local online = vRP.isConnected(user_id)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `user_id` | `number` | The user's unique ID |

**Returns:** `boolean`

---

## vRP.getUsers

Gets all currently connected users.

```lua
local users = vRP.getUsers()
-- users[user_id] = User object
```

**Returns:** `table<number, User>`

---

## vRP.getUserTmpTable

Gets the user's in-memory temporary data table.

```lua
local tmp = vRP.getUserTmpTable(user_id)
if tmp then
    print(tmp.handcuffed)
end
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `user_id` | `number` | The user's unique ID |

**Returns:** `UserTmpTable|nil`

> **Alias:** `vRP.getUserDataTable(user_id)`

### UserTmpTable fields

| Field | Type | Description |
|-------|------|-------------|
| `inventory` | `table` | Player's inventory contents |
| `handcuffed` | `boolean` | Whether player is handcuffed |
| `spawns` | `number` | Number of times player has spawned |
| `selfweapons` | `table[]` | Player's saved weapons |
| `savedAppearance` | `table` | Player's saved skin/appearance |

---

## vRP.getDataIdentifier

Gets the player's ESX identifier string.

```lua
local identifier = vRP.getDataIdentifier(source)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `source` | `number` | Player server ID |

**Returns:** `string`

---

## vRP.getUserAvatar

Gets the player's Discord avatar URL (synchronous).

```lua
local url = vRP.getUserAvatar(source)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `source` | `number` | Player server ID |

**Returns:** `string` — Avatar URL.

> **Async version:** `vRP.getUserAvatarASync(source)`

---

## vRP.getIdsBySource

Gets a mapping of all active server sources to their `user_id`s.

```lua
local map = vRP.getIdsBySource()
-- map[source] = user_id
```

**Returns:** `table<number, number>`
