# xPlayer Object

The `xPlayer` object is returned by `ESX.GetPlayerFromId(source)` and provides methods to interact with a player's ESX data.

```lua
local xPlayer = ESX.GetPlayerFromId(source)
if xPlayer then
    -- use xPlayer methods
end
```

---

## ESX Functions

### ESX.GetPlayerFromId

```lua
local xPlayer = ESX.GetPlayerFromId(source)
```

**Returns:** `xPlayer|nil`

---

### ESX.GetPlayerFromIdentifier

```lua
local xPlayer = ESX.GetPlayerFromIdentifier("license:abc123")
```

**Returns:** `xPlayer|nil`

---

### ESX.GetPlayers

```lua
local players = ESX.GetPlayers()
for _, xPlayer in ipairs(players) do
    print(xPlayer.source)
end
```

**Returns:** `xPlayer[]`

---

### ESX.RegisterServerCallback / ESX.TriggerServerCallback

```lua
-- Server
ESX.RegisterServerCallback("myResource:getData", function(source, cb, arg1)
    cb({ value = arg1 })
end)

-- Client
ESX.TriggerServerCallback("myResource:getData", function(result)
    print(result.value)
end, "hello")
```

---

## Money

| Method | Description |
|--------|-------------|
| `xPlayer.getMoney()` | Get cash |
| `xPlayer.setMoney(amount)` | Set cash |
| `xPlayer.addMoney(amount)` | Add cash |
| `xPlayer.removeMoney(amount)` | Remove cash |

---

## Accounts (Bank / Black Money)

```lua
local bank = xPlayer.getAccount("bank")
print(bank.money)  -- balance
```

| Method | Description |
|--------|-------------|
| `xPlayer.getAccount(name)` | Get an Account object |
| `xPlayer.addAccountMoney(name, amount)` | Add to account |
| `xPlayer.removeAccountMoney(name, amount)` | Remove from account |
| `xPlayer.setAccountMoney(name, amount)` | Set account balance |

**Account object fields:** `name`, `money`, `label`

Common account names: `"bank"`, `"black_money"`

---

## Inventory

| Method | Description |
|--------|-------------|
| `xPlayer.getInventory()` | Get all items |
| `xPlayer.getInventoryItem(name)` | Get a specific item |
| `xPlayer.addInventoryItem(name, count)` | Add item |
| `xPlayer.removeInventoryItem(name, count)` | Remove item |
| `xPlayer.setInventoryItem(name, count)` | Set item count |

**InventoryItem fields:** `name`, `label`, `count`, `weight`, `usable`, `rare`, `canRemove`

---

## Job

```lua
local job = xPlayer.getJob()
print(job.name, job.grade, job.grade_label)
```

| Method | Description |
|--------|-------------|
| `xPlayer.getJob()` | Get job object |
| `xPlayer.setJob(name, grade)` | Set job |

**Job object fields:** `name`, `label`, `grade`, `grade_name`, `grade_label`, `grade_salary`

---

## Weapons

| Method | Description |
|--------|-------------|
| `xPlayer.addWeapon(name, ammo)` | Give a weapon |
| `xPlayer.removeWeapon(name)` | Remove a weapon |
| `xPlayer.hasWeapon(name)` | Check if player has weapon |

---

## Metadata

```lua
xPlayer.setMeta("someKey", { value = 42 })
local data = xPlayer.getMeta("someKey")
```

| Method | Description |
|--------|-------------|
| `xPlayer.getMeta(key)` | Get metadata value |
| `xPlayer.setMeta(key, value)` | Set metadata value |

---

## xPlayer Properties

| Property | Type | Description |
|----------|------|-------------|
| `source` | `number` | Player server ID |
| `identifier` | `string` | Player identifier |
| `name` | `string` | Player display name |
| `job` | `Job` | Current job |
| `inventory` | `InventoryItem[]` | Inventory contents |
