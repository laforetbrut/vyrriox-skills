# Scene recipes

Each step is one tool call, arguments as JSON. Numbers are examples: take positions from the replay
(`get_entity`, `get_entity_track`, `ground_height`) and ticks from its length (`get_state`). Check every argument
name against `tools.md` when in doubt. Times are ticks (20 a second).

## 1. Orbit around a character with a title, exported 5 seconds

Goal: the camera turns around the player for 5 s (100 ticks) while a title shows, one MP4.

1. `get_state {}`: a replay is open? Else `list_replays {}` and `open_replay {"replay": "<id>"}`.
2. Pick the start tick `T` (a marker: `list_markers {}`; else a moment where the player stands still enough:
   `get_entity_track {"id": "recorder", "from": T, "to": T+100}` shows how far it moves). If it moves more than a
   block or two, the fixed orbit of step 4 loses it: use a FOLLOW camera with `followMode: "ORBIT"` instead
   (SKILL.md, step 4) and skip to step 5.
3. `get_entity {"id": "recorder", "tick": T}` gives the feet, say `{"x": 10.5, "y": 64, "z": -3.2}`.
4. `seek {"tick": T}`, then `camera_preset {"preset": "ORBIT", "subject": [10.5, 65.5, -3.2], "tick": T,
   "duration": 100, "degrees": 180, "radius": 6, "height": 1.5}`. The subject is the eyes (feet + 1.5).
   The answer names the new camera; it is selected, so the export follows it.
5. `check_camera_path {"camera": "project", "from": T, "to": T+100}`: `clear: true` is what you want. Through
   blocks? Call `undo {}` and try a bigger `radius`, a higher `height` or fewer `degrees`.
6. `render_frames {"ticks": [T, T+50, T+99]}` and look: subject in frame on each one?
7. `edit_overlay {"action": "add", "type": "TEXT", "anchor": "SCREEN", "text": "THE BASE", "screenY": 0.25,
   "screenSize": 0.08, "start": T+10, "end": T+90, "fadeIn": 10, "fadeOut": 10, "inAnim": "FADE"}`.
   `render_frame {"tick": T+40}` shows it.
8. `start_export {"from": T, "to": T+100, "name": "base_orbit", "resolution": "HD_720", "fps": 30}`, then
   `get_export {}` every few seconds until `state` is `written`. The file is in the `justreplay/exports/` folder of
   the game directory (`list_exports {}` lists it). The video follows replay time: 100 ticks make 5 s at any fps.

## 2. Two-shot dialogue between two actors

1. `ground_height {"x": 20, "z": 5, "radius": 4}` finds the ground, say surface `y = 70`.
2. Two actors facing each other (yaw: 0 looks south, so the one in the north looks south):
   `batch {"calls": [
     {"tool": "edit_actor", "arguments": {"action": "add", "type": "player", "name": "Alex", "x": 20, "y": 70, "z": 3, "yaw": 0}},
     {"tool": "edit_actor", "arguments": {"action": "add", "type": "player", "name": "Steve", "x": 20, "y": 70, "z": 7, "yaw": 180}}]}`.
3. Gestures: `edit_actor_action {"action": "add", "actor": "Alex", "tick": 40, "type": "WAVE", "duration": 30}`,
   `edit_actor_action {"action": "add", "actor": "Steve", "tick": 100, "type": "POINT", "duration": 20}`.
4. Cameras: a wide shot from the side and two over-the-shoulder shots, as static cameras of `create_shots`:
   `create_shots {"shots": [
     {"name": "Wide", "from": 20, "to": 80, "camera": {"static": {"x": 26, "y": 71.6, "z": 5, "yaw": 90, "pitch": 5, "fov": 60}}},
     {"name": "Over Steve", "from": 80, "to": 140, "transition": "dissolve", "transitionSeconds": 0.5,
      "camera": {"static": {"x": 20.6, "y": 72, "z": 8.2, "yaw": 175, "pitch": 8, "fov": 50}}}]}`.
5. Subtitles: `edit_subtitle {"action": "add", "text": "Over there!", "start": 100, "end": 140}`.
6. `render_preview {}`, `get_sequence {}` until done, then `export_film {"name": "dialogue"}`.

## 3. Trailer cut to music

1. `list_files {"kind": "audio"}` gives the music files (put by the person in `.minecraft/justreplay/audio/`).
2. `edit_audio_clip {"action": "add", "file": "theme.ogg", "start": 0, "fadeOut": 40}`.
3. `detect_beats {"clip": "<clip id from step 2>"}` gives `bpm`, `beats` and `downbeats` in replay ticks, and
   stores the beat grid on the clip.
4. Shots: several `camera_preset` moves (different presets and subjects), then `edit_cut {"action": "add",
   "tick": <near a downbeat>, "camera": "<camera>", "snap": "bar", "transition": "CUT"}` for each change of camera.
   `snap: "bar"` puts each cut on the nearest downbeat.
5. Grade and fades: `set_effects {"fadeIn": 20, "fadeOut": 30}`; a title card at the end with `edit_overlay`
   (`anchor: "SCREEN"`) or `create_shots` `titles` (`template: "title"`).
6. Lower the recorded sound under the music: `set_audio_mix {"gameVolume": 0.3}`.
7. `start_export {"name": "trailer", "resolution": "FULL_HD_1080", "fps": 60}` (no range: the cut track).
   Several replays in one film: `start_sequence_export {"parts": [...], "music": "theme.ogg"}`, followed by
   `get_sequence`.

## 4. Transparent YouTube thumbnail

With the photo tools (`get_photo`, `photo_setup`, `photo_render`):

1. `get_photo {}` lists the scene and the subjects to choose from. Subjects are `actor:<id>` or the UUID of a
   recorded entity (the recorder's UUID is in `list_players`); `recorder` is not accepted here.
2. `photo_setup {"subjects": ["<uuid>"], "onlySubjects": true, "frame": true, "format": "THUMBNAIL",
   "background": "TRANSPARENT", "lights": "THREE_POINT", "groundShadow": true, "output": "PNG"}`. Pose the
   subject first if wanted (`list_parts`, `set_pose_key`, `apply_pose`).
3. `photo_render {"name": "thumb"}`, then `get_photo {}` until it says the file is written. Look at it.
4. `save_photo_preset {"name": "thumbnail look"}` keeps the setup for the next one.

Without the photo tools: aim the camera (`set_camera`, `edit_camera_keyframe` at one tick), then
`start_export {"from": T, "to": T+1, "format": "png", "transparent": true, "background": "SKY_AND_WORLD",
"width": 1280, "height": 720, "name": "thumb"}`: RGBA PNG frames where only entities stay.

## 5. Particle text and light on a hero shot

1. `edit_scene_fx {"action": "add", "type": "PARTICLE_TEXT", "text": "VICTORY", "particle": "minecraft:dust",
   "color": "#FFC040", "entity": "recorder", "start": T, "end": T+80, "values": {"offset_y": 3, "scale": 0.1}}`.
2. `edit_light {"action": "add", "x": 12, "y": 68, "z": -6, "aim_at": [10.5, 65, -3.2], "color": "#FFE0B0",
   "start": T, "end": T+80, "values": {"intensity": 1.5, "cone": 35}}`.
3. A new particle text is sharp: it shows on any `render_frame`, paused or not, with full letters. For a long text
   or a far shot keep `textDensity` on AUTO; DENSE or ULTRA for a close-up, `textStyle` OUTLINE for hollow letters.
   Other particle effects only spawn while the replay plays: `set_playback {"playing": true, "until": T+40}` before
   a `render_frame`, or judge them in the export.

## 6. Film a new scene by playing the character

Needs *Let AI assistants drive my player* on, and no replay open (the person is in a world). On a server, check its
rules on bots first.

1. `drive_status {}`: `canDrive: true`? Note the position and `entitiesInSight`.
2. `start_recording {}`.
3. `drive_follow_path {"points": [[8, 64, 0], [8, 64, 8]], "sprint": true, "wait": true}`,
   `drive_look {"entity": "<id from entitiesInSight>", "ticks": 40, "wait": true}`.
4. `stop_recording {"name": "Run to the village"}`, then `open_replay {"replay": "<id>"}` and edit as above.

## 7. A camera that keeps a walking mob in frame, checked through its eyes

1. `list_entities {"tick": T}`: pick the mob, note its id and position.
2. `edit_camera {"action": "add", "type": "STATIC"}` (or a path camera from `camera_preset`); the answer names it.
3. `studio_edit {"action": "create", "type": "camera_target", "camera": "<camera>", "x": 12, "y": 65, "z": 4,
   "tick": T}`, then `studio_edit {"action": "attach", "id": "<target id>", "entity": "<mob uuid>"}`: the camera
   now turns to follow the mob.
4. `render_frames {"ticks": [T, T+40, T+80]}` and look. To show the person, `camera_view {"action": "enter",
   "camera": "<camera>"}`, then `{"action": "leave"}`.

## 8. Lights by hand: a head light that follows an actor, then a photo with its own rig

1. `edit_light {"action": "add", "x": 8, "y": 68, "z": 2, "aim": "TARGET", "aimTarget": "actor:<id>",
   "aimPart": "HEAD", "values": {"intensity": 3, "cone": 25}}`. `render_frame {"tick": T}` to judge it.
2. Photo of the same moment: `photo_setup {"subjects": ["actor:<id>"], "frame": true, "background": "GRADIENT"}`,
   `photo_lights {"action": "editable"}` (the rig becomes lights you can move), then `photo_lights {"action":
   "update", "light": "<name>", "position": [6, 67, 0], "aimPoint": [8, 66, 3]}`.
3. `photo_render {}`, then `get_photo {}` until the file is written. `photo_lights {"action": "copy_to_scene"}`
   puts the same lights into the film when the person likes them.

## 9. Retime a finished edit on the timeline

1. `timeline_tracks {"groups": ["texts", "scene_fx"]}`: blocks with ids, start, end and fades.
2. Push two titles one second later together: `timeline_edit {"action": "move", "ids": ["<a>", "<b>"],
   "delta": 20}`.
3. Shorten an effect and fade it out: `timeline_edit {"action": "set_range", "id": "<fx>", "start": 200,
   "end": 260, "fade_out": 10}`. Each call is one `undo` step.
