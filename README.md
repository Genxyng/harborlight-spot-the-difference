# Harborlight — Spot the Difference

A complete, original spot-the-difference game that plays offline in a desktop
browser from static files. Open `game/index.html` — no network, no build step.

Three hand-drawn harbor scenes (Dawn Harbor, Noon Market Pier, Dusk
Lighthouse), each rendered from canvas primitives, with seven differences per
level: sun size, a missing sail, a dark lamp, a vanished gull, flag color,
missing crates, a lit window, awning stripes, a renamed sign, a missing cat,
a lighthouse beam, an extra star, and more.

Features: click either picture, red ring markers on found differences, a
found/remaining counter, timer, mistake counter, a pulsing hint ring,
WebAudio chimes, keyboard shortcuts (H hint, N next, R restart), and a win
state per harbor.

Entry for the make.fun bounty "Make the best spot the difference game"
(free to enter, $100 USDC, 50 places paid, ends 16 Dec 2026 04:00 UTC).
`main.ts` copies `game/` and `screenshots/` into the output directory.
