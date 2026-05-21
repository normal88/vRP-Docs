# Money

Functions for managing a player's cash and bank balance.

---

## Cash

### vRP.getMoney

```lua
local cash = vRP.getMoney(user_id)
```

**Returns:** `number` — Current cash amount.

---

### vRP.setMoney

```lua
vRP.setMoney(user_id, 5000)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `user_id` | `number` | The user's unique ID |
| `value` | `number` | Amount to set |

---

### vRP.giveMoney

Adds cash to a player.

```lua
vRP.giveMoney(user_id, 1000)
```

---

### vRP.tryPayment

Takes cash from the player. Returns `false` if they can't afford it.

```lua
local success = vRP.tryPayment(user_id, 500)
if not success then
    -- insufficient funds
end
```

**Returns:** `boolean`

---

## Bank

### vRP.getBankMoney

```lua
local balance = vRP.getBankMoney(user_id)
```

**Returns:** `number`

---

### vRP.setBankMoney

```lua
vRP.setBankMoney(user_id, 10000)
```

---

### vRP.giveBankMoney

Adds money directly to the player's bank account.

```lua
vRP.giveBankMoney(user_id, 2500)
```

---

### vRP.tryBankPayment

Takes money from the bank. Returns `false` if insufficient funds.

```lua
local success = vRP.tryBankPayment(user_id, 1500)
```

**Returns:** `boolean`

---

## Transfers

### vRP.tryWithdraw

Moves money from bank → cash.

```lua
local success = vRP.tryWithdraw(user_id, 500)
```

**Returns:** `boolean`

---

### vRP.tryDeposit

Moves money from cash → bank.

```lua
local success = vRP.tryDeposit(user_id, 500)
```

**Returns:** `boolean`

---

### vRP.tryFullPayment

Tries to take payment — cash first, then bank if cash is insufficient.

```lua
local success = vRP.tryFullPayment(user_id, 750)
```

**Returns:** `boolean`

---

## Example

```lua
local user_id = vRP.getUserId(source)
if user_id then
    if vRP.tryPayment(user_id, 500) then
        vRP.notify(source, "You paid $500.", "success")
    else
        vRP.notify(source, "Not enough cash!", "error")
    end
end
```
