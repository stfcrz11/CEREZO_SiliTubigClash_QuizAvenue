# Release Readiness Checklist and Evidence Index (PT7 · PA2)

Status for **v1.3.5** (2026-11-29).

## 1. Minimum game requirements (module) — status in v1.3.5

| Requirement | Where | Status |
|---|---|---|
| Title / start screen and instructions | Title screen, HOW TO PLAY | Done |
| Complete core loop with a clear goal | Maze round, scrolls, win/lose | Done |
| Mobile input + immediate feedback | Joystick, RUN, USE; sound, text popups, vibration | Done (vibration: verify on phone) |
| Win / loss / progression | Team win/lose, 4 solo rounds, best round saved | Done |
| Pause or settings + restart / retry | Pause button / Esc → pause menu (settings, HELP, LEAVE), Play Again / Retry / Next Round | Done (v1.3 pause menu) |
| Credits and acknowledgements | CREDITS button in game, `CREDITS.md`, README | Done — **audio sources still to add** |
| Player-data / service component | Local profile, leaderboard with tamper check, reset | Done |
| Error handling, stable installable build | Connection errors, damaged saves, backgrounding | Clean install of 1.3.4 recorded (`ci.mp4`); **export 1.3.5 and repeat** |

## 2. Release steps (to do)

- [ ] Fill in the audio sources in `CREDITS.md` and `docs/RESPONSIBLE_DEVELOPMENT.md`
- [x] Copy the tileset's and template's license terms into `docs/RESPONSIBLE_DEVELOPMENT.md`
- [x] Export the Android APK (Project → Export → Android) as `build/SiliTubig_QuizAvenue_v1.3.5.apk` (version 1.3.5, code 9) — 2026-11-29, 72.2 MB
- [ ] Uninstall the old app, install the new APK, run TC-01…TC-28 and H-01…H-10 on the phone (done for 1.3.4: `ci.mp4` + the clips in §3; repeat the install for 1.3.5)
- [x] Record the commit ID in README; tag the release: `git tag v1.3.5` then `git push origin v1.3.5` — `5c007be`, pushed
- [ ] Publish a GitHub Release for v1.3.5 with the APK attached as `SiliTubig_QuizAvenue.apk` (the README download link uses that name)
- [ ] Fill the acceptance summary in `TEST_PLAN.md` and the phone table in `PERFORMANCE.md`

## 3. Evidence index

| Evidence | File / location |
|---|---|
| Theme-to-Mechanics Justification, player analysis, loop diagram | `docs/THEME_AND_DESIGN.md` |
| Data inventory, data-flow diagram, security controls, data tests | `docs/DATA_AND_SECURITY.md` |
| Traceability matrix, test cases, defect log | `docs/TEST_PLAN.md` |
| Performance baseline and method | `docs/PERFORMANCE.md`, `tools/tests/perf.gd` |
| Usability protocol and findings | `docs/USABILITY_TEST_KIT.md` (fill in with your testers) |
| AI and asset disclosure | `docs/RESPONSIBLE_DEVELOPMENT.md`, `CREDITS.md` |
| User guide | `docs/USER_GUIDE.md` |
| v1.3 HUD / pause sketches (design source) | *your sketch photos — add them to the evidence folder* |
| v1.3 screenshots (HUD, pause menu, help, frozen, settings layout) | *take them on your phone; PC versions were checked by `tools/tests/shot_hud.gd`* |
| Automated tests | `tools/tests/` |
| Phone screen recordings, 2026-11-24 (TECNO Spark 30C, 1600×720; student's Week_15 and Week_17 evidence folders) | `clean_install.mp4` 9:15 PM (install + launch, v1.2.0 shown); `d10.mp4` (D-10 before: number keyboard, one dot, v1.2.0); `ip.mp4` (D-10 after, v1.3.3); `p1.mp4` (D-11 rename, v1.3.3); `p2.mp4` (D-08 reset + D-09 stale join error before fix, v1.3.3); `ci.mp4` 10:38 PM (clean install + launch, v1.3.4); `a.mp4` (12-letter rename, v1.3.4); `b.mp4` (D-09 after: wrong IP → CANCEL → solo LEAVE → clean title, v1.3.4); `c.mp4` (Layout swap + Reset my data → "Player", v1.3.4); `perf.mp4` (Solo Round 1 on the phone: scrolls, Yelo Shield, TAMA! popup, to 5/6 at 2:19, v1.3.4) |
| Weekly reflections | *your own PDFs: Lastname_Firstname_Week##_Reflection.pdf* |
| Commits | https://github.com/stfcrz11/CEREZO_SiliTubigClash_QuizAvenue/commits |
