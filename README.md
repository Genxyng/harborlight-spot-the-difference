# Harborlight Spot the Difference

[![make.fun bounty](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/Genxyng/harborlight-spot-the-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/Genxyng/harborlight-spot-the-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)

Harborlight is an original spot-the-difference game that runs offline in a
desktop browser from static files. Just open `game/index.html`. There is no
network request and nothing to build first.

You get three hand-drawn harbor scenes. Dawn Harbor comes first, then Noon
Market Pier, and Dusk Lighthouse last. Every scene is rendered from canvas
primitives and hides seven differences. A sun changes size. A sail goes
missing. Somewhere a lamp goes dark, a gull vanishes, and a flag changes
color. You will also run into missing crates, a lit window, awning stripes, a
renamed sign, a missing cat, a lighthouse beam, an extra star, and more.

Click either picture when you spot something. Found differences get a red
ring, and the counter keeps track of how many you have found and how many are
left. There is a timer too, plus a mistake counter for wrong clicks. Stuck?
The hint ring pulses around one difference you have not found yet, and small
WebAudio chimes answer your clicks. The H key asks for a hint, N moves to the
next harbor, and R restarts the level. Clear all seven in a harbor and the
game tells you that harbor is done.

That is really all there is to playing it. Compare the two pictures, click
each change you find in either one, and finish the level before moving on to
the next harbor.

This game is an entry for the make.fun bounty
["Make the best spot the difference game"](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400).
Entry is free, with $100 USDC paid across 50 places, and it ends 16 Dec 2026
at 04:00 UTC. The `main.ts` file copies `game/` and `screenshots/` into the
output directory and writes the entry dossier.
