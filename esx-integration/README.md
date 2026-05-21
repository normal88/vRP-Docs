# ESX Integration Overview

vRP+ runs on top of ESX. The ESX shared object is available server-side after importing:

```lua
-- Already done in vrp/import.lua — no need to re-import inside vrp resources
ESX = exports["es_extended"]:getSharedObject()
```

| Page | Description |
|------|-------------|
| [xPlayer Object](xplayer.md) | Per-player ESX methods (money, inventory, job, weapons) |
| [MySQL & oxmysql](mysql.md) | Database queries |
