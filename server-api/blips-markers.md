# Blips & Markers

Functions to add/remove map blips and world-space interaction markers for a player.

---

## Blips

### vRP.addBlip

Adds a one-time blip (not persisted on reconnect).

```lua
vRP.addBlip(source, 100.0, 200.0, 30.0, 1, 2, "My Location")
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `source` | `number` | Player server ID |
| `x` | `number` | X coordinate |
| `y` | `number` | Y coordinate |
| `z` | `number` | Z coordinate |
| `idtype` | `number` | Blip sprite ID |
| `idcolor` | `number` | Blip color ID |
| `text` | `string` | Blip label |

---

### vRP.addBlips

Adds a persistent blip that is re-synced when the player spawns.

```lua
vRP.addBlips(source, 100.0, 200.0, 30.0, 1, 2, "My Location")
```

Same parameters as `addBlip`.

---

### vRP.removeBlip

```lua
vRP.removeBlip(source, blipId)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `source` | `number` | Player server ID |
| `id` | `number` | Blip handle to remove |

---

## Markers

### vRP.addMarker

Adds an interactive world-space marker for a player.

```lua
vRP.addMarker(source,
    100.0, 200.0, 29.5,   -- position
    1.0, 1.0, 1.0,         -- scale (x, y, z)
    0, 150, 255, 180,      -- color RGBA
    30.0,                  -- visible distance
    "circle",              -- icon
    "Press ~INPUT_CONTEXT~ to interact",
    "myResource:onMarkerEnter"
)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `source` | `number` | Player server ID |
| `x/y/z` | `number` | World position |
| `sx/sy/sz` | `number` | Scale |
| `r/g/b/a` | `number` | Color (0–255) |
| `visible_distance` | `number` | Draw distance in meters |
| `icon` | `string` | Interaction icon |
| `txtUI` | `string` | Interaction hint text |
| `eventName` | `string` | Event triggered on interaction |

---

### vRP.removeMarker

Removes a marker at specific world coordinates.

```lua
vRP.removeMarker(source, 100.0, 200.0, 29.5)
```

---

### vRP.reloadMarkers

Re-syncs all markers for a player (e.g., after reconnect).

```lua
vRP.reloadMarkers(source)
```
