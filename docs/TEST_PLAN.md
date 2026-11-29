# Test Plan, Traceability, Defects and Acceptance (AS3 Milestone)

## 1. Build and environment

| Item | Value |
|---|---|
| Build | 1.3.5 (Android version code 9), commit 5c007be, tag v1.3.5, APK `build/SiliTubig_QuizAvenue_v1.3.5.apk` (last build tested on the phone: 1.3.4, d6a3693) |
| Development PC | Windows 11 Home, NVIDIA GeForce MX250, Godot 4.7.2-stable |
| Target devices | TECNO Spark 30C (model KL5), Android 14, 720×1600 screen; Windows 11 PC |
| Phone evidence | Screen recordings of 2026-11-24 in the student's evidence folders (Week_15: d10, ip, p1, p2, a, b, c; Week_17: ci, clean_install, perf) (listed in §3, "Phone checks", and in `RELEASE_CHECKLIST.md` §3) |
| Network | Phone hotspot or home Wi-Fi, UDP ports 7777 (game) and 7778 (discovery) allowed |

**Acceptance criteria (release candidate):** all critical paths below pass on a phone; no open
defect that loses data, blocks finishing a round, shows another player's data, or crashes repeatedly.

## 2. Requirements-to-test traceability matrix

| Req | Requirement | Test cases |
|---|---|---|
| R1 | Title screen, How to Play, Credits, version shown | TC-01, TC-02 |
| R2 | Solo vs Bot: 4 rounds, win → next, lose → retry, best round saved | TC-03, TC-04 |
| R3 | LAN host / join, 2–6 players, 7th refused | TC-05, TC-06 |
| R4 | Movement on keyboard and touch (joystick, RUN, USE; joystick only on touch devices) | TC-07, TC-08, U-06 |
| R5 | Scroll questions, help request, Tubig win | TC-09, TC-10 |
| R6 | Tag → freeze; all frozen or time up → Sili wins; 3 hearts, OUT on the 3rd freeze | TC-11, TC-12, H-03…H-06 |
| R7 | Buhos-Tubig rescue quiz | TC-13 |
| R8 | Huling Hirit self-thaw | TC-14 |
| R9 | Power-up stations: random spots inside the maze, used with E / USE; shield, turbo, gate | TC-15, TC-16, TC-17, TC-18, TC-19 |
| R10 | Bot behaviour by difficulty | TC-20 |
| R11 | Pause menu (Esc / button) with settings, HELP, LEAVE; settings saved (incl. controls layout); pause on app background | TC-21, TC-22, TC-23, H-07…H-10 |
| R12 | Player data: name rules, leaderboard, tamper check, reset | DT-01 … DT-10 (`DATA_AND_SECURITY.md`) |
| R13 | Error handling: host leaves, wrong IP, player leaves; LEAVE rules (pause menu) | TC-24, TC-25, TC-27, TC-28 |
| R14 | Performance: steady 60 FPS on the target phone | TC-26 (`PERFORMANCE.md`) |
| R15 | HUD matches the sketch: score + hearts top left, round + clock top centre, MAPA + pause top right; no start caption | H-01, H-02 |

## 3. Test cases and results

Automated scripts are in `tools/tests/` (run with `godot --headless --path . --script tools/tests/<file>`).
"Executed (AI)" means Claude ran the script on the development PC on 2026-11-10 while developing;
these results are real but are **not** phone tests. Repeat them yourself and add your phone results.

| ID | Steps | Expected | Actual | Status |
|---|---|---|---|---|
| TC-01 | Open the game; press HOW TO PLAY, CREDITS; close with ✕/Esc | Windows open and close; version "v1.3.5" bottom left | Screenshots 1280×720 (`tools/tests/shot_ui.gd`): all windows render. Phone: title with PLAY, HOW TO PLAY, LEADERBOARD, CREDITS, QUIT and "v1.3.4" after a clean install (`ci.mp4`) | Pass (PC + phone, v1.3.4) |
| TC-02 | Change player name to an invalid value | Error message, name not saved | DT-01…04 | Executed (AI): Pass |
| TC-03 | Solo Round 4: Tubig stands still | Bots tag; 2 Huling Hirit tries; then "SILI WINS…", button "Retry Round 4" | As expected (`sim_solo.gd`, SIM_ROUND=4) | Executed (AI): Pass |
| TC-04 | Win a solo round | "Next Round" button; best round saved and shown in PLAY window | End panel "Next Round" seen in screenshot test; best-round display not yet checked by hand | Partly executed |
| TC-05 | Host + 2 joiners on one PC (multiple instances) | All see each other; START works | Tested in v1.0 (PROJECT_STATE test runs) | Re-test on phones |
| TC-06 | 7th player joins | Refused | Not re-tested since v1.0 | Not run |
| TC-07 | Keyboard: WASD, Shift, E | Moves, sprints, uses station | E opens station quiz (`sim_e.gd`) | Executed (AI): Pass |
| TC-08 | Phone: joystick, RUN, USE button next to a cooler | USE appears only near a station; tap opens quiz | Phone: joystick and RUN move the Tubig; USE shows next to the Buko Pandan cooler ("tap USE" label), the quiz opens and the Yelo Shield starts (`perf.mp4`) | Pass (phone, v1.3.4) |
| TC-09 | Pick up a scroll, answer correctly | Count goes up; popup TAMA! | Phone, Solo Round 1: scroll quiz (A–D, 15 s timer), TAMA! popup "Answer: Ifugao", count 3/6 → 5/6 during the clip (`perf.mp4`) | Pass (phone, v1.3.4) |
| TC-10 | 2 Tubigs: ask for help, teammate says YES | Question moves to helper | Tested in v1.0 | Re-test |
| TC-11 | Sili touches Tubig | Ice block, "SAVE name!" | Seen in screenshot test | Executed (AI): Pass |
| TC-12 | All Tubigs frozen (team game) | "SILI WINS! ALL TUBIG FROZEN" | Tested in v1.0 | Re-test |
| TC-13 | 3 players: Ana frozen, I touch her and answer correctly | Ana freed, my rescues +1 | As expected (`sim_team.gd`) | Executed (AI): Pass |
| TC-14 | Solo: get tagged, answer 2 hard questions | Thawed, 2 s safety | As expected (`sim_solo.gd`) | Executed (AI): Pass |
| TC-15 | Start 2 rounds; list station cells | All inside the maze (≥2 cells from edge), on road, not under a scroll, different each round | As expected, 2 runs (`sim_e.gd`) | Executed (AI): Pass |
| TC-16 | Walk over a cooler without pressing E | No question | No question | Executed (AI): Pass |
| TC-17 | Press E on a cooler, answer correctly | Yelo Shield ~10 s; cooler rests 20 s | PC: shield 8.9 s left, rest 19 s when checked. Phone: "YELO SHIELD 10s" counting down to 4s, bubble around the Tubig (`perf.mp4`) | Pass (PC + phone) |
| TC-18 | Bot tags a shielded Tubig | Tag blocked, Sili extinguished 5 s | Stun 4.9 s | Executed (AI): Pass |
| TC-19 | Press E next to a Kalamansi gate, answer correctly | Moved to the other side | Cell (20,6) as expected | Executed (AI): Pass |
| TC-20 | Rounds 3–4 bots | Bots use peppers, retry after a wrong bugtong, tag | Seen in real-time runs | Executed (AI): Pass |
| TC-21 | Pause button / Esc as host | Everyone paused, timers stop; pause menu opens; closing it resumes | Solo: paused + menu open, closed → PLAYING (`shot_hud.gd`, 2026-11-24); LAN not run | Executed (AI): Pass (solo) |
| TC-22 | Change settings, restart the app | Settings kept | Not run yet (v1.0 tested audio) | Not run |
| TC-23 | Phone: go to home screen mid-round | Round paused on return | Not run | Phone test needed |
| TC-24 | Host closes the game mid-round | Clients return to title with "The host left the game." | Tested in an earlier version | Re-test |
| TC-25 | Join with a wrong IP | "Could not connect…" message | Phone: 192.168.43.1 with no host → "Connecting…", then "Could not connect. Check the IP and that you are on the same Wi-Fi/hotspot" (`ip.mp4` v1.3.3, `b.mp4` v1.3.4) | Pass (phone) |
| TC-27 | Solo: pause menu → LEAVE → LEAVE GAME? → LEAVE | Title screen | Phone v1.3.4: pause menu → LEAVE → LEAVE GAME? (STAY / LEAVE) → LEAVE → title screen, no old join error (`b.mp4`). v1.3.5 changes only the solo message ("Round N is saved…"): re-check on the 1.3.5 APK | Pass (phone, v1.3.4) |
| TC-28 | LAN, 2 instances on one PC: client taps LEAVE mid-round; host leaves mid-round | Client button locked with message; host warned that the game ends for everyone; client sees "GAME OVER — THE HOST LEFT" with Main Menu | As expected (`test_leave.gd`, ROLE=host + ROLE=client, real time) | Executed (AI): Pass |
| TC-26 | 60 s Solo Round 4 performance scenario | ≥ 55 FPS average on the phone | PC: 59–60 FPS (see `PERFORMANCE.md`) | Phone test needed |

### v1.2 checks (executed by Claude (AI), 2026-11-17, development PC, Godot 4.7.2)

Scripts: `tools/tests/test_v12.gd` (solo, `--fixed-fps 60`), `test_ui12.gd`
(title screen, `SILITUBIG_MOBILE_UI=0/1`), `test_lan12.gd` (real-time LAN with
several copies on one PC), `check_questions.py`.

| ID | Check | Result |
|---|---|---|
| V-01…V-04 | Role reveal + round line; READY with full clock; no movement before GO; GO after the countdown | Pass |
| V-05…V-11 | QUIZ heading, A–D badges, key A answers, check / X marks before the popup, movement blocked until keys let go, popup after ~0.9 s, host waits while it is open, key closes it and play resumes | Pass |
| V-12 | Headings: HULING HIRIT 1/2, BUHOS-TUBIG, BUGTONG, KALAMANSI GATE, cooler flavor | Pass |
| V-13…V-15, V-19 | LEAVE GAME?: opens, solo pauses, touch blocked, solo message; Esc = STAY resumes; LEAVE → title | Pass |
| V-16…V-18 | 49 general questions without repeats; new cycle doesn't start with the last one; pool of 3 reshuffles cleanly | Pass |
| U-01…U-07 | Finger drag (phone mode) / wheel (desktop) scrolls Credits and How to Play to the bottom; wide scrollbar; platform-only texts; joystick switch only in phone mode | Pass |
| L-2 | 2 players: both Tubig + Bot Labuyo on both devices; Frozen 0/2 → 1/2; round 2:40; no bot on the leaderboard | Pass |
| L-3 | 3 players: 1 human Sili, no bot; GO within 11 ms on all copies | Pass |
| L-5 | 5 players: 2 Silis + 3 Tubigs; round 2:20; GO within 15 ms on all copies | Pass |
| Q | `check_questions.py`: no exact duplicates; 2 bugtong choices that could also be right were replaced (Paniki → Lobo, Gripo → Kaldero) | Done |

Screenshots of the intro, quiz, feedback, result popups and leave window at
2400×1080 (phone mode), 1920×1080 and 1024×768 were checked. **Not tested:**
a real phone (touch, safe area, vibration), 6 players, the 12 s slow-device
drop, Help hand-off during the countdown.

### v1.3 checks (executed by Claude (AI), 2026-11-24, development PC, Godot 4.7.2)

Scripts: `tools/tests/sim_solo.gd` (bot game, no script errors),
`tools/tests/shot_hud.gd` (H-01, H-02, H-07, H-08) and `tools/tests/test_hearts.gd`
(H-03…H-06, H-09), at 2340×1080 phone mode (`SILITUBIG_MOBILE_UI=1`) and 1280×720 desktop.
These are PC results, **not** phone tests.

| ID | Check | Expected | Result |
|---|---|---|---|
| H-01 | HUD layout | Scroll icon + `0/6` and name + 3 hearts top left; `Easy vs 1 Bot` + `2:59` top centre; MAPA + pause button top right; no dark bar | Pass (phone + desktop screenshots) |
| H-02 | Round start | No yellow caption at the bottom when the round starts | Pass |
| H-03 | 1st freeze | 2 hearts left, icy blue; can be rescued | Pass (hearts=2, rescuable=true) |
| H-04 | 2nd freeze after a thaw | 1 heart left | Pass (hearts=1) |
| H-05 | 3rd freeze | 0 hearts, OUT, can't be rescued, label "Stef is OUT", name grey "Stef OUT" | Pass |
| H-06 | Solo OUT | Round ends "SILI WINS! STEF IS OUT" | Pass |
| H-07 | Pause button (solo) | Round PAUSED, menu with settings + HELP + LEAVE; ✕ → PLAYING | Pass |
| H-08 | HELP | How to Play window opens over the menu; BACK / Esc returns to the menu | Pass |
| H-09 | Controls layout | Two Layout buttons, chosen one gold; choice saved (`swap_controls`); controls text says left / right half | Pass (desktop run; phone: layout buttons and "right half" text seen in `c.mp4`, v1.3.4) |
| H-10 | Vibration row | Visible on phone mode; visible but greyed out on desktop ("phones and tablets only") | Pass |

**Not tested:** playing a round with the swapped layout on the phone, LAN host pause showing the
settings + HELP window on clients, hearts with several Tubigs over LAN.

## 4. Defect log

| ID | Severity | Found | Steps to reproduce | Expected | Actual (before fix) | Fix | Status |
|---|---|---|---|---|---|---|---|
| D-01 | High | 2026-11-10, `sim_solo.gd` | Solo Round 4, get tagged, thaw | Bots wait a few steps away | All 3 bots stood on the frozen Tubig and tagged again as soon as the 2 s safety ended | Bots keep a "lurk distance" from untaggable Tubig (`bot_sili.gd`) | Fixed, re-run passed |
| D-02 | Medium | 2026-11-10, `sim_e.gd` | Start a round after stations were moved inside the maze | 2+ Kalamansi gates | Only 1 gate (spacing rule too strict) | Gate spacing 3 cells from stations, 5 between gates | Fixed, 2 gates |
| D-03 | Medium | 2026-11-10, screenshot | Open the title screen | Sharp pixel buttons | Buttons blurred (title forced smooth filtering) | Title uses nearest filtering; logo stays smooth | Fixed |
| D-04 | Medium | 2026-11-10, review | Export APK and get tagged on a phone | Phone vibrates | Android needs the VIBRATE permission, which was off | `permissions/vibrate=true` in `export_presets.cfg` | Fixed; verify on phone |
| D-05 | Low | 2026-11-10, review | Edit `leaderboard.cfg` by hand | Edit is detected | Edited numbers were trusted | Checksum + reset (DT-08) | Fixed |
| D-06 | Low | 2026-11-24, screenshot (phone mode) | Open the pause menu on a 2340×1080 phone screen | Settings list readable above HELP / LEAVE | Stacked HELP and LEAVE left room for only ~3 settings rows | HELP and LEAVE side by side | Fixed |
| D-07 | Low | 2026-11-24, student review | Look at the hearts row in the HUD | Hearts right after the name | Wide fixed name column left a big gap | Name column = width of the longest name | Fixed |
| D-08 | Low | 2026-11-24, phone (AI-run adb test) | Rename, then Settings > Reset my data > confirm, look at the title card | Card shows "Player" at once | Old name stayed until the game was restarted (settings panel called a title function that did not exist) | `GameState.data_reset` signal; title card refreshes on it | Fixed in v1.3.4, verified on phone |
| D-09 | Low | 2026-11-24, phone (AI-run adb test) | Join with a wrong IP, CANCEL, play Solo, LEAVE | Title screen without old messages | "Could not connect..." shown again on the title, 3 lines, last line over the menu frame | Join/Host window clears the error when closed; title error label max 2 lines with "..." | Fixed in v1.3.4, verified on phone (stale message) and PC phone-mode screenshot (2-line cap) |
| D-10 | High | 2026-11-24, phone (AI-run adb test) | Join > type `192.168.43.1` on the phone keyboard | All dots typed | Number keyboard allowed only one "." | URL keyboard for the IP box | Fixed in v1.3.1, verified on phone (v1.3.2, v1.3.3) |
| D-11 | Medium | 2026-11-24, phone (AI-run adb test) | Rename > delete "Player" > type a 7+ letter name | Up to 12 letters | Only 6 letters fit (Android keyboard counted the deleted "Player" against the 12 limit) | Keyboard opened on an empty field, then the saved name is filled in | Fixed in v1.3.3, verified on phone |
| D-12 | Low | 2026-11-29, code review | Compare the name limit in the title-screen box and in `GameState` | One limit | Box allowed 12 letters, `NAME_MAX` and the docs said 16 (a LAN name of 13–16 letters was accepted) | `NAME_MAX = 12`; DT-03 uses a 13-letter name; docs updated | Fixed in v1.3.5; re-run DT-01…DT-06 |

Earlier defects and fixes (v1.0): see `PROJECT_STATE.md` §10 (29 entries).

### v1.3.5 checks (2026-11-29, code changes; to run in Godot and on the 1.3.5 APK)

| ID | Check | Expected | Result |
|---|---|---|---|
| DT-01…DT-06 | Name rules with `NAME_MAX = 12` (D-12) | 11-letter "Stef Cerezo" accepted; 13-letter name rejected; symbols rejected; LAN names cleaned and cut to 12 | *run `tools/tests/test_data.gd`* |
| V-14 | Solo LEAVE GAME? message | "Round N is saved. Come back and tap RESUME to try it again." | *run `tools/tests/test_v12.gd`* |
| TC-27 | Solo leave on the phone, then RESUME on the title | Title screen; SOLO GAME FOUND offers RESUME at the same round (from Round 2 on) | *phone, 1.3.5 APK* |

### Phone checks (recorded 2026-11-24, screen recordings)

| Clip | Build | What it shows | Tests |
|---|---|---|---|
| `d10.mp4` | 1.2.0 | IP box opens a number keyboard; only one "." can be typed → "192.168431", "Invalid address" | D-10 before |
| `ip.mp4` | 1.3.3 | IP box opens the full keyboard; "192.168.43.1" typed; Connecting… then "Could not connect…" | D-10 after, TC-25 |
| `p1.mp4` | 1.3.3 | Rename: "Player" deleted, "tester" typed and saved; card shows "tester..." | D-11 |
| `p2.mp4` | 1.3.3 | Reset my data → "Tap again to confirm" → card still showed the old name; old "Could not connect" message on the title | D-08, D-09 before |
| `ci.mp4` | 1.3.4 | Home screen 10:38 PM → install → launch → title with v1.3.4 | Clean install, TC-01 |
| `a.mp4` | 1.3.4 | Rename opens on an empty "Enter your name" field; 11+ letters typed ("testernumbe…") | D-11 re-test, DT-01 |
| `b.mp4` | 1.3.4 | Wrong IP → Could not connect → CANCEL; Solo → pause → LEAVE GAME? → LEAVE → clean title | D-09 after, TC-25, TC-27 |
| `c.mp4` | 1.3.4 | Settings: Layout swap ("Joystick left / RUN-USE right"), help text changes to "right half"; Reset my data → "Data cleared" → card shows "Player" | H-09, D-08 after, DT-10 |
| `perf.mp4` | 1.3.4 | Solo Round 1 (Easy vs 1 Bot): HUD, joystick, RUN, USE at a cooler, Yelo Shield, scroll quiz, TAMA! popup, 5/6 at 2:19 | TC-08, TC-09, TC-17, H-01 |

Not in any clip yet: a round played to the WIN / LOSE panel, a LAN game between two phones, TC-23 (home screen mid-round), vibration.

## 5. Acceptance summary (to complete)

| Passed | Failed | Blocked | Not run |
|---|---|---|---|
| *count after your phone tests* | | | |

*Ready for optimization?* Write your decision and the evidence for it here.
