---
name: just-replay
description: Drive Just Replay, the Minecraft replay mod, through its built-in MCP server to make videos and pictures from a recorded replay - open a replay, plan shots and cameras, place, pose and animate actors, add lights, text, effects, music and subtitles, make transparent photos, play the character to shoot a new scene, export in the right format for where it will be seen (YouTube, TikTok, Discord, the person's own screen) and check the result. Also helps set the mod up - connect the assistant (Claude Code, Claude Desktop, Codex, any MCP client), FFmpeg, which settings to use, and common problems (no MCP badge, black video, slow export, missing chunks). Use it whenever someone asks for a Minecraft cinematic, a replay edit, a trailer, a thumbnail or a still made with Just Replay, says "help me configure Just Replay" or asks about its settings, mentions the justreplay MCP server or its tools, or has a problem with Just Replay.
---

# Just Replay through MCP

Just Replay records Minecraft and replays it in an editor (cameras, actors, effects, audio, export). The game can run
a local MCP server, so you can see the replay (frames as pictures, entities, blocks) and drive the editor with tools.
Every change goes through the same code as the editor: it is saved at once and undoable (`undo`, Ctrl+Z).

Files of this skill:

- `references/connect.md`: switching the server on, the token, client configuration (Claude Code, Claude Desktop,
  Codex, others), the scene job that keeps a replay open, troubleshooting. Read it when the tools are not there yet.
- `references/tools.md`: every tool with its arguments, generated from the mod's code. It is long: search it for
  ``### `tool_name` `` instead of reading it whole. Trust it over this page when they differ.
- `references/recipes.md`: worked scenes (orbit with a title, dialogue two-shot, trailer to music, transparent
  thumbnail, scripted scene, filming a new scene with the player) and the video format for each place it is seen.
- `references/setup.md`: first use, the questions to ask, settings profiles, where to change them, common problems
  and the safety rules. `references/settings.md`: every setting, generated from the mod's code.

## First use and settings

When the person wants help to set the mod up, asks which settings to use or has a problem, follow
`references/setup.md`: see what is there (`get_state`, `get_screen`), connect, check FFmpeg, ask at most four
questions, propose settings with a reason each, apply only after a yes, then a short test. Someone who only asks
for a film skips the questions. Never ask for the token, and never switch on deleting files or driving the player
without a clear yes.

## First: is the server there?

If no `just-replay` tool (`get_state`, `render_frame`...) is available, the server is not connected: follow
`references/connect.md`, or tell the person what to switch on. Never guess a token and never print one back.

Then always start with `get_state`: it says whether a replay is open, the play head, the length, whether an export
runs, the screen shown and the game version.

## Units and conventions (get these right, most mistakes come from here)

- Time is in **ticks, 20 per second**. 5 seconds = 100 ticks. Most tools also accept or answer text like `1:02.5`.
- Yaw 0 looks south (+Z), 90 west (-X), 180 north, -90 east. Positive pitch looks **down**. `fov` is vertical, in
  degrees.
- Cameras are placed by their **eye**; actors by their **feet**. `get_project` stores camera keyframes by the feet,
  1.62 blocks lower: do not copy those numbers into `set_camera` without adding 1.62.
- Entities are named by `ref`: `recorder` (the player who recorded), `actor:<id>` (an editor actor) or a UUID.
  Prefer `ref` over the numeric id, which changes when the editor rebuilds an actor.
- A call with a wrong argument changes nothing and says what to fix: read the message, correct, call again.
  An argument that does not apply to the `action` is refused too.

## The usual workflow

1. **Find and open the replay.** `list_replays` (with `query`), then `open_replay {"replay": "<id>"}`. If the
   answer says other mods were used, ask the person or pass `force: true` when they agreed. If a replay is already
   open and it is the right one, keep it.
2. **Look before you edit.** `get_project` (summary) shows the existing edit. `list_markers` gives the person's own
   notes ("best moment", "wide shot here"): they often say what is wanted. `list_entities` / `get_entity` /
   `get_entity_track {"id": "recorder"}` tell where the subject is and how it moves over the shot; `ground_height`
   gives the terrain for placing actors and low cameras.
3. **Plan the shot on paper first**: range (`from`, `to` in ticks), subject, camera move, what text or sound goes
   where. Keep the person's existing edit unless asked: add a new camera instead of rewriting theirs.
4. **Build the camera.**
   - Ready-made moves: `camera_preset` (`ORBIT`, `CRANE`, `TRAVELLING`, `DOLLY_ZOOM`, `ESTABLISHING`) with
     `subject` (a point `[x, y, z]`, not an entity: take the subject's position from `get_entity` and add about
     1.5 for a player's eyes), `tick`, `duration` (ticks, 100 by default), `degrees`, `radius`, `height`. It builds
     the move from the current view, adds a new PATH camera and selects it: the quickest route to a good orbit.
     The subject point stays fixed: when the subject walks during the shot (check `get_entity_track` over the
     range first), pick a stiller range or use a FOLLOW camera instead: `edit_camera {"action": "add", "type":
     "FOLLOW", "target": "<entity id>", "followMode": "ORBIT", "orbitSpeed": 72, "distance": 5, "height": 0.5}`
     turns 360 degrees in 5 s around the subject wherever it goes.
   - By hand: `set_camera` to place the view (`lookAtEntity`, `lookAt`), then `edit_camera_keyframe {"action":
     "add", "tick": T}` takes the current view as a keyframe; or give `x, y, z, yaw, pitch` in the call.
   - Several cameras: `edit_cut` places cuts and transitions; or write a whole storyboard (step 7).
   - Aim a camera at something: `studio_edit {"action": "create", "type": "camera_target", "camera": "<camera>",
     "x": .., "y": .., "z": .., "tick": T}` gives it a target cube it keeps looking at; `{"action": "attach", "id":
     "<target id>", "entity": "actor:<id>"}` makes the target follow a mob or an actor (`detach` leaves it where it
     is). `camera_view {"action": "enter", "camera": "<camera>"}` shows the person what that camera sees, `leave`
     gives their view back; `lock` makes their view move the camera, so only use it when asked.
   - Then `check_camera_path {"camera": "project"}`: a path that goes through blocks shows dirt on screen.
     Fix the stretches it reports (raise or move the keyframes) and check again.
5. **Check the framing with pictures**, not with numbers: `render_frames {"ticks": [start, middle, end]}` draws
   several frames in one pass (much cheaper than several `render_frame`). Look at them. Is the subject in frame,
   not too small, not hidden? Adjust and look again. Never export a shot that a check frame shows wrong: fix it
   first, a draft that misses its subject wastes the whole render. `project_to_screen` tells where a point or entity lands on
   the picture when you need to aim precisely. A frame takes a few seconds on a good graphics card but can take a
   minute or more on a weak one: if the call times out on your side, the game was still drawing, not broken. Do not
   skip the check: ask again with one tick and a small `width` (320), and tell the person to raise the client's
   tool timeout (`references/connect.md`).
6. **Dress the scene** (only what was asked):
   - Titles and captions: `edit_overlay` with `anchor: "SCREEN"` (`screenX`, `screenY` 0 to 1, `screenSize`,
     `inAnim`/`outAnim`, `start`/`end` ticks), or `titles` of `create_shots` (`title`, `lower_third`, `chapter`).
   - Actors: `edit_actor` (`type` `player`, a mob id, or `model`; `skin`, equipment slots, `visible` keys with an
     `effect`), `edit_actor_keyframe` for where it stands over time, `edit_actor_action` for swings, sitting,
     waving, walking to a spot, emotes (`list_emotes`). Pose limbs with `set_pose_key`, aim a hand at a point
     with `solve_ik`, reuse poses and animations (`list_animations`, `apply_pose`, `apply_animation`). Turn pose
     keys into an emote any actor plays with `save_emote` (then `CUSTOM_EMOTE` with its id); `edit_emote`,
     `rename_emote`, `delete_emote` manage them, and a name already taken is never replaced without `overwrite`.
     The skeleton of a part (`set_part_rig`: pivot, `EULER` or `QUAT` rotation, `inherit`, locked channels) changes
     how it turns; `list_parts` first, and `mirror_pose` copies or swaps left and right.
   - Recorded entities: `edit_entity` hides, moves, scales, mutes or reskins them (`hidden` hides the recorder for
     good; `set_editor_view {"hideRecorder": true}` only for this session).
   - Light: `edit_light` (spot or point light, `aim_at`, `values.intensity`, `cone`; `aim: "TARGET"` with
     `aimTarget` and `aimPart: "HEAD"` keeps it on an actor's head as it moves, `aim: "POINT"` with `aimPoint` on a
     spot), at most 16 drawn at once, mood with `set_world_mood`
     (sky and fog colour) and `set_world` (time, weather).
   - Effects: `edit_scene_fx` (`PARTICLES`, `PARTICLE_TEXT` writes words in particles, `SHOCKWAVE`, `COLLAPSE`...),
     `edit_effect` for grading and post effects, `set_effects` for fades in and out of the export.
   - Sound: `edit_audio_clip` places a file of the audio folder (`list_files {"kind": "audio"}`) or a game sound
     (`file: "sound:minecraft:..."`); `detect_beats` then `snap: "beat"` on cuts and keyframes syncs to music;
     `edit_subtitle` adds subtitles; `set_audio_mix` sets the recorded sound under the music.
   - Move anything that has a place: `studio_objects` lists every object of the edit (effects, overlays, cameras
     and their points, actors, entities, markers...) with its id and transform; `studio_edit {"action":
     "set_transform", "id": .., "x": ..}` moves, turns or scales it with the editor's transform tool rules. On
     something animated, `key_mode` picks `at_tick` (key at the tick, the default), `current_key` (just the key in
     effect) or `shift_all` (the whole animation); no key is ever removed. `lock` protects an object the person
     placed by hand.
   - Timing: `timeline_tracks` reads the timeline row by row (blocks and their keys); `timeline_edit` moves blocks
     together (`move` with `ids` and `delta`), sets their range and fades, splits them, and moves, stretches or
     aligns keys. One call is one undo step.
7. **Scripted scenes in one call**: `create_shots` writes shots (with camera presets, keyframes or a static
   camera), actors, scene effects, titles and sounds as one undoable step. One mistake refuses the whole call,
   nothing half done. `render_preview` renders the film small to review it, `export_film` the real one.
8. **Export**: `start_export {"from": A, "to": B, "name": "...", "resolution": "FULL_HD_1080", "fps": 30}`
   (without `from`/`to` it exports the cut track or the selected camera's keyframes). Pick the size and fps from
   where the video will be seen, then the screen (`get_screen`): table in `references/recipes.md`, section 10. Poll `get_export` until
   `state` is `written` (or `failed`/`cancelled`); the answer gives the file. Films and sequences
   (`export_film`, `start_sequence_export`): `get_sequence`, same states. A first percent of 0 for a while is normal
   (chunks load before the first frame). An export renders every frame for real: count roughly the shot length times
   ten on an average PC, much more on a weak one; use `HD_720` for drafts. Stay with it until it ends and report
   the real file and length; if your client cannot wait that long, say the export is still running, give the
   expected file and tell the person how to check it (`get_export` / `get_sequence`, or the export folder).
   An export that a crash stopped is listed by `list_exports` under `interrupted`: `resume_export` goes on from
   its last resume point.
9. **Check the result** and tell the person the file name and what you did. Videos land in the `justreplay/exports/`
   folder of the game directory (`.minecraft` for a normal install, another folder for a modpack launcher or a
   development run): `get_sequence` gives the full path, `list_exports` the name, size and date. Do not guess the
   path. If they dislike it, `undo {"steps": n}` takes the edit back.

## Good practice

- **Batch**: many small calls cost round trips. `batch` runs up to 50 calls in order in one request (each checked
  as if alone; `stopOnError` to stop at the first failure). Use it for sets of keyframes, overlays or actor
  changes. Never write hundreds of single calls where one `batch`, one `create_shots` or one preset does it.
- **Pictures**: `render_frames` for several ticks at once (up to 16), 640 px wide is enough to judge framing.
  `warmup` (default 10 frames, then it waits for chunks in view) matters after a big camera jump: a frame with
  missing terrain or `warmup.ready: false` needs a bigger `warmup`, not a new camera.
- **Chunks and distant terrain**: exports wait for chunks after cuts and jumps by themselves (`settleOnCuts`, on by
  default) and for Distant Horizons LODs of each shot. A first frame with holes in a preview is usually loading,
  not a broken scene.
- **Read before writing**: `get_project` with `sections` for just the part you change; ids from answers, not
  guessed. Edit tools find things by id, or by exact name when only one thing has it.
- **Keep the person in control**: change their cameras, markers and actors only when asked; add your own, named
  clearly. Leave a marker (`edit_marker`) with a note of what you made when it helps them find it.
- **Long jobs**: exports take a while (real rendering). The progress tools answer at once and have no wait
  argument: poll every 10 to 30 seconds when your client can pause between calls (Claude Code accepts a short
  `sleep 20` but refuses longer standalone sleeps); otherwise just call again, a few dozen polls are fine for a
  short film. `get_export` answers `remaining` once frames are drawn: use it to space the polls. A frame can take up to 60 seconds while
  chunks load, `render_frames` up to four minutes.
- **Subject points**: a `subject` or `lookAt` point aims the camera at that exact point. Positions from
  `get_entity` and `list_players` are the feet: add about 1.5 for a player's face, in `camera_preset` and in the
  camera presets of `create_shots` alike.
- **Photo mode** (`get_photo`, `photo_setup`, `photo_render`, from 1.4.0): `photo_setup` chooses subjects
  (`actor:<id>` or a UUID, never `recorder`), camera (or `frame: true`), format (`LANDSCAPE`, `PORTRAIT`, `SQUARE`,
  `FOUR_FIVE`, `THUMBNAIL`...), background (`TRANSPARENT`, `SOLID`, `GRADIENT`, `WORLD`), light rig (`lights`), grading,
  depth of field and output (`PNG`, `SEQUENCE`, `WEBM` with alpha, `GIF`); `photo_render` writes the picture or
  short animation into the photo folder of the exports, `get_photo` tells when it is written. `save_photo_preset`
  and `apply_photo_preset` keep a look. `photo_lights` places lights by hand: `editable` turns the rig into lights
  that stay where they are, `add` with `position` and `aimPoint`, `update`, `remove`, and `copy_to_scene` puts them
  into the film as projected lights (they are saved in the preset). Without photo tools, a transparent still is a one
  frame `start_export` with `format: "png"` and `transparent: true`.

## Limits and safeguards

- **Read only** (`mcp.readOnly`): every change is refused, reads keep working. Say so instead of retrying.
- **Deleting files** (`delete_replay`, `delete_export`, `discard_export`) needs **Allow deleting files**
  (`mcp.allowDestructive`, off by default). Never ask for it unless the person wants files gone.
- **Playing the player's character** (`drive_*` tools): off until the person switches on *Let AI assistants drive my
  player* (`drive.allowDriving`). It presses the same keys a person does, at normal speed: no flying, no teleport.
  It never runs while a replay is open. On a multiplayer server, that server's rules on bots and automation apply:
  warn the person and do not drive there unless they confirm the server allows it. They take control back with any
  key, the mouse, Esc or Backspace.
- **Live photo** (`live_photo`): opens the photo mode on the running game with the player as subject. It needs the
  same *Let AI assistants drive my player* switch as the drive tools. On a multiplayer world its camera stays within
  4 blocks of the player and only what the player saw is drawn, on every server: no wider shot is possible there.
- Opening a replay is refused while the person is in a world of their own, recording or exporting: ask them.
- `close_replay` goes back to the title screen; do not close a replay the person is working in unless asked.
- The server only listens on 127.0.0.1 and needs the token. It cannot be reached from another computer.
