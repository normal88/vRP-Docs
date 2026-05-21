# Animations & Screen Effects

Server-side functions to trigger animations and screen effects on a player's client.

---

## Animations

### vRP.playAnim

Plays an animation sequence on a player.

```lua
vRP.playAnim(source, {
    true,   -- upper body only
    {
        { "mp_common_fanim", "home_req_enter", 8.0 }
    },
    false   -- not looping
})
```

**AnimationSequence structure:**

| Index | Type | Description |
|-------|------|-------------|
| `[1]` | `boolean` | Upper body only |
| `[2]` | `AnimationData[]` | Array of animation steps |
| `[3]` | `boolean` | Loop the sequence |

**AnimationData (each step):**

| Index | Type | Description |
|-------|------|-------------|
| `[1]` | `string` | Animation dictionary |
| `[2]` | `string` | Animation name |
| `[3]` | `number` | Blend in speed |

---

### vRP.stopAnim

Stops the current animation on a player.

```lua
vRP.stopAnim(source)
-- or with callback:
vRP.stopAnim(source, nil, function() print("stopped") end)
```

---

## Screen Effects

### vRP.playScreenEffect

Plays a screen overlay effect on a player.

```lua
vRP.playScreenEffect(source, "DrugsDrivingIn", 5000)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `source` | `number` | Player server ID |
| `name` | `string` | Effect name (GTA native name) |
| `duration` | `number` | Duration in milliseconds |

Common effect names: `"DrugsDrivingIn"`, `"DeathFailOut"`, `"FocusOut"`, `"SuccessNeutral"`

---

### vRP.stopScreenEffect

```lua
vRP.stopScreenEffect(source, "DrugsDrivingIn")
```
