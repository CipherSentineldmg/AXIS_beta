# AXIS: Anima Engine — Development log

A public record of how Axis was built: decisions, problems and how they were solved. The source code is private; this log is not.

## Approach
- A single-file app (HTML, CSS, vanilla JavaScript) until the Android packaging step, to keep the project simple to reason about and avoid dependency sprawl.
- Change only what was asked. Every change is validated before it is delivered.
- Free, no account, no ads, no tracking. Data stays on the device.

## What exists
- **Profile and onboarding**: psychological quiz, archetype, inner antagonist ("boss"), chosen values.
- **Core loop**: daily missions with timers, focus sessions, a journal with quality scoring (minimum length, random-text detection), XP, levels, streaks.
- **Skill tree**: 15 skills across 5 archetype branches, with unlock rules per branch.
- **Adaptive audio** (Web Audio API): a heartbeat that speeds up in the last minute of a timer, with a texture that changes as urgency rises.
- **Narrator**: written voice lines per archetype and boss, with an optional AI-generated layer (Gemini API) that falls back to the written lines when offline.
- **Discipline mechanics**: a daily reminder at 8:00 (local notification), progressive XP penalty for missed days, and a full progression reset after 11 days of absence.
- **Interface**: HUD-style design (segmented XP ring, chevron bars, hexagonal skill icons, bevelled cards), a single "next action" button, haptic feedback on taps.
- **Delivery**: web app (PWA) and Android APK (Capacitor), beta 0.1 published December 11, 2026.

## Timeline (late 2026)
| Date | Step |
|---|---|
| Nov 11 | Stats screen becomes a normal tab; "next action" card; haptic feedback; daily reminders; absence penalty and 11-day reset; new logo |
| Dec 6 | Installed on a real device: launcher icon, header logo, XP ring. HUD design, lots 1 and 2 |
| Dec 7 | Daily reminder confirmed on a real device. Public beta site published (privacy policy, terms) |
| Dec 10 | Return screen (reset / penalty) fixed so the message stays on screen |
| Dec 11 | Signed APK built, SHA-256 fingerprint verified, beta 0.1 released |

## Problems and solutions
- **Stats panel shifted off-screen.** A `translate(-50%, -50%)` kept applying after the opening animation ended (`animation-fill-mode: forwards`). Removed from the keyframes; Stats then became a regular tab.
- **Launcher icon did not change.** The web manifest only controls the web app. The Android icon is generated separately in Android Studio.
- **`cap sync` failed ("must contain an index.html").** The web folder must contain a file named exactly `index.html`.
- **Reset message never visible.** It was shown as a toast and immediately replaced by another toast. Replaced by a full-screen notice that stays until dismissed. A global `body > *` rule also forced `position: relative`, so the notice had to be targeted by ID to win on specificity.
- **Duplicate folder committed by mistake.** Detected during a repository review, compared file by file against the original, then removed from version control.
- **Secrets.** An API key placeholder is used in the code; the repository history was searched for key patterns before anything was made public.

## Design decisions
- The 11-day reset is deliberate, to push discipline over comfort. The beta is meant to show whether it is too harsh; it will be reviewed after at least 5 testers' feedback.
- The existing blue/purple palette was kept; only the technical HUD style was taken from the reference images.
- Code stays in a private repository; the public repository carries the site, the privacy policy, the terms and the APK releases.

## Next
- Collect feedback during the 30-day beta (Dec 11, 2026 – Jan 10, 2027).
- Google Play release, after the beta.
- Later: native background timers, audio narration, a modular code structure.

Contact: charles.soc@proton.me
