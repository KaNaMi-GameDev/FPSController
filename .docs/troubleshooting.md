# Troubleshooting

[Documentation map](index.md) | [Setup](getting-started.md) | [API reference](scripting.md)

## Character initialization

The character scene and `FPSController.instantiate()` do not call
`FPSController.update()` automatically. The character's `_ready()` only applies
the initial camera input lock. After the character enters the tree and becomes
ready, call `update()` once from the host. Calling it before readiness returns
without applying configuration.

Without that call, the character's Data defaults, collision dimensions and
masks, eye height, floor snap, rig settings, and processing state are not
initialized by the character. The rig's own `_ready()` still initializes the
camera independently. See [getting started](getting-started.md#applying-edits).

## Camera factory with a wrong scene root

`FPSControllerCamera.instantiate()` expects the UID-resolved scene to have an
`FPSControllerCamera` root. If that scene is replaced with a different root,
the current failure branch attempts to call `free()` on the failed typed cast
and can report a follow-up null access. The supplied scene has the correct root.
Keep its root class compatible or correct the factory when replacing the scene.

## Scene or UID cannot be loaded

The factories use `PACK_UID`, not script-relative scene paths. Import the whole
folder in the destination editor, preserve `.gd.uid` files and scene UID
headers, and check that no second copy has conflicting UIDs/class names.
Current external resource fallback paths start at `res://FPSController/`.
See [relocation](architecture.md#uids-and-relocation).

Use the supplied PackedScenes rather than attaching the scripts to empty nodes.
Removing/renaming uniquely named children breaks script references.

## No movement

| Check | Reason |
| --- | --- |
| `controller.update()` | Required once after the character becomes ready |
| Initialization errors | The controller may never reach normal physics processing |
| Host Input Map | Current source does not install default actions |
| Data action strings | Names must exactly match configured actions |
| `is_disabled()` / `move_enabled` | Input can be locked or movement disabled |
| Active camera | Movement normally requires `camera.is_current()` |
| Mouse capture | Movement normally requires captured mouse |
| Acceleration/speed | Zero acceleration prevents approach to target; zero speed has no target motion |
| Collision layers/placement | Embedded capsule or blocking geometry can prevent actual motion |

If `is_moving()` is true but position does not change, it may simply be blocked:
that flag tracks accepted input, not displacement.

## Mouse look or capture does not work

Only the current rig handles mouse input. Check `input_enabled`,
`data.look_enabled`, any `set_input_blocked()` lock, and captured mouse mode.
UI may consume an event before `_unhandled_input()`. There is no gamepad-look
implementation.

If look stops when the character is disabled, that is the default policy.
Set `camera_independent_input = true` for look during a character lock.

If Escape does nothing, add/configure `data.input_release_mouse` in the host
Input Map. The action is not automatically bound. Capture is global, not private
to one camera or viewport.

## Invalid capsule

Radius must be positive and finite. Total height must be finite and at least
twice radius. An invalid shape disables character physics/input, blocks rig
input, and emits `updated(false)`. Fix settings and call `update()`.
Do not nonuniformly scale the character to change collision dimensions.

## Stairs do not climb

Check `step_enabled`, step height greater than `0.01`, compatible masks, a
static/animatable target, walkable top angle, and enough upward/forward
clearance. The character must have been grounded, not rising, and actually
moving horizontally. Rigid-body obstacles are not accepted as custom stairs.

A visual mesh without collision is not a step. Changing `step_max_height`
requires update to reapply floor-snap length.

## Jump is blocked

Check grounding, jump action, enabled movement/jump, cooldown, and flight mode.
The upward ceiling ray can reject jumping under an overhang. Its mask follows
the character mask. Holding jump only repeats when `jump_continuous` is true.

## FOV snaps back or ignores direct changes

Character synchronization overwrites the rig target while both
`camera_sync_motion` and `movement_fov_enabled` are true. Disable movement FOV
for manual control and call `set_target_fov()`.

Direct edits to `camera.fov` are blended back toward the stored target.
Rig update reapplies normal FOV instantly. A zero transition rate prevents
noninstant blending. The additive modifier is applied even to instant commands.

## Detached camera still shakes or is freed with the character

`follow_parent = false` only stops transform inheritance. Disable
`camera_sync_motion` to stop character motion feeds; call `reset_effects()` for
an immediate procedural reset or set `effects_enabled = false`.

Top-level transform mode does not remove the rig from the scene tree. It remains
owned by its parent for lifetime and process hierarchy purposes.

## Landing signal or dip is missing

The signal needs `fall_impact_enabled` and a measured fall at least
`fall_impact_min_height`. A dip additionally needs character synchronization,
rig effects, rig landing tween enabled, and positive amplitude.

Turning off the rig tween does not suppress qualifying landing signals.
Flight does not track/emit normal landing impacts. The system does not apply
fall damage.

## Attachment disappears, clips, or has the wrong pose

Use a Node3D-root PackedScene and check the returned value. Attachment transforms
are local to Hands, with `-Z` forward, and replace the old local pose. A detached
node must be reparented or freed; the API does not preserve world pose.

Configure model scale, near-plane clipping, and colliders yourself. Hands has no
automatic collision exclusion, special render layer, or wall-clipping solver.
`clear_attachments()` queues deletion; do not keep using the returned children
after that operation.

## Settings unexpectedly change on another instance

The current Data classes do not automatically force local-to-scene resources.
Make assigned settings unique when necessary. Runtime disabled flags/effects
are separate, but changing a shared Data resource changes shared configuration.

## Older examples mention missing methods

Use ready fields `controller.camera_rig`, `camera_rig.camera`, and
`camera_rig.hands`. The current public source no longer defines
`get_camera_rig()`, `get_camera()`, `get_hands()`, or an automatic input-binding
option. See the [API reference](scripting.md).
