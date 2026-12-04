# LodeSprinter 3D

A first-person 3D take on the classic dig-and-dodge platformer. Collect every gold bar, dig holes to trap the guards, then climb the escape ladder that appears on the top floor.

**Play:** https://scottyates.github.io/lodesprinter/

## Controls

| Key | Action |
|---|---|
| W A S D / arrows | Move |
| Mouse | Look (click to capture the pointer) |
| Click / E | Dig the brick one step ahead, at your feet |
| Space | Climb up a ladder |
| Shift / C | Climb down / let go of a rope |
| R | Restart the round (costs a life) |
| Esc | Pause |

## Guard rules

- Each guard patrols its own floor and never uses ladders.
- Guards see only in a cone in front of them (shown as light on the floor); walls and pillars block it. They also hear you within about one cell.
- When a guard spots you it freezes for a moment, then chases. Chasers are slower than you.
- Stay out of sight for 3 seconds and the guard searches where it last saw you, then goes back to patrolling.
- A guard that falls into a dug hole is trapped; if the hole refills first, it's buried and respawns later.

## Running locally

It's a single `index.html` with no build step. Open it in a browser, or serve the folder:

```
python3 -m http.server
```

Three.js r128 and its post-processing scripts load from CDNs.
