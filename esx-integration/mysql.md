# MySQL & oxmysql

vRP+ supports both the legacy `MySQL` interface and the modern `oxmysql` style.

---

## MySQL.Async (legacy)

Non-blocking queries with callbacks.

### MySQL.Async.execute

```lua
MySQL.Async.execute("UPDATE users SET money = ? WHERE identifier = ?",
    { 5000, identifier },
    function(affectedRows)
        print("Rows affected:", affectedRows)
    end
)
```

---

### MySQL.Async.fetchAll

```lua
MySQL.Async.fetchAll("SELECT * FROM users WHERE job = ?", { "police" },
    function(rows)
        for _, row in ipairs(rows) do
            print(row.identifier, row.money)
        end
    end
)
```

---

### MySQL.Async.fetchScalar

Returns a single value from the first column of the first row.

```lua
MySQL.Async.fetchScalar("SELECT money FROM users WHERE identifier = ?",
    { identifier },
    function(money)
        print("Money:", money)
    end
)
```

---

### MySQL.Async.insert

```lua
MySQL.Async.insert("INSERT INTO logs (player, action) VALUES (?, ?)",
    { identifier, "arrested" },
    function(insertId)
        print("Log ID:", insertId)
    end
)
```

---

## MySQL.Sync (legacy, blocking)

> Use with caution — blocks the server thread.

| Function | Description |
|----------|-------------|
| `MySQL.Sync.execute(query, params)` | Execute query, returns result |
| `MySQL.Sync.fetchAll(query, params)` | Returns `table[]` |
| `MySQL.Sync.fetchScalar(query, params)` | Returns single value |

---

## oxmysql style

The preferred modern API. All functions support an optional callback or can be `Citizen.Await`-ed.

### MySQL.update

```lua
MySQL.update("UPDATE users SET money = ? WHERE identifier = ?", { 5000, identifier })
```

---

### MySQL.query

```lua
MySQL.query("SELECT * FROM users WHERE job = ?", { "police" }, function(rows)
    for _, row in ipairs(rows) do print(row.identifier) end
end)
```

---

### MySQL.single

Returns only the first row.

```lua
MySQL.single("SELECT * FROM users WHERE identifier = ?", { identifier }, function(row)
    if row then print(row.money) end
end)
```

---

### MySQL.scalar

Returns a single value.

```lua
MySQL.scalar("SELECT money FROM users WHERE identifier = ?", { identifier }, function(money)
    print(money)
end)
```

---

### MySQL.insert

```lua
MySQL.insert("INSERT INTO logs (player, action) VALUES (?, ?)", { identifier, "arrested" }, function(id)
    print("Insert ID:", id)
end)
```

---

### MySQL.prepare

Prepares and executes a statement synchronously.

```lua
local result = MySQL.prepare("SELECT money FROM users WHERE identifier = ?", { identifier })
```

---

## Async/Await pattern

```lua
local p = promise.new()
MySQL.scalar("SELECT money FROM users WHERE identifier = ?", { identifier }, function(money)
    p:resolve(money)
end)
local money = Citizen.Await(p)
print("Money:", money)
```
