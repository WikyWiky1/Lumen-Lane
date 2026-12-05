# Lumen Lane

A calm, glowing roll-ball arcade game for your phone. Roll it up the lane, hop the ramp, and drop it in the rings.

**Play:** https://wikywiky1.github.io/Lumen-Lane/

## How to play
- **Touch and hold** the ball. It follows your finger near the foul line.
- **Flick** it up the lane. It rolls exactly where you flick it, and a faster flick means a harder roll.
- Flick too hard and it flies off the machine. Too soft and it rolls back for a free re-roll.
- Desktop: click, drag and flick with the mouse.

## Modes
- **Classic**: 9 balls, highest score wins
- **60 Second Rush**: roll as many as you can
- **Endless**: no limits, just roll

## Scoring
Rings are worth 10, 20, 30, 40 and 50 (the small center hole). The two top corner holes are worth 100. Anything that lands in the target but misses the rings drops into the 10 trough. Falling short, gutter balls and fly-offs score 0.

## Tech
A single `index.html`. Rendering uses [three.js](https://threejs.org), loaded from a CDN, with bloom post-processing. The ball physics engine is custom: sphere-vs-signed-distance collision, with rolling friction and spin. All sound is synthesized with the Web Audio API.

---
A WikyWiky Studios game.