# Position & Interior

---

## getPosition

Returns the local player's current world coordinates.

```lua
local x, y, z = getPosition()
```

**Returns:** `number, number, number`

---

## vRPClient.isInside

Checks whether the local player is inside a building/interior.

```lua
if vRPclient.isInside() then
    print("Player is indoors")
end
```

**Returns:** `boolean`

---

## vRPClient.getDistanceBetweenCoords

Calculates 3D distance between two points.

```lua
local x, y, z = getPosition()
local dist = vRPclient.getDistanceBetweenCoords(x, y, z, 200.0, 300.0, 30.0)
print("Distance:", dist, "m")
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `x/y/z` | `number` | First point |
| `x2/y2/z2` | `number` | Second point |

**Returns:** `number` — Distance in meters.
