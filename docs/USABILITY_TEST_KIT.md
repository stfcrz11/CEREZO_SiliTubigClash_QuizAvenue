# Usability and Accessibility Test Kit (PT6)

Use this kit with **at least 3 testers who did not build the game**. Do not coach them
through the interface. Record what you see; don't write down your opinion as if it were a
finding. Don't collect names: use P1, P2, P3.

## 1. Briefing and consent (read aloud)

> "I'm testing my phone game, not you. There are no wrong moves. Please think aloud. I won't
> help unless you are stuck for a long time. I'll write notes and may take screenshots of the
> screen only, not your face. You can stop at any time. Is that OK?"

Record: consent yes/no, tester code, age group only if needed (e.g. 18–24), has played sili-tubig before (yes/no).

## 2. Tasks

| Task | What the tester must do | Success means |
|---|---|---|
| T1 Onboarding | From the title screen, find out how to play and start Solo vs Bot | Reaches the maze without help |
| T2 Core loop | Find a "?" scroll and answer it | Opens and answers a question |
| T3 Power-up | Use a Halo-Halo cooler (press E / tap USE) | Gets the Yelo Shield |
| T4 Settings and pause | Turn the music down, then pause and resume | Both done |
| T5 Recovery | After being frozen, get unfrozen (Huling Hirit) or retry the round | Continues playing |

## 3. Observation sheet (one per tester)

| Task | Done? (Y / with help / N) | Time (s) | Errors / hesitations | Asked for help? | Tester's words |
|---|---|---|---|---|---|
| T1 | | | | | |
| T2 | | | | | |
| T3 | | | | | |
| T4 | | | | | |
| T5 | | | | | |

Closing questions: What was confusing? What was fun? Was any text hard to read? Did the
controls feel OK on the phone?

## 4. Accessibility checklist (check on the phone)

| Item | How to check | Result |
|---|---|---|
| Text size readable at arm's length | Questions, HUD, name tags | |
| Contrast | Yellow/white text on dark panels; red warning text | |
| Not colour-only | Roles also shown by name tags, warnings have text, minimap squares also have labels in game | |
| Touch targets ≥ 44 px | Answer buttons, RUN, USE, pause, ✕ | |
| Alternative feedback | Sound + text + vibration on tag / answer | |
| Volume control | Settings: music and sound separately | |
| Pause | Pause button → pause menu (settings, HELP, LEAVE) + auto-pause when leaving the app | |
| Game pace | 15 s / 10–12 s answer timers; is it enough for slower readers? | |
| Input | Joystick on the right half; is it usable left-handed? | |

## 5. Findings matrix

Playtest on builds **v1.1.0** (commit 45e5758) and **v1.2.0** (tag v1.2.0, a601716), 3 testers
(P1–P3) who did not build the game, TECNO Spark 30C (KL5, Android 14, 720×1600), LAN and Solo vs Bot. Observation sheets:
the student's evidence folder (one sheet per tester). Severity: **High** = blocks or loses a
core action (answering, joining); **Medium** = information missed, play continues.

| # | Finding (observed) | Testers | Severity | Change made | Commit | Re-test result |
|---|---|---|---|---|---|---|
| F1 | Answering was hard on the phone: the quiz showed 4 full-width numbered bars (1–4) and the time only as small text ("Time to answer: 10") | *P#* | High — answering is the core loop; a missed or wrong tap loses the question | New quiz card: A–D choices in a 2×2 grid with bigger touch targets, a time bar plus a large countdown, ✓ / ✗ marks before the result popup | 861aff6 (v1.2.0) | Phone, v1.3.4: question answered by touch, ✓ shown, TAMA! popup (`perf.mp4`) — Pass |
| F2 | The top text bar ("Questions 0/6 · Time 2:52 · Frozen 1/1") was hard to read and easy to ignore during the chase | *P#* | Medium — status missed, play continues | HUD rebuilt from the student's sketches: scroll icon + 0/6 and name + 3 hearts top left, clock top centre, MAPA + one pause button top right; dark bar removed | 1a7f5df (v1.3.0) | Phone, v1.3.4 HUD (`perf.mp4`); H-01 Pass |
| F3 | Joining by IP on the phone failed: the number keyboard allowed only one "." (192.168431 → "Invalid address") | *P#* | High — blocks joining whenever the host is not in the GAMES NEARBY list | IP box uses the full (URL) keyboard; the Join window stays above the keyboard. Reproduced and logged as D-10 | 61ee7d9 (v1.3.1) | Phone: 192.168.43.1 typed, Connecting… (`ip.mp4` v1.3.3, `b.mp4` v1.3.4) — Pass |

*P#*: write which testers hit each finding (e.g. P1, P3).

## 6. Before-and-after screenshots (student's Week 14 evidence folder, `before_after/`)

| Finding | Before | After |
|---|---|---|
| F1 quiz | `before_B_quiz_list_huling_hirit_v1.1.jpg` (numbered list, small timer text) | `after_B_quiz_card_v1.3.4.jpg` (A–D card, time bar, ✓) |
| F2 HUD | `before_A_hud_topbar_tama_v1.1.jpg`, `before_A_result_panel_v1.1.jpg` (text top bar) | `after_A_hud_v1.3.4.jpg`, `after_A_tama_popup_v1.3.4.jpg` (sketch HUD) |
| F3 IP keyboard | `before_D_join_ip_v1.2.0.jpg`, `before_D_number_keyboard_v1.2.0.jpg` (one dot only) | `after_D_full_keyboard_v1.3.3.jpg` (full keyboard with dots) |

"Before" images are phone screenshots from the playtest builds; "after" images are frames
from the phone screen recordings of 2026-11-24.
