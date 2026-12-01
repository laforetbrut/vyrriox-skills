# Setting Just Replay up for someone

Read this when the person asks for help to set the mod up ("help me configure Just Replay", first use), asks
which settings to use, or has a problem (no badge, black video, slow export...). Someone who only asks for a film
does not get this questionnaire: check what blocks the film (server, FFmpeg) and make it.

Every setting, its name on the screen in English and French, its default, limits and when a change counts:
`settings.md`. Never name a setting that is not there.

## 1. What is already there

- With the MCP tools: `get_state` gives `minecraft`, `loader`, `modVersion`, whether a world is loaded and whether
  it is single player or a server (`world.server`), recording, the instant replay buffer, `mcp.readOnly` and
  `mcp.allowDestructive`. `get_screen` gives the screens, the game window, free disk space, Java memory, video
  memory when the driver tells it and the largest picture side the graphics card renders.
- Without them: the server is off or not connected. Ask the version (Mods list of the title screen) and go on
  with step 2. Everything below except the test can be done without the server.

## 2. Connect the assistant

Follow `connect.md`. The person switches the server on and puts the token in place themselves.

## 3. FFmpeg

Video export (MP4 and PNG frames), the photo mode's WebM and GIF need FFmpeg, a separate program the person
installs; a single photo-mode PNG picture does not.

- Check: the 2 second test export of step 7. When FFmpeg cannot start, `start_export` or the export screen says
  "Cannot run FFmpeg (<path>). Install it or set its path." With a terminal, `ffmpeg -version` also tells.
- Fix: install it only after the person said yes, from https://ffmpeg.org/download.html or the system's package
  manager (winget on Windows, Homebrew on macOS, the distribution's packages on Linux). Then either FFmpeg is on
  the PATH (the default setting `ffmpeg` finds it after a game restart), or the full path to the executable goes in
  **FFmpeg executable** (`export.ffmpegPath`), on the export screen or in the settings.

## 4. At most four questions

Ask only the ones whose answer changes a setting, in the person's language, all at once:

1. What do you want to make? (clips of play, edited films, trailers, pictures, a wallpaper)
2. Where will it be seen? (YouTube, TikTok / Shorts / Reels, Instagram, Discord, your own screen)
3. How strong is the computer? (`get_screen` answers part of it: memory, video memory, processors)
4. Do you play solo, on servers, or both?

## 5. Propose, explain, wait for a yes

Give each proposed change with its reason in one line, using the names of the settings screen in the person's
language (`settings.md` has English and French; for another language, name the section and describe the setting,
the screen shows it in their language). Change nothing before a clear yes.

Ready profiles (only the settings that differ from the defaults; keep the rest):

| Profile | Settings | Why |
|---|---|---|
| Small computer | `export.fps` 30, `export.resolution` `FULL_HD_1080` or `HD_720`, `playback.viewDistance` 16, `recording.extraChunkRadius` 8, `editor.previewMode` true | fewer frames and chunks to render, smoother editor |
| Balanced | the defaults (`fps` 60, `crf` 18, `resolution` `WINDOW`), `export.resolution` `FULL_HD_1080` when the window is not 16:9 | the defaults are made for this |
| Best quality | `export.resolution` `QHD_1440` or `UHD_2160`, `export.crf` 14, `export.warmupFrames` 200, `export.motionBlur` 0.5 | sharper, fewer encoding marks, film motion; motion blur renders `motionBlurSamples` times more frames |
| Social video | `export.fps` 30 or 60, `export.rangeInFileName` false; size per video in `recipes.md` (formats) | phones show 30 or 60 fps; clean file names to upload |
| Long recordings | `recording.replayBuffer` true with `recording.bufferMinutes` as needed, `recording.checkpointMinutes` 5 | the buffer keeps the last minutes in memory (about 10 to 25 MB per 10 minutes) so nothing is missed |

Solo or server: on a server, `recording.autoRecordMultiplayer` records every session (ask first, follow the
server's rules about recording); `playback.serverResourcePacks` `CACHED` shows the server's packs in replays.

## 6. Apply

- **Settings screen** (best): guide the person to it (gear of the replay list or of the editor; on Forge and
  NeoForge also Mods, Just Replay, Config), name the section and the setting with the words of their language,
  then **Done**.
- **The file** `config/justreplay-client.json` of the game folder, only when all of this holds: you can edit
  files, the game is **closed**, the person said yes, and you made a copy of the file first. Change only the agreed
  keys, keep every other line. The file is JSON with `//` comment lines: check it parses once those lines are
  left out, and that each value stays within the limits of `settings.md`: a bad value is replaced by its default
  when the game starts, and a file that does not parse is kept as a backup while every setting goes back to its
  default. Say how to undo: put the copy back, or delete a line to get its default.
- **MCP**: no tool changes the settings. Export settings can be given per export to `start_export` (`fps`,
  `quality`, `resolution`, `width`/`height`, `format`, `motionBlur`...) without changing the person's settings.

## 7. Test, and say plainly what worked

1. A short recording: in a world, `start_recording`, play ten seconds, `stop_recording` (or the record key).
2. Open it (`list_replays`, `open_replay`), one frame with `render_frame` and look at it.
3. A 2 second export (`start_export` with `from`/`to` 40 ticks apart), follow `get_export` until `written`, then
   check the file in `list_exports` (size and date).
Then tell what worked and what did not, in one short list. Never claim a step you did not run.

## 8. Common problems: check first, then fix

| Problem | Check | Fix |
|---|---|---|
| No MCP badge | Settings, **MCP server (AI assistants)**, **Start the MCP server** | switch it on, **Done**; a toast gives the address |
| Refused token (HTTP 401) | the client sends `Authorization: Bearer <token>` with the token of `mcp.token` | the person copies it again into the client; emptying it makes a new one at the next start |
| Port busy (toast "port in use") | another program has 24464 | another **Port** (`mcp.port`) in the game and the same in the client |
| The client does not see the tools | game running, badge on, client restarted after adding the server | `connect.md`, section of the client |
| FFmpeg missing | the message "Cannot run FFmpeg" | step 3 |
| Empty or black video | `render_frame` of the same range; a shader pack on? `transparent` with a pack comes out opaque | export again without the shader pack for that shot; a transparent export needs vanilla rendering |
| Not enough memory or video memory | `get_screen` (`javaFreeMemoryMB`, `videoMemoryMB`, `maxRenderSide`) | a smaller size or `fps`; a size above `maxRenderSide` renders at window size and FFmpeg scales it |
| Slow export | `motionBlur` on? 4K? 120 fps? | turn motion blur off, 1080p, 60 or 30 fps; the export is frame exact whatever the speed |
| Chunks missing in the video | `export.settleOnCuts` on? `playback.viewDistance`? | keep `settleOnCuts` on, raise `export.warmupFrames`, raise the view distance; with Distant Horizons `distantHorizonsExportWait` |
| Shaders | which pack, which shot | post effects of the mod show over packs; when a pack hides something, turn it off for that shot |
| Text too small or too large | **Interface size** (`editor.interfaceScale`) | 0 = Auto, -1 = the game's GUI scale, 1 to 8 fixed; Ctrl+- / Ctrl++ in the editor, Ctrl+0 back to Auto |
| No sound | the replay has sound when played? audio clips muted (`get_project` section `audio`)? | game sounds go quiet outside x0.5 to x2 speed; MP3 must be converted to OGG or WAV |
| Export stopped (crash) | `list_exports` lists it under `interrupted` | `resume_export` goes on from the last part (`export.resumeSeconds`, 10 s by default); or the title screen's Resume |

## 9. Safety rules

- Never ask for the token, never print, copy or store it: the person puts it in the client themselves.
- Never switch on, without explaining what it allows and getting a clear yes: deleting files
  (`mcp.allowDestructive`), driving the player (`drive.allowDriving`), other browser origins
  (`mcp.allowedOrigins`), a longer instant replay buffer (`recording.bufferMinutes`, it lives in memory).
- Nothing that weakens the live photo limits (`livePhoto.cameraDistance`, `livePhoto.exitOnDamage`).
- Download or install nothing, FFmpeg included, without asking, and only from its official site or the system's
  package manager. Nothing is sent outside the computer.
- On a server, follow its rules about recording and replays.
- Never change the person's screen, display scaling or system settings: `get_screen` only reads them.
