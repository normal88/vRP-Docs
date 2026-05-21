# Server API Overview

All functions are available on the `vRP` object, obtained via:

```lua
vRP = exports["vrp"]:getvRP()
```

| Module | Description |
|--------|-------------|
| [User Identification](user-identification.md) | Get user IDs, sources, identifiers |
| [Money](money.md) | Cash, bank, payments, withdrawals |
| [Groups & Permissions](groups-permissions.md) | Job groups, permission checks |
| [Health & Status](health-status.md) | Health, hunger, thirst, coma |
| [Inventory](inventory.md) | Items, weights, chests |
| [Animations & Screen Effects](animations.md) | Play/stop anims, screen effects |
| [Blips & Markers](blips-markers.md) | Map blips and interaction markers |
| [Vehicles](vehicles.md) | Closest vehicle lookup |
| [Notifications](notifications.md) | In-game notifications |
| [Webhooks](webhooks.md) | Discord webhook logging |
| [Callbacks](callbacks.md) | Server ↔ client callbacks |
| [Data Storage](data-storage.md) | Key-value server data |
| [Menu System](menu-system.md) | Open menus, prompts, requests |
| [Proximity](proximity.md) | Nearest player detection |
| [Police & Jail](police-jail.md) | Jail system |
