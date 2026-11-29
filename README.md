<p align="center">
  <img src="assets/icon/icon.png" alt="Sili-Tubig: Quiz Avenue icon" width="160">
</p>

<p align="center">
# Sili-Tubig: Quiz Avenue
</p>

<p align="center">
  <a href="https://github.com/stfcrz11/CEREZO_SiliTubigClash_QuizAvenue/releases/latest/download/SiliTubig_QuizAvenue.apk"><b>⬇ Download for Android (APK)</b></a>
  ·
  <a href="https://github.com/stfcrz11/CEREZO_SiliTubigClash_QuizAvenue/releases">All releases</a>
</p>

Individual prototype for PEBSIT 004 LAB (MAD2) Preliminary Examination.
Adopted, with the instructor's permission, from the group project
**Sili-Tubig Clash** (F.I.R.E.S DEV, ULS CODE & CONQUER Cagayan Valley
entry), where I served as tester and support developer.

**Student:** Stefane B. Cerezo, BSIT 4A
**Naming convention:** PEBSIT004_Prelim_Cerezo_SiliTubigQuizAvenue
**Category:** Board Games or Brain Games (trivia chase)

| Project information | |
|---|---|
| Game title | Sili-Tubig: Quiz Avenue (short name: Quiz Avenue; called "Task Avenue" before 1.2.0) |
| Version | **1.3.5** (Android version code 9) — `application/config/version` in `project.godot` |
| Theme | Board Games or Brain Games (trivia chase), built on the Filipino street game *sili-tubig* — see `docs/THEME_AND_DESIGN.md` |
| Platform | Android phones (landscape, touch controls); Windows for development and LAN testing |
| Engine | Godot 4.7.2-stable, GDScript |
| Repository | https://github.com/stfcrz11/CEREZO_SiliTubigClash_QuizAvenue |
| Current commit | `5c007be` — tag `v1.3.5`, the commit the 1.3.5 APK was built from |
| Install | Android: see [Download and install](#download-and-install). PC: open the folder in Godot 4.7 and press F5 |
| Known limitations | see "Incomplete / not attempted" and "Known issues" below |

Course documents (MOBILE DEV 002, Weeks 13-18) are in [`docs/`](docs/): theme and
design, data and security, test plan, performance, usability test kit,
responsible development (AI and asset disclosure), user guide, release checklist.

## Download and install

**Android phone (Android 7.0 or newer)**

1. On the phone, open
   **[Download SiliTubig_QuizAvenue.apk](https://github.com/stfcrz11/CEREZO_SiliTubigClash_QuizAvenue/releases/latest/download/SiliTubig_QuizAvenue.apk)**
   (always the newest version; older ones are on the
   [Releases page](https://github.com/stfcrz11/CEREZO_SiliTubigClash_QuizAvenue/releases)).
2. Open the downloaded file. If Android asks, allow **Install unknown apps**
   for your browser or file manager.
3. Tap **Install**, then **Open**. The app is called
   **Sili-Tubig: Quiz Avenue** and uses the icon above.

Already have Task Avenue or an older Quiz Avenue? The new APK installs as an
update: your name, settings, Solo progress and leaderboard are kept.

**LAN play:** every phone must be on the same Wi-Fi or phone hotspot. One
player taps PLAY → HOST GAME, the others tap PLAY → JOIN GAME and pick the
game from the list (or type the host's IP). Playing alone: PLAY → SOLO VS BOT.

**Windows / PC:** there is no Windows build yet. Open this folder in
Godot 4.7.2 and press F5.

## New name: Quiz Avenue

The game is now **Sili-Tubig: Quiz Avenue** (it was *Task Avenue*). The
window title, the Android app name, the title logo and the credits use the
new name. What stays the same, on purpose:

- The Android package id `com.cerezo.silitubig.taskavenue`, so the new APK
  **updates** the installed game instead of installing a second copy.
- Saved data on PC: `project.godot` keeps `user://` in the old folder
  (`%APPDATA%\Godot\app_userdata\Sili-Tubig- Task Avenue`), so your name, settings, Solo progress and
  leaderboard are still there.
- The LAN discovery message (`SILITUBIG_TASKAVENUE` in
  `autoloads/network.gd`), so devices on this version still find each other.

## What's new in 1.3.0 (later fixes: see [Changelog](#changelog))

Built from the student's hand-drawn screen sketches (HUD frame and pause frame).

- **New in-game HUD.** No dark top bar. Top left: a scroll icon with the
  question count (`0/6`) and, under it, one row per Tubig with their name and
  **3 hearts** (solo: only you). Top centre: the round (`Easy vs 1 Bot`) with
  the clock under it (`2:59`). Top right: the MAPA and **one pause button**
  in the corner. The settings and leave buttons and the "Frozen: X / Y" text
  are gone.
- **3 hearts = 3 freezes.** Every Tubig can be frozen 3 times per round. Each
  freeze costs a heart for good, even after a rescue. While frozen the hearts
  turn icy blue. Frozen with the last heart = **OUT**: no Buhos-Tubig rescue,
  no Huling Hirit, the name turns grey ("Stef OUT") and the ice block says
  "Stef is OUT". Solo: OUT ends the round ("SILI WINS! STEF IS OUT").
- **Pause menu instead of the PAUSED banner.** The pause button, Esc or the
  Android Back button opens the SETTINGS window with **HELP** (How to Play)
  and **LEAVE** (LEAVE GAME? STAY / LEAVE). Solo and the LAN host: the round
  pauses while it is open and closing it resumes. When the host pauses, the
  other players get the same window with settings and HELP only. A LAN
  player who opens it by themselves keeps playing.
- **Controls layout choice (phones).** Settings > Controls > Layout:
  **RUN / USE left | Joystick right** (default) or **Joystick left |
  RUN / USE right**. Saved on the device.
- **Vibration** is listed in Settings on every device (greyed out on PC:
  "phones and tablets only").
- **No yellow caption at the start of a round** ("Find ? scrolls...",
  "Waiting for players..."); the role reveal already explains the goal.

## What's new in 1.2.0

- **Solo vs Bot remembers your round.** When you win a round, the next round
  is saved right away. Next time you press SOLO VS BOT past Round 1, a
  **SOLO GAME FOUND** window shows "Last played: Round 3 - Hard" and asks
  **RESUME** (start that round again) or **NEW GAME** (back to Round 1). You
  must pick one; the Back button returns to the PLAY window.
- **New result screens.** "TUBIG WINS!" and "SILI WINS!" now look like the
  Host / Join store: blue or red awning and title plank, a water drop or an
  ice block, and the stats (reason, correct answers, scrolls opened, time
  left) on a chalkboard. The window drops in with a short bounce. Buttons:
  NEXT ROUND / RETRY ROUND N / MAIN MENU (they work as before).
- **Bigger Host, Join and Leaderboard windows on phones.** About 92% of the
  screen height, text about 4% of the screen height, buttons and the close
  button at least 64 px tall. Host shows the IP and the players side by side;
  Join has 64 px game rows (tap anywhere on a row), a 72 px IP box with a
  number keypad, and slides up when the phone keyboard opens. TOP PLAYERS
  now uses the same store look, with 56 px+ rows that scroll with a finger.
- **Player name card.** Your name is shown on a card at the top left of the
  title screen; tap it to change it (CHANGE PLAYER NAME window, max 12
  characters).

## Online play (room codes)

LAN play needs everyone on the same Wi-Fi or hotspot. **Online play** works
across networks (home Wi-Fi, mobile data, school Wi-Fi): the host taps
**PLAY ONLINE** in the HOST A GAME window and gets a 5-letter room code;
friends type it in **ONLINE ROOM CODE** in JOIN A GAME.

It goes through a small relay server (`server/relay/`, Node.js) that has to
be running on the internet; the game finds it through `RELAY_URL` in
`data/online_config.gd`. Until that address is set, the online buttons are
hidden and the game is LAN-only as before. Setup steps (free Render
deployment): [`server/relay/README.md`](server/relay/README.md).

## Concept

A LAN multiplayer chase game based on the Filipino street game sili-tubig,
played in a maze that looks like a Philippine city (roads, sari-sari stores,
jeepneys). **Sili** players chase, **Tubig** players run — and the Tubig team
has a task: "?" scrolls in the maze hold multiple-choice questions about
Filipino culture (mythology, epics, traditions, dances, games).

- **2–6 players**, each on their own device (same Wi-Fi or hotspot).
- **Roles:** 2 players → both are Tubig and the host runs a **bot Sili**;
  3–4 players → 1 Sili; 5–6 players → 2 Silis; everyone else is Tubig. The
  Sili role rotates every round (Play Again). Before every round a **role
  reveal + 3-2-1-GO countdown** starts everyone at the same moment.
- **Tubig team wins** by answering **10 questions correctly** before time
  runs out. Round time: **3:00 for 1 Tubig, 20 s less for each extra Tubig**
  (Tubigs can answer at the same time), never below 1:30.
- **Sili wins** by freezing **all** Tubigs at the same time (catching one is
  not enough, teammates can save them), or when time runs out. The HUD shows
  every Tubig's name and **hearts** (top left).
- **Scrolls:** Tubigs see the scrolls as **yellow dots on their minimap**;
  the Sili doesn't, but can guess where they are going.
- **Answering:** walking into a scroll opens a question for that Tubig only
  (15 s). While answering, that Tubig **can't move and can't be tagged**; the
  others keep playing, and several Tubigs can answer at the same time.
  If there is only one Tubig, the whole chase stops while they answer.
  Answers are **A–D** (tap, click, or keys A–D; 1–4 also work). Questions
  never repeat in a game session (all solo rounds / a whole LAN match).
- **Asking for help:** the answerer can press **ASK A TEAMMATE FOR HELP (H)**
  once. Only one Tubig can ask at a time. Free teammates get a YES/NO alert;
  the **first YES** gets the question with a fresh timer, and the asker is
  free to run.
- **Result:** the player who answered gets a big **TAMA! / MALI! / TIME'S UP!**
  popup with the answer and a fun fact; everyone else sees a short line like
  "Stef answered correctly". Questions come at random from 49 general
  questions, 16 hard ones (self-thaw) and 14 bugtong riddles (peppers).
- A Sili touching a Tubig freezes it (an ice block). **Buhos-Tubig:** a
  teammate who touches a frozen Tubig must answer 1 question to splash them
  free (1.5 s of safety plus a speed burst). **Huling Hirit:** a Tubig with no
  one to save them can thaw themselves with 2 hard questions in a row.
  **3 hearts:** each freeze costs a heart; frozen with the last heart = OUT
  (nobody can save them for the rest of the round).
- **Power-up stations**, in new random spots inside the maze every round
  (press **E** / tap **USE**): Halo-Halo coolers give a Tubig a Yelo Shield,
  Bicol Express peppers give a Sili Extra Anghang (bugtong riddles), and
  Kalamansi gates let anyone squeeze through a shortcut.
- **Solo vs Bot:** 4 rounds from Easy (1 bot) to Labuyo (3 bots).
- Tubigs get a warning when a Sili is close: "!! SILI NEARBY !!", then
  "RUN! SILI IS RIGHT THERE!", with a flashing red screen edge.
- **Leaderboard:** points per round (win 3, correct answer 1, tag 1,
  rescue 1) are saved on each device and shown in **TOP PLAYERS**.

Intended users: students and barkada groups who want short party rounds and
a fun way to learn Filipino culture.

## Development environment

- Godot Engine **4.7** (tested with 4.7.2-stable), GDScript only, no
  third-party plugins
- Godot high-level multiplayer (ENetMultiplayerPeer + RPCs); own UDP LAN
  discovery; online rooms through a WebSocket relay (custom
  MultiplayerPeerExtension in `autoloads/relay_peer.gd`, server in
  `server/relay/`, Node.js + `ws`)
- PNG art in `assets/` (see "Authorized assets" and `assets/README.md`);
  the maze is a TileMap in `scenes/city_map.tscn`

## Project structure

```
autoloads/
  game_state.gd       Round state, scene paths, keyboard controls, player name
  network.gd          Host / join (LAN and online), LAN discovery, player list, roles
  relay_peer.gd       Online play: sends the game's packets through the relay
  sound.gd            Music and sound effects (assets/audio/)
data/
  how_to_play.gd      HOW TO PLAY text (desktop and phone versions)
  questions.gd        Question lists: 49 general (culture, food, places),
					  16 hard (self-thaw), 14 bugtong riddles (peppers)
  leaderboard.gd      Points and rankings, saved on this device
  solo_save.gd        Solo vs Bot progress (user://solo_save.cfg)
  online_config.gd    Relay server address for online play (RELAY_URL)
scenes/
  title_screen.*      Menu, name card, How to Play, Credits
  host_modal.*        "Host a game" window (sari-sari store): IP, player slots, Start
  join_modal.*        "Join a game" window: games found nearby, type-the-IP
  store_modal.gd      Shared parts of both windows (slots, status, close, sizes)
  pixel_store.gd      The shared sari-sari store window (roof, awning, title
					  plank, shelves, counter) and its screen-based sizes
  leaderboard_modal.gd  TOP PLAYERS window (store look, scrolling rows)
  solo_resume_modal.gd  SOLO GAME FOUND window (RESUME / NEW GAME)
  result_panel.gd     End-of-round TUBIG WINS / SILI WINS window
  png_button.gd       Buttons made from PNG pictures (hover glow, press)
  city_map.tscn       The maze, painted with tiles (edit it in the editor)
  maze_game.*         The round: camera, scrolls, quizzes (scroll, rescue,
					  self-thaw, cooler, pepper, gate), help requests,
					  tags, effects, timer, win/lose, solo rounds (host decides)
  bot_sili.gd         Computer Sili for SOLO VS BOT (easy/medium/hard/labuyo)
  player.*            One character (5-direction animations, effects, trails)
  minimap.gd          The MAPA in the corner (your dot, scroll dots)
  question_scroll.*   The "?" pickup
  quiz_panel.*        Question card: heading + seconds, question, time bar,
					  A-D answers (2 x 2), help button, right/wrong marks
  answer_popup.*      Big TAMA! / MALI! / TIME'S UP! result popup
  round_intro.*       Role reveal + 3-2-1-GO before every round
  confirm_modal.*     Reusable "are you sure?" window (LEAVE GAME?)
  help_alert.*        "<name> needs help" YES/NO alert
  ui_scale.gd         Sizes for every screen: dp, touch targets, safe area
  pixel_ui.gd         Shared pixel window look (panels, plaques, buttons)
  touch_scroll.gd     Finger scrolling + wide scrollbar for long windows
  settings_panel.*    Settings window (audio on/off + volume, controls)
server/relay/        Online relay server (Node.js): room codes, packet relay
tools/art/           Python scripts that made the character sheets, city
					 atlas and station props (not used by the game)
```

**Networking model:** the host is the only one who decides roles, round
time, scrolls, questions, answers, help requests, tags, rescues, the timer
and the result, and sends each decision to all devices by RPC. Every device
moves only its own character and sends its position ~30 times per second.
To find games, joiners broadcast a "who is hosting?" message and the host
answers directly.

## Setup and run

1. Open Godot 4.7 and import this folder.
2. Press Run (F5). Tap the name card at the top left to set your name, then
   press **PLAY**. The PLAY window has three choices:
   - **SOLO VS BOT** — you are the Tubig in 4 rounds, easy to difficult:
	 Round 1 Easy (1 bot), 2 Medium (1 bot), 3 Hard (2 bots), 4 Labuyo
	 (3 bots). Win to go to the next round, lose to retry. Solo rounds don't
	 go on the leaderboard. Your round is saved: if you stopped past Round 1,
	 you are asked RESUME or NEW GAME first.
   - **HOST GAME** — host a LAN game on one PC.
   - **JOIN GAME** — on other devices on the same network, press **JOIN** next
	 to the game in the list (or type the IP shown in the host's window).
3. Host presses **START GAME** (needs at least 2 players).

To test on one PC: Debug → Customize Run Instances → Enable Multiple
Instances → 2 or more, then Run. Host in one window, join from the others.

**Tips:**
- Venue/school Wi-Fi often blocks device-to-device traffic. Use the host's
  phone or laptop hotspot instead, or online play (room code).
- Allow Godot (or the exported game) through Windows Firewall on the host PC,
  otherwise others can't join.

## Controls

| Action | Key |
|---|---|
| Move | W A S D or arrow keys |
| Sprint | Shift or Space (drains stamina) |
| Use a power-up station | E (phone: USE button, appears next to a station) |
| Answer | Click a choice, or keys A B C D (1–4 also work) |
| Ask a teammate for help | H (or the button) |
| Accept / refuse a help request | Y / N (or the buttons) |
| Pause menu (settings, HELP, LEAVE) | Esc or the pause button, top right. Solo / LAN host: pauses the round for everyone; closing the menu resumes. LAN players: opens the menu without pausing. The game also pauses when the phone app goes to the background |
| Leave the game | Pause menu → LEAVE → LEAVE GAME? window (STAY / LEAVE; Esc = STAY). Solo: any time. LAN host: any time, ends the game for everyone. LAN players: only after the round is over (no LEAVE button until then) |
| Close a window | Esc (the SOLO GAME FOUND window: Esc / Back returns to PLAY) |
| Settings (audio, controls) | Gear button on the title screen; pause menu in the game |
| **Phone:** move | Drag on the right half of the screen (left half with the swapped layout; joystick — phones / touch screens only) |
| **Phone:** sprint | Hold the RUN button (bottom left, or bottom right with the swapped layout) |
| **Phone:** use a station | Tap USE (appears next to a station) |
| **Phone:** answer / help | Tap an answer; tap ASK A TEAMMATE FOR HELP; tap YES / NO |
| **Phone:** pause menu | Pause button, top right (48 dp or bigger) |
| **Phone:** back / close / pause | Android Back button (same as Esc) |
| **Phone:** controls layout | Settings → Layout: RUN / USE left + joystick right, or the other way round |

Phones show only touch instructions and desktops only keyboard instructions
(How to Play, Settings and in-game hints).

## Completed features

- Title screen with sunset city background, How to Play (scrollable) and a
  Leaderboard pop-up
- Host/Join windows drawn as a sari-sari store; automatic LAN discovery
  (each host listed once, even with several network adapters) and
  type-the-IP fallback; 2-player minimum, 6-player maximum (7th refused)
- Role assignment (1 or 2 Silis by player count) and rotation each round
- City maze painted with a TileMap; close-up camera following your own
  player; minimap with your position and (for Tubigs) the scrolls
- Movement, sprint/stamina and walking animation synced across devices;
  player names above their heads
- Question scrolls: several Tubigs can answer at once, the answerer is safe,
  one help request at a time, first YES takes the question
- Result popup with the correct answer and a fact; 10 correct = win
- Sili tag → freeze (ice block); **Buhos-Tubig** rescue: touch a frozen
  teammate and answer 1 question; **Huling Hirit** self-thaw: 2 hard
  questions in a row when no teammate can help (2 per round in solo);
  Sili-nearby warning
- Quiz stations, in new random spots inside the maze every round (press **E**,
  or tap **USE** on a phone): **Halo-Halo coolers** (Yelo Shield 10 s;
  a Sili who tags a shielded Tubig is extinguished 5 s), **Bicol Express
  peppers** (Sili solves a bugtong: faster + wider tag reach 6 s),
  **Kalamansi gates** (answer to squeeze through a shortcut; wrong = slowed
  3 s). Stations show on the MAPA and rest after use
- SOLO VS BOT: 4 rounds with 1-3 bots. Bot AI adapted from the group
  project's BotBrain: sight with buildings blocking view, memory of the
  last sighting, human-like tag reaction delay, leading a running Tubig,
  unstick logic, waiting a few steps away from a frozen Tubig; team bots
  share sightings and split into chaser / flanker / scroll guard; bots use
  peppers
- City re-skinned with the Simple 32x32 City Tileset; new Sili / Tubig
  characters from Eris Esra's 16x32 template (idle, walk, run and answering
  animations in 5 directions); red ember / blue water trails
- Round time based on the number of Tubigs; win/lose screen with "You
  win/lose" and points earned; leaderboard saved per device
- Host pause for everyone; Play Again (next Sili); Leave
- Player leaving mid-round is handled (round ends if no Sili / no Tubig left)
- Fits any screen shape (wide phones, 4:3, 16:9)
- Sound: title music, button clicks, game start, a loop while you answer,
  correct/wrong, help alert, Sili-nearby warning, game over, win/lose
- Settings (gear button on the title screen, pause menu in the game): music
  and sound effects on/off + volume, controls list, touch controls, layout,
  vibration, Show FPS, Reset my data; saved on the device
- Android touch controls: joystick (right half) and RUN button (left), turned on
  automatically on touch screens (switch in Settings, shown only on touch devices);
  **v1.3:** the two sides can be swapped (Settings → Layout)
- **v1.3:** sketch-based HUD (score + hearts top left, round + clock top
  centre, MAPA + pause button top right), 3 hearts per Tubig with OUT on the
  3rd freeze, pause menu with HELP and LEAVE, no start-of-round caption
- **v1.2:** bigger phone UI sized from the real screen (48 dp+ buttons, safe
  area, larger text); finger scrolling in Credits / How to Play / Leaderboard
  / Settings; platform-only instructions; new quiz card (A–D, 2 x 2, time bar,
  check / X feedback); big animated result popup (tap to close); LEAVE GAME?
  confirmation window; role reveal + synced countdown before every round;
  no repeated questions in a session; 2 players = both Tubig + a bot Sili;
  the "Tubig is answering" notice was removed
- **Online play with room codes** through a relay server (hidden until
  `RELAY_URL` is set); LAN play unchanged
- **v1.2 (Quiz Avenue update):** renamed to Quiz Avenue; Solo vs Bot progress
  saved with a RESUME / NEW GAME window; store-style pixel result screens;
  bigger phone-friendly Host, Join and TOP PLAYERS windows; name card on the
  title screen

## Tested (Godot 4.7.2, several game instances on one PC over ENet)

- 2, 3, 4 and 6 players joined (by the list's JOIN button and by IP); roles
  1/1, 1/2, 1/3 and 2/4
- Question, answer, score, result popup, several questions at once, help
  request (NO, first YES, late YES ignored, one request at a time), tag,
  rescue, pause, Sili win, Play Again rotation, round time by Tubig count,
  leaderboard points, scroll dots on the minimap — all matched on every
  instance
- Screen sizes 2400×1080, 1024×768 and 1920×1080
- Still to test: separate physical devices on a hotspot, 7th player refused
  and players leaving (tested in an earlier version), Android export

## Incomplete / not attempted (honestly declared)

- No reconnect if a player drops
- No Filipino voice callouts yet
- Bots only play Sili (no bot Tubig teammates)
- One maze only (Solo saves are stored under the map id `classic_maze`)
- Leaderboard is saved per device and matches players by name

## Known issues

- If the host leaves, the round ends for everyone (the host runs the rules)
- Automatic discovery can be blocked on some networks — use the IP box
- Several copies of the game on one PC share one leaderboard file

## Fixed during development

- Sili could never tag: collision circles (12 + 13 = 25 px) stopped the
  bodies before the 20 px tag distance. Tubig and Sili now use different
  collision layers (both hit walls) and tag by distance.
- Esc could pause but not resume (`get_tree().paused` froze the node that
  listens for Esc). Pause now uses the round state, sent to all devices.
- A teammate standing next to a tagged Tubig rescued them instantly.
  A caught Tubig must now stay frozen 1 s before a rescue counts.
- The same host was listed twice (PC with Wi-Fi + VirtualBox adapters), and
  a second joiner on the same PC saw no games (port already in use).
  Discovery now works by "ask and answer" with a host id.
- The Tama/Mali result was too small to read → big result popup.
- The game had black bars on other screen shapes → it now fills any screen.
- How to Play did not fit the screen → scrollable window.
- Import errors from an old, deleted lobby scene and leftover cache files →
  removed.

- (v1.2) Credits / How to Play could not be scrolled with a finger on a
  phone. Cause: the RichTextLabel / PanelContainer inside the scroll caught
  the touch (mouse_filter STOP). Fix: `scenes/touch_scroll.gd` lets the drag
  through, adds a wide scrollbar and handles raw touch drags. Result: a
  simulated finger drag scrolls both to the very bottom (test U-01 / U-05).
- (v1.2) The joystick switch and overlay could show on a desktop from a saved
  phone setting. Fix: `GameState.touch_controls_on()` = touch device AND the
  setting. Result: no joystick row on desktop (test U-06).
- (v1.2) Answering with A or D could make the player walk when the question
  closed (A/D are movement keys). Fix: movement is ignored until the keys are
  let go (`GameState.move_input()`). Result: test V-08.
- (v1.2) New windows came out taller than the screen. Cause: wrapped text was
  measured before Godot knew its width, and a hand-set size never shrank
  back. Fix: windows are centred by containers anchored to the safe area, and
  wrapped labels get their width first. Result: every window fits at
  2400x1080, 1920x1080 and 1024x768.
- (v1.2) The round label in the top bar overlapped "Frozen" and the leave
  button. Cause: its offsets count from the right edge but were set from the
  left. Fix: corrected, and the label hides when there is no room.

See `PROJECT_STATE.md` for the full list (cause, fix and result of each).

## Build and export

Export presets are in `export_presets.cfg`. There is one preset, **Android**
(APK, no Gradle build, ARM 32/64-bit, min Android 7.0). There is no Windows
preset yet; on PC, run the project from the Godot editor.

```
godot --headless --path . --export-debug "Android" build/SiliTubig_QuizAvenue.apk
```

- Needs the Godot 4.7.2 Android export templates, the Android SDK and a JDK
  (Editor Settings > Export > Android).
- The APK is signed with the Godot **debug** key. The earlier APKs of this
  game were signed with the same key, so it installs as an update over them.
- For a release build, set a release keystore in Project > Export > Android
  (or the environment variables `GODOT_ANDROID_KEYSTORE_RELEASE_PATH`,
  `GODOT_ANDROID_KEYSTORE_RELEASE_USER`, `GODOT_ANDROID_KEYSTORE_RELEASE_PASSWORD`)
  and use `--export-release`. Never commit a keystore or its password.
- `build/`, `*.apk`, `*.aab` and keystores are listed in `.gitignore`.

## Build status

Latest export: **Android (debug APK)** — `build/SiliTubig_QuizAvenue_v1.3.5.apk`
Result: **Success** (2026-11-29, Godot 4.7.2), 72.2 MB, no export warnings.
Commit `5c007be`, tag `v1.3.5`; download it from the [Releases page](https://github.com/stfcrz11/CEREZO_SiliTubigClash_QuizAvenue/releases).
Previous build 1.3.4 was installed from a clean state on the phone (2026-11-24, 10:38 PM, clip `ci.mp4`).
- Package `com.cerezo.silitubig.taskavenue`, label "Sili-Tubig: Quiz Avenue",
  version 1.3.5, version code 9, min Android 7.0 (API 24), target API 36,
  signed with the debug key (checked with apksigner; same certificate as the
  earlier APKs)
- Permissions: Internet, network/Wi-Fi state, Wi-Fi multicast (for LAN play)
- Earlier: the first Android export (2026-09-27) failed with "ETC2/ASTC
  texture compression is required for Android export"; fixed by enabling
  Import ETC2 ASTC in Project Settings.
- Playable on a phone: on-screen joystick + RUN button, tap for answers and
  buttons, Back button = Esc. App icon: the title logo (`assets/icon/`, made
  by `tools/art/make_icon.py`), also the Windows .ico.

## Changelog

### 1.3.5 — wording and name limit (version code 9)

- Solo LEAVE GAME? window now says what is kept: "Round N is saved. Come
  back and tap RESUME to try it again." (`maze_game.gd _on_leave_pressed()`).
  LAN host and player messages unchanged.
- Name limit is 12 letters everywhere: `GameState.NAME_MAX` was 16 while the
  title-screen box allowed 12 (D-12). Older saved names longer than 12 are
  shortened when loaded. DT-03 now checks a 13-letter name.

### 1.3.4 — title defects (version code 8)

- D-08: the title name card refreshes right after Reset my data
  (`GameState.data_reset` signal).
- D-09: the Join/Host window clears its error when closed; the title error
  label is capped at 2 lines.

### 1.3.3 — phone rename (version code 7)

- D-11: the rename box opens the keyboard on an empty field, then fills in
  the saved name, so all 12 letters can be typed on Android.

### 1.3.1 / 1.3.2 — phone keyboard (version code 6)

- D-10: the IP box uses the URL keyboard, so several dots can be typed; the
  name and Join windows stay above the keyboard. 1.3.2 corrected the version
  metadata.

### 1.3.0 — HUD and pause menu update (version code 5)

- New HUD from the student's sketches (`scenes/maze_game.tscn`,
  `_apply_ui_scale()` in `scenes/maze_game.gd`): scroll icon + `0/6`, a name
  and hearts row per Tubig (`scenes/hearts.gd`, drawn in code), round +
  clock in the centre, MAPA + one pause button top right. Removed: top bar
  colour, settings / leave buttons, `FrozenLabel`, `PauseLabel`.
- Hearts rule: `max_freezes = 3` per Tubig per round (`player.gd`:
  `freezes`, `out`). OUT Tubigs can't be rescued (`can_be_rescued`) or
  self-thaw; solo OUT ends the round; bots stop lurking next to them.
- Pause menu: `settings_panel.gd` `open_menu()` adds HELP (How to Play
  window inside the panel) and LEAVE; `maze_game.gd` `_on_pause_pressed()`,
  `_open_menu()`, `_on_menu_closed()`. LAN players get settings + HELP only.
- Controls layout choice: `GameState.swap_controls` (saved as
  `controls/swap`), mirrored in `touch_controls.gd`; Layout row with two
  buttons in Settings. Vibration row shown on every device.
- Start-of-round yellow captions removed.
- Tests: `test_leave.gd` and `test_lan12.gd` updated for the removed nodes
  (`_can_leave_now()`, `frozen_summary()`).

### 1.2.0 — Quiz Avenue update (version code 4)

- Renamed to **Sili-Tubig: Quiz Avenue** (window title, Android app name,
  title logo, credits). Package id, PC save folder and LAN discovery
  message unchanged so updates and saves keep working.
- Solo vs Bot progress saved per map (`data/solo_save.gd`); SOLO GAME FOUND
  window with RESUME / NEW GAME (`scenes/solo_resume_modal.gd`).
- Result screens redrawn in the store style with icons, a chalkboard stats
  table and a drop-in animation (`scenes/result_panel.gd`).
- Host, Join and TOP PLAYERS sized from the screen height for phones; one
  shared store window (`scenes/pixel_store.gd`, roof and awning pieces from
  `tools/art/make_store_parts.py`).
- Name card and CHANGE PLAYER NAME window on the title screen.
- Online play across networks: PLAY ONLINE (room code) in HOST A GAME and an
  ONLINE ROOM CODE box in JOIN A GAME, through the relay in `server/relay/`
  (`autoloads/relay_peer.gd`, `data/online_config.gd`). Shown once a relay
  address is set.

## Authorized assets

- **Title background (until v1.0; no longer in the game):** "Sunset in the city background" by **inbevel13**,
  downloaded from Freepik under the **Freepik Premium license**: free to use
  in personal and commercial projects and to modify; it may not be
  sub-licensed, resold, rented, or included in an online/offline archive or
  database (Freepik Terms of Use, sections 7 and 8:
  http://www.freepik.com/terms_of_use). The personal license certificate is
  available from the Freepik profile (https://profile.freepik.com/my_downloads).
  Credit: image by inbevel13 on Freepik.
- **City tiles:** "Simple 32x32 City Tileset" by **Acxa Rmz**
  (https://acxaonpixelia.itch.io/simple-32x32-city-tileset). The maze tiles in
  `assets/walls/city_atlas.png` are cut and combined from it (curbs, roof
  edges, shop/apartment fronts, hedges) by `tools/art/reskin_city.py`.
  Page terms (read 2026-11-21): personal and commercial use in your own games and
  editing allowed; reselling or redistributing the files not allowed; credit appreciated.
- **Characters:** **Eris Esra's character template v4.1** (16x32). The Sili
  and Tubig outfits in `assets/characters/*_sheet.png` were painted onto the
  template by `tools/art/make_characters.py`.
- **Props, scroll, buttons and store windows** (jeepney, tricycle, post,
  Halo-Halo coolers, Bicol Express pepper, ice block, store roof and awning
  pieces, water drop, name-card icons) were made for this project with
  Python scripts (`tools/art/make_props.py`, `make_ui.py`,
  `make_store_parts.py`, `make_profile_ui.py`).
- **Audio** (`assets/audio/`, 11 MP3 files: title music, answering loop,
  button click, game start, correct, wrong, help alert, Sili nearby,
  game over, win, lose): collected during development; the original sources,
  authors and licenses were not recorded (disclosed in `CREDITS.md` as audio of
  unverified origin, to be replaced before any public release).
- **Fonts:** a 5x7 pixel font drawn for this game
  (`assets/fonts/pixel5x7.fnt`, made by `tools/art/make_pixel_font.py`) for
  window titles, code-drawn buttons and the result screens; Godot's default
  font for body text. Text inside the PNG buttons is drawn pixel by pixel by
  `tools/art/make_ui.py`.
- **Questions** are original, written for this game.
- If art from the group project is added later, carry forward the
  attribution in the group repo's `CREDITS.md` (EsriEsra, LimeZu, Crusenho,
  Yūki — CC BY-SA 4.0).

## Development assistance

Claude (Anthropic) was used to help design and write the maze, LAN
networking, question, help-request and leaderboard scripts, generate the
starter art, test the game with multiple instances, and draft
documentation.

## Next development steps

- Test on real phones
- Reconnect support
- Filipino voice callouts from the group game; key rebinding
- More mazes and questions (e.g. Cagayan Valley culture)
