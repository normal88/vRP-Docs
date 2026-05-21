# Menu System

Functions for opening interactive menus, input prompts, and confirmation dialogs.

---

## vRP.openMenu

Opens a choice menu for a player.

```lua
vRP.openMenu(source, {
    name = "Vehicle Options",
    onclose = function()
        print("menu closed")
    end,
    ["Repair Vehicle"] = {
        function(source, choice)
            -- handle repair
        end,
        "Fully repairs your vehicle"
    },
    ["Wash Vehicle"] = {
        function(source, choice)
            -- handle wash
        end,
        "Cleans your vehicle"
    }
})
```

**MenuData structure:**

| Field | Type | Description |
|-------|------|-------------|
| `name` | `string` | Menu title |
| `css` | `table?` | CSS styling overrides |
| `onclose` | `function?` | Called when menu is closed |
| `[choice_label]` | `table` | `{ handler_fn, description_string }` |

---

## vRP.closeMenu

Closes the currently open menu for a player.

```lua
vRP.closeMenu(source)
```

---

## vRP.prompt

Opens a text input dialog and returns the player's response via callback.

```lua
vRP.prompt(source, "Enter your name:", "John", function(source, value)
    print("Player entered:", value)
end)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `source` | `number` | Player server ID |
| `prompt` | `string` | Prompt message |
| `default_value` | `string` | Pre-filled default text |
| `callback` | `function` | `function(source, value)` |

---

## vRP.request

Sends a yes/no confirmation request to a player.

```lua
vRP.request(source, "Accept the contract?", 30, function(source, accepted)
    if accepted then
        print("Player accepted!")
    end
end)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `source` | `number` | Player server ID |
| `message` | `string` | Request message |
| `timeout` | `number` | Seconds before auto-decline |
| `callback` | `function` | `function(source, accepted: boolean)` |
