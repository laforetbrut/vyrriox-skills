# Just Replay MCP tools

Generated from the mod's code: do not edit by hand.
113 tools. Each one lists what it may do, its description as the server gives it, and its
arguments (name, type, limits and default, description). Times are ticks (20 a second) unless said.

## Contents

- **Reading the mod and the replays**: `get_state`, `list_replays`, `get_project`, `list_markers`, `get_marker`
- **Seeing the replay**: `render_frame`, `list_entities`, `get_entity`, `get_entity_track`, `get_world`, `get_block`, `list_players`, `project_to_screen`
- **Playback and view**: `open_replay`, `close_replay`, `set_playback`, `seek`, `set_camera`
- **Cameras, cuts, speed, markers, project**: `edit_camera`, `edit_camera_keyframe`, `camera_preset`, `edit_cut`, `edit_speed`, `edit_marker`, `save_project`, `undo`, `redo`, `list_files`
- **Actors and recorded entities**: `edit_actor`, `edit_actor_keyframe`, `edit_actor_action`, `edit_entity`, `list_emotes`
- **Audio, effects, overlays and world settings**: `edit_audio_track`, `edit_audio_clip`, `set_audio_mix`, `edit_effect`, `set_effects`, `edit_overlay`, `set_world`
- **Sky and fog, block changes, volume keys, subtitles**: `set_world_mood`, `edit_block_change`, `set_volume_keys`, `edit_subtitle`
- **Scene effects and lights**: `edit_scene_fx`, `edit_light`
- **Studio**: `studio_objects`, `studio_edit`, `camera_view`
- **Timeline**: `timeline_tracks`, `timeline_edit`
- **Recordings**: `start_recording`, `stop_recording`, `save_instant_replay`, `rename_replay`, `delete_replay`
- **Exports**: `start_export`, `get_export`, `cancel_export`, `list_exports`, `delete_export`, `resume_export`, `discard_export`
- **Import**: `import_replay`
- **Many answers in one call**: `ground_height`, `check_camera_path`, `render_frames`
- **Editor view**: `set_editor_view`
- **Music and sequences**: `detect_beats`, `start_sequence_export`, `get_sequence`, `cancel_sequence`
- **Playing the game (player driving)**: `drive_status`, `drive_move`, `drive_look`, `drive_jump`, `drive_action`, `drive_select`, `drive_inventory`, `drive_follow_path`, `drive_sequence`, `drive_stop`
- **Posing and animating**: `list_parts`, `set_pose_key`, `edit_pose_keys`, `set_pose_layer`, `set_part_rig`, `mirror_pose`, `solve_ik`, `list_animations`, `save_animation`, `apply_animation`, `save_emote`, `edit_emote`, `rename_emote`, `delete_emote`, `save_pose`, `apply_pose`
- **Batch**: `batch`
- **Storyboard and scripted scenes**: `get_shots`, `edit_shots`, `create_shots`, `export_film`, `render_preview`
- **Photo mode**: `get_photo`, `photo_setup`, `photo_render`, `live_photo`, `list_photo_presets`, `save_photo_preset`, `apply_photo_preset`, `photo_lights`
- **Screens and render limits**: `get_screen`

## Reading the mod and the replays

### `get_state` (Just Replay state)

*reads only*

What Just Replay is doing now: recording, instant replay buffer, the replay open for watching or editing (play head, length, speed), whether the editor is open, the video export in progress, the screen shown and the game version. Call it first.

No arguments.

### `list_replays` (Saved replays)

*reads only*

The saved replays, newest first, with their metadata: id, name, server or singleplayer, date, length, game and mod versions, size, whether they have an edit (project) and which one is open.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `query` | string |  | Keeps only the replays whose name, id or server contains this text (any case). |
| `limit` | integer | 1 to 500, default `50` | Most replays given. |
| `offset` | integer | 0 to 1000000, default `0` | Replays skipped first, to page through a long list. |

### `get_project` (Replay project)

*reads only*

The edit of a replay: cameras and their keyframes, cuts, actors, actor actions, audio tracks and clips, effects, overlays, world settings, speed changes and entity edits, with field names as in project.json. Summary by default (keyframe lists shortened to their count and first and last tick); detail=full gives everything. Pick sections to keep the answer short.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `replay` | string |  | Id of a saved replay (the 'id' field of list_replays). Leave it out for the replay open in the game. |
| `sections` | array, each one of `overview`, `cameras`, `cuts`, `actors`, `actions`, `audio`, `effects`, `overlays`, `world`, `speed`, `entities` |  | Sections to give, all of them when left out. |
| `detail` | one of `summary`, `full` | default `"summary"` | summary or full. |

### `list_markers` (Markers)

*reads only*

The markers of a replay, in time order, with their notes: moments (INSTANT), stretches of time (RANGE), spots of the world (POINT) and entities (ENTITY). A note often says what the player wants done there.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `replay` | string |  | Id of a saved replay (the 'id' field of list_replays). Leave it out for the replay open in the game. |
| `type` | one of `INSTANT`, `RANGE`, `POINT`, `ENTITY` |  | Keeps only the markers of this type. |
| `query` | string |  | Keeps only the markers whose name or note contains this text (any case). |

### `get_marker` (Marker)

*reads only*

One marker of a replay by its id (from list_markers): name, full note, type, times, colour, the spot or entity it is pinned to, and the ids of the markers before and after it.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `id` | string | required | Id of the marker. |
| `replay` | string |  | Id of a saved replay (the 'id' field of list_replays). Leave it out for the replay open in the game. |

## Seeing the replay

### `render_frame` (Render a frame)

*reads only*

Draws the frame of a tick of the open replay and returns it as a picture (JPEG by default, PNG for exact pixels) with the camera it was drawn from. By default it is a clean video frame, rendered the way the video export renders it (effects, letterbox, overlays, no editor), from the project's camera path when it has one, else from the current view; ui=true gives the window as the player sees it instead, editor and HUD included. At most 1280 pixels a side and 1280x720 pixels in all; a bigger size is scaled down. Takes about a second, longer while chunks load.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `tick` | integer | 0 to 100000000 | Tick to look at (20 per second). The play head when left out; another tick is reached by jumping there and back, unseen by the player. |
| `camera` | one of `auto`, `project`, `current`, `free` |  | auto: for a video frame the project's camera path when it has one, else the current view; for ui=true the current view. project: the camera path, as the video shows it. current: the view the window shows now. free: the camera given by x, y, z, yaw, pitch, roll and fov (chosen by itself when x, y and z are given). |
| `x` | number | -30000000 to 30000000 | Eye X of a free camera. |
| `y` | number | -30000000 to 30000000 | Eye Y of a free camera. |
| `z` | number | -30000000 to 30000000 | Eye Z of a free camera. |
| `yaw` | number | -3600 to 3600 | Yaw of a free camera in degrees: 0 looks south (+Z), 90 west (-X), 180 north, -90 east. |
| `pitch` | number | -90 to 90 | Pitch of a free camera in degrees: positive looks down, 90 straight down. |
| `roll` | number | -180 to 180 | Roll of a free camera in degrees. |
| `fov` | number | 1 to 170 | Vertical field of view of a free camera in degrees (the game's setting when left out). |
| `width` | integer | 1 to 100000 | Width in pixels (64 to 1280). Left out, it follows the window's shape from the height, or is 640 when both are left out. |
| `height` | integer | 1 to 100000 | Height in pixels (64 to 1280). Left out, it follows the window's shape. |
| `format` | one of `jpeg`, `png` | default `"jpeg"` | jpeg (small) or png (exact). |
| `quality` | integer | 1 to 100, default `80` | JPEG quality, 1 to 100. |
| `ui` | boolean | default `false` | true: the window as the player sees it, editor and HUD included, drawn at window size then scaled. false: a clean video frame like the export. |
| `warmup` | integer | 0 to 1200 | Frames drawn at least before the capture, then it waits for the chunks around the camera to be built (at most 1200 frames). 0 captures at once without waiting. Left out: 10 frames then the chunks; true is the same, false is 0. The result's warmup says how many frames it took and whether the world was ready. |

### `list_entities` (Entities at a tick)

*reads only*

The entities of the replay world at a tick: id, ref, UUID, type, name, recorded entity or editor actor, position, rotation, velocity (blocks per second), health, equipment (vanilla slots, then the slots of Curios, Accessories and Trinkets as curios:<slot>, accessories:<slot>, trinkets:<group>/<slot>), vehicle and passengers. Filters: types, source, a name, a sphere around a point, a marker or an entity. Nearest first around a centre, by id otherwise; one page at a time (nextOffset gives the next one).

| Argument | Type | Limits | Description |
|---|---|---|---|
| `tick` | integer | 0 to 100000000 | Tick to look at (20 per second). The play head when left out; another tick is reached by jumping there and back, unseen by the player. |
| `types` | array of string | 0 to 32 items | Types to keep: full ids (minecraft:pig), names without namespace (pig) or whole mods (create:*). |
| `source` | one of `recorded`, `actor` |  | recorded: entities of the recording only; actor: actors added in the editor only. |
| `query` | string |  | Keeps the entities whose name, custom name or type contains this text (any case). |
| `x` | number | -30000000 to 30000000 | X of the centre of the sphere to look in (with y and z). |
| `y` | number | -30000000 to 30000000 | Y of the centre. |
| `z` | number | -30000000 to 30000000 | Z of the centre. |
| `marker` | string |  | Id of a marker to look around: a POINT marker's spot or an ENTITY marker's entity. |
| `near` | string |  | Ref, UUID or id of an entity to look around. |
| `radius` | number | 0 to 4096 | Radius of the sphere in blocks (32 when a centre is given). |
| `limit` | integer | 1 to 200, default `50` | Most entities given. |
| `offset` | integer | 0 to 1000000, default `0` | Entities skipped first, to page through a long list. |
| `detail` | one of `summary`, `full` | default `"summary"` | summary or full (adds size, eye position, pose, custom name, item names; at most 50 entities a page). |

### `get_entity` (Entity)

*reads only*

Everything about one entity at a tick: position, eye, rotation, velocity, size, pose, health, equipment with item names, what it rides and what rides it, and the markers pinned to it.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `id` | string | required | Ref, UUID or id of the entity, as list_entities gives them (actor:<id> for an actor, recorder for the recording player). |
| `tick` | integer | 0 to 100000000 | Tick to look at (20 per second). The play head when left out; another tick is reached by jumping there and back, unseen by the player. |

### `get_entity_track` (Entity path)

*reads only*

Where one entity is over a stretch of the replay, sampled at regular ticks: compact rows [tick, x, y, z, yaw, pitch], with the distance travelled, the top speed and the box it moved in. At most 10 minutes (12000 ticks) and 500 samples per call.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `id` | string | required | Ref, UUID or id of the entity (prefer the ref or UUID: an actor's id changes when it is rebuilt). |
| `from` | integer | 0 to 100000000 | First tick (the play head minus 5 seconds when left out). |
| `to` | integer | 0 to 100000000 | Last tick (5 seconds after from when left out). |
| `step` | integer | 1 to 12000 | Ticks between samples; when left out the stretch is cut into 'samples' samples. |
| `samples` | integer | 2 to 500, default `100` | Number of samples when no step is given. |

### `get_world` (World and time)

*reads only*

The replay's clock (length, play head, speed, paused) and the world at a tick: dimension, time of day as shown and as recorded, weather, difficulty, counts of entities, players and chunks, the project's time and weather settings, and the camera the window shows.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `tick` | integer | 0 to 100000000 | Tick to look at (20 per second). The play head when left out; another tick is reached by jumping there and back, unseen by the player. |

### `get_block` (Block)

*reads only*

The block at a position at a tick: id, state properties, fluid, block entity, biome and light (as the game computed it, it may lag right after a jump), or that its chunk is not loaded.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `x` | integer | required, -30000000 to 30000000 | X of the block (east is +X). |
| `y` | integer | required, -4096 to 4096 | Y of the block (height). |
| `z` | integer | required, -30000000 to 30000000 | Z of the block (south is +Z). |
| `tick` | integer | 0 to 100000000 | Tick to look at (20 per second). The play head when left out; another tick is reached by jumping there and back, unseen by the player. |

### `list_players` (Players)

*reads only*

The players of the replay at a tick: who recorded it, the players present in the world with their position, and the tab list (name, game mode, latency).

| Argument | Type | Limits | Description |
|---|---|---|---|
| `tick` | integer | 0 to 100000000 | Tick to look at (20 per second). The play head when left out; another tick is reached by jumping there and back, unseen by the player. |
| `limit` | integer | 1 to 200, default `100` | Most players of each list given. |

### `project_to_screen` (Project to the frame)

*reads only*

Where points of the world, markers and entities fall on a frame drawn by render_frame with the same tick, camera, size and ui arguments: pixel x from the left and y from the top, depth in front of the camera, whether it is in front and on the picture. An entity gives its centre, feet and head.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `points` | array of array of number | 0 to 64 items | Points of the world, each [x, y, z]. |
| `markers` | array of string | 0 to 64 items | Ids of markers with a place (POINT, ENTITY), or 'all' for every one. |
| `entities` | array of string | 0 to 64 items | Refs, UUIDs or ids of entities. |
| `tick` | integer | 0 to 100000000 | Tick to look at (20 per second). The play head when left out; another tick is reached by jumping there and back, unseen by the player. |
| `camera` | one of `auto`, `project`, `current`, `free` |  | auto: for a video frame the project's camera path when it has one, else the current view; for ui=true the current view. project: the camera path, as the video shows it. current: the view the window shows now. free: the camera given by x, y, z, yaw, pitch, roll and fov (chosen by itself when x, y and z are given). |
| `x` | number | -30000000 to 30000000 | Eye X of a free camera. |
| `y` | number | -30000000 to 30000000 | Eye Y of a free camera. |
| `z` | number | -30000000 to 30000000 | Eye Z of a free camera. |
| `yaw` | number | -3600 to 3600 | Yaw of a free camera in degrees: 0 looks south (+Z), 90 west (-X), 180 north, -90 east. |
| `pitch` | number | -90 to 90 | Pitch of a free camera in degrees: positive looks down, 90 straight down. |
| `roll` | number | -180 to 180 | Roll of a free camera in degrees. |
| `fov` | number | 1 to 170 | Vertical field of view of a free camera in degrees (the game's setting when left out). |
| `width` | integer | 1 to 100000 | Width of the frame in pixels, as given to render_frame. |
| `height` | integer | 1 to 100000 | Height of the frame in pixels, as given to render_frame. |
| `ui` | boolean | default `false` | The frame shows the window (render_frame ui=true). |

## Playback and view

### `open_replay` (Open a replay)

*changes things (refused when `readOnly` is on)*

Opens a saved replay for watching and editing, as the replay list does, and waits until its world is shown (a few seconds, longer for a long replay). A replay already open is closed first, its edit saved. Refused while the player is in a world of their own (they leave it first), during a recording or an export. When the replay was recorded with other mods, the game asks the player first and the answer says so; force: true opens it without asking and lists the differences in modsChanged.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `replay` | string | required | Id of the saved replay (the 'id' field of list_replays). |
| `wait` | boolean | default `true` | Wait until the replay is shown; false answers as soon as it starts loading. |
| `force` | boolean | default `false` | Open a replay recorded with other mods without asking the player (the differences come back in modsChanged). A mods warning already on screen is dismissed. |

### `close_replay` (Close the replay)

*changes things (refused when `readOnly` is on)*

Closes the open replay and goes back to the title screen, as leaving it from the pause menu does; its edit is saved first. Refused while a video export runs (cancel_export stops it) and while the replay's resource packs are still loading, just after it opened.

No arguments.

### `set_playback` (Play, pause, speed)

*changes things (refused when `readOnly` is on)*

Plays or pauses the open replay and sets its speed (one of the steps of the speed keys: 0.1, 0.25, 0.5, 1, 2, 4 or 8). 'until' plays from the play head and pauses on that tick, the world moving on the way. The speed changes of the edit (edit_speed) apply on top while playing.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `playing` | boolean |  | true plays, false pauses. |
| `speed` | number | 0.1 to 8 | Playback speed, 1 is real time. |
| `until` | integer | 0 to 100000000 | Plays from the play head and pauses on this tick. |

### `seek` (Move the play head)

*changes things (refused when `readOnly` is on)*

Moves the play head of the open replay to a tick, a time, a marker (its start) or by some ticks, as the timeline does; it stays paused or playing. Give exactly one of tick, time, marker and by.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `tick` | integer | 0 to 100000000 | Tick to go to (20 per second). |
| `time` | string |  | Time to go to, such as 1:02.5, 62.5 (seconds) or 1:00:02. |
| `marker` | string |  | Id of a marker (list_markers gives them), or its exact name when no other marker has it. |
| `by` | integer | -100000000 to 100000000 | Ticks to move from the play head, negative to go back. |

### `set_camera` (Place the view)

*changes things (refused when `readOnly` is on)*

Sets what the window shows in the open replay. view=free puts the free camera at an eye position with angles, roll and field of view (fields left out keep the current view; lookAt or lookAtEntity aim it); view=path lets the project's camera path drive the view, as the camera path key does; view=entity views through an entity, as spectating does. The free camera's roll and field of view hold until the path or an entity takes over the view, or the replay closes. Nothing is added to the edit: edit_camera_keyframe does that.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `view` | one of `free`, `path`, `entity` |  | free, path or entity. free when x, y, z, angles or lookAt are given. |
| `entity` | string |  | view=entity: the entity to view through (list_entities gives the ids). |
| `x` | number | -30000000 to 30000000 | Eye X of the free camera. |
| `y` | number | -30000000 to 30000000 | Eye Y of the free camera. |
| `z` | number | -30000000 to 30000000 | Eye Z of the free camera. |
| `yaw` | number | -3600 to 3600 | Yaw in degrees: 0 looks south (+Z), 90 west (-X), 180 north, -90 east. |
| `pitch` | number | -90 to 90 | Pitch in degrees: positive looks down, 90 straight down. |
| `roll` | number | -180 to 180 | Roll in degrees. |
| `fov` | number | 1 to 170 | Vertical field of view in degrees. |
| `lookAt` | array of number | 3 to 3 items | Aims the camera at this point [x, y, z] (replaces yaw and pitch). |
| `lookAtEntity` | string |  | Aims the camera at the eyes of this entity (replaces yaw and pitch). |

## Cameras, cuts, speed, markers, project

### `edit_camera` (Edit a camera)

*changes things (refused when `readOnly` is on)*

Adds, changes, removes or selects a camera of the edit. PATH cameras follow their keyframes (edit_camera_keyframe), STATIC cameras hold one placement (x, y, z of the eye with yaw and pitch, or the current view), FOLLOW cameras track an entity from an offset. The selected camera is the one edited and exported when the edit has no cuts. Removing a camera removes its cuts and the effects bound to it; the edit keeps at least one camera.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `add`, `update`, `remove`, `select` | required | add, update, remove or select. |
| `camera` | string |  | update, remove, select: id or exact name of the camera. |
| `type` | one of `PATH`, `STATIC`, `FOLLOW` |  | add: PATH (default), STATIC or FOLLOW. A camera keeps its type. |
| `name` | string |  | Name of the camera. |
| `curve` | one of `CATMULL_ROM`, `BEZIER`, `LINEAR` |  | PATH: CATMULL_ROM goes through every keyframe, BEZIER is rounder, LINEAR draws straight lines. |
| `timing` | one of `CONSTANT_SPEED`, `KEYFRAMES` |  | PATH: CONSTANT_SPEED moves evenly from the first keyframe to the last, KEYFRAMES reaches each keyframe at its tick. |
| `ease` | boolean |  | PATH with CONSTANT_SPEED: starts and stops gently. |
| `roll` | number | -180 to 180 | STATIC and FOLLOW: roll in degrees (a PATH camera takes it from its keyframes). |
| `fov` | number | 10 to 150 | STATIC and FOLLOW: vertical field of view in degrees, 10 to 150. |
| `followMode` | one of `BEHIND`, `SIDE`, `FRONT`, `ORBIT` |  | FOLLOW: BEHIND, SIDE, FRONT, or ORBIT around the target. |
| `distance` | number | 0.5 to 64 | FOLLOW: horizontal distance from the target in blocks. |
| `height` | number | -16 to 32 | FOLLOW: height above the target's eyes in blocks. |
| `orbitSpeed` | number | -360 to 360 | FOLLOW with ORBIT: degrees per second, negative turns the other way. |
| `smoothing` | number | 0 to 5 | FOLLOW: smoothing time in seconds, 0 for a rigid follow. |
| `shake` | number | 0 to 1 | Handheld shake, 0 (off) to 1. |
| `shakeSpeed` | number | 0.1 to 8 | Shake frequency, 1 is a calm handheld feel. |
| `x` | number | -30000000 to 30000000 | STATIC: eye X of the placement. |
| `y` | number | -30000000 to 30000000 | STATIC: eye Y of the placement. |
| `z` | number | -30000000 to 30000000 | STATIC: eye Z of the placement. |
| `yaw` | number | -3600 to 3600 | STATIC: yaw in degrees, 0 looks south (+Z). |
| `pitch` | number | -90 to 90 | STATIC: pitch in degrees, positive looks down. |
| `fromView` | boolean |  | STATIC: placed at the current view (the default of a new STATIC camera). PATH, add only: a first keyframe at the play head from the current view. |
| `target` | string |  | FOLLOW: the entity to follow (list_entities gives the ids; an actor is also actor:<id>). |
| `lookAt` | string |  | STATIC and PATH: an entity the camera keeps aimed at, or an empty string for none. |
| `select` | boolean | default `true` | add: makes it the selected camera. |

### `edit_camera_keyframe` (Edit a camera keyframe)

*changes things (refused when `readOnly` is on)*

Adds, changes or removes a keyframe of a PATH camera (the selected camera when 'camera' is left out). A keyframe holds the eye position, yaw, pitch, roll and field of view at a tick; a new one takes the current view for what is left out (set_camera places the view first, render_frame previews it), and replaces a keyframe already at its tick, as the editor's keyframe button does. x, y and z are the eye, as in render_frame; project.json stores the feet, 1.62 lower.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `add`, `update`, `remove` | required | add, update or remove. |
| `camera` | string |  | Id or exact name of a PATH camera; the selected camera when left out. |
| `tick` | integer | 0 to 100000000 | Tick of the keyframe; add: the play head when left out. |
| `newTick` | integer | 0 to 100000000 | update: moves the keyframe to this tick. |
| `x` | number | -30000000 to 30000000 | Eye X of the keyframe. |
| `y` | number | -30000000 to 30000000 | Eye Y of the keyframe. |
| `z` | number | -30000000 to 30000000 | Eye Z of the keyframe. |
| `yaw` | number | -3600 to 3600 | Yaw in degrees: 0 looks south (+Z), 90 west (-X), 180 north, -90 east. |
| `pitch` | number | -90 to 90 | Pitch in degrees, positive looks down. |
| `roll` | number | -180 to 180 | Roll in degrees (0 for a new keyframe). |
| `fov` | number | 10 to 150 | Vertical field of view in degrees, 10 to 150 (the current view's for a new keyframe). |
| `lookAt` | array of number | 3 to 3 items | Aims the keyframe at this point [x, y, z] (replaces yaw and pitch). |
| `snap` | one of `beat`, `bar` |  | add, update: Snaps the tick to the nearest beat (beat: downbeats and beats) or bar (bar: downbeats only) of the beat grids made by detect_beats. update without newTick snaps the keyframe where it is. |

### `camera_preset` (Add a camera preset)

*changes things (refused when `readOnly` is on)*

Adds a new PATH camera holding a ready-made move from the current view and selects it: ORBIT (turns around the subject), CRANE (rises while aiming at it), TRAVELLING (slides sideways without turning), DOLLY_ZOOM (the Vertigo effect: moves toward or away from the subject while the field of view keeps it the same size) or ESTABLISHING (wide and high, pushing in to the subject).

| Argument | Type | Limits | Description |
|---|---|---|---|
| `preset` | one of `ORBIT`, `CRANE`, `TRAVELLING`, `DOLLY_ZOOM`, `ESTABLISHING` | required | The move. |
| `subject` | array of number | 3 to 3 items | Point [x, y, z] the move is built around (eye level of an actor); the point 8 blocks in front of the view when left out. |
| `tick` | integer | 0 to 100000000 | First tick of the move; the play head when left out. |
| `duration` | integer | 1 to 72000 | Length of the move in ticks (100 when left out). |
| `degrees` | number | -720 to 720 | ORBIT: degrees turned, negative the other way (180). |
| `radius` | number | 0 to 256 | ORBIT: radius in blocks (the current distance). |
| `height` | number | -256 to 256 | ORBIT: eye height above the subject; CRANE: blocks risen (4); ESTABLISHING: start height above the subject. |
| `distance` | number | -256 to 256 | TRAVELLING: blocks to the right, negative left (6); DOLLY_ZOOM: blocks toward the subject, negative away (half the distance); ESTABLISHING: start distance. |

### `edit_cut` (Edit a camera cut)

*changes things (refused when `readOnly` is on)*

Edits the cut track, which says which camera is live from which tick. add makes a camera live from a tick (the play head when left out), with a blend of the camera move and a picture transition; update and remove act on the cut at 'tick'; end sets where the cut track ends (left out: with the replay). A video export covers the cut track when there is one.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `add`, `update`, `remove`, `end` | required | add, update, remove or end. |
| `tick` | integer | 0 to 100000000 | Tick of the cut; add: the play head when left out. end: last tick of the track. |
| `newTick` | integer | 0 to 100000000 | update: moves the cut to this tick. |
| `camera` | string |  | add, update: id or exact name of the camera made live. |
| `blend` | integer | 0 to 200 | Ticks over which the camera move blends into the new camera, 0 for a hard cut. |
| `transition` | one of `CUT`, `DISSOLVE`, `FADE_BLACK`, `FADE_WHITE`, `WIPE`, `SLIDE`, `ZOOM_BLUR`, `IRIS` |  | Picture transition from the cut: CUT, DISSOLVE, FADE_BLACK, FADE_WHITE, WIPE, SLIDE, ZOOM_BLUR, IRIS. |
| `transitionTicks` | integer | 1 to 200 | Length of the transition in ticks. |
| `transitionDir` | one of `LEFT`, `RIGHT`, `UP`, `DOWN` |  | Direction of a WIPE or SLIDE. |
| `snap` | one of `beat`, `bar` |  | add, update: Snaps the tick to the nearest beat (beat: downbeats and beats) or bar (bar: downbeats only) of the beat grids made by detect_beats. update without newTick snaps the cut where it is. |

### `edit_speed` (Edit the speed track)

*changes things (refused when `readOnly` is on)*

Edits the speed changes of previews and exported videos: speed keys (from a tick the replay runs at a speed, ramping smoothly to the next key with ramp=true), timelapses (a stretch played in some seconds of video), freezes (the picture stops for some seconds) and the speeds at which game sounds are heard. clear removes them all.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `set_key`, `remove_key`, `add_timelapse`, `remove_timelapse`, `add_freeze`, `remove_freeze`, `set_sounds`, `clear` | required | set_key, remove_key, add_timelapse, remove_timelapse, add_freeze, remove_freeze, set_sounds or clear. |
| `tick` | integer | 0 to 100000000 | set_key, add_freeze: tick (the play head when left out). remove_key, remove_freeze: tick of the key or freeze. |
| `speed` | number | 0.10000000149011612 to 8 | set_key: speed from the tick, 0.1 to 8. |
| `ramp` | boolean |  | set_key: changes smoothly to the next key. |
| `from` | integer | 0 to 100000000 | add_timelapse, remove_timelapse: first tick of the timelapse. |
| `to` | integer | 0 to 100000000 | add_timelapse: last tick of the timelapse. |
| `seconds` | number | 0.05 to 600 | add_timelapse: seconds of video it lasts (5 when left out). add_freeze: seconds the picture holds (2 when left out). |
| `orbit` | number | -720 to 720 | add_freeze: bullet time, degrees the camera turns around its target (or the point 4 blocks ahead) while the picture holds; 360 comes back to the start. 0 when left out. |
| `push` | number | -50 to 50 | add_freeze: bullet time, blocks the camera moves toward that point while the picture holds (negative: away). 0 when left out. |
| `soundMin` | number | 0.10000000149011612 to 8 | set_sounds: slowest speed at which game sounds play. |
| `soundMax` | number | 0.10000000149011612 to 8 | set_sounds: fastest speed at which game sounds play. |

### `edit_marker` (Edit a marker)

*changes things (refused when `readOnly` is on)*

Adds, changes or removes a marker of the open replay, as the Markers tab does: a moment (INSTANT), a stretch of time (RANGE, with 'end'), a spot of the world (POINT, x y z) or an entity (ENTITY), with a name, a colour and a note for whoever edits next. The type follows the fields when left out. Markers the player placed are edited the same way: change them only when asked.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `add`, `update`, `remove` | required | add, update or remove. |
| `marker` | string |  | update, remove: id of the marker (list_markers gives them), or its exact name. |
| `type` | one of `INSTANT`, `RANGE`, `POINT`, `ENTITY` |  | INSTANT, RANGE, POINT or ENTITY. |
| `name` | string |  | Name shown on the timeline (128 characters at most). |
| `note` | string |  | Note for whoever edits the replay next (2000 characters at most). |
| `tick` | integer | 0 to 100000000 | First tick; add: the play head when left out. |
| `end` | integer | -1 to 100000000 | Last tick of a stretch; -1 makes it a single moment again. |
| `x` | number | -30000000 to 30000000 | POINT: X of the spot. |
| `y` | number | -30000000 to 30000000 | POINT: Y of the spot. |
| `z` | number | -30000000 to 30000000 | POINT: Z of the spot. |
| `dimension` | string |  | POINT: dimension of the spot, the one shown when left out. |
| `entity` | string |  | ENTITY: the entity (list_entities gives the ids), actor:<id> for an actor, or recorder for the recording player. |
| `color` | string |  | Colour: gold, orange, red, pink, purple, blue, aqua, green, white, or #RRGGBB. |

### `save_project` (Save the edit)

*changes things (refused when `readOnly` is on)*

Writes the edit of the open replay to its project.json. Every change made in the editor or over MCP is already saved when it is made, as the editor does; this writes it once more and says what the edit holds.

No arguments.

### `undo` (Undo)

*changes things (refused when `readOnly` is on)*

Takes back the last changes of the edit, as Ctrl+Z in the editor does. The history is the editor's, shared with the player: it holds the last 100 changes made since the replay opened, by hand or over MCP, and is lost when the replay closes.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `steps` | integer | 1 to 50, default `1` | How many changes to take back. |

### `redo` (Redo)

*changes things (refused when `readOnly` is on)*

Applies again the changes undo took back, as Ctrl+Y in the editor does; a new change empties it.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `steps` | integer | 1 to 50, default `1` | How many changes to apply again. |

### `list_files` (Files for the edit)

*reads only*

The files the edit can use, from the justreplay folders of the game: skins (PNG skins of player actors), models (Blockbench models of model actors, with their animations), audio (music and sounds for audio clips), images (picture overlays) and luts (LUT filters). Names are given as the edit stores them; the player adds files by dropping them in those folders.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `kind` | one of `skins`, `models`, `audio`, `images`, `luts` |  | Only this kind of file; all of them when left out. |

## Actors and recorded entities

### `edit_actor` (Edit an actor)

*changes things (refused when `readOnly` is on)*

Adds, changes or removes an actor of the edit: a player wearing a skin (an account's or a PNG of the skins folder), a Blockbench model, or any entity type such as minecraft:zombie. A new actor stands at x, y, z (its feet) from 'tick', or where the view looks when no position is given, facing the camera. Skin changes over time: add_skin_change and remove_skin_change. Appearing and leaving over time: add_visibility_key (visible true or false from 'tick', with an effect over 'duration' ticks: an appearance plays from the tick, a disappearance ends at it) and remove_visibility_key; 'visible' holds before the first key. Items over time: add_equipment_change (slot, item, sound) and remove_equipment_change; the slot fields hold before a slot's first change. Keyframes and actions have their own tools.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `add`, `update`, `remove`, `add_skin_change`, `remove_skin_change`, `add_visibility_key`, `remove_visibility_key`, `add_equipment_change`, `remove_equipment_change` | required | add, update, remove, add_skin_change, remove_skin_change, add_visibility_key, remove_visibility_key, add_equipment_change or remove_equipment_change. |
| `actor` | string |  | Id or exact name of the actor (all actions but add). |
| `type` | string |  | player (default), model, or an entity type id such as minecraft:zombie. |
| `name` | string |  | Player actors: the account whose skin they wear when no skin file is set. Other actors: the name shown above them. |
| `visible` | boolean |  | false hides the actor from the replay and the videos. |
| `showName` | boolean |  | Shows the name above the actor. |
| `pose` | one of `STANDING`, `CROUCHING`, `SWIMMING`, `FALL_FLYING`, `SLEEPING`, `SPIN_ATTACK`, `SITTING` |  | Pose: STANDING, CROUCHING, SWIMMING, FALL_FLYING, SLEEPING, SPIN_ATTACK, SITTING. |
| `groundSnap` | boolean |  | Keeps the feet on the ground between keyframes (not for flying mobs). |
| `faceMovement` | boolean |  | The body turns the way the actor walks while it moves (the keyframe yaw holds while it stands). On for new actors. |
| `mainHand` | string |  | Item in the mainHand slot, such as minecraft:diamond_sword; an empty string clears it. |
| `offHand` | string |  | Item in the offHand slot, such as minecraft:diamond_sword; an empty string clears it. |
| `head` | string |  | Item in the head slot, such as minecraft:diamond_sword; an empty string clears it. |
| `chest` | string |  | Item in the chest slot, such as minecraft:diamond_sword; an empty string clears it. |
| `legs` | string |  | Item in the legs slot, such as minecraft:diamond_sword; an empty string clears it. |
| `feet` | string |  | Item in the feet slot, such as minecraft:diamond_sword; an empty string clears it. |
| `skin` | string |  | Player actors: a PNG of the skins folder (list_files kind=skins), or an empty string for the skin of the account named by 'name'. |
| `slim` | boolean |  | Player actors wearing a skin file: slim (Alex) arms. |
| `hideSkinLayers` | boolean |  | Player actors: hides the outer layer of the skin (hat, jacket, sleeves, trousers). |
| `hiddenParts` | array of string | 0 to 6 items | Player actors: body parts hidden, among head, body, left_arm, right_arm, left_leg, right_leg; an empty list shows them all. |
| `hiddenArmor` | array of string | 0 to 4 items | Armor pieces not drawn, among head, chest, legs, feet; the equipment stays set. An empty list shows them all. |
| `model` | string |  | Model actors: a Blockbench file of the models folder (list_files kind=models). |
| `modelAnimation` | string |  | Model actors: animation played in a loop when no action plays another one; empty for none. |
| `modelScale` | number | 0.05 to 50 | Model actors: scale of the model. |
| `scale` | number | 0.05 to 10 | Render scale around the feet, 0.05 to 10 (1 leaves the actor as it is). |
| `tick` | integer | 0 to 100000000 | add: tick of the first keyframe (the play head when left out). Skin, visibility and equipment changes: their tick. |
| `effect` | one of `NONE`, `SCALE`, `SINK`, `SPIN`, `POOF` |  | add_visibility_key: NONE, SCALE, SINK, SPIN, POOF (NONE when left out). SCALE pops with an overshoot, SINK rises from or sinks into the ground, SPIN turns while it grows or shrinks, POOF switches at once with a burst of smoke. |
| `duration` | integer | 1 to 200 | add_visibility_key: ticks the effect lasts. |
| `slot` | one of `mainHand`, `offHand`, `head`, `chest`, `legs`, `feet` |  | Equipment changes: the slot. |
| `item` | string |  | add_equipment_change: item id such as minecraft:iron_sword, or an empty string to empty the slot. |
| `sound` | boolean |  | add_equipment_change: plays the item's equip sound when the play head passes the change. |
| `x` | number | -30000000 to 30000000 | add: X of the feet. |
| `y` | number | -30000000 to 30000000 | add: Y of the feet. |
| `z` | number | -30000000 to 30000000 | add: Z of the feet. |
| `yaw` | number | -3600 to 3600 | add: the way the actor faces, in degrees (0 south); toward the camera when left out. |

### `edit_actor_keyframe` (Edit an actor keyframe)

*changes things (refused when `readOnly` is on)*

Adds, changes or removes a keyframe of an actor: where its feet are and the way it faces at a tick; the actor walks between keyframes. A new keyframe at a tick replaces the one there. Without a position, the actor stands under the camera, as the editor's keyframe button does.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `add`, `update`, `remove` | required | add, update or remove. |
| `actor` | string | required | Id or exact name of the actor. |
| `tick` | integer | 0 to 100000000 | Tick of the keyframe; add: the play head when left out. |
| `newTick` | integer | 0 to 100000000 | update: moves the keyframe to this tick. |
| `x` | number | -30000000 to 30000000 | X of the feet. |
| `y` | number | -30000000 to 30000000 | Y of the feet. |
| `z` | number | -30000000 to 30000000 | Z of the feet. |
| `yaw` | number | -3600 to 3600 | The way the actor faces, in degrees (0 south, 90 west). |
| `pitch` | number | -90 to 90 | Head pitch in degrees, positive looks down. |
| `snap` | one of `on`, `off`, `actor` |  | Ground snapping from this keyframe to the next: on, off, or actor (follow the actor's groundSnap, the default). While snapping, a height more than 1 block over the ground or 0.5 under its surface is kept, unless both keyframes of the stretch stand on the ground. |

### `edit_actor_action` (Edit an actor action)

*changes things (refused when `readOnly` is on)*

Adds, changes or removes a timed action of an actor: one shot animations (SWING_MAIN, HURT, JUMP...) and states held for 'duration' ticks or until the next IDLE (WALK, SIT, SLEEP, WAVE, LOOK_AT, WALK_TO, FOLLOW, EMOTE, DANCE...). An action is found by its tick and type. Parameters: LOOK_AT camera, recorder or an entity; WANDER a radius; WALK_TO and RUN_TO 'x y z' (or 'target'); FOLLOW 'recorder|2.5'; ANIMATION a model animation, '|once' to play it once; ENTITY_EVENT an event byte; EMOTE an Emotecraft emote; DANCE 'style|bpm|origin tick'; CUSTOM_EMOTE 'file:animation'.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `add`, `update`, `remove` | required | add, update or remove. |
| `actor` | string | required | Id or exact name of the actor. |
| `tick` | integer | 0 to 100000000 | Tick of the action; add: the play head when left out. |
| `type` | one of `IDLE`, `WALK`, `RUN`, `SWING_MAIN`, `SWING_OFF`, `ATTACK`, `HURT`, `JUMP`, `DEATH`, `CROUCH`, `SIT`, `SLEEP`, `SWIM`, `ELYTRA`, `SPIN_ATTACK`, `USE_ITEM`, `BLOCK`, `BOW`, `EAT`, `AGGRESSIVE`, `WAVE`, `POINT`, `CHEER`, `HANDS_UP`, `LOOK_AT`, `LOOK_AROUND`, `WANDER`, `WALK_TO`, `RUN_TO`, `FOLLOW`, `FLY`, `ANIMATION`, `ENTITY_EVENT`, `EMOTE`, `DANCE`, `CUSTOM_EMOTE` |  | Type of the action: IDLE, WALK, RUN, SWING_MAIN, SWING_OFF, ATTACK, HURT, JUMP, DEATH, CROUCH, SIT, SLEEP, SWIM, ELYTRA, SPIN_ATTACK, USE_ITEM, BLOCK, BOW, EAT, AGGRESSIVE, WAVE, POINT, CHEER, HANDS_UP, LOOK_AT, LOOK_AROUND, WANDER, WALK_TO, RUN_TO, FOLLOW, FLY, ANIMATION, ENTITY_EVENT, EMOTE, DANCE, CUSTOM_EMOTE. |
| `newTick` | integer | 0 to 100000000 | update: moves the action to this tick. |
| `duration` | integer | 0 to 72000 | Ticks the state lasts; 0 holds it until the next IDLE action (or the natural length of a one shot). |
| `param` | string |  | Parameter of the action (see the description); its default when left out on add. |
| `target` | array of number | 3 to 3 items | WALK_TO and RUN_TO: the destination [x, y, z] (sets param). |
| `clipFrom` | integer | 0 to 100000000 | EMOTE, CUSTOM_EMOTE: first emote tick played. |
| `clipTo` | integer | -1 to 100000000 | EMOTE, CUSTOM_EMOTE: last emote tick played, -1 for the end. |
| `blend` | integer | 0 to 40 | CUSTOM_EMOTE: ticks it crossfades in from the pose or emote before it (4 by default; the last emote also fades out over its own blend). |

### `edit_entity` (Edit a recorded entity)

*changes things (refused when `readOnly` is on)*

Changes how a recorded entity shows in the replay and the videos, as the Entities tab does: hidden (from hideFrom to hideTo), its sounds scaled or muted, scaled, glowing, a recorded player's skin layers, body parts, armor and skin changes; set_offset moves it by an offset from a tick. reset drops every change of the entity. hide_type and show_type hide every entity of a type (entity=... is then left out). Actors are edited with edit_actor.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `update`, `reset`, `set_offset`, `remove_offset`, `add_skin_change`, `remove_skin_change`, `hide_type`, `show_type` | required | update, reset, set_offset, remove_offset, add_skin_change, remove_skin_change, hide_type or show_type. |
| `entity` | string |  | The entity: an id from list_entities (or the UUID of an entity edited before). |
| `type` | string |  | hide_type, show_type: an entity type id such as minecraft:bat. |
| `hidden` | boolean |  | Hides the entity from hideFrom to hideTo. |
| `hideFrom` | integer | 0 to 100000000 | First tick it is hidden. |
| `hideTo` | integer | -1 to 100000000 | Last tick it is hidden, -1 for the end of the replay. |
| `hideEffect` | one of `NONE`, `SCALE`, `SINK`, `SPIN`, `POOF` |  | How it leaves at hideFrom and comes back after hideTo: NONE, SCALE, SINK, SPIN, POOF (NONE switches at once). |
| `hideEffectTicks` | integer | 1 to 200 | Ticks the hide effect lasts. |
| `soundGain` | number | 0 to 4 | Volume of its sounds, 0 to 4 (1 leaves them as they are). |
| `muted` | boolean |  | Silences its sounds. |
| `scale` | number | 0.05 to 10 | Render scale around the feet, 0.05 to 10. |
| `glow` | boolean |  | Outlined through walls in its team colour. |
| `hideSkinLayers` | boolean |  | Recorded players: hides the outer layer of the skin. |
| `hiddenParts` | array of string | 0 to 6 items | Recorded players: body parts hidden, among head, body, left_arm, right_arm, left_leg, right_leg; an empty list shows them all. |
| `hiddenArmor` | array of string | 0 to 4 items | Armor pieces not drawn, among head, chest, legs, feet; an empty list shows them all. |
| `tick` | integer | 0 to 100000000 | set_offset, remove_offset, skin changes: tick (the play head when left out). |
| `x` | number | -64 to 64 | set_offset: X offset in blocks. |
| `y` | number | -64 to 64 | set_offset: Y offset in blocks. |
| `z` | number | -64 to 64 | set_offset: Z offset in blocks. |
| `yaw` | number | -180 to 180 | set_offset: turn in degrees. |
| `skin` | string |  | add_skin_change: a PNG of the skins folder, or an empty string for the recorded skin. |
| `slim` | boolean |  | add_skin_change: slim (Alex) arms. |

### `list_emotes` (Emotes for actors)

*reads only*

The emotes a humanoid actor can play with a CUSTOM_EMOTE action (param 'id' or 'id|speed'): the ones built into the mod (ids justreplay:...) and the Blockbench and Emotecraft files of the justreplay/emotes folder, with their length in ticks and whether they loop or hold their last frame; files that cannot be read are listed with why.

No arguments.

## Audio, effects, overlays and world settings

### `edit_audio_track` (Edit an audio track)

*changes things (refused when `readOnly` is on)*

Adds, changes or removes an audio track of the edit (music and sound design mixed over the game sounds). Removing a track removes its clips; the audio files stay.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `add`, `update`, `remove` | required | add, update or remove. |
| `track` | string |  | update, remove: id or exact name of the track. |
| `name` | string |  | Name of the track. |
| `volume` | number | 0 to 4 | Volume of the track, 0 to 4 (1 leaves the clips as they are). |
| `mute` | boolean |  | Silences the track. |
| `solo` | boolean |  | Plays only the solo tracks. |
| `crossfade` | boolean |  | Overlapping clips crossfade instead of adding up. |

### `edit_audio_clip` (Edit an audio clip)

*changes things (refused when `readOnly` is on)*

Adds, changes, moves to another track or removes a clip of an audio file (list_files kind=audio) on a track. A clip starts at a timeline tick ('start', the play head for a new one) and plays its file from 'in' to 'out' (source ticks, the whole file by default), at a volume with fades, a speed and an optional loop. A new clip goes on 'track', else the first track (made when there is none). The file is decoded first, which takes a moment for a long one.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `add`, `update`, `move`, `remove` | required | add, update, move or remove. |
| `clip` | string |  | update, move, remove: id of the clip. |
| `track` | string |  | add: the track it goes on. move: the track it moves to. Id or exact name. |
| `file` | string |  | add: a file of the audio folder (list_files kind=audio), or a Minecraft sound effect 'sound:<sound event id>' such as sound:minecraft:entity.creeper.primed (speed = pitch). |
| `start` | integer | 0 to 100000000 | Timeline tick where the clip starts (the play head for a new clip). |
| `in` | number | 0 to 100000000 | First source tick played (trim). |
| `out` | number | 0 to 100000000 | Source tick where it stops, or wraps when looping (the end of the file for a new clip). |
| `volume` | number | 0 to 4 | Volume, 0 to 4. |
| `fadeIn` | integer | 0 to 100000000 | Fade in, in ticks from the start of the clip. |
| `fadeOut` | integer | 0 to 100000000 | Fade out, in ticks before the end of the clip. |
| `fadeCurve` | one of `LINEAR`, `EQUAL_POWER`, `EXPONENTIAL` |  | Shape of both fades: LINEAR, EQUAL_POWER or EXPONENTIAL. |
| `loop` | boolean |  | Repeats the trimmed part for 'length' ticks. |
| `length` | integer | 1 to 100000000 | Looping clips: length on the timeline, in ticks. |
| `offset` | number | 0 to 100000000 | Looping clips: source position at the start of the clip, in ticks after 'in'. |
| `speed` | number | 0.5 to 2 | Playback rate, 0.5 to 2; the pitch follows. |

### `set_audio_mix` (Set the sound mix)

*changes things (refused when `readOnly` is on)*

Sets the mix of the recorded sounds under the audio tracks: their volume, the volume of each kind of game sound (footsteps, players, blocks, hostile, neutral, ambient, weather, records), muting them, the recorded voice chat, and ducking (game sounds and voices lowered while a clip plays).

| Argument | Type | Limits | Description |
|---|---|---|---|
| `gameVolume` | number | 0 to 1 | Volume of the recorded game sounds, 0 to 1. |
| `soundGains` | object |  | Volume of kinds of game sounds, 0 to 4, such as {"footsteps": 0.5}; null for the default of a kind. |
| `muteGame` | boolean |  | Silences the recorded game sounds (the voices keep their own switch). |
| `voices` | boolean |  | Plays the recorded voice chat and puts it in the videos. |
| `ducking` | boolean |  | Lowers the game sounds and voices while an audio clip plays. |
| `duckAmount` | number | 0 to 1 | How much ducking lowers them, 0 to 1. |

### `edit_effect` (Edit an effect)

*changes things (refused when `readOnly` is on)*

Adds, changes, moves in the stack or removes a video effect, or sets and removes keyframes of its parameters. Effects apply in the order of the stack, to every camera or only while one camera is live. 'values' sets fixed values; an animated parameter follows its keyframes (set_key). Types and parameters: EXPOSURE [exposure -3..3, brightness -0.5..0.5]; CONTRAST [contrast 0..2]; SATURATION [saturation 0..2]; TEMPERATURE [temperature -1..1, tint -1..1]; HUE [hue -180..180]; VIGNETTE [amount 0..1, softness 0.05..1]; GRAIN [amount 0..1, size 1..4]; BLACK_WHITE [amount 0..1]; SEPIA [amount 0..1]; LUT [amount 0..1]; SHARPEN [amount 0..2]; BLUR [radius 0..24]; CHROMATIC [amount 0..12]; DEPTH_OF_FIELD [focus 0.5..256, range 0..64, blur 0..24]; LETTERBOX [ratio (0..3: 2.39:1, 1.85:1, 2:1, 4:3), amount 0..1].

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `add`, `update`, `move`, `remove`, `set_key`, `remove_key` | required | add, update, move, remove, set_key or remove_key. |
| `effect` | string |  | Id of the effect (all actions but add). |
| `type` | one of `EXPOSURE`, `CONTRAST`, `SATURATION`, `TEMPERATURE`, `HUE`, `VIGNETTE`, `GRAIN`, `BLACK_WHITE`, `SEPIA`, `LUT`, `SHARPEN`, `BLUR`, `CHROMATIC`, `DEPTH_OF_FIELD`, `LETTERBOX` |  | add: the type of effect. |
| `camera` | string |  | Id or exact name of the camera it is bound to, or an empty string for every camera. |
| `enabled` | boolean |  | Switches the effect on or off. |
| `values` | object |  | Fixed values of parameters, such as {"amount": 0.4}. |
| `file` | string |  | LUT effects: a file of the luts folder (list_files kind=luts). |
| `index` | integer | 0 to 1000 | add, move: position in the stack, 0 first (the end when left out). |
| `param` | string |  | set_key, remove_key: the parameter. |
| `tick` | integer | 0 to 100000000 | set_key, remove_key: tick of the keyframe (the play head when left out). |
| `value` | number | -1000000 to 1000000 | set_key: value of the parameter at the tick. |
| `ease` | boolean |  | set_key: smooths the change that starts at this keyframe. |

### `set_effects` (Set the effect chain and fades)

*changes things (refused when `readOnly` is on)*

Switches the whole effect chain on or off (filters, transitions and fades) and sets the fades from and to black (or white) at the start and end of an exported video.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `effectsEnabled` | boolean |  | Renders the effects, transitions and fades. |
| `fadeIn` | integer | 0 to 1200 | Fade in at the start of the export, in ticks. |
| `fadeOut` | integer | 0 to 1200 | Fade out at the end of the export, in ticks. |
| `fadeWhite` | boolean |  | The fades go through white instead of black. |

### `edit_overlay` (Edit an overlay)

*changes things (refused when `readOnly` is on)*

Adds, changes or removes a text or picture overlay placed in the world (at a position, on a block face, or following an entity), shown from 'start' to 'end', or sets and removes keyframes of its animated parameters (offset_x, offset_y, offset_z, scale, yaw, pitch, roll, opacity). A new overlay shows for 5 seconds from the play head, 3 blocks in front of the view when no position is given. anchor=SCREEN makes a title drawn flat on the frame (screenX, screenY, pivot, screenSize, font, letterSpacing, lineSpacing, glow, inAnim, outAnim...), never shaking with the camera; its offsets move it in frame heights.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `add`, `update`, `remove`, `set_key`, `remove_key` | required | add, update, remove, set_key or remove_key. |
| `overlay` | string |  | Id or exact name of the overlay (all actions but add). |
| `type` | one of `TEXT`, `IMAGE` |  | add: TEXT (default) or IMAGE. |
| `name` | string |  | Name shown in the Overlays tab. |
| `visible` | boolean |  | Shows the overlay. |
| `anchor` | one of `POSITION`, `BLOCK`, `ENTITY`, `SCREEN` |  | POSITION (x, y, z), BLOCK (a face of 'block') or ENTITY (follows 'entity'). |
| `face` | one of `DOWN`, `UP`, `NORTH`, `SOUTH`, `WEST`, `EAST` |  | BLOCK: the face of the block it lies on. |
| `facing` | one of `BILLBOARD`, `FIXED`, `FLAT` |  | BILLBOARD turns to the camera, FIXED keeps its yaw and pitch, FLAT lies on the block face (BLOCK only). |
| `throughWalls` | boolean |  | Drawn through walls. |
| `start` | integer | 0 to 100000000 | First tick shown. |
| `end` | integer | 1 to 100000000 | Tick it disappears. |
| `fadeIn` | integer | 0 to 1200 | Fade in, in ticks. |
| `fadeOut` | integer | 0 to 1200 | Fade out, in ticks. |
| `text` | string |  | TEXT: the text, \n for a new line; formatting codes with the section sign are kept. |
| `fontSize` | number | 0.01 to 16 | TEXT: size of a line in blocks. |
| `color` | string |  | TEXT: colour of the text, #RRGGBB. |
| `align` | one of `LEFT`, `CENTER`, `RIGHT` |  | TEXT: LEFT, CENTER or RIGHT. |
| `shadow` | boolean |  | TEXT: drop shadow. |
| `outline` | boolean |  | TEXT: outline. |
| `outlineColor` | string |  | TEXT: colour of the outline, #RRGGBB. |
| `plate` | boolean |  | TEXT: a plate behind the text. |
| `plateColor` | string |  | TEXT: colour of the plate, #RRGGBB. |
| `plateOpacity` | number | 0 to 1 | TEXT: opacity of the plate, 0 to 1. |
| `padding` | number | 0 to 32 | TEXT: room around the text on the plate. |
| `image` | string |  | IMAGE: a file of the images folder (list_files kind=images). |
| `width` | number | 0.05 to 256 | IMAGE: width in blocks. |
| `height` | number | 0.05 to 256 | IMAGE: height in blocks (with keepAspect=false). |
| `keepAspect` | boolean |  | IMAGE: keeps the picture's shape. |
| `tint` | string |  | IMAGE: colour multiplied with the picture, #RRGGBB. |
| `screenX` | number | -1 to 2 | SCREEN: place across the frame, 0 left to 1 right. |
| `screenY` | number | -1 to 2 | SCREEN: place down the frame, 0 top to 1 bottom. |
| `pivot` | one of `TOP_LEFT`, `TOP`, `TOP_RIGHT`, `LEFT`, `CENTER`, `RIGHT`, `BOTTOM_LEFT`, `BOTTOM`, `BOTTOM_RIGHT` |  | SCREEN: point of the title placed at screenX, screenY. |
| `screenSize` | number | 0.005 to 2 | SCREEN: height of a line of text (or of the picture) in frame heights, so 720p and 4K look alike (0.08 = 8%). |
| `font` | string |  | SCREEN TEXT: font id: minecraft:default, minecraft:uniform, minecraft:alt, minecraft:illageralt or a resource pack font (namespace:path). |
| `letterSpacing` | number | -4 to 32 | SCREEN TEXT: extra room between letters, in text pixels (a line is 9). |
| `lineSpacing` | number | -4 to 32 | SCREEN TEXT: extra room between lines, in text pixels. |
| `glow` | boolean |  | SCREEN: a soft glow around the letters or the picture. |
| `glowColor` | string |  | SCREEN: colour of the glow, #RRGGBB. |
| `glowRadius` | number | 0.5 to 16 | SCREEN: reach of the glow, in text pixels. |
| `glowStrength` | number | 0 to 1 | SCREEN: strength of the glow, 0 to 1. |
| `inAnim` | one of `NONE`, `FADE`, `SLIDE_LEFT`, `SLIDE_RIGHT`, `SLIDE_UP`, `SLIDE_DOWN`, `ZOOM`, `POP`, `TYPEWRITER`, `TRACKING`, `CASCADE` |  | SCREEN: entrance over fadeIn ticks. |
| `outAnim` | one of `NONE`, `FADE`, `SLIDE_LEFT`, `SLIDE_RIGHT`, `SLIDE_UP`, `SLIDE_DOWN`, `ZOOM`, `POP`, `TYPEWRITER`, `TRACKING`, `CASCADE` |  | SCREEN: exit over fadeOut ticks. |
| `inEase` | one of `LINEAR`, `EASE_IN`, `EASE_OUT`, `EASE_IN_OUT`, `BACK` |  | SCREEN: easing of the entrance. |
| `outEase` | one of `LINEAR`, `EASE_IN`, `EASE_OUT`, `EASE_IN_OUT`, `BACK` |  | SCREEN: easing of the exit. |
| `x` | number | -30000000 to 30000000 | POSITION: X in the world. |
| `y` | number | -30000000 to 30000000 | POSITION: Y in the world. |
| `z` | number | -30000000 to 30000000 | POSITION: Z in the world. |
| `block` | array of number | 3 to 3 items | BLOCK: the block [x, y, z] whose face holds it. |
| `entity` | string |  | ENTITY: the entity it follows (list_entities gives the ids), actor:<id>, or recorder. |
| `values` | object |  | Fixed values of the animated parameters, such as {"scale": 2}. |
| `param` | string |  | set_key, remove_key: offset_x, offset_y, offset_z, scale, yaw, pitch, roll or opacity. |
| `tick` | integer | 0 to 100000000 | set_key, remove_key: tick of the keyframe (the play head when left out). |
| `value` | number | -1000000 to 1000000 | set_key: value of the parameter at the tick. |
| `ease` | boolean |  | set_key: smooths the change that starts at this keyframe. |

### `set_world` (Set the world)

*changes things (refused when `readOnly` is on)*

Sets the time of day, moon, weather, fog, night vision and particles shown over the recording (RECORDED keeps what was recorded), or keyframes the time, rain or thunder (set_key, remove_key, clear_keys). A time keyframe fixes the time, as the World tab does.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `set`, `set_key`, `remove_key`, `clear_keys` | default `"set"` | set (default), set_key, remove_key or clear_keys. |
| `timeMode` | one of `RECORDED`, `FIXED` |  | RECORDED keeps the recorded time, FIXED shows 'time' (or its keyframes). |
| `time` | number | 0 to 24000 | FIXED: time of day, 0 to 24000 (0 is sunrise, 6000 noon, 18000 midnight). |
| `moonPhase` | integer | -1 to 7 | Moon phase 0 to 7, -1 for the recorded one. |
| `weather` | one of `RECORDED`, `CLEAR`, `RAIN`, `THUNDER` |  | RECORDED, CLEAR, RAIN or THUNDER. |
| `rain` | number | 0 to 1 | Strength of the rain, 0 to 1. |
| `thunder` | number | 0 to 1 | Strength of the thunder, 0 to 1. |
| `nightVision` | boolean |  | Lights the world as night vision does. |
| `fog` | one of `NORMAL`, `REDUCED`, `OFF` |  | NORMAL, REDUCED or OFF. |
| `particles` | one of `ALL`, `NONE`, `CHOSEN` |  | ALL, NONE, or CHOSEN (all but hiddenParticles). |
| `hiddenParticles` | array of string | 0 to 256 items | CHOSEN: particle type ids not drawn, such as minecraft:smoke. |
| `key` | one of `time`, `rain`, `thunder` |  | set_key, remove_key, clear_keys: time, rain or thunder. |
| `tick` | integer | 0 to 100000000 | set_key, remove_key: tick of the keyframe (the play head when left out). |
| `value` | number | 0 to 24000 | set_key: time of day (0 to 24000) or strength (0 to 1). |

## Sky and fog, block changes, volume keys, subtitles

### `set_world_mood` (Set the sky, fog and lightning)

*changes things (refused when `readOnly` is on)*

Sets the colour laid over the sky and over the fog, the fog density, or keyframes them (set_key, remove_key, clear_keys with key sky, fog_color or fog_density); strikes lightning at a tick (strike: at x y z, or in front of the camera without them), remove_strike, clear_strikes. Shown in playback, frames and exports.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `set`, `set_key`, `remove_key`, `clear_keys`, `strike`, `remove_strike`, `clear_strikes` | default `"set"` | set (default), set_key, remove_key, clear_keys, strike, remove_strike or clear_strikes. |
| `key` | one of `sky`, `fog_color`, `fog_density` |  | set_key, remove_key, clear_keys: sky, fog_color or fog_density. |
| `tick` | integer | 0 to 1073741823 | set_key, remove_key, strike, remove_strike: the tick (the play head when left out). |
| `color` | string |  | set_key of sky or fog_color: the colour #RRGGBB. |
| `mix` | number | 0 to 1 | set_key of sky or fog_color: 0 to 1 (1 by default). |
| `value` | number | 0.05000000074505806 to 20 | set_key of fog_density: the density. |
| `x` | number | -30000000 to 30000000 | strike: x of the bolt. |
| `y` | number | -2048 to 2048 | strike: y of the bolt. |
| `z` | number | -30000000 to 30000000 | strike: z of the bolt. |
| `duration` | integer | 0 to 1200 | strike: ticks the bolt shows (0 or left out: the game's own bolt, a few ticks). |
| `skyColorOn` | boolean |  | Lays skyColor over the sky. |
| `skyColor` | string |  | Sky colour #RRGGBB (without keyframes). |
| `skyMix` | number | 0 to 1 | How much the sky colour covers the game's sky, 0 to 1. |
| `fogColorOn` | boolean |  | Lays fogColor over the fog and the horizon. |
| `fogColor` | string |  | Fog colour #RRGGBB (without keyframes). |
| `fogMix` | number | 0 to 1 | How much the fog colour covers the game's fog, 0 to 1. |
| `fogDensity` | number | 0.05000000074505806 to 20 | Fog density: 1 = the game's fog, 2 = twice as close, 0.5 = twice as far. |

### `edit_block_change` (Change blocks over time)

*changes things (refused when `readOnly` is on)*

Adds, changes or removes a block change of the replayed world: a box (corner 'from_pos' to 'to_pos', inclusive, at most 32768 blocks) hidden, placed, replaced or filled over a span of ticks. The recording is not changed: the recorded blocks come back when the span ends or the change is removed. clear removes them all.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `add`, `update`, `remove`, `clear` | required | add, update, remove or clear. |
| `id` | string |  | update, remove: id of the block change. |
| `corner1` | array of number | 3 to 3 items | add, update: first corner [x, y, z] (block coordinates). |
| `corner2` | array of number | 3 to 3 items | add, update: second corner [x, y, z]; the first corner alone gives one block. |
| `name` | string |  | Name shown in the list. |
| `blockAction` | one of `HIDE`, `PLACE`, `REPLACE`, `FILL` |  | HIDE (blocks become air), PLACE (fills the air), REPLACE (changes blocks that are there) or FILL (the whole box). |
| `block` | string |  | Block in command syntax, minecraft:oak_stairs[facing=east]. |
| `from` | integer | 0 to 1073741823 | First tick of the change. |
| `to` | integer | -1 to 1073741823 | Last tick of the change, -1 for the end of the replay. |
| `enabled` | boolean |  | Off keeps the change without showing it. |

### `set_volume_keys` (Animate the volume of an audio track)

*changes things (refused when `readOnly` is on)*

Volume automation of an audio track: set_key puts a gain (0 to 2, multiplied with the track volume) at a tick, remove_key and clear_keys remove them. Heard in the preview and in exports.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `track` | string | required | Id or exact name of the track. |
| `action` | one of `set_key`, `remove_key`, `clear_keys` | required | set_key, remove_key or clear_keys. |
| `tick` | integer | 0 to 1073741823 | set_key, remove_key: the tick (the play head when left out). |
| `value` | number | 0 to 2 | set_key: the gain, 0 to 2. |
| `ease` | boolean |  | set_key: smooths the change that starts at this key (true by default). |

### `edit_subtitle` (Edit the subtitles)

*changes things (refused when `readOnly` is on)*

Adds, changes or removes a subtitle (index from get_project, in start order), clear removes them all; 'burnIn' draws them on the frames, 'srt' writes an .srt next to each exported video.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `add`, `update`, `remove`, `clear`, `options` | required | add, update, remove, clear or options. |
| `index` | integer | 0 to 100000 | update, remove: index of the subtitle. |
| `burnIn` | boolean |  | options: draw the subtitles on the frames. |
| `srt` | boolean |  | options: write an .srt next to exported videos. |
| `text` | string |  | Text; \n starts a new line. |
| `start` | integer | 0 to 1073741823 | First tick shown. |
| `end` | integer | 1 to 1073741823 | Tick after the last one shown. |
| `color` | string |  | Text colour #RRGGBB. |
| `size` | number | 0.02 to 0.2 | Line height as a share of the frame height, 0.02 to 0.2. |
| `position` | one of `BOTTOM`, `TOP` |  | BOTTOM or TOP; drops a point given by x and y. |
| `x` | number | -0.5 to 1.5 | Centre of the text across the frame, 0 left to 1 right (placed by hand: position is then ignored). |
| `y` | number | -0.5 to 1.5 | Centre of the text down the frame, 0 top to 1 bottom. |
| `background` | boolean |  | A dark plate behind the text. |

## Scene effects and lights

### `edit_scene_fx` (Edit a scene effect)

*changes things (refused when `readOnly` is on)*

Lists, adds, changes or removes a scene effect, or sets and removes keyframes of its parameters. Kinds and their parameters (every kind also has offset_x, offset_y, offset_z): PARTICLES (rate, radius, height, velocity, spread, lifetime, size); PARTICLE_TEXT (scale, yaw, reveal, dissolve, refresh, size, density, pitch, spin, wave, wave_length, wave_speed, scatter, spread); LIGHT (radius, level, falloff); SPOT_LIGHT (yaw, pitch, cone, softness, intensity, range, shadow, aim_x, aim_y, aim_z); ORBIT (count, radius, height, speed, wobble, spin, scale, rise); SHOCKWAVE (radius, speed, height, width); COLLAPSE (radius, duration, lift, randomness, spin). An effect sits at a position (x, y, z) or follows an entity, from 'start' to 'end'; a new one lasts 5 seconds from the play head, 4 blocks in front of the view when no position is given. Everything is drawn on the client from the replay time and the seed: block copies float over the real blocks, the world never changes, particles spawn only while the replay plays or exports, except a sharp PARTICLE_TEXT (the default for new texts), placed on every frame, also paused.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `list`, `add`, `update`, `remove`, `set_key`, `remove_key` | required | list, add, update, remove, set_key or remove_key. |
| `fx` | string |  | Id or exact name of the effect (all actions but list and add). |
| `type` | one of `PARTICLES`, `PARTICLE_TEXT`, `LIGHT`, `SPOT_LIGHT`, `ORBIT`, `SHOCKWAVE`, `COLLAPSE` |  | add: the kind of effect. |
| `name` | string |  | Name shown in the Scene FX tab. |
| `enabled` | boolean |  | Turns the effect on. |
| `start` | integer | 0 to 100000000 | First tick of the effect. |
| `end` | integer | 1 to 100000000 | Last tick of the effect. |
| `seed` | integer | 0 to 2147483647 | Seed of its randomness: the same seed gives the same result. |
| `particle` | string |  | PARTICLES, PARTICLE_TEXT: particle id such as minecraft:end_rod; minecraft:dust takes 'color'. |
| `color` | string |  | Colour of dust particles, #RRGGBB. |
| `shape` | one of `POINT`, `SPHERE`, `RING`, `SPIRAL`, `CYLINDER`, `BEAM` |  | PARTICLES: POINT, SPHERE, RING, SPIRAL, CYLINDER or BEAM (to 'to'). |
| `text` | string |  | PARTICLE_TEXT: the text, \n for a new line. |
| `facing` | one of `CAMERA`, `FIXED` |  | PARTICLE_TEXT: CAMERA turns to the camera, FIXED keeps the 'yaw' parameter. |
| `order` | one of `LEFT_TO_RIGHT`, `RANDOM`, `CENTER_OUT` |  | PARTICLE_TEXT: order the points appear and fly off in. |
| `font` | string |  | PARTICLE_TEXT: game font id (minecraft:default, minecraft:alt, minecraft:illageralt, or one of a resource pack), or builtin for the built-in pixel font. A font without a bitmap draws with the built-in one. |
| `appear` | one of `REVEAL`, `SCATTER`, `DISSOLVE` |  | PARTICLE_TEXT: how it comes in over 'reveal' ticks: REVEAL in order, SCATTER flies together from 'scatter' blocks away, DISSOLVE in random order rising in. |
| `disappear` | one of `REVEAL`, `SCATTER`, `DISSOLVE` |  | PARTICLE_TEXT: how it goes out over the last 'dissolve' ticks: REVEAL erases in order, SCATTER flies apart, DISSOLVE drifts away. |
| `textRender` | one of `CLASSIC`, `SHARP` |  | PARTICLE_TEXT: SHARP places every point on every frame (full letters, also paused, after a seek and in exports; new texts), CLASSIC spawns particles on the ticks played (texts made before 1.4.0). |
| `textDensity` | one of `AUTO`, `LIGHT`, `NORMAL`, `DENSE`, `VERY_DENSE`, `ULTRA` |  | PARTICLE_TEXT, SHARP: particles per letter pixel side: LIGHT 1, NORMAL 2, DENSE 3, VERY_DENSE 4, ULTRA 6, AUTO from the text size and the camera distance (same in preview and export). |
| `textStyle` | one of `FILL`, `OUTLINE` |  | PARTICLE_TEXT, SHARP: FILL or OUTLINE (only the edge of the letters). |
| `color2` | string |  | PARTICLE_TEXT with minecraft:dust: #RRGGBB of the right edge (a gradient from 'color'), or none. |
| `blocks` | array of string | 0 to 16 items | ORBIT: block ids; empty takes the ground under the effect. |
| `origin` | one of `CENTER`, `EDGE` |  | COLLAPSE: the ground leaves from the CENTER or from the EDGE first. |
| `voidBehind` | boolean |  | COLLAPSE: a dark box hides the real block once its copy flew away. |
| `lightModel` | one of `OLD`, `NEW` |  | SPOT_LIGHT: colour model, NEW keeps the texture and its contrast (lights made now), OLD is the look of lights saved before 1.4.0. |
| `aim` | one of `FREE`, `POINT`, `TARGET` |  | SPOT_LIGHT: what it points at. FREE uses yaw and pitch; POINT always looks at aimPoint wherever the light is; TARGET follows aimTarget at aimPart. aim_x, aim_y, aim_z (keyable) move the aim point. |
| `aimPoint` | array of number | 3 to 3 items | SPOT_LIGHT aimed at a POINT: the point [x, y, z]. |
| `aimTarget` | string |  | SPOT_LIGHT aimed at a TARGET: recorder, actor:<id> or an entity UUID (list_entities). |
| `aimPart` | one of `HEAD`, `CHEST`, `CENTER`, `FEET` |  | SPOT_LIGHT aimed at a TARGET: the body part it looks at. |
| `x` | number | -30000000 to 30000000 | X of the effect in the world. |
| `y` | number | -30000000 to 30000000 | Y of the effect in the world. |
| `z` | number | -30000000 to 30000000 | Z of the effect in the world. |
| `to` | array of number | 3 to 3 items | PARTICLES with shape BEAM: the other end [x, y, z]. |
| `entity` | string |  | The entity it follows (list_entities gives the ids), actor:<id>, or recorder. |
| `values` | object |  | Fixed values of the parameters, such as {"rate": 20}. |
| `param` | string |  | set_key, remove_key: a parameter of the effect's kind. |
| `tick` | integer | 0 to 100000000 | set_key, remove_key: tick of the keyframe (the play head when left out). |
| `value` | number | -1000000 to 1000000 | set_key: value of the parameter at the tick. |
| `ease` | boolean |  | set_key: smooths the change that starts at this keyframe. |

### `edit_light` (Edit a projected light)

*changes things (refused when `readOnly` is on)*

Lists, adds, changes or removes a projected light (a SPOT_LIGHT scene effect): a spotlight with a cone, or a point light with point=true. It lights blocks and entities through a post pass over the frame (at most 16 lights drawn, the brightest near the camera and in view); with a shader pack it lights entities only. A new light sits at the camera and shines where the view looks unless x, y, z or aim_at say otherwise. Every value can be animated with set_key and param (yaw, pitch, cone, softness, intensity, range, shadow, offset_x, offset_y, offset_z).

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `list`, `add`, `update`, `remove`, `set_key`, `remove_key` | required | list, add, update, remove, set_key or remove_key. |
| `fx` | string |  | Id or exact name of the light (all actions but list and add). |
| `name` | string |  | Name shown in the Scene FX tab. |
| `enabled` | boolean |  | Turns the effect on. |
| `start` | integer | 0 to 100000000 | First tick of the effect. |
| `end` | integer | 1 to 100000000 | Last tick of the effect. |
| `seed` | integer | 0 to 2147483647 | Seed of its randomness: the same seed gives the same result. |
| `particle` | string |  | PARTICLES, PARTICLE_TEXT: particle id such as minecraft:end_rod; minecraft:dust takes 'color'. |
| `color` | string |  | Colour of dust particles, #RRGGBB. |
| `shape` | one of `POINT`, `SPHERE`, `RING`, `SPIRAL`, `CYLINDER`, `BEAM` |  | PARTICLES: POINT, SPHERE, RING, SPIRAL, CYLINDER or BEAM (to 'to'). |
| `text` | string |  | PARTICLE_TEXT: the text, \n for a new line. |
| `facing` | one of `CAMERA`, `FIXED` |  | PARTICLE_TEXT: CAMERA turns to the camera, FIXED keeps the 'yaw' parameter. |
| `order` | one of `LEFT_TO_RIGHT`, `RANDOM`, `CENTER_OUT` |  | PARTICLE_TEXT: order the points appear and fly off in. |
| `font` | string |  | PARTICLE_TEXT: game font id (minecraft:default, minecraft:alt, minecraft:illageralt, or one of a resource pack), or builtin for the built-in pixel font. A font without a bitmap draws with the built-in one. |
| `appear` | one of `REVEAL`, `SCATTER`, `DISSOLVE` |  | PARTICLE_TEXT: how it comes in over 'reveal' ticks: REVEAL in order, SCATTER flies together from 'scatter' blocks away, DISSOLVE in random order rising in. |
| `disappear` | one of `REVEAL`, `SCATTER`, `DISSOLVE` |  | PARTICLE_TEXT: how it goes out over the last 'dissolve' ticks: REVEAL erases in order, SCATTER flies apart, DISSOLVE drifts away. |
| `textRender` | one of `CLASSIC`, `SHARP` |  | PARTICLE_TEXT: SHARP places every point on every frame (full letters, also paused, after a seek and in exports; new texts), CLASSIC spawns particles on the ticks played (texts made before 1.4.0). |
| `textDensity` | one of `AUTO`, `LIGHT`, `NORMAL`, `DENSE`, `VERY_DENSE`, `ULTRA` |  | PARTICLE_TEXT, SHARP: particles per letter pixel side: LIGHT 1, NORMAL 2, DENSE 3, VERY_DENSE 4, ULTRA 6, AUTO from the text size and the camera distance (same in preview and export). |
| `textStyle` | one of `FILL`, `OUTLINE` |  | PARTICLE_TEXT, SHARP: FILL or OUTLINE (only the edge of the letters). |
| `color2` | string |  | PARTICLE_TEXT with minecraft:dust: #RRGGBB of the right edge (a gradient from 'color'), or none. |
| `blocks` | array of string | 0 to 16 items | ORBIT: block ids; empty takes the ground under the effect. |
| `origin` | one of `CENTER`, `EDGE` |  | COLLAPSE: the ground leaves from the CENTER or from the EDGE first. |
| `voidBehind` | boolean |  | COLLAPSE: a dark box hides the real block once its copy flew away. |
| `lightModel` | one of `OLD`, `NEW` |  | SPOT_LIGHT: colour model, NEW keeps the texture and its contrast (lights made now), OLD is the look of lights saved before 1.4.0. |
| `aim` | one of `FREE`, `POINT`, `TARGET` |  | SPOT_LIGHT: what it points at. FREE uses yaw and pitch; POINT always looks at aimPoint wherever the light is; TARGET follows aimTarget at aimPart. aim_x, aim_y, aim_z (keyable) move the aim point. |
| `aimPoint` | array of number | 3 to 3 items | SPOT_LIGHT aimed at a POINT: the point [x, y, z]. |
| `aimTarget` | string |  | SPOT_LIGHT aimed at a TARGET: recorder, actor:<id> or an entity UUID (list_entities). |
| `aimPart` | one of `HEAD`, `CHEST`, `CENTER`, `FEET` |  | SPOT_LIGHT aimed at a TARGET: the body part it looks at. |
| `x` | number | -30000000 to 30000000 | X of the light in the world. |
| `y` | number | -30000000 to 30000000 | Y of the light in the world. |
| `z` | number | -30000000 to 30000000 | Z of the light in the world. |
| `aim_at` | array of number | 3 to 3 items | add, update: turns the light toward this point [x, y, z]. |
| `point` | boolean |  | add, update: true for a point light (no cone), false for a 30 degree spotlight. |
| `entity` | string |  | The entity it follows (list_entities gives the ids), actor:<id>, or recorder. |
| `values` | object |  | Fixed values: yaw, pitch, cone (half angle, degrees), softness, intensity, range, shadow. |
| `param` | string |  | set_key, remove_key: a parameter of the light. |
| `tick` | integer | 0 to 100000000 | set_key, remove_key: tick of the keyframe (the play head when left out). |
| `value` | number | -1000000 to 1000000 | set_key: value of the parameter at the tick. |
| `ease` | boolean |  | set_key: smooths the change that starts at this keyframe. |

## Studio

### `studio_objects` (List the studio objects)

*reads only*

Every object of the open project that has a place, a time or keys, as the editor's transform tool and timeline see it: id (type:key, stable across saves; path points and other objects without an id are keyed by their tick, so a change of time gives a new id), name, parent, position, rotation (yaw, pitch, roll in degrees, game convention), scale, what can be moved, turned or scaled (with the reason when not), time span, lock. Position is in world blocks, or an offset when 'attachedTo' is set. With 'timeline', the rows of the timeline by group with their blocks and key ticks.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `types` | array, each one of `particles`, `particle_text`, `light`, `spot_light`, `orbit`, `shockwave`, `collapse`, `overlay`, `overlay_screen`, `camera`, `camera_key`, `camera_target`, `focus`, `cut`, `shot`, `actor`, `actor_key`, `actor_action`, `actor_visibility`, `equipment_change`, `skin_change`, `pose_animation`, `entity`, `marker`, `strike`, `block_override`, `world_keys`, `speed`, `image_fx`, `audio_clip`, `subtitle` |  | Only these types (ids such as particles, camera, camera_key). |
| `id` | string |  | Only this object. |
| `tick` | integer | 0 to 100000000 | Tick the values are read at (the play head when left out). |
| `timeline` | boolean |  | Also return the timeline rows. |

### `studio_edit` (Move, retime, place or remove a studio object)

*changes things (refused when `readOnly` is on)*

Changes an object through the transform tool's rules. set_transform: x, y, z, yaw, pitch, roll, scale or sx/sy/sz (only what the type allows; the rest is ignored and listed; screen overlays and subtitles: x, y are shares of the frame, roll turns a screen overlay, scale is a subtitle's text size), key_mode at_tick (the key at the tick, made when missing), current_key (the key in effect at the tick, no new key) or shift_all (the whole animation). set_range: start, end, fade_in, fade_out in ticks (keys inside move with the start). create: a new object of a placeable type at an explicit x, y, z (screen overlays: x, y from 0 to 1) and tick, without moving any view; camera_target gives 'camera' (else the selected camera) a target cube the camera keeps aimed at. remove, duplicate, lock, unlock. attach: a camera_target follows 'entity' (UUID or actor:<id>), keeping its place; detach: it stays where it is now. A locked object refuses every change. The recording itself is never changed: recorded entities move by an offset.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `set_transform`, `set_range`, `create`, `remove`, `duplicate`, `lock`, `unlock`, `attach`, `detach` | required | What to do. |
| `id` | string |  | Object id from studio_objects (all actions but create). |
| `camera` | string |  | create camera_target: id or name of the still or path camera (the selected one when left out). |
| `entity` | string |  | attach: the entity (UUID or actor:<id>, see list_entities) the camera target follows. |
| `type` | one of `particles`, `particle_text`, `light`, `spot_light`, `orbit`, `shockwave`, `collapse`, `overlay`, `overlay_screen`, `camera`, `camera_key`, `camera_target`, `focus`, `actor`, `marker`, `strike` |  | create: the type to place. |
| `x` | number | -30000000 to 30000000 | X (world blocks, screen share for screen overlays). |
| `y` | number | -30000000 to 30000000 | Y. |
| `z` | number | -30000000 to 30000000 | Z. |
| `yaw` | number | -100000 to 100000 | Yaw in degrees. |
| `pitch` | number | -90 to 90 | Pitch in degrees. |
| `roll` | number | -100000 to 100000 | Roll in degrees. |
| `scale` | number | 0.001 to 10000 | Uniform scale or size. |
| `sx` | number | 0.001 to 10000 | Scale or size on X. |
| `sy` | number | 0.001 to 10000 | Scale or size on Y. |
| `sz` | number | 0.001 to 10000 | Scale or size on Z. |
| `key_mode` | one of `at_tick`, `current_key`, `shift_all` | default `"at_tick"` | set_transform on an animated object. |
| `tick` | integer | 0 to 100000000 | Tick of the change (the play head when left out). |
| `start` | integer | 0 to 100000000 | set_range: first tick. |
| `end` | integer | 0 to 100000000 | set_range: last tick. |
| `fade_in` | integer | 0 to 100000000 | set_range: fade in, ticks. |
| `fade_out` | integer | 0 to 100000000 | set_range: fade out, ticks. |

### `camera_view` (Look through a camera, lock it to the view)

*changes things (refused when `readOnly` is on)*

The editor's camera view. enter: the editor shows what a camera sees (the camera is not changed); leave: back to the editor's view as it was; lock: moving the editor's view moves the camera (a still camera takes the view's place, a path camera gets a key at the play head; follow cameras refuse), shown by a banner, one undo step at unlock; unlock; state: read only. Needs the replay editor open.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `state`, `enter`, `leave`, `lock`, `unlock` | default `"state"` | What to do. |
| `camera` | string |  | enter or lock: id or name of the camera (the chosen one when left out). |

## Timeline

### `timeline_tracks` (Read the timeline)

*reads only*

Every track of the editor's full timeline, by group in display order (empty groups left out): each row (one per object) with its blocks (id, type, name, start, end, fades, instant), its key objects (camera path points, actor keys: id and tick, movable with timeline_edit move), the keys of each animated setting (tick, value, smooth) and a warning when the row needs a look (hidden, after the end of the film, overlapping blocks). Each group gives a summary: blocks, keys, first and last tick. Ids are those of studio_objects and studio_edit.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `groups` | array, each one of `shots`, `actors`, `animations`, `lights`, `scene_fx`, `image_fx`, `texts`, `subtitles`, `sound`, `ambience`, `speed`, `markers` |  | Only these groups. |
| `row` | string |  | Only the row of this object id. |
| `values` | boolean | default `true` | Also give the keys of every animated setting with their values (default true). |

### `timeline_edit` (Edit blocks and keys on the timeline)

*changes things (refused when `readOnly` is on)*

The timeline's own edits, one undo step per call. Blocks: move (ids, delta: several blocks or key objects together, none before tick 0, keys inside follow), set_range (id, start, end, fade_in, fade_out; an edge moved keeps the keys inside in place, or stretches them with stretch_keys), split (id, tick), same_length (id = the reference, ids = the others), whole_film (id). Keys of an animated setting of the object id (param, every setting when left out) on the given ticks: move_keys (delta), stretch_keys (factor around pivot, default the first chosen key), align_keys (tick), smooth_keys, straight_keys, delete_keys. Duplicate, remove, lock and unlock are in studio_edit.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `move`, `set_range`, `split`, `same_length`, `whole_film`, `move_keys`, `stretch_keys`, `align_keys`, `smooth_keys`, `straight_keys`, `delete_keys` | required | What to do. |
| `id` | string |  | Object id (timeline_tracks, studio_objects). |
| `ids` | array of string | 0 to 500 items | move: the blocks or key objects; same_length: the blocks to change. |
| `delta` | integer | -100000000 to 100000000 | move, move_keys: ticks to add (negative goes earlier). |
| `start` | integer | 0 to 100000000 | set_range: first tick. |
| `end` | integer | 0 to 100000000 | set_range: last tick. |
| `fade_in` | integer | 0 to 100000000 | set_range: fade in, ticks. |
| `fade_out` | integer | 0 to 100000000 | set_range: fade out, ticks. |
| `stretch_keys` | boolean |  | set_range: stretch the keys inside with the block instead of keeping them. |
| `tick` | integer | 0 to 100000000 | split: where; align_keys: the tick every chosen key goes to. |
| `param` | string |  | Key actions: the animated setting (timeline_tracks lists them). |
| `ticks` | array of integer | 1 to 10000 items | Key actions: the ticks of the chosen keys. |
| `factor` | number | 0.01 to 100 | stretch_keys: 2 doubles the spacing, 0.5 halves it. |
| `pivot` | integer | 0 to 100000000 | stretch_keys: the tick that stays. |

## Recordings

### `start_recording` (Start recording)

*changes things (refused when `readOnly` is on)*

Starts recording the world the player is in, as the record key does; with 'minutes' the recording stops by itself, as the timed recording key does. Refused while a replay is open or a recording runs.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `minutes` | integer | 1 to 600 | Stops by itself after this many minutes; until stop_recording when left out. |

### `stop_recording` (Stop recording)

*changes things (refused when `readOnly` is on)*

Stops the running recording and writes it as a saved replay, as the record key does. With 'name' the replay is named at once (never over another replay: a taken name gets (2)).

| Argument | Type | Limits | Description |
|---|---|---|---|
| `name` | string |  | A name for the replay (64 characters at most), as the naming window gives it; left out, the naming window comes up for the player as when they press the key (when the settings ask for it). |

### `save_instant_replay` (Save the last minutes)

*changes things (refused when `readOnly` is on)*

Saves the last minutes kept in memory as a replay, as the instant replay key does; needs the instant replay setting on (get_state tells). The recording keeps going.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `name` | string |  | A name for the replay (64 characters at most), as the naming window gives it; left out, the naming window comes up for the player as when they press the key (when the settings ask for it). |

### `rename_replay` (Rename a replay)

*changes things (refused when `readOnly` is on)*

Renames a saved replay, as the replay list does: its name and, when it can, its folder, so its id may change (the answer gives the new one). Never over another replay. Refused while it is open, recorded or being renamed.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `replay` | string | required | Id of the saved replay (list_replays gives them). |
| `name` | string | required | The new name, 64 characters at most. |

### `delete_replay` (Delete a replay)

*deletes files (needs `allowDestructive`)*

Deletes a saved replay for good, its recording and its edit, as the replay list does. Refused unless the player switched on 'Allow deleting files' in the MCP settings, and while the replay is open or recorded. There is no undo.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `replay` | string | required | Id of the saved replay (list_replays gives them). |

## Exports

### `start_export` (Export a video)

*changes things (refused when `readOnly` is on)*

Starts a video export of the open replay as the export screen does: the project's camera path and cuts with every effect, overlay and sound, into the export folder. The range is the cut track, else the keyframes of the selected camera, unless from and to are given. Settings left out are the player's export settings (which this never changes). The file never overwrites another: a taken name gets _2. The export runs on; get_export follows it, cancel_export stops it. Needs FFmpeg for an MP4.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `from` | integer | 0 to 100000000 | First tick exported. |
| `to` | integer | 1 to 100000000 | Last tick exported. |
| `name` | string |  | File name before the range and the extension; the replay's name when left out. |
| `fps` | integer | 10 to 240 | Frames per second, 10 to 240. |
| `quality` | integer | 0 to 51 | x264 quality factor (CRF), 0 to 51, lower is better (18 is visually lossless). |
| `resolution` | one of `WINDOW`, `HD_720`, `FULL_HD_1080`, `QHD_1440`, `UHD_2160` |  | Size: WINDOW keeps the window's, the others render at that size. |
| `width` | integer | 16 to 7680 | Exact width in pixels, with height (replaces resolution). |
| `height` | integer | 16 to 7680 | Exact height in pixels, with width. |
| `format` | one of `mp4`, `png` | default `"mp4"` | mp4 (default), or png for a folder of PNG frames with the sound as a WAV. |
| `rangeInName` | boolean |  | Ends the file name with the range it holds (the player's setting when left out). |
| `settleOnCuts` | boolean |  | After a cut to another camera or a camera jump, the export clock waits until the chunks around the new view are built, so the shot never starts on missing terrain (the player's setting when left out, on by default). The video keeps its exact length. |
| `transparent` | boolean |  | png only: clears the background to transparent (RGBA PNG, straight alpha), for keying without a green screen. The player's setting when left out. |
| `background` | one of `SKY`, `SKY_AND_WORLD` |  | What a transparent export removes: SKY (sky and clouds) or SKY_AND_WORLD (only entities, actors and what they hold stay). |
| `motionBlur` | number | 0 to 1 | Motion blur: fraction of a frame the shutter stays open, 0 (off) to 1; 0.5 is the film look. The player's setting when left out. |
| `blurSamples` | integer | 2 to 16 | Sub-frames rendered and averaged per frame with motion blur, 2 to 16. |

### `get_export` (Export progress)

*reads only*

How the video export goes: running or not, file, range, frames written of how many, percent, time spent and left, and how the last export ended (written, failed or cancelled).

No arguments.

### `cancel_export` (Cancel the export)

*changes things (refused when `readOnly` is on)*

Stops the running video export, as Escape does; its unfinished file is removed and the replay goes back to where it was.

No arguments.

### `list_exports` (Exported videos)

*reads only*

The files of the export folder, newest first: videos, PNG frame folders and stills, with their size and date; then the exports a crash interrupted (interrupted), which resume_export goes on with and discard_export throws away.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `limit` | integer | 1 to 500, default `50` | Most files given. |
| `offset` | integer | 0 to 1000000, default `0` | Files skipped first. |

### `delete_export` (Delete an exported file)

*deletes files (needs `allowDestructive`)*

Deletes an exported video, PNG frame folder or still for good. Refused unless the player switched on 'Allow deleting files' in the MCP settings, and for the export running now. There is no undo.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `file` | string | required | Name of the file or folder, as list_exports gives it. |

### `resume_export` (Resume an interrupted export)

*changes things (refused when `readOnly` is on)*

Goes on with an export a crash interrupted (list_exports gives them under interrupted): opens its replay when needed and renders from its last resume point, with the settings it started with; the parts are joined and the sound added at the end. Refused when the replay or the project changed since. get_export follows it.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `file` | string | required | File name of the interrupted export, as list_exports gives it under interrupted. |

### `discard_export` (Discard an interrupted export)

*deletes files (needs `allowDestructive`)*

Throws an interrupted export away for good: its parts folder and, for a PNG sequence, the frames written so far. Refused unless the player switched on 'Allow deleting files' in the MCP settings. There is no undo.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `file` | string | required | File name of the interrupted export, as list_exports gives it under interrupted. |

## Import

### `import_replay` (Import a Replay Mod file)

*changes things (refused when `readOnly` is on)*

Imports a Replay Mod recording (.mcpr) made on this game version as a new saved replay (never over another one), as the Import button of the replay list does. A recording of another game version is refused (packets differ between versions). The answer gives the new replay id and the import report: packets kept, packets left out by phase and name, unknown packets, warnings.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `path` | string | required | Path of the .mcpr file; a relative path is read from Replay Mod's folder (replay_recordings in the game folder). |

## Many answers in one call

### `ground_height` (Ground over an area)

*reads only*

The ground of every sampled column of an area at a tick: the height of the highest block that counts as ground, the height of its top face (a slab is half a block) and its id. Give a square with x, z and radius, or a rectangle with x0, z0, x1, z1; step picks one column every so many blocks. Plants (grass, flowers, crops) are passed by default, leaves and liquids count as ground unless ignoreLeaves or ignoreLiquid. At most 4096 columns per call. Rows are [x, z, y, surface, block] with block an index into 'blocks'; a column whose chunk is not loaded is [x, z, null].

| Argument | Type | Limits | Description |
|---|---|---|---|
| `x` | integer | -30000000 to 30000000 | X of the centre of a square (with z and radius). |
| `z` | integer | -30000000 to 30000000 | Z of the centre of a square. |
| `radius` | integer | 0 to 512 | Half the side of the square in blocks. |
| `x0` | integer | -30000000 to 30000000 | X of one corner of a rectangle (with z0, x1, z1). |
| `z0` | integer | -30000000 to 30000000 | Z of that corner. |
| `x1` | integer | -30000000 to 30000000 | X of the opposite corner. |
| `z1` | integer | -30000000 to 30000000 | Z of the opposite corner. |
| `step` | integer | 1 to 64, default `1` | Blocks between two sampled columns. |
| `tick` | integer | 0 to 100000000 | Tick of the world to look at (20 per second). The play head when left out; another tick is reached by jumping there and back, unseen by the player. |
| `ignorePlants` | boolean | default `true` | Pass grass, flowers, saplings and crops. |
| `ignoreLeaves` | boolean | default `false` | Pass leaves. |
| `ignoreLiquid` | boolean | default `false` | Pass water and lava (the ground is then under them). |

### `check_camera_path` (Check a camera path)

*reads only*

Where a camera path goes through blocks: samples the path every 'step' ticks and returns the stretches (spans) where the camera touches solid blocks, plants, leaves, liquid or other blocks, with their ticks, the first block touched, how many blocks and where the camera is. camera is a camera id or name, or 'project' for the view the video shows (cuts and blends included). The world is the one of 'tick' (the play head by default): blocks that change later are not seen. The editor shows the same check on the path of the selected camera.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `camera` | string |  | Id or name of a camera of the project, or 'project' (default): the view the video shows. |
| `from` | integer | 0 to 100000000 | First tick checked (the camera's first keyframe when left out; 0 for the project view with cuts). |
| `to` | integer | 0 to 100000000 | Last tick checked (the camera's last keyframe when left out; the end of the replay for the project view with cuts). |
| `step` | number | 0.05 to 5 | Ticks between two samples of the path, 0.05 to 5 (default 0.25). |
| `radius` | number | 0 to 0.45 | Radius of the camera in blocks, 0 to 0.45 (default 0.15). |
| `ignoreLiquid` | boolean | default `false` | Do not report water and lava. |
| `maxSpans` | integer | 1 to 256, default `64` | Most spans given. |
| `tick` | integer | 0 to 100000000 | Tick of the world to look at (20 per second). The play head when left out; another tick is reached by jumping there and back, unseen by the player. |

### `render_frames` (Render several frames)

*reads only*

Draws the frames of several ticks of the open replay, like render_frame with the same camera, size, format and warmup for all of them, and returns the pictures in the order the ticks were given. The frames are drawn in tick order in one pass forward through the replay, so asking for many frames costs far less than many render_frame calls; the play head is put back once at the end. At most 16 frames and 8 MB of pictures per call (later frames are left out with a note); a frame that fails gives its error and the others still come.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `ticks` | array of integer | required, 1 to 16 items | Ticks to draw, in the order the pictures should come back. |
| `camera` | one of `auto`, `project`, `current`, `free` |  | auto: for a video frame the project's camera path when it has one, else the current view; for ui=true the current view. project: the camera path, as the video shows it. current: the view the window shows now. free: the camera given by x, y, z, yaw, pitch, roll and fov (chosen by itself when x, y and z are given). |
| `x` | number | -30000000 to 30000000 | Eye X of a free camera. |
| `y` | number | -30000000 to 30000000 | Eye Y of a free camera. |
| `z` | number | -30000000 to 30000000 | Eye Z of a free camera. |
| `yaw` | number | -3600 to 3600 | Yaw of a free camera in degrees: 0 looks south (+Z), 90 west (-X), 180 north, -90 east. |
| `pitch` | number | -90 to 90 | Pitch of a free camera in degrees: positive looks down, 90 straight down. |
| `roll` | number | -180 to 180 | Roll of a free camera in degrees. |
| `fov` | number | 1 to 170 | Vertical field of view of a free camera in degrees (the game's setting when left out). |
| `width` | integer | 1 to 100000 | Width in pixels (64 to 1280). Left out, it follows the window's shape from the height, or is 640 when both are left out. |
| `height` | integer | 1 to 100000 | Height in pixels (64 to 1280). |
| `format` | one of `jpeg`, `png` | default `"jpeg"` | jpeg (small) or png (exact). |
| `quality` | integer | 1 to 100, default `80` | JPEG quality, 1 to 100. |
| `warmup` | integer | 0 to 1200 | Frames drawn at least before each capture, then it waits for the chunks (as render_frame). 0 captures at once. |

## Editor view

### `set_editor_view` (Editor view)

*changes things (refused when `readOnly` is on)*

Switches what the editor draws over the replay and what the replay shows: showPath (camera paths and gizmos, with their collision warnings), showMarkers (markers in the world), both saved in the project and undoable; hideRecorder hides the recording player for this session only, without changing the project (scene jobs hide it by default; edit_entity hides it for good). None of them shows in video frames except hideRecorder.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `showPath` | boolean |  | Draw the camera paths in the editor. |
| `showMarkers` | boolean |  | Draw the markers in the world. |
| `hideRecorder` | boolean |  | Hide the recording player for this session (frames and exports included). |

## Music and sequences

### `detect_beats` (Detect the beats of music)

*changes things (refused when `readOnly` is on)*

Finds the tempo (BPM), the beats and the bars (4/4) of an audio clip of the open replay, or of a file of the audio folder. For a clip, the beats are kept on it as a beat grid (saved in project.json, drawn on the timeline, used by snap=beat|bar of edit_cut and edit_camera_keyframe) and given as replay ticks, following the clip's start, trim, speed and loop. For a file, they are ticks from the start of the file (20 per second). Decoding and analysis take a few seconds for a song.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `clip` | string |  | Id of an audio clip of the open replay (get_project section=audio gives them). |
| `file` | string |  | Name of a file of the audio folder (list_files kind=audio), instead of a clip. |
| `store` | boolean | default `true` | Clip: keep the beat grid on the clip (default true). |
| `limit` | integer | 1 to 2000, default `500` | Beats listed at most (all are stored). |

### `start_sequence_export` (Export a sequence of replays)

*changes things (refused when `readOnly` is on)*

Exports several replays (or ranges of one) one after the other with the same settings, each with its own edit (cameras, cuts, effects), then joins them into one MP4 with a transition between parts. With music, that file is the only sound (from musicStart in the file, musicOffset into the video, at musicVolume, faded out over the last musicFadeOut seconds); without, each part keeps its game sound, crossfaded on transitions. Opens each replay in turn (the replay open now when 'replay' is left out or 'current'). The part files are deleted unless keepParts. Runs on; get_sequence follows it, cancel_sequence stops it. Needs FFmpeg.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `parts` | array of object | required, 1 to 32 items | The parts in order: {replay (folder name, or 'current'), from, to (replay ticks; left out: the project's export range, else the whole replay), transition (into the next part: none, fade, fadeblack, fadewhite, wipeleft, wiperight, slideleft, slideright, circleopen, dissolve, zoomin), transitionSeconds (default 1)}. |
| `parts[].replay` | string |  | Folder name of the replay, or 'current'. |
| `parts[].from` | integer | 0 to 100000000 | First tick. |
| `parts[].to` | integer | 1 to 100000000 | Last tick. |
| `parts[].transition` | one of `none`, `fade`, `fadeblack`, `fadewhite`, `wipeleft`, `wiperight`, `slideleft`, `slideright`, `circleopen`, `dissolve`, `zoomin` | default `"none"` | Transition into the next part. |
| `parts[].transitionSeconds` | number | 0.05 to 10 | Length of the transition. |
| `name` | string |  | File name of the result (sequence by default); a taken name gets _2. |
| `music` | string |  | Music file of the audio folder (any format FFmpeg reads), the only sound of the result. |
| `musicOffset` | number | 0 to 36000 | Seconds into the video where the music starts. |
| `musicStart` | number | 0 to 36000 | Seconds into the music file where it starts. |
| `musicVolume` | number | 0 to 4 | Volume of the music, 0 to 4 (1 = as is). |
| `musicFadeOut` | number | 0 to 60 | Fade out at the end of the video, in seconds. |
| `keepParts` | boolean |  | Keep the part files beside the result (default false). |
| `gameAudio` | boolean |  | Without music: keep the game sound of the parts (default true). |
| `fps` | integer | 10 to 240 | Frames per second, 10 to 240 (the export settings when left out). |
| `quality` | integer | 0 to 51 | x264 quality factor (CRF), 0 to 51 (the export settings when left out). |
| `resolution` | one of `WINDOW`, `HD_720`, `FULL_HD_1080`, `QHD_1440`, `UHD_2160` |  | Size of every part (the export settings when left out). |
| `width` | integer | 16 to 7680 | Exact width, with height (even). |
| `height` | integer | 16 to 7680 | Exact height, with width (even). |

### `get_sequence` (Sequence progress)

*reads only*

How the sequence export goes: the part being exported of how many, its progress and the overall one, then the join, and how it ended (written with its file and length, failed with why, or cancelled).

No arguments.

### `cancel_sequence` (Cancel the sequence)

*changes things (refused when `readOnly` is on)*

Stops the running sequence export: the part being exported is cancelled and the part files are removed.

No arguments.

## Playing the game (player driving)

### `drive_status` (Drive status)

*reads only*

Whether AI driving is allowed and under way, the drive under way or the last one (steps, state, why it ended, fastest speed), and what the player sees: position, look, health, hotbar, the open screen and the entities in sight (ids for drive_look).

No arguments.

### `drive_move` (Move)

*changes things (refused when `readOnly` is on)*

Holds movement keys (relative to the look) for a while, with sprint, sneak or jump if asked, and can turn the look meanwhile. Normal walking and sprinting speed: these are the player's own keys. Needs 'AI driving' on in the settings. Returns the drive id at once, or with wait=true once it ended.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `direction` | one of `forward`, `back`, `left`, `right`, `forward_left`, `forward_right`, `back_left`, `back_right`, `none` | default `"forward"` | Movement keys to hold, relative to where the player looks. |
| `ticks` | integer | 1 to 1200, default `20` | How long to hold them, in ticks (20 per second). |
| `sprint` | boolean | default `false` | Hold the sprint key too (sprinting only happens forward, as by hand). |
| `sneak` | boolean | default `false` | Hold the sneak key too. |
| `jump` | boolean | default `false` | Hold the jump key too: the player jumps again each time it lands. |
| `yaw` | number | -3600 to 3600 | Turn to this yaw while moving (0 south, 90 west, 180 north, -90 east). |
| `pitch` | number | -90 to 90 | Turn to this pitch while moving (-90 up, 0 level, 90 down). |
| `rate` | number | 0.5 to 45 | Look speed in degrees per tick, default 15 (a quick mouse flick), 0.5 to 45. |
| `wait` | boolean | default `false` | Answer once the drive ended (or the wait ran out) instead of at once. |
| `waitSeconds` | integer | 1 to 60, default `30` | Longest wait with 'wait', in seconds. |

### `drive_look` (Look)

*changes things (refused when `readOnly` is on)*

Turns the look to a yaw and pitch, a point or an entity in sight, at a mouse-like speed; with 'ticks' it keeps it (or follows the entity) a while. Needs 'AI driving' on in the settings. Returns the drive id at once, or with wait=true once it ended.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `yaw` | number | -3600 to 3600 | Yaw to turn to (0 south, 90 west, 180 north, -90 east); kept when left out. |
| `pitch` | number | -90 to 90 | Pitch to turn to (-90 up, 0 level, 90 down); kept when left out. |
| `at` | array of number | 3 to 3 items | A point [x, y, z] to look at instead. |
| `entity` | string |  | Id of an entity in sight to look at instead (drive_status lists them); with 'ticks' the eyes follow it. |
| `ticks` | integer | 0 to 1200, default `0` | Keep the look (or follow the entity) this many ticks once there. |
| `rate` | number | 0.5 to 45 | Look speed in degrees per tick, default 15 (a quick mouse flick), 0.5 to 45. |
| `wait` | boolean | default `false` | Answer once the drive ended (or the wait ran out) instead of at once. |
| `waitSeconds` | integer | 1 to 60, default `30` | Longest wait with 'wait', in seconds. |

### `drive_jump` (Jump)

*changes things (refused when `readOnly` is on)*

Jumps once or a few times, on the spot. Needs 'AI driving' on in the settings. Returns the drive id at once, or with wait=true once it ended.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `times` | integer | 1 to 10, default `1` | How many jumps, one after the other on landing. |
| `wait` | boolean | default `false` | Answer once the drive ended (or the wait ran out) instead of at once. |
| `waitSeconds` | integer | 1 to 60, default `30` | Longest wait with 'wait', in seconds. |

### `drive_action` (Use or attack)

*changes things (refused when `readOnly` is on)*

Clicks or holds the use (right) or attack (left) mouse button on what the player looks at, through the game's own click handling: the usual reach, cooldowns and server checks apply. Needs 'AI driving' on in the settings. Returns the drive id at once, or with wait=true once it ended.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `use`, `attack` | required | Mouse button: use (right click: place, eat, open, use an item) or attack (left click: hit, break). |
| `clicks` | integer | 1 to 20, default `1` | How many clicks, a quarter of a second apart (when not held). |
| `hold` | integer | 1 to 1200 | Hold the button this many ticks instead of clicking (eat, draw a bow, break a block). |
| `wait` | boolean | default `false` | Answer once the drive ended (or the wait ran out) instead of at once. |
| `waitSeconds` | integer | 1 to 60, default `30` | Longest wait with 'wait', in seconds. |

### `drive_select` (Select a hotbar slot)

*changes things (refused when `readOnly` is on)*

Presses the number key of a hotbar slot. Needs 'AI driving' on in the settings. Returns the drive id at once, or with wait=true once it ended.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `slot` | integer | required, 1 to 9 | Hotbar slot 1 to 9, as the number keys. |
| `wait` | boolean | default `false` | Answer once the drive ended (or the wait ran out) instead of at once. |
| `waitSeconds` | integer | 1 to 60, default `30` | Longest wait with 'wait', in seconds. |

### `drive_inventory` (Open or close the inventory)

*changes things (refused when `readOnly` is on)*

Opens the inventory as its key does, or closes it (or a chest the player opened) as Esc does. Needs 'AI driving' on in the settings. Returns the drive id at once, or with wait=true once it ended.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `open` | boolean | required | True opens the inventory (the inventory key), false closes it (Esc). |
| `wait` | boolean | default `false` | Answer once the drive ended (or the wait ran out) instead of at once. |
| `waitSeconds` | integer | 1 to 60, default `30` | Longest wait with 'wait', in seconds. |

### `drive_follow_path` (Follow a path)

*changes things (refused when `readOnly` is on)*

Walks (or sprints) through points in order, turning towards each and jumping onto steps on the way. Stops at the last point; fails when stuck or out of time. No flying, no shortcut through walls. Needs 'AI driving' on in the settings. Returns the drive id at once, or with wait=true once it ended.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `points` | array of array of number | required, 0 to 32 items | Points [x, y, z] to walk through in order (feet position; x and z decide the arrival). |
| `sprint` | boolean | default `false` | Sprint on the straight parts. |
| `tolerance` | number | 0.3 to 3 | Distance in blocks that counts as arrived at the last point. |
| `timeoutSeconds` | integer | 1 to 300 | Give up after this many seconds (default from the length of the path). |
| `rate` | number | 0.5 to 45 | Look speed in degrees per tick, default 15 (a quick mouse flick), 0.5 to 45. |
| `wait` | boolean | default `false` | Answer once the drive ended (or the wait ran out) instead of at once. |
| `waitSeconds` | integer | 1 to 60, default `30` | Longest wait with 'wait', in seconds. |

### `drive_sequence` (Drive several steps)

*changes things (refused when `readOnly` is on)*

Runs up to 64 steps one after the other (move, look, jump, action, select, inventory, path, wait), as one drive: it stops at the first step that fails. Needs 'AI driving' on in the settings. Returns the drive id at once, or with wait=true once it ended.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `steps` | array of object | required, 1 to 64 items | The steps, in order. |
| `steps[].type` | one of `move`, `look`, `jump`, `action`, `select`, `inventory`, `path`, `wait` | required | Kind of step: move, look, jump, action, select, inventory, path, wait; the other fields are those of the matching drive_* tool (wait: 'ticks'). |
| `steps[].direction` | one of `forward`, `back`, `left`, `right`, `forward_left`, `forward_right`, `back_left`, `back_right`, `none` |  | move: movement keys, relative to the look. |
| `steps[].ticks` | integer | 0 to 1200 | move, wait: how long; look: how long to keep the look once there. |
| `steps[].sprint` | boolean |  | move, path: sprint. |
| `steps[].sneak` | boolean |  | move: sneak. |
| `steps[].jump` | boolean |  | move: hold jump. |
| `steps[].yaw` | number | -3600 to 3600 | move, look: yaw to turn to. |
| `steps[].pitch` | number | -90 to 90 | move, look: pitch to turn to. |
| `steps[].rate` | number | 0.5 to 45 | move, look, path: Look speed in degrees per tick, default 15 (a quick mouse flick), 0.5 to 45. |
| `steps[].at` | array of number | 3 to 3 items | look: a point to look at. |
| `steps[].entity` | string |  | look: id of an entity in sight. |
| `steps[].times` | integer | 1 to 10 | jump: how many jumps. |
| `steps[].action` | one of `use`, `attack` |  | action: use or attack. |
| `steps[].clicks` | integer | 1 to 20 | action: how many clicks. |
| `steps[].hold` | integer | 1 to 1200 | action: hold this many ticks instead. |
| `steps[].slot` | integer | 1 to 9 | select: hotbar slot 1 to 9. |
| `steps[].open` | boolean |  | inventory: open (true) or close (false). |
| `steps[].points` | array of array of number | 0 to 32 items | path: points [x, y, z] to walk through. |
| `steps[].tolerance` | number | 0.3 to 3 | path: arrival distance. |
| `steps[].timeoutSeconds` | integer | 1 to 300 | path: time limit. |
| `wait` | boolean | default `false` | Answer once the drive ended (or the wait ran out) instead of at once. |
| `waitSeconds` | integer | 1 to 60, default `30` | Longest wait with 'wait', in seconds. |

### `drive_stop` (Stop driving)

*reads only*

Stops the drive under way at once and lets go of every key. Always allowed, even when the server is read only: stopping only gives the controls back.

No arguments.

## Posing and animating

### `list_parts` (List model parts)

*reads only*

Names the parts of the model an actor or a recorded entity is drawn with (head, body, right_arm... for players and humanoids, tail, wings and the like for mobs and mod models whose parts have names), with their angles as drawn now and the pose keys of the target. The target must be in view: its parts are read from the frames being drawn. Players and humanoid mobs also get the skeleton: root (whole body), pelvis, lower_torso, waist (upper torso), neck, shoulders, forearms, hands, lower legs, feet, held items (right_item, left_item) and cape; 'parent' gives the part that carries each one.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `target` | string | required | Actor id or exact name, or the UUID of a recorded entity. |

### `set_pose_key` (Key a part)

*changes things (refused when `readOnly` is on)*

Sets keys of a part of an actor or a recorded entity at a tick, one per channel given (rx, ry, rz rotations in degrees, tx, ty, tz offsets in model pixels, sx, sy, sz, su scales, tw twist in degrees), replacing the keys of those channels at that tick. Channels left out keep following the animation. Keys are joined by curves (Bezier with clamped auto handles by default). Saved and undoable like an edit in the editor.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `target` | string | required | Actor id or exact name, or the UUID of a recorded entity. |
| `part` | string | required | Part name (list_parts gives them). |
| `tick` | integer | 0 to 100000000 | Tick of the key; the play head when left out. |
| `layer` | string |  | Layer name or id; the base layer when left out. A new name makes an ADD layer. |
| `interpolation` | one of `CONSTANT`, `LINEAR`, `BEZIER` |  | Curve from this key to the next: CONSTANT, LINEAR or BEZIER (default for a new key). |
| `handles` | one of `AUTO`, `AUTO_CLAMPED`, `VECTOR`, `FREE`, `ALIGNED` |  | Bezier handles: AUTO_CLAMPED (default, no overshoot), AUTO, VECTOR, FREE or ALIGNED. |
| `rx` | number | -3600 to 3600 | Rotation around X in degrees (an override layer sets the angle the part is drawn with, an add layer adds to it; several turns allowed). |
| `ry` | number | -3600 to 3600 | Rotation around Y in degrees (an override layer sets the angle the part is drawn with, an add layer adds to it; several turns allowed). |
| `rz` | number | -3600 to 3600 | Rotation around Z in degrees (an override layer sets the angle the part is drawn with, an add layer adds to it; several turns allowed). |
| `tx` | number | -512 to 512 | Offset of the pivot along X in model pixels (1/16 block, y points down in model space). |
| `ty` | number | -512 to 512 | Offset of the pivot along Y in model pixels (1/16 block, y points down in model space). |
| `tz` | number | -512 to 512 | Offset of the pivot along Z in model pixels (1/16 block, y points down in model space). |
| `sx` | number | 0.01 to 16 | Scale along the part's own X axis (1 = as modelled; an add layer multiplies). |
| `sy` | number | 0.01 to 16 | Scale along the part's own Y axis (1 = as modelled; an add layer multiplies). |
| `sz` | number | 0.01 to 16 | Scale along the part's own Z axis (1 = as modelled; an add layer multiplies). |
| `su` | number | 0.01 to 16 | Uniform scale (1 = as modelled), times the axis scales. |
| `tw` | number | -3600 to 3600 | Twist in degrees around the part's own length (its Y axis), after the rotation: forearm, leg, torso. |

### `edit_pose_keys` (Edit pose keys)

*changes things (refused when `readOnly` is on)*

Deletes or moves pose keys of a target: action=delete removes the keys at 'ticks' (of one part and channel when given, else of all), action=move moves the keys at 'tick' to 'newTick' (a key already there is replaced), action=interpolation sets the interpolation and handles of the keys at 'ticks'.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `delete`, `move`, `interpolation` | required | delete, move or interpolation. |
| `target` | string | required | Actor id or exact name, or the UUID of a recorded entity. |
| `part` | string |  | Only this part. |
| `channel` | one of `rx`, `ry`, `rz`, `tx`, `ty`, `tz`, `sx`, `sy`, `sz`, `su`, `tw` |  | Only this channel. |
| `layer` | string |  | Only this layer (name or id). |
| `ticks` | array of integer | 1 to 512 items | delete, interpolation: ticks of the keys. |
| `tick` | integer | 0 to 100000000 | move: tick of the keys to move. |
| `newTick` | integer | 0 to 100000000 | move: where they go. |
| `interpolation` | one of `CONSTANT`, `LINEAR`, `BEZIER` |  | interpolation: CONSTANT, LINEAR or BEZIER. |
| `handles` | one of `AUTO`, `AUTO_CLAMPED`, `VECTOR`, `FREE`, `ALIGNED` |  | interpolation: handle type. |

### `set_pose_layer` (Pose layers)

*changes things (refused when `readOnly` is on)*

Adds, changes or removes a pose layer of a target. An OVERRIDE layer sets the angles of the channels it keys (blended by its weight), an ADD layer adds its values on top; muted layers do nothing, and when a layer is solo only solo layers play. Layers apply in order, the first one (base) first.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `add`, `update`, `remove` | required | add, update or remove. |
| `target` | string | required | Actor id or exact name, or the UUID of a recorded entity. |
| `layer` | string | required | Name or id of the layer (the new name for add). |
| `name` | string |  | update: a new name. |
| `mode` | one of `OVERRIDE`, `ADD` |  | OVERRIDE or ADD. |
| `weight` | number | 0 to 1 | 0 to 1. |
| `mute` | boolean |  | Mutes the layer. |
| `solo` | boolean |  | Plays only the solo layers. |

### `set_part_rig` (Skeleton settings of a part)

*changes things (refused when `readOnly` is on)*

Sets how a part of a target moves: 'pivot' moves the point it turns around ([x, y, z] in model pixels from the model's own pivot, [0, 0, 0] puts it back), 'rotation' EULER blends the three angles one by one as keyed (several turns per key possible) while QUAT goes from key to key by the shortest rotation (no gimbal lock), 'inherit' false keeps the part's orientation when the parts carrying it turn (a head that keeps looking ahead while the torso turns), 'lock' and 'unlock' list channels the gizmo, pasted poses and set_pose_key leave alone. Saved and undoable.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `target` | string | required | Actor id or exact name, or the UUID of a recorded entity. |
| `part` | string | required | Part name (list_parts gives them). |
| `pivot` | array of number | 3 to 3 items | Pivot offset [x, y, z] in model pixels. |
| `rotation` | one of `EULER`, `QUAT` |  | EULER or QUAT. |
| `inherit` | boolean |  | False keeps the part's orientation when its carriers turn. |
| `lock` | array of string | 0 to 11 items | Channels to lock (rx ... tw). |
| `unlock` | array of string | 0 to 11 items | Channels to unlock. |

### `mirror_pose` (Mirror a pose left/right)

*changes things (refused when `readOnly` is on)*

Keys at the tick the mirror image of the keyed pose of 'parts' (all parts with a left and a right side when left out): mode=swap trades both sides (the whole pose seen in a mirror), mode=copy copies each given part onto the other side (right_arm onto left_arm). Angles around Y and Z, the twist and the sideways offset change sign. Locked channels of the receiving part are left alone.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `target` | string | required | Actor id or exact name, or the UUID of a recorded entity. |
| `parts` | array of string | 0 to 64 items | Parts to mirror (both sides of each pair for swap). |
| `mode` | one of `swap`, `copy` | default `"swap"` | swap (default) or copy. |
| `tick` | integer | 0 to 100000000 | Tick of the keys; the play head when left out. |
| `layer` | string |  | Layer name or id; the base layer when left out. |

### `solve_ik` (Point a limb (IK))

*changes things (refused when `readOnly` is on)*

Brings the end of a limb of a target to a world point and keys the rotations at the tick, in the base layer or 'layer'. On players and humanoid mobs the arm (leg) and its elbow (knee) joint are both keyed, 'bend' turning the elbow or knee around the limb; on other models the whole limb aims. The target must be in view at the play head, which should be the tick keyed (the limb is measured where it is drawn). Answers the angles of each keyed part.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `target` | string | required | Actor id or exact name, or the UUID of a recorded entity. |
| `part` | string | required | The limb, such as right_arm. |
| `x` | number | required, -30000000 to 30000000 | World X of the point. |
| `y` | number | required, -30000000 to 30000000 | World Y of the point. |
| `z` | number | required, -30000000 to 30000000 | World Z of the point. |
| `tick` | integer | 0 to 100000000 | Tick of the keys; the play head when left out. |
| `layer` | string |  | Layer name or id; the base layer when left out. |
| `bend` | number | -360 to 360 | Turn of the elbow or knee around the limb, degrees (0: elbows back, knees forward). |

### `list_animations` (List the library)

*reads only*

Lists the animations and poses saved in the library (shared by every replay), with the parts they key and the length of the animations in ticks.

No arguments.

### `save_animation` (Save an animation)

*changes things (refused when `readOnly` is on)*

Saves the pose keys of a target from 'from' to 'to' (its first and last keys when left out) as a named animation of the library, every layer kept, starting at tick 0. Saving under a name already used replaces that animation.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `target` | string | required | Actor id or exact name, or the UUID of a recorded entity. |
| `name` | string | required | Name of the animation. |
| `from` | integer | 0 to 100000000 | First tick. |
| `to` | integer | 0 to 100000000 | Last tick. |

### `apply_animation` (Apply an animation)

*changes things (refused when `readOnly` is on)*

Pastes an animation of the library on a target from 'tick' (the play head when left out): parts are matched by name (a player's arms are a quadruped's front legs), parts the target lacks are skipped, keys already at the pasted ticks are replaced.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `target` | string | required | Actor id or exact name, or the UUID of a recorded entity. |
| `name` | string | required | Name of the animation (list_animations). |
| `tick` | integer | 0 to 100000000 | Where it starts; the play head when left out. |

### `save_emote` (Save pose keys as an emote)

*changes things (refused when `readOnly` is on)*

Saves the pose keys of a target (from 'from' to 'to', its first and last keys when left out; every layer, curve and handle kept) as an emote of the justreplay/emotes folder: it shows at once in list_emotes and plays with a CUSTOM_EMOTE action (param = the returned id) on any humanoid actor, in every replay. 'play' says what happens at the end: ONCE (back to the body's animation), LOOP or HOLD (keeps the last pose). An existing emote is never replaced unless 'overwrite' is true; Bedrock and Emotecraft files never are.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `target` | string | required | Actor id or exact name, or the UUID of a recorded entity. |
| `name` | string | required | Name of the emote. |
| `play` | one of `ONCE`, `LOOP`, `HOLD` | default `"ONCE"` | End behaviour, ONCE by default. |
| `length` | integer | 1 to 100000000 | Length in ticks; the span of the keys when left out. |
| `loopStart` | integer | 0 to 100000000 | LOOP: tick it starts again from (0 by default). |
| `from` | integer | 0 to 100000000 | First tick. |
| `to` | integer | 0 to 100000000 | Last tick. |
| `overwrite` | boolean |  | Replace an emote of the same name. |

### `edit_emote` (Open an emote in pose mode)

*changes things (refused when `readOnly` is on)*

Pastes a pose-mode emote (save_emote) on a target from 'tick' (the play head when left out) as pose keys, layers and curves as saved, so it can be changed with set_pose_key and saved again with save_emote (overwrite=true).

| Argument | Type | Limits | Description |
|---|---|---|---|
| `target` | string | required | Actor id or exact name, or the UUID of a recorded entity. |
| `name` | string | required | Name or id of the emote. |
| `tick` | integer | 0 to 100000000 | Where it starts; the play head when left out. |

### `rename_emote` (Rename an emote)

*changes things (refused when `readOnly` is on)*

Renames a pose-mode emote (its file and its name). Refused when the new name is taken. Actions that played it by its old id keep that id: point them to the new one with edit_actor_action.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `name` | string | required | Current name or id. |
| `to` | string | required | New name. |

### `delete_emote` (Delete an emote)

*deletes files (needs `allowDestructive`)*

Deletes a pose-mode emote file for good (Bedrock and Emotecraft files are never deleted).

| Argument | Type | Limits | Description |
|---|---|---|---|
| `name` | string | required | Name or id of the emote. |

### `save_pose` (Save a pose)

*changes things (refused when `readOnly` is on)*

Saves the pose a target shows in the current frame (every part: rotations, and the offsets of the pose keys) as a named pose of the library. The target must be in view.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `target` | string | required | Actor id or exact name, or the UUID of a recorded entity. |
| `name` | string | required | Name of the pose. |

### `apply_pose` (Apply a pose)

*changes things (refused when `readOnly` is on)*

Keys a pose of the library on a target at 'tick' (the play head when left out), in the base layer, parts matched by name.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `target` | string | required | Actor id or exact name, or the UUID of a recorded entity. |
| `name` | string | required | Name of the pose (list_animations). |
| `tick` | integer | 0 to 100000000 | Tick of the keys; the play head when left out. |

## Batch

### `batch` (Run several tools)

*changes things (refused when `readOnly` is on)*

Runs up to 50 tool calls in one request, in the order given, and returns one result per call (ok, the tool's JSON or its error). Each call gets the checks it would get on its own: a read only server refuses the calls that change something, deleting files needs the player's permission, arguments are checked the same way. stopOnError stops at the first failed call (the rest are reported as skipped). A batch cannot contain another batch. Pictures of render_frame calls come back in order before the JSON, up to 8 MB in all.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `calls` | array of object | required, 1 to 50 items | The calls, in order: {"tool": name, "arguments": {...}}. |
| `calls[].tool` | string | required | Name of the tool, as tools/list gives it. |
| `calls[].arguments` | object |  | Its arguments, as for a call of its own. |
| `stopOnError` | boolean | default `false` | Stop at the first call that fails. |

## Storyboard and scripted scenes

### `get_shots` (List the storyboard)

*reads only*

The shots of the open project in film order: range, takes (camera of each), selected take, transition into the next shot, problems, and the length of the film in seconds.

No arguments.

### `edit_shots` (Edit the storyboard)

*changes things (refused when `readOnly` is on)*

action=add (from, to, camera: id or name of a project camera, or 'cuts' for the cut track; name, replay, transition, transitionSeconds, index), update (shot plus name, from, to, transition, transitionSeconds, preset: a transition preset cut|fade|dissolve|flash|wipe_left|wipe_right|slide|zoom|iris, note), remove (shot), add_take (shot, camera, name), select_take (shot, take: id, name or number), remove_take (shot, take), reorder (order: shot ids or names, first to last). Shots play in list order, whatever their place in the replay.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `add`, `update`, `remove`, `add_take`, `select_take`, `remove_take`, `reorder` | required | What to do. |
| `shot` | string |  | Shot id or name. |
| `name` | string |  | Shot or take name. |
| `from` | integer | 0 to 100000000 | First tick. |
| `to` | integer | 1 to 100000000 | Last tick. |
| `camera` | string |  | Camera id or name, or 'cuts'. |
| `replay` | string |  | Replay id of another saved replay (the open one when left out). |
| `transition` | one of `none`, `fade`, `fadeblack`, `fadewhite`, `wipeleft`, `wiperight`, `slideleft`, `slideright`, `circleopen`, `dissolve`, `zoomin` |  | Transition into the next shot. |
| `transitionSeconds` | number | 0.05 to 10 | Transition length in seconds. |
| `preset` | one of `cut`, `fade`, `dissolve`, `flash`, `wipe_left`, `wipe_right`, `slide`, `zoom`, `iris` |  | Transition preset. |
| `take` | string |  | Take id, name or number (1 = first). |
| `note` | string |  | Free note. |
| `index` | integer | 0 to 32 | Place in the list (0 = first). |
| `order` | array of string | 0 to 32 items | Shot ids or names in film order. |

### `create_shots` (Build a scripted scene)

*changes things (refused when `readOnly` is on)*

Creates in one undoable step everything a short script needs. shots: [{name, from, to, transition (none, fade, fadeblack, fadewhite, wipeleft, wiperight, slideleft, slideright, circleopen, dissolve, zoomin), transitionSeconds, camera, takes: [camera...]}] where a camera is {preset: orbit|crane|travelling|dolly_zoom|establishing, subject: [x,y,z], start: [x,y,z] (camera feet, default 6 blocks south of the subject), degrees, radius, height, distance, fov} or {keyframes: [{tick,x,y,z,yaw,pitch,fov}]} (y is the eye) or {static: {x,y,z,yaw,pitch,fov}}; every camera gets its own project camera. actors: [{name (player skin), skin (file), keyframes: [{tick,x,y,z,yaw}], actions: [{tick,type,duration,param}], crowd: {count, shape GRID|CIRCLE|LINE|RANDOM, spacing, seed, skins: [names or files]}}]. scene: [{preset: explosion|falling_blocks|shockwave|smoke, x,y,z, tick}] or [{type: PARTICLES|PARTICLE_TEXT|LIGHT|SPOT_LIGHT|ORBIT|SHOCKWAVE|COLLAPSE (lights included), x,y,z, start, end, particle, values: {param: number}}]. titles: [{template (title|lower_third|chapter or a saved one), text, subtitle, tick}]. sounds: [{file (audio folder), tick, volume}]. replace=true clears the storyboard first. Then render_preview.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `shots` | array of object | 1 to 32 items | Shots in film order. |
| `actors` | array of object | 1 to 64 items | Actors to add. |
| `scene` | array of object | 1 to 64 items | Scene effects, presets and lights. |
| `titles` | array of object | 1 to 64 items | Title cards. |
| `sounds` | array of object | 1 to 64 items | Sound clips. |
| `replace` | boolean | default `false` | Clear the storyboard first. |

### `export_film` (Export the film)

*changes things (refused when `readOnly` is on)*

Exports every shot on its selected take, in storyboard order, joined with their transitions into one MP4 (a sequence export: follow it with get_sequence, stop it with cancel_sequence).

| Argument | Type | Limits | Description |
|---|---|---|---|
| `name` | string |  | File name (default: film). |
| `resolution` | one of `WINDOW`, `HD_720`, `FULL_HD_1080`, `QHD_1440`, `UHD_2160` |  | Size (the export settings when left out). |
| `fps` | integer | 10 to 240 | Frames per second. |
| `crf` | integer | 0 to 51 | Quality, 0 best to 51 worst. |

### `render_preview` (Render a quick preview of the film)

*changes things (refused when `readOnly` is on)*

Same film as export_film at a small size and frame rate (426x240 by default, 20 fps, low quality) so it renders fast; review it, change the shots, render again.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `name` | string |  | File name (default: preview). |
| `width` | integer | 64 to 1280 | Width in pixels, even. |
| `height` | integer | 36 to 720 | Height in pixels, even. |
| `fps` | integer | 10 to 30 | Frames per second. |

## Photo mode

### `get_photo` (Photo scene)

*reads only*

The photo scene of the open replay: subjects, camera (eye position, yaw, pitch, roll, focal length and the field of view it gives), format and picture size, background, light rig, effects, output, the subjects that can be chosen (actors and recorded entities nearby), the saved presets and how the last render went.

No arguments.

### `photo_setup` (Set up the photo)

*changes things (refused when `readOnly` is on)*

Changes the photo scene; fields left out keep their value. subjects replaces the list (actor:<id> or a UUID, as get_photo lists them); onlySubjects hides every other entity. Camera: position (eye) with yaw, pitch, roll and focal (mm), or frame=true to frame the subjects from the current angles; orbitYaw/orbitPitch turn around them, dolly moves closer (below 1) or away. Format LANDSCAPE|PORTRAIT|SQUARE|FOUR_FIVE|THUMBNAIL|UHD|CUSTOM (CUSTOM uses width and height), scale multiplies it. background TRANSPARENT keeps real alpha; SOLID and GRADIENT use color and color2; hideSet hides the blocks behind them; WORLD is a normal frame. Shows the scene in the game at once.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `subjects` | array of string | 0 to 32 items | Subjects of the picture. |
| `onlySubjects` | boolean |  | Hide every entity that is not a subject. |
| `position` | array of number | 3 to 3 items | Eye position of the camera. |
| `yaw` | number | -360 to 360 | Camera yaw in degrees (0 looks south). |
| `pitch` | number | -90 to 90 | Camera pitch in degrees (90 looks down). |
| `roll` | number | -180 to 180 | Camera roll in degrees. |
| `focal` | number | 8 to 600 | Focal length in mm (35 mm equivalent). |
| `frame` | boolean |  | Frame the subjects from the camera angles. |
| `orbitYaw` | number | -360 to 360 | Turn around the subjects, degrees. |
| `orbitPitch` | number | -180 to 180 | Raise or lower around the subjects, degrees. |
| `dolly` | number | 0.05 to 20 | Distance factor to the subjects. |
| `format` | one of `LANDSCAPE`, `PORTRAIT`, `SQUARE`, `FOUR_FIVE`, `THUMBNAIL`, `UHD`, `CUSTOM` |  | Picture format. |
| `width` | integer | 16 to 16384 | Width of a CUSTOM format. |
| `height` | integer | 16 to 16384 | Height of a CUSTOM format. |
| `scale` | number | 0.25 to 4 | Multiplies the format size. |
| `grid` | one of `NONE`, `THIRDS`, `CENTER`, `GOLDEN`, `THIRDS_CENTER` |  | Composition guide of the preview. |
| `background` | one of `TRANSPARENT`, `SOLID`, `GRADIENT`, `WORLD` |  | Background. |
| `color` | string |  | Solid colour or gradient start, #RRGGBB. |
| `color2` | string |  | Gradient end, #RRGGBB. |
| `gradientAngle` | number | -360 to 360 | Gradient direction, degrees (90 = top to bottom). |
| `hideSet` | boolean |  | Hide the blocks behind a transparent, solid or gradient background. |
| `lights` | one of `NONE`, `KEY`, `KEY_FILL`, `RIM`, `THREE_POINT` |  | Studio light rig. |
| `lightIntensity` | number | 0 to 4 | Strength of the rig. |
| `ambient` | number | 0 to 1 | Studio ambient light, 0 to 1: lifts the subjects' light whatever the time and the world light. |
| `lightModel` | one of `OLD`, `NEW` |  | Colour model of the studio light: NEW keeps the texture and its contrast, OLD is the look of photos made before 1.4.0. |
| `exposure` | number | -3 to 3 | Exposure of the picture in stops, -3 to 3. |
| `protectHighlights` | boolean |  | New light model: bright parts roll off below white instead of clipping. |
| `showClipping` | boolean |  | Stripes over clipped highlights in the preview (never in the picture). |
| `groundShadow` | boolean |  | Soft shadow under the subjects. |
| `shadowOpacity` | number | 0 to 1 | Darkness of the ground shadow. |
| `grade` | one of `NONE`, `CINEMATIC`, `VINTAGE`, `NOIR`, `WARM`, `COLD`, `TEAL_ORANGE`, `BLEACH_BYPASS`, `NIGHT_BLUE`, `DREAMY`, `HIGH_KEY` |  | Grading preset. |
| `depthOfField` | boolean |  | Blur what is away from the focus. |
| `focus` | number | 0 to 256 | Focus distance in blocks, 0 = on the subjects. |
| `blur` | number | 0 to 24 | Blur strength of the depth of field. |
| `output` | one of `PNG`, `SEQUENCE`, `WEBM`, `GIF` |  | What photo_render writes. |
| `tick` | integer | -1 to 100000000 | Replay tick of the picture (first tick of an animation), -1 = play head. |
| `seconds` | number | 0.10000000149011612 to 30 | Length of an animation. |
| `fps` | integer | 5 to 60 | Frames per second of an animation. |
| `boomerang` | boolean |  | Play the animation forward then back. |
| `gifWidth` | integer | 0 to 16384 | Width of a GIF, 0 = picture size. |

### `photo_render` (Render the photo)

*changes things (refused when `readOnly` is on)*

Renders the photo scene into the export folder's photo folder: a PNG, a folder of PNG frames, a WebM with alpha (VP9 yuva420p) or a looping GIF, as output says (or the output given here). Returns at once; get_photo tells when the file is written.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `name` | string |  | File name, without extension. |
| `output` | one of `PNG`, `SEQUENCE`, `WEBM`, `GIF` |  | Output for this render only. |

### `live_photo` (Live photo mode)

*changes things (refused when `readOnly` is on)*

Opens (open=true) or closes (open=false) the photo mode on the running game, with the player as the subject; then get_photo, photo_setup and photo_render work on it. Allowed only when the player switched on AI driving (drive.allowDriving), as for the drive tools. On a multiplayer world the camera stays near the player, never sees through blocks and the picture keeps its limits.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `open` | boolean | default `true` | True to open, false to close. |

### `list_photo_presets` (Photo presets)

*reads only*

Names of the saved photo presets.

No arguments.

### `save_photo_preset` (Save a photo preset)

*changes things (refused when `readOnly` is on)*

Saves the photo scene under a name, with the camera relative to the subjects. An existing preset of that name is only replaced with replace=true.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `name` | string | required | Preset name. |
| `replace` | boolean | default `false` | Replace a preset of that name. |

### `apply_photo_preset` (Apply a photo preset)

*changes things (refused when `readOnly` is on)*

Takes the look of a saved preset (format, background, light, effects, output) and, with framing=true, its camera placed the same way around the current subjects. Shows it at once.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `name` | string | required | Preset name. |
| `framing` | boolean | default `true` | Take the camera of the preset too. |

### `photo_lights` (Photo lights placed by hand)

*changes things (refused when `readOnly` is on)*

Lights of the photo that stay where you put them. list; editable turns the studio rig into such lights at the places it gives them now (or places one key light without a rig); add places one at 'position' looking at 'aimPoint' (the subjects by default); update changes one (light = id or name): position, aimPoint (it then always looks at that point), aim (FREE, POINT, TARGET), aimTarget, aimPart, name, color, intensity, cone (half angle), softness, range, shadow, enabled; remove deletes one; reset drops them all so the rig places itself again; copy_to_scene copies them into the film's scene effects from the play head (one undo step of the project). They never change the film otherwise, and are saved in photo presets.

| Argument | Type | Limits | Description |
|---|---|---|---|
| `action` | one of `list`, `editable`, `add`, `update`, `remove`, `reset`, `copy_to_scene` | required | What to do. |
| `light` | string |  | update, remove: id or exact name of the light. |
| `position` | array of number | 3 to 3 items | add, update: where the light is [x, y, z]. |
| `aimPoint` | array of number | 3 to 3 items | add, update: the point it looks at [x, y, z]. |
| `aim` | one of `FREE`, `POINT`, `TARGET` |  | add, update: what it points at. FREE keeps its direction; POINT looks at aimPoint (or where it shines now); TARGET follows aimTarget at aimPart. |
| `aimTarget` | string |  | add, update: with aim TARGET, recorder, actor:<id> or an entity UUID (list_entities). |
| `aimPart` | one of `HEAD`, `CHEST`, `CENTER`, `FEET` |  | add, update: with aim TARGET, the body part it looks at. |
| `name` | string |  | add, update: its name. |
| `color` | string |  | add, update: colour, #RRGGBB. |
| `intensity` | number | 0 to 20 | add, update: strength. |
| `cone` | number | 1 to 180 | add, update: half angle of the cone in degrees (180 = point light). |
| `softness` | number | 0 to 1 | add, update: soft edge of the cone, 0 to 1. |
| `range` | number | 1 to 64 | add, update: reach in blocks. |
| `shadow` | number | 0 to 1 | add, update: short screen space shadow, 0 to 1. |
| `enabled` | boolean |  | add, update: false hides it. |

## Screens and render limits

### `get_screen` (Screens and render limits)

*reads only*

The player's screens as the game's window library sees them: size in real pixels (after the system's display scaling is undone), refresh rate, aspect ratio and orientation, and which one shows the game; the game window's size in real pixels, full screen or minimised; free disk space, Java memory, video memory when the driver tells it, and the largest picture side the graphics card renders. Anything the system does not tell is null with the reason. Changes nothing.

No arguments.

## Resources

- `justreplay://state`: Same as the get_state tool.
- `justreplay://replays`: The 500 newest saved replays, as list_replays gives them.
- `justreplay://project`: Summary of the project of the replay open in the game.
- `justreplay://markers`: The markers of the replay open in the game.
- `justreplay://markers/{id}`: One marker of the replay open in the game, by id.

## Server instructions

What the server tells every client when it connects:

> Just Replay records Minecraft sessions as replays and edits them into videos (cameras, actors, audio, effects, overlays, markers), inside the player's game. Start with get_state to see what the mod is doing and whether a replay is open; list_replays gives the saved replays and their ids; get_project shows the edit of a replay; list_markers and get_marker give its markers with their notes, which often say what the player wants. Times are ticks (20 per second), also given as text such as 1:02.5. To see the replay: render_frame draws the frame of a tick as a picture (from the project's camera, the current view or a camera you place), list_entities and get_entity tell what is in the world at a tick, get_entity_track follows one entity over time, get_world, get_block and list_players describe the world, and project_to_screen tells where points, markers or entities fall on a frame of the same camera and size. Positions are in blocks, angles in degrees (yaw 0 looks south, +Z). To drive it: open_replay and close_replay, set_playback, seek and set_camera play the replay; the edit_* and set_* tools change its edit (cameras, keyframes, cuts, speed, actors and their actions, audio, effects, overlays, world, entities, markers) exactly as the editor does: each change is saved at once and undo takes it back. start_recording, stop_recording and save_instant_replay record; start_export, get_export and cancel_export make videos, which never overwrite a file. Positions of cameras are the eye, as in render_frame. Deleting files is refused unless the player allows it in the settings. For many answers in one call: ground_height gives the ground over an area, check_camera_path finds where a camera path goes through blocks, plants, leaves or liquid, and render_frames draws several frames in one pass through the replay. detect_beats finds the tempo of an audio clip and keeps its beats on the timeline; edit_cut and edit_camera_keyframe then take snap=beat or snap=bar. start_sequence_export chains several replays into one video with transitions and one music track; get_sequence follows it. To save round trips, batch runs up to 50 tool calls in one request, in order, with a result per call. When the player switched on 'AI driving' (drive.allowDriving, off by default), the drive_* tools play the player's character in the live game, singleplayer or a server, with the keys and mouse a person uses: drive_move, drive_look, drive_jump, drive_action (use, attack), drive_select (hotbar), drive_inventory, drive_follow_path, or drive_sequence for several steps. Each returns a drive id at once (or waits with wait=true); drive_status tells how it goes, drive_stop stops it. Normal speed and reach only, and any key or mouse move of the player stops it. Start a recording first (start_recording) to film the scene. To pose and animate: list_parts names the model parts of an actor or a recorded entity; set_pose_key keys their rotations (rx, ry, rz in degrees) and offsets (tx, ty, tz in model pixels) at a tick, curves between keys; edit_pose_keys deletes or moves keys, set_pose_layer manages layers; solve_ik points a limb at a world point; save_animation, apply_animation, save_pose and apply_pose use the library. Storyboard: get_shots lists the shots (a replay range seen through a take, a camera of the project) in film order; edit_shots adds, updates, reorders shots and their takes; create_shots builds a whole written scene in one undoable call (shots with camera presets or keyframes, actors with actions or crowds, scene effects and presets, lights, title cards, sounds); render_preview exports a small fast film of the shots to review, export_film the real one; follow either with get_sequence. Photo mode: get_photo shows the photo scene and the subjects to choose from; photo_setup sets subjects, camera (or frame=true to frame them), format, background (transparent, solid, gradient, world), studio light, effects and output; photo_render writes the picture or animation, follow it with get_photo; save_photo_preset and apply_photo_preset keep and reuse a look. live_photo opens the photo mode on the running game (no replay), only when the player allowed AI driving; its limits hold for every tool. get_screen gives the player's screens in real pixels, the one that shows the game, the game window and the free disk, memory and video memory: read it before choosing an export size.
