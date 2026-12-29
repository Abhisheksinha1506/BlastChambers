# Blast Chamber

[![CI](https://github.com/Abhisheksinha1506/BlastChambers/actions/workflows/ci.yml/badge.svg)](https://github.com/Abhisheksinha1506/BlastChambers/actions/workflows/ci.yml)

**A timebomb is strapped to your body.** Grab the glowing crystal, rotate the riveted chamber by pushing the flashing arrow pads, and score in a colored goal before the clock runs out — against bots or friends on one keyboard.

A development base and playable rebuild of Blast Chamber, built from the files in the supplied archive. Version **1.0.0** (see `VERSION`).

- `docs/CONTEXT.md`: **start here.** What the original files prove, what they don't, and every assumption the project makes.
- `game/`: **the full release build.** HTML5 Canvas + vanilla JS, zero build step. Open `game/index.html` in a browser, or serve the folder (`python3 -m http.server`).
- `prototype/index.html`: the original minimal 2D prototype the full version grew from. Kept for reference.
- `reference/screens/`: the three mode help screens as PNG (originals in `reference/original/`).
- `reference/help-txt-utf8.txt`: the original `HELP.TXT`, readable.
- `reference/original/`: every supplied file, unmodified. `reference/MANIFEST.txt` has sizes and hashes.
- `reference/generated-docs/`: machine-written summaries, kept for completeness. They contain errors; see CONTEXT.md section 6.
- `tests/`: automated test suites (see below).

![BlastChambers Architecture](docs/architecture.svg)

<details>
<summary>Technical Architecture &amp; Audit Flowchart (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Entry["1. Entry & Interface (JavaScript/HTML)"]
        UI["sim.js, ui.js"]
    end
    subgraph Core["2. Audited Code Modules"]
        Logic["padSide, turnsFor, rectHit, head"]
    end
    subgraph Data["3. State, Assets & Integrations"]
        Store["Express"]
        Audit["[AUDIT] Browser localStorage state (client-only)"]
    end
    UI -->|"Invokes / Events"| Logic
    Logic -->|"Reads / Writes"| Store
    Logic -.->|"Audit Finding"| Audit
```

</details>

## The game

You have a **timebomb strapped to your body**. A glowing crystal sits in a riveted chamber that you **rotate by pushing the flashing arrow pads** on the side walls — the crystal, players and gravity all turn with it. Carry the crystal into a **colored goal** to score.

- **Solo Survivor** — a 6-stage campaign. Reach your colored goal before the clock hits zero; bot thieves steal the crystal and run. Later stages add spikes and more thieves.
- **Eliminator** — up to 4 players (humans + bots). Your own goal adds bomb time, an enemy goal drains it. Last one standing wins the round; first to the round limit wins the match.
- **Free-For-All** — same crystal rules, but you respawn after blowing up. Fewest deaths when the clock ends wins.

## Controls

| Action | Default |
|---|---|
| Player 1 move / jump | `A` `D` / `W` or `Space` (arrow keys also work in solo) |
| Player 2 move / jump | Arrow keys / `↑` (enable "Second player" on the title screen) |
| Rotate chamber | Walk into the flashing arrow pads on the side walls |
| Pause / confirm | `Esc` / `Enter` |
| Gamepads | Left stick or d-pad to move, `A`/`B` to jump (toggle in Settings) |

All bindings are rebindable in **Settings → Keyboard bindings**.

## Features

- 90° chamber rotation with gravity reorientation, coyote time, jump buffering
- Crystal carry / steal / respawn physics; tackling stuns the carrier
- Camera shake, hit-stop, particles, synthesized Web Audio SFX + adaptive music
- Bomb ticking and rising music intensity under 10 seconds
- Solo campaign with par times and persistent best times (localStorage)
- Match customization: bot count (0–3), bot difficulty, start time, rounds / match length
- Live **Debug tools** panel (Settings → Debug): every tunable from CONTEXT.md §5 is a slider
- Save data: settings, bindings, solo progress — all in `localStorage`

## Running

Zero build. Either:

```sh
open blast-chamber/game/index.html          # macOS, works from file://
python3 -m http.server -d blast-chamber/game 8080   # or serve it
```

## Tests

```sh
cd blast-chamber/tests
npm install
node headless.mjs   # 16 simulation tests, no browser needed
node e2e.mjs        # 17 Playwright tests: UI flows, all modes, edge cases
```

The e2e suite serves `game/` locally, drives the real UI, and fails on any console/page error. `BC.debugAPI` (on `window`) exposes `state()`, `step(seconds)`, and `start(mode, cfg)` for deterministic tests; `BC.sim.debug` exposes `giveCrystal`, `teleport`, `setTime`, `kill`, `forceRotate`, `setInput`.

## Architecture

Plain scripts loaded in order (no modules, so `file://` works):

| File | Role |
|---|---|
| `js/core.js` | Namespace, utils, palette, `BC.T` tunables, `BC.DIFFS`, settings persistence |
| `js/modes.js` | Stage layouts, goal/spike geometry, match info (DOM-free) |
| `js/sim.js` | **Pure simulation** — physics, rotation, crystal, combat, mode rules. No DOM; headless-testable |
| `js/ai.js` | Bot controller (think interval, aim error, tackle aggression per difficulty) |
| `js/audio.js` | Web Audio synth: SFX + adaptive music, volume buses |
| `js/input.js` | Rebindable keyboard bindings + gamepad polling |
| `js/render.js` | Canvas renderer + particles/screen shake |
| `js/ui.js` | DOM screens: title, stages, match config, how-to, settings, pause, game over |
| `js/main.js` | Boot, screen state machine, rAF loop, event→audio/fx routing, debug API |

The simulation (`sim.js` + `modes.js` + `ai.js`) has no DOM dependencies, which is what makes the headless Node tests possible.
