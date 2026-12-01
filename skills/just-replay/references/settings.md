# Just Replay settings

Generated from the mod's code: do not edit by hand.
Every client setting, section by section, as the file `config/justreplay-client.json` (in the game folder) holds them. Each
one gives its name on the settings screen (English, French), its key in the file, its default and
limits, what it does (the comment the file carries) and when a change takes effect.

The settings screen opens from the gear button of the replay list and of the replay editor, and on Forge
and NeoForge from the Mods list (Just Replay, Config). Its Done button saves. The file is JSON with `//`
comment lines; deleting a line puts its default back. Edit it only while the game is closed.

## Contents

- [Recording](#recording) (`recording`)
- [Playback](#playback) (`playback`)
- [Video export](#export) (`export`)
- [Editor](#editor) (`editor`)
- [Live photo](#livephoto) (`livePhoto`)
- [MCP server (AI assistants)](#mcp) (`mcp`)
- [Full timeline](#timeline) (`timeline`)
- [AI driving](#drive) (`drive`)
- [Mod integrations](#compat) (`compat`)

## recording

On screen: **Recording** / **Enregistrement**. Recording.

| Key | On screen (EN / FR) | Type | Default | Limits or choices | Takes effect | What it does |
|---|---|---|---|---|---|---|
| `autoRecordMultiplayer` | Auto record on servers / Enregistrement auto sur les serveurs | true or false | `false` |  | next recording or instant replay buffer | Start recording automatically when joining a server. |
| `autoRecordSingleplayer` | Auto record in singleplayer / Enregistrement auto en solo | true or false | `false` |  | next recording or instant replay buffer | Start recording automatically when opening a singleplayer world. |
| `showRecordingIndicator` | Show the REC indicator (top left) / Afficher l'indicateur REC (en haut à gauche) | true or false | `true` |  | at once | Show the REC indicator in the top left corner while recording. Off: the recording goes on with nothing on screen, so screen captures (OBS) stay clean. |
| `captureExtraChunks` | Record cached chunks / Enregistrer les chunks en cache | true or false | `true` |  | next recording or instant replay buffer | Also record the chunks the client has beyond the server view distance (cached chunks of mods such as Bobby), a few per tick, so replays show the whole render distance. |
| `captureVoiceChat` | Record voice chat / Enregistrer le chat vocal | true or false | `true` |  | at once | Record Simple Voice Chat audio (other players and your microphone) when that mod is installed. |
| `extraChunkRadius` | Cached chunk radius / Rayon des chunks en cache | whole number | `16` | 2 to 48 | next recording or instant replay buffer | Largest radius (in chunks around the player) of the cached chunks and checkpoints recorded beyond the server view distance. Each chunk is written once per recording; a larger radius means more data on disk. |
| `checkpointMinutes` | Minutes between checkpoints / Minutes entre les points de reprise | whole number | `5` | 1 to 30 | at once | Minutes between two checkpoints of a recording (snapshots that make seeking fast). Fewer checkpoints means fewer bytes written; recordings shorter than this have none. |
| `replayBuffer` | Instant replay buffer / Tampon du replay instantané | true or false | `false` |  | at once | Instant replay: always keep the last minutes of play in memory (compressed), from joining a world or server, so the 'Save last minutes' key can save them as a replay after the fact. |
| `bufferMinutes` | Instant replay length (minutes) / Durée du replay instantané (minutes) | whole number | `5` | 1 to 120 | at once | Minutes kept by the instant replay buffer (1 to 120). Saved clips start at the last checkpoint before that window, so they can be up to a minute longer (a fifth longer for long windows). WARNING: the buffer lives in RAM. Expect roughly 10 to 25 MB per 10 minutes on a busy server, more with cached chunks: about 150 to 300 MB for 2 hours. Lower it if your game is short on memory. |
| `nextMinutes` | Timed recording length (minutes) / Durée de l'enregistrement minuté (minutes) | whole number | `5` | 1 to 240 | next recording or instant replay buffer | Length of a recording started with the 'Record next minutes' key; it stops by itself. |
| `nameOnSave` | Ask for a name when saving / Demander un nom à la sauvegarde | true or false | `true` |  | next save of a replay | Ask for a name when a recording stops or the last minutes are saved. The replay is saved under the date and time first; Esc or Skip keeps that name. |

## playback

On screen: **Playback** / **Lecture**. Watching replays.

| Key | On screen (EN / FR) | Type | Default | Limits or choices | Takes effect | What it does |
|---|---|---|---|---|---|---|
| `seekStepSeconds` | Seek step (seconds) / Pas de saut (secondes) | whole number | `5` | 1 to 600 | at once | Seconds skipped by the seek keys. |
| `cleanHud` | Hide HUDs in replays / Masquer les HUD dans les replays | true or false | `true` |  | at once | Hide the hotbar, health, crosshair and every HUD added by other mods while watching a replay. Chat, titles, boss bars, scoreboard and the tab list stay visible since they are part of the recording. |
| `hidePlayerArmor` | Hide player armor in replays / Masquer l'armure des joueurs dans les replays | true or false | `false` |  | at once | Hide the armor of every player (helmet, chestplate, leggings, boots, elytra) while watching a replay and in exported videos. The editor can also hide it on one player or one actor. |
| `viewDistance` | Replay view distance (chunks) / Distance d'affichage du replay (chunks) | whole number | `32` | 8 to 64 | next replay opened | Chunks kept around the camera while watching a replay. Chunks the recording server unloaded stay visible up to this distance instead of disappearing. |
| `warnModChanges` | Warn when mods changed / Prévenir quand des mods ont changé | true or false | `true` |  | next replay opened | Before opening a replay, list the mods that are missing, were added or changed version since it was recorded, with a choice to open it anyway. A replay without a mod list opens directly. |
| `serverResourcePacks` | Server resource packs / Packs de ressources du serveur | one of | `CACHED` | `CACHED` (Cached / En cache), `DOWNLOAD` (Download / Télécharger), `OFF` (Off / Désactivé) | at once | Resource packs the recorded server sent (textures, models, sounds). CACHED applies the ones found in the game's cache of server packs, which holds the packs downloaded while playing there; DOWNLOAD also downloads the missing ones from the server's address; OFF never applies them. They are removed when the replay closes. |
| `distantHorizonsLods` | Distant Horizons LODs in replays / LOD de Distant Horizons dans les replays | true or false | `true` |  | next replay opened | With Distant Horizons installed, show the distant terrain (LODs) of the recorded world in replays and exported videos. The recorded world's LOD database is copied to a temporary folder when the replay opens and read from there, so the original is never opened or changed; the copy is deleted when the replay closes. Needs a recording made with this option's support (older recordings play without LODs). |
| `distantHorizonsMaxCopyMb` | Largest Distant Horizons database copied (MB) / Plus grosse base Distant Horizons copiée (Mo) | whole number | `4096` | 16 to 1048576 | next replay opened | Largest Distant Horizons database (in MB, per dimension) copied for a replay. A larger one is skipped and that dimension plays without LODs, to spare the drive. |
| `distantHorizonsFillHoles` | Distant Horizons LODs near the camera / LOD de Distant Horizons près de la caméra | true or false | `true` |  | next replay opened | With Distant Horizons, show LODs close to the camera too, where the replay has no chunks (a camera far from the recorded player sees holes inside the vanilla render distance otherwise). Turns DH's overdraw prevention down during replays; your DH setting comes back when the replay closes. |
| `distantHorizonsHoldLods` | Hold Distant Horizons detail per shot / Figer le détail Distant Horizons par plan | true or false | `true` |  | at once | With Distant Horizons, keep the LOD detail fixed for each camera shot: DH centres its detail on the middle of the shot instead of the moving camera, so no LOD swaps or reloads during a travelling shot. |
| `distantHorizonsBlend` | Smooth Distant Horizons fade / Fondu Distant Horizons adouci | true or false | `true` |  | next replay opened | With Distant Horizons, use DH's smoothest fade between real chunks and LODs during replays (vanilla fade on both passes, dithered LOD fade). Never written to DH's config. |
| `distantHorizonsExportWait` | Wait for Distant Horizons LODs (seconds) / Attente des LOD Distant Horizons (secondes) | whole number | `30` | 0 to 600 | next export (and the export screen's defaults) | With Distant Horizons, longest wait (in seconds) for the LODs of a shot before an export captures its first frame, and after each cut. 0 never waits. |

## export

On screen: **Video export** / **Export vidéo**. Video export.

| Key | On screen (EN / FR) | Type | Default | Limits or choices | Takes effect | What it does |
|---|---|---|---|---|---|---|
| `ffmpegPath` | FFmpeg executable / Exécutable FFmpeg | text | `"ffmpeg"` |  | next export (and the export screen's defaults) | Path to the ffmpeg executable, or just 'ffmpeg' when it is on the PATH. |
| `fps` | Frames per second / Images par seconde | whole number | `60` | 10 to 240 | next export (and the export screen's defaults) | Frames per second of exported videos. |
| `crf` | Quality (CRF, lower is better) / Qualité (CRF, plus bas = mieux) | whole number | `18` | 0 to 51 | next export (and the export screen's defaults) | x264 quality factor, lower is better (18 is visually lossless). |
| `warmupFrames` | Warm-up frames / Images de préchauffage | whole number | `90` | 0 to 2000 | next export (and the export screen's defaults) | Minimum frames rendered before capture starts; capture also waits for the chunks to be built. |
| `resumeSeconds` | Resume point every (seconds) / Point de reprise toutes les (secondes) | whole number | `10` | 0 to 600 | next export (and the export screen's defaults) | Seconds of video per resume point: a longer export is written in parts of this length, so a crash only loses the part being written and the export can be resumed on the next launch. 0 turns it off. |
| `resolution` | Resolution / Résolution | one of | `WINDOW` | `WINDOW` (Window / Fenêtre), `HD_720` (720p / 720p), `FULL_HD_1080` (1080p / 1080p), `QHD_1440` (1440p / 1440p), `UHD_2160` (2160p / 2160p) | next export (and the export screen's defaults) | Size of exported videos. WINDOW keeps the window size; the others render at that size whatever the window, or are scaled by FFmpeg when the graphics card cannot render that large. |
| `rangeInFileName` | Exported range in file names / Plage exportée dans les noms de fichiers | true or false | `true` |  | next export (and the export screen's defaults) | End the file name of an export with the part of the replay it holds (Boss_fight_00m10s-00m20s.mp4, with hours for replays of an hour or more). Off keeps the old names (Boss_fight.mp4). |
| `settleOnCuts` | Wait for chunks after cuts / Attendre les chunks après les coupes | true or false | `true` |  | next export (and the export screen's defaults) | After a cut to another camera, a camera jump or a time shift, hold the export clock until the chunks around the new view are built. The video keeps its exact length; only the export takes longer. |
| `jumpDistance` | Camera jump distance (blocks) / Distance d'un saut de caméra (blocs) | number | `16.0` | 1.0 to 100000.0 | next export (and the export screen's defaults) | Blocks the camera must move between two frames to count as a jump (rotation never counts). |
| `pngSequence` | PNG sequence / Séquence PNG | true or false | `false` |  | next export (and the export screen's defaults) | Export a folder of PNG pictures (one per frame, sound as a WAV file) instead of an MP4 video. |
| `transparent` | Transparent background / Fond transparent | true or false | `false` |  | next export (and the export screen's defaults) | PNG sequence only: clear the background to transparent (keying without a green screen). |
| `background` | Transparent background removes / Le fond transparent retire | one of | `SKY` | `SKY` (Sky / Ciel), `SKY_AND_WORLD` (Sky and world / Ciel et monde) | next export (and the export screen's defaults) | What a transparent export removes: SKY (sky and clouds) or SKY_AND_WORLD (only entities stay). |
| `motionBlur` | Motion blur shutter / Obturateur du flou de mouvement | number | `0.0` | 0.0 to 1.0 | next export (and the export screen's defaults) | Motion blur at export: fraction of a frame the shutter stays open (0 = off, 0.5 = film look). |
| `motionBlurSamples` | Motion blur samples / Échantillons du flou de mouvement | whole number | `8` | 2 to 16 | next export (and the export screen's defaults) | Sub-frames rendered and averaged for each frame with motion blur (more is smoother and slower). |

## editor

On screen: **Editor** / **Éditeur**. Replay editor.

| Key | On screen (EN / FR) | Type | Default | Limits or choices | Takes effect | What it does |
|---|---|---|---|---|---|---|
| `previewMode` | Fast editor preview / Aperçu rapide de l'éditeur | true or false | `false` |  | at once | Fast preview while the editor is open: the world renders at half size and a short render distance. Exports always render at full quality. |
| `interfaceScale` | Interface size / Taille de l'interface | whole number | `0` | -1 to 8 | at once | Size of the Just Replay screens: 0 = Auto (the largest scale that keeps 640 x 360 pixels, never above the game's), -1 = the game's GUI scale, 1 to 8 = a fixed scale. The game's own option is never changed. |
| `mode` | Editor mode / Mode de l'éditeur | one of | `SIMPLE` | `SIMPLE` (Simple / Simple), `ADVANCED` (Advanced / Avancé) | at once | SIMPLE shows the essentials of the replay editor with big controls; ADVANCED shows every tool. Switching keeps all the work done in either mode. |
| `autosaveMinutes` | Automatic versions (minutes) / Versions automatiques (minutes) | whole number | `5` | 0 to 120 | at once | Minutes between two automatic versions of a project while it changes (0: off). The last 20 versions are kept. |
| `textParticleBudget` | Particle text budget (editor) / Budget des textes en particules (éditeur) | whole number | `8000` | 500 to 14000 | at once | Most particles the particle texts show at once in the editor; past it the texts get lighter, never cut. The game's Particles option lowers it (Decreased: half, Minimal: a quarter). Exports always draw them in full. |

## livePhoto

On screen: **Live photo** / **Photo en direct**. Photo mode in the running game (key or pause menu).

| Key | On screen (EN / FR) | Type | Default | Limits or choices | Takes effect | What it does |
|---|---|---|---|---|---|---|
| `exitOnDamage` | Leave when hurt / Quitter en cas de dégâts | true or false | `true` |  | next live photo session | Leave the live photo mode at once when the player is hurt. Death, teleports, dimension changes and disconnects always end it. |
| `cameraDistance` | Camera distance (blocks) / Distance de la caméra (blocs) | number | `4.0` | 0.5 to 4.0 | next live photo session | Blocks the camera may go from the player's eyes on a multiplayer world, 4 at most; on a single player world that is not open to the network the camera is free. |
| `saveTo` | Save photos to / Enregistrer les photos dans | one of | `PHOTOS` | `PHOTOS` (Photos / Photos), `SCREENSHOTS` (Screenshots / Captures d'écran), `CLIPBOARD` (Clipboard / Presse-papiers) | next live photo taken | Where live photos go: PHOTOS (justreplay/exports/photo), SCREENSHOTS (the game's screenshots folder) or CLIPBOARD (copied as a picture, no file kept; when the copy fails the file stays in the photo folder). |

## mcp

On screen: **MCP server (AI assistants)** / **Serveur MCP (assistants IA)**. MCP server (Model Context Protocol): lets AI assistants on this computer see and drive Just Replay.

| Key | On screen (EN / FR) | Type | Default | Limits or choices | Takes effect | What it does |
|---|---|---|---|---|---|---|
| `enabled` | Start the MCP server / Démarrer le serveur MCP | true or false | `false` |  | at once | Start the MCP server, so AI assistants and other MCP clients on this computer can see and drive Just Replay: read your replays, the open project and its markers, play and edit the replay, record and export. It only listens on 127.0.0.1 (this computer, never the network) and every request must carry the token below. Off by default. |
| `port` | Port / Port | whole number | `24464` | 1024 to 65535 | at once | Port of the MCP server. Clients connect to http://127.0.0.1:<port>/mcp. |
| `token` | Access token / Jeton d'accès | text | `""` |  | at once | Access token. MCP clients send it in the header 'Authorization: Bearer <token>'. A random one is written here when the server first starts; empty this value to get a new one. At least 16 characters (letters, digits, - _ . ~ + / =), a shorter one is replaced. Keep it to yourself. |
| `timeoutSeconds` | Answer timeout (seconds) / Délai de réponse (secondes) | whole number | `10` | 1 to 120 | at once | Longest wait, in seconds, for the game to answer one request (while a world loads, for instance). Past it the request fails with an error the client can show. |
| `allowedOrigins` | Allowed browser origins (comma separated) / Origines de navigateur autorisées (séparées par des virgules) | list of texts | `empty` |  | at once | Web pages allowed to call the server from a browser, as origins such as http://localhost:6274 (the MCP Inspector). Desktop and command line clients send no origin and need nothing here. |
| `readOnly` | Read only (refuse every change) / Lecture seule (refuser toute modification) | true or false | `false` |  | at once | Only let MCP clients look: every tool that changes something (playback, the edit, recordings, exports) is refused, the read and observation tools keep working. |
| `allowDestructive` | Allow deleting files (replays, exports) / Autoriser la suppression de fichiers (replays, exports) | true or false | `false` |  | at once | Let MCP clients delete saved replays and exported videos for good. Off by default: such calls are refused and nothing is deleted. Changes to the edit of a replay stay undoable either way. |

## timeline

On screen: **Full timeline** / **Timeline complète**. Full timeline of the replay editor (display only, never saved in a project).

| Key | On screen (EN / FR) | Type | Default | Limits or choices | Takes effect | What it does |
|---|---|---|---|---|---|---|
| `classicTracks` | Classic tracks / Pistes classiques | true or false | `false` |  | next time the editor opens | Show the old fixed tracks (cuts, camera, selected actor...) instead of the full timeline in the advanced editor. |
| `height` | Timeline height (pixels) / Hauteur de la timeline (pixels) | whole number | `96` | 24 to 600 | at once | Height of the full timeline in GUI pixels. Drag the top edge of the timeline to change it. |
| `rowSize` | Row size / Taille des lignes | one of | `NORMAL` | `COMPACT` (Compact / Compacte), `NORMAL` (Normal / Normale), `LARGE` (Large / Grande) | at once | Row size of the full timeline: COMPACT, NORMAL or LARGE. |
| `timeUnit` | Time unit / Unité de temps | one of | `SECONDS` | `SECONDS` (Seconds / Secondes), `TICKS` (Ticks / Ticks), `FRAMES` (Frames / Images) | at once | How times are shown and typed on the timeline: SECONDS, TICKS or FRAMES (at the export frame rate). |
| `snapPlayHead` | Snap to the play head / Aimanter à la tête de lecture | true or false | `true` |  | at once | Dragged blocks and keys snap to the play head. |
| `snapKeys` | Snap to keys / Aimanter aux images clés | true or false | `true` |  | at once | Dragged blocks and keys snap to other keys. |
| `snapEdges` | Snap to block edges / Aimanter aux bords des blocs | true or false | `true` |  | at once | Dragged blocks and keys snap to the edges of other blocks. |
| `snapCuts` | Snap to cuts / Aimanter aux coupes | true or false | `true` |  | at once | Dragged blocks and keys snap to cuts. |
| `snapBeats` | Snap to beats / Aimanter aux temps | true or false | `true` |  | at once | Dragged blocks and keys snap to the beats of the music. |
| `snapMarkers` | Snap to markers / Aimanter aux repères | true or false | `true` |  | at once | Dragged blocks and keys snap to markers. |
| `snapPixels` | Snap distance (pixels) / Distance d'aimantation (pixels) | whole number | `6` | 0 to 30 | at once | Distance in GUI pixels within which a dragged item snaps (0: off). |
| `previewWhileDragging` | Preview while dragging / Aperçu pendant le glissement | true or false | `true` |  | at once | While a block edge or a key is dragged, the world shows the time under the mouse, then goes back to the play head. |
| `stretchKeys` | Stretch keys with blocks / Étirer les images clés avec les blocs | true or false | `false` |  | at once | When a block gets longer or shorter, stretch the keys inside with it (otherwise they stay where they are). |
| `typedEdgeKeepsLength` | Typed edge keeps the length / Un bord saisi garde la durée | true or false | `false` |  | at once | When a start or an end is typed on the timeline, keep the length (the block moves) instead of the other edge. |
| `openGroups` | not on the screen | list of texts | `empty` |  | at once | Groups of the full timeline shown open (the others show a one line summary). Changed by clicking a group. |

## drive

On screen: **AI driving** / **Conduite par IA**. AI driving: lets MCP clients play your character in a real game.

| Key | On screen (EN / FR) | Type | Default | Limits or choices | Takes effect | What it does |
|---|---|---|---|---|---|---|
| `allowDriving` | Let AI assistants drive my player / Laisser les assistants IA conduire mon joueur | true or false | `false` |  | at once | Let AI assistants connected to the MCP server play your character in a real game, in singleplayer and on a server: walk, look, jump, sneak, sprint, use and attack, change item, open the inventory, follow a path. It goes through the same keys and mouse a person uses, at normal speed and reach, and never does what you could not do by hand. 'AI driving' shows on screen while it plays; the stop key (Backspace by default), any movement key, a click or moving the mouse takes the controls back at once. On a server, its rules about automation and bots apply to you. Needs the MCP server on. Off by default. |

## compat

On screen: **Mod integrations** / **Intégrations de mods**. Integrations with other mods, one switch per mod id. An integration that fails turns itself off until the
next start and says so in the log; set it to false here to keep it off. Changes apply at the next start.

One switch per supported mod, `true` by default, shown on the screen only when that mod is installed and labelled with its name. Takes effect at the next game start.


