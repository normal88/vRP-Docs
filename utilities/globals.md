# Global Helpers

Utility functions available globally in all vRP+ resources.

---

## String Utilities

### splitString

Splits a string by a separator.

```lua
local parts = splitString("hello world", " ")
-- { "hello", "world" }
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `str` | `string` | String to split |
| `sep` | `string?` | Separator (default: whitespace) |

**Returns:** `string[]`

---

### joinStrings

Joins an array of strings with a separator.

```lua
local result = joinStrings({ "a", "b", "c" }, ", ")
-- "a, b, c"
```

---

### sanitizeString

Filters characters from a string.

```lua
-- Allow only alphanumeric
local clean = sanitizeString(input, "abcdefghijklmnopqrstuvwxyz0123456789", true)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `str` | `string` | Input string |
| `strchars` | `string` | Character set |
| `allow_policy` | `boolean` | `true` = allow only these chars, `false` = block these chars |

**Returns:** `string`

---

## Number Utilities

### parseInt

```lua
local n = parseInt("42")  -- 42
```

---

### parseDouble / parseFloat

```lua
local f = parseDouble("3.14")  -- 3.14
```

---

## Table Utilities

### tableHasValue

```lua
if tableHasValue({"police", "admin"}, "admin") then
    -- found
end
```

**Returns:** `boolean`

---

## Menu Builders

### registerMenuBuilder

Registers a function that populates a named menu (e.g. the main player menu).

```lua
registerMenuBuilder("main", function(add, data)
    add({
        ["My Option"] = {
            function(source, choice)
                -- handle
            end,
            "Description text"
        }
    })
end)
```

---

## Task

Creates a task with timeout, useful for async operations.

```lua
local t = Task(function(result)
    print("done:", result)
end, nil, 10000)  -- 10s timeout
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `callback` | `function` | Called on completion |
| `dparams` | `table?` | Default parameters |
| `timeout` | `number?` | Timeout in ms (default: 5000) |

**Returns:** `Task` — has a `done` boolean field.

---

## module

Loads a Lua module from a resource.

```lua
-- Load a module from another resource
local myModule = module("my_resource", "server/utils")

-- Load within vrp itself
local utils = module("vrp", "lib/utils")
```

---

## async

Wraps a function to run asynchronously.

```lua
local fn = async(function()
    Citizen.Wait(1000)
    return "done"
end)
fn()
```

---

## getProxy

Unwraps proxy-wrapped values. Used internally — you typically don't need this directly.

```lua
local value = getProxy(proxiedValue)
```

---

## Client: IDGenerator (Tools)

```lua
local gen = Tools.newIDGenerator()

local id1 = gen:gen()  -- 1
local id2 = gen:gen()  -- 2
gen:free(id1)
local id3 = gen:gen()  -- reuses 1
```

---

## Client: cache (ox_lib)

Read-only table updated by ox_lib:

```lua
local ped     = cache.ped      -- local player ped handle
local vehicle = cache.vehicle  -- current vehicle (0 if on foot)
local seat    = cache.seat     -- seat index (-1 = driver)
```
