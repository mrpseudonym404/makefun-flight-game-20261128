# Sky Courier

[![make.fun bounty](https://make.fun/badge/best-flight-game-20261126-0057.svg)](https://make.fun/bounty/best-flight-game-20261126-0057)
[![rank](https://make.fun/badge/best-flight-game-20261126-0057/mrpseudonym404/makefun-flight-game-20261128/rank.svg)](https://make.fun/bounty/best-flight-game-20261126-0057)
[![reward](https://make.fun/badge/best-flight-game-20261126-0057/mrpseudonym404/makefun-flight-game-20261128/reward.svg)](https://make.fun/bounty/best-flight-game-20261126-0057)

A one-file arcade flight game for the [make.fun best flight game bounty](https://make.fun/bounty/best-flight-game-20261126-0057). You are the valley's mail pilot: fly the courier plane across a scrolling valley, dodge storms, birds and hot-air balloons, and deliver as many packages as you can before the fuel runs out.

## How to play

- **Steer:** Arrow keys / WASD, or drag with mouse / touch. The plane banks into turns and the propeller spins faster as you climb.
- **Deliver:** fly through gold **packages (+100)** and **stars (+25)**.
- **Dodge:** **storm clouds** (with flickering lightning), **birds** and **hot-air balloons** cost a life on impact — you have 3.
- **Fuel:** it drains constantly. Grab green **fuel cans (+35)** or you glide down and crash. After a crash you get mercy fuel and keep flying until lives run out.
- **Speed:** the valley scrolls faster every second, and new hazards spawn more often. Distance itself scores points, so surviving is scoring.

Keys: **P** pause, **M** mute, **R** restart after game over, **Enter** start. Best score is saved in your browser.

## Run it

No build step, no network request, no assets — pure HTML5 canvas + WebAudio. Serve the `game/` folder with any static server and open it:

```sh
python3 -m http.server 8123 --directory game
# open http://127.0.0.1:8123/
```

Or just double-click `game/index.html` — it runs from `file://` too.
