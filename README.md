# LodeSprinter 3D

A first-person 3D take on the classic dig-and-dodge platformer. Collect every gold bar, dig holes to trap the guards, then climb the escape ladder that appears on the top floor.

**Play:** https://scottyates.github.io/LodeSprinter/

## Controls

| Key | Action |
|---|---|
| W A S D / arrows | Move |
| Mouse | Look (click to capture the pointer) |
| Click / E | Dig the brick you're aiming at (see Digging) |
| Space | Climb up a ladder |
| Shift / C | Climb down / let go of a rope |
| R | Restart the round (costs a life) |
| Esc | Pause |

## Digging

There's one dig button. What it does depends on where you aim:

- **The floor next to you:** dig down. This makes a trap, or a hole to drop through to the floor below.
- **A brick wall next to you, aimed low:** tunnel straight through it.
- **A brick wall next to you, aimed high:** carve it into a ramp up to the next level, for example to climb out of a hole. If there's no room above, you tunnel instead.

The targeted brick is outlined in green (dig down), orange (tunnel) or blue (ramp), and a hint under the crosshair says what a click will do.

Dug bricks grow back after about 5 seconds. If you're inside a hole or tunnel when it refills, you're buried. On a ramp you're pushed out on top if you're at least halfway up, and buried if you're lower. Guards that walk over a hole, tunnel or ramp fall in and get trapped.

## Guard rules

- Each guard patrols its own floor and never uses ladders.
- Guards see only in a cone in front of them (shown as light on the floor); walls and pillars block it. They also hear you within about one cell.
- When a guard spots you it freezes for a moment, then chases. Chasers are slower than you.
- Stay out of sight for 3 seconds and the guard searches where it last saw you, then goes back to patrolling.
- A guard that falls into a dug hole is trapped; if the hole refills first, it's buried and respawns later.

## Levels

| # | Level | Floors | Idea |
|---|---|---|---|
| 1 | The Cellar | 3 | The basics: ladders, ropes and digging traps |
| 2 | The Well | 4 | Floors stacked around an open shaft, with ropes across it |
| 3 | Crossfire Halls | 2 | Long corridors watched by guards; some floor bricks are false |
| 4 | Dig Down | 3 | You start at the top and have to dig through the floors to reach the gold |
| 5 | The Gauntlet | 3 | Pits, false floors and ten guards |

Any level can be picked from the title or pause screen. After the last level the game loops, and guards see farther and run faster each lap.

### Level format

Levels live in the `LEVELS` array in `index.html`. Each one has a `storeys` list (one map per floor, bottom first) and a `slabs` list (the floor under each storey; `slabs[0]` is `null` because the ground floor is always solid brick).

| Char | In a slab | In a storey |
|---|---|---|
| `#` | brick (diggable) | |
| `@` | stone | stone pillar |
| `#` | | brick wall, 2 high (you can tunnel through it) |
| `.` | gap | empty |
| `~` | false brick (you fall through) | |
| `P` | | player start |
| `G` | | guard |
| `$` | | gold |
| `H` | | ladder (continues through the slab above) |
| `-` | | rope |
| `%` | | rope with gold on it |
| `S` | | hidden escape ladder; top floor only, appears when all gold is collected |

## Running locally

It's a single `index.html` with no build step. Open it in a browser, or serve the folder:

```
python3 -m http.server
```

Three.js r128 and its post-processing scripts load from CDNs.
