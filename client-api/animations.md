# Animations & Screen Effects (Client)

---

## vRPClient.playAnim

Plays an animation sequence or scenario on the local player.

```lua
-- Standard animation
vRPclient.playAnim(false, {
    { "mp_common_fanim", "home_req_enter", 8.0 }
}, false)

-- Scenario (NPC task)
vRPclient.playAnim(false, {
    { task = "WORLD_HUMAN_STAND_MOBILE", play_exit = true }
}, false)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `upper` | `boolean` | `true` for upper-body only |
| `seq` | `AnimSequence[]\|ScenarioTask` | Animation steps or scenario |
| `looping` | `boolean` | Loop the animation |

**AnimSequence:**

| Index | Type | Description |
|-------|------|-------------|
| `[1]` | `string` | Animation dictionary |
| `[2]` | `string` | Animation name |
| `[3]` | `number?` | Loop count (default: 1) |

**ScenarioTask:**

| Field | Type | Description |
|-------|------|-------------|
| `task` | `string` | Scenario task name |
| `play_exit` | `boolean?` | Play exit animation |

---

## vRPClient.stopAnim

Stops the current animation on the local player.

```lua
vRPclient.stopAnim(false)   -- stop full body
vRPclient.stopAnim(true)    -- stop upper body only
```

---

## vRPClient.setRagdoll

Enables or disables ragdoll on the local player.

```lua
vRPclient.setRagdoll(true)   -- enable ragdoll
vRPclient.setRagdoll(false)  -- disable
```

---

## vRPClient.playScreenEffect

Plays a named screen overlay effect.

```lua
vRPclient.playScreenEffect("DrugsDrivingIn", 5)  -- 5 seconds
vRPclient.playScreenEffect("DeathFailOut", -1)   -- infinite
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | `string` | GTA effect name |
| `duration` | `number` | Seconds (`-1` for infinite) |

---

## vRPClient.stopScreenEffect

```lua
vRPclient.stopScreenEffect("DrugsDrivingIn")
```
