# Proximity

---

## vRP.getNearestPlayer

Gets the server source of the player nearest to a given player.

```lua
vRP.getNearestPlayer(source, {5}, function(nearestSource)
    if nearestSource then
        print("Nearest player:", nearestSource)
    else
        print("No players within range")
    end
end)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `source` | `number` | Player server ID (the searcher) |
| `options` | `table` | `{radius}` — e.g. `{5}` for 5 meters |
| `callback` | `function` | `function(nearestSource: number|nil)` |

> The `options` table's first element is the search radius in meters.
