# Vehicles

---

## vRP.getClosestVehicle

Gets the network ID of the vehicle closest to a player.

```lua
-- Synchronous
local netId = vRP.getClosestVehicle(source)

-- Async with callback
vRP.getClosestVehicle(source, function(netId)
    if netId then
        print("Closest vehicle netId:", netId)
    end
end)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `source` | `number` | Player server ID |
| `callback` | `function?` | Optional async callback |

**Returns:** `number|nil` — Network ID of the closest vehicle, or `nil` if none nearby.

> Use `NetworkGetEntityFromNetworkId(netId)` on the client to get the local entity handle.
