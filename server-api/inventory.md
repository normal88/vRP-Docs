# Inventory

Functions for managing player inventory items, weights, and chests.

---

## Item Definitions

### vRP.defInventoryItem

Registers a new item type. Call this during resource start.

```lua
vRP.defInventoryItem("bandage", "Bandage", "Restores 10 HP", {
    ["Use"] = {
        function(source, choice)
            vRP.varyHealth(source, 10)
        end,
        "Use the bandage"
    }
}, 0.2, "bandage.png")
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `idname` | `string` | Unique item identifier |
| `name` | `string\|function` | Display name or function returning it |
| `description` | `string` | Item description |
| `choices` | `table\|function` | Action choices |
| `weight` | `number?` | Weight in kg (default: 0) |
| `img` | `string?` | Image path |

---

### vRP.getItemData

```lua
local data = vRP.getItemData("bandage")
-- data.name, data.description, data.weight, data.img
```

**Returns:** `ItemData|nil`

---

### vRP.getAllItems

Returns all registered item definitions.

```lua
local items = vRP.getAllItems()
```

**Returns:** `table<string, ItemData>`

---

### vRP.getItemName

```lua
local name = vRP.getItemName("bandage")
```

**Returns:** `string`

---

### vRP.parseItem

Splits an item `idname` by `"|"` — used for parameterized items.

```lua
local args = vRP.parseItem("weapon|pistol")
-- args = { "weapon", "pistol" }
```

**Returns:** `string[]`

---

## Player Inventory

### vRP.getInventoryItemAmount

```lua
local count = vRP.getInventoryItemAmount(user_id, "bandage")
```

**Returns:** `number`

---

### vRP.giveInventoryItem

```lua
vRP.giveInventoryItem(user_id, "bandage", 3)
-- optional: suppress notification
vRP.giveInventoryItem(user_id, "bandage", 3, false)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `user_id` | `number` | The user's unique ID |
| `itemName` | `string` | Item identifier |
| `amount` | `number` | Amount to give |
| `notify` | `boolean?` | Show notification (default: `true`) |

---

### vRP.tryGetInventoryItem

Removes an item from the player's inventory. Returns `false` if they don't have enough.

```lua
if vRP.tryGetInventoryItem(user_id, "bandage", 1) then
    -- item consumed
end
```

**Returns:** `boolean`

---

### vRP.clearInventory

Removes all items from the player's inventory.

```lua
vRP.clearInventory(user_id)
```

---

### vRP.getUserInvTable

Returns the raw inventory table.

```lua
local inv = vRP.getUserInvTable(user_id)
-- inv.inventory["bandage"] = { amount = 3, hasItem = true }
```

---

## Weight

### vRP.getInventoryWeight

```lua
local weight = vRP.getInventoryWeight(user_id)
```

**Returns:** `number` — Current weight in kg.

---

### vRP.getInventoryMaxWeight

```lua
local max = vRP.getInventoryMaxWeight()
```

**Returns:** `number`

---

### vRP.computeItemsWeight

Calculates the total weight of an array of item objects.

```lua
local total = vRP.computeItemsWeight(items)
```

**Returns:** `number`

---

## UI

### vRP.openInventory

Opens the inventory menu for a player.

```lua
vRP.openInventory(source)
```

---

### vRP.openChest

Opens a shared chest UI for a player.

```lua
vRP.openChest(source, "storage_1", 50,
    function() print("chest closed") end,
    function(item, amount) print("added", item, amount) end,
    function(item, amount) print("removed", item, amount) end
)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `source` | `number` | Player server ID |
| `name` | `string` | Chest identifier |
| `max_weight` | `number` | Maximum chest weight |
| `cb_close` | `function?` | Called when chest closes |
| `cb_in` | `function?` | Called when item added |
| `cb_out` | `function?` | Called when item removed |
