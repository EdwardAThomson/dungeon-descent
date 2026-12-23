# Dungeon Descent

A tiny first-person dungeon crawler in raw WebGL2. You're a mage: throw fireballs and burn your way down 13 procedurally generated floors to reach the bottom.

Everything is generated at runtime: levels, textures, monsters, lighting and sound. The packed build is **about 12.79 KiB zipped**, as a sizecoding exercise in the spirit of [js13kGames](https://js13kgames.com) and .kkrieger.

![A fireball bursting on a ghoul in a torchlit corridor](docs/combat.jpg)

## Play

Open `index.html` in a browser that supports WebGL2. There's nothing to install and no build step needed to play.

Click to start. If the cursor disappears, move the mouse **without pressing a button** to look around. Hold the left button to keep firing. If the cursor stays visible, **drag with the left button to turn** and release it before moving the mouse back. A stationary click fires once. Right-click to try capturing the mouse again.

Each run uses a seed shown in the URL hash (for example `index.html#ember`), so you can replay or share a dungeon. Dying restarts the same seed.

The timer starts when you begin a run. Press P or Escape to pause it. Choosing spells also stops the clock. Victory shows your time to the hundredth of a second and your best local time for that seed. Records stay in the current browser and site. If storage is unavailable, you still get a finish time. Local file storage can vary by browser.

**Optional Hunt** — Win with at least 105 kills on any seed, including the daily dungeon. The Golden Eye counts. A check mark by your kill count means you have enough kills. Reach the final stairs alive to earn a separate Hunt time. Every win still qualifies for your regular best time.

| Key | Action |
|---|---|
| W A S D | Move |
| Hold Shift | Half the selected mouse sensitivity while aiming or dragging |
| Mouse, Q/E or ← → | Turn. Tap a key for fine aim or hold to turn faster. |
| Left click or Space | Throw a fireball. Hold Space to keep firing. |
| Right click | Recapture the mouse during play |
| P or Escape | Open the pause menu or resume |
| M | Mute |
| G | Toggle vaulted corridors and the high-DPI resolution cap |
| 1–5 | Choose a spell at the upgrade screen |
| Y | Select the daily dungeon on the title, death or victory screen |
| N | New random seed |

### Pause menu

During play, losing window focus, hiding the tab or losing mouse capture pauses the run. Returning to the window leaves the game paused. The menu shows your seed, floor, time, HP, kills and controls. Click a button or use its shortcut.

- **P or Escape** resumes and requests mouse capture.
- **R** restarts the same dungeon on floor 1 with a fresh timer.
- **S** cycles mouse sensitivity through 1×, 1.5×, 2× and 0.5× for captured and drag turning.
- **G** switches graphics quality. **M** toggles sound.
- **T** ends the run and returns to the title for the same seed.

Settings last until you reload the page. Restarting or returning to the title leaves your saved records intact.

### Playing a run

Find the green stairs to go down. Choose an upgrade after floors 3, 6, 9 and 12. On floor 13, defeat the Golden Eye to unlock the red stairs. Health pickups (red crosses) restore 25 HP, and each new floor restores 15.

A fireball grows in your raised hand, flies until it hits a wall or a monster, and bursts. The blast hurts enemies close by that it can see, and hits hardest at the centre. The fire in your hand, each fireball and each blast are real lights, so they light up the corridor as they go.

## Daily dungeon

Press **Y** on the title screen, then click to begin. Everyone gets the same 13 floors and starting enemy positions for the UTC date. The challenge is to beat the Golden Eye and reach the bottom as fast as you can. Your fastest win for each date is saved locally when browser storage is available.

Share the game URL including its date, for example `index.html#20261222`. Opening it later replays that day. If you play from a local file, share the eight digits and append them after `#` on another copy of the game. Watcher attack timing can vary between attempts.

Retry as often as you like. A run and its retries keep the selected date across midnight. Press **Y** again on a title or result screen to select the latest challenge, or **N** for a random dungeon.

![Daily dungeon title screen](docs/daily.png)

## What's in the dungeon

![The three monsters, front and side](docs/monsters.jpg)

- **Ghoul (red):** a hunched melee brute that hunts you down. Its jaw drops open as it swings its claws.
- **Watcher (purple):** a floating eye that keeps its distance and fires glowing bolts. The iris brightens just before it shoots.
- **Crawler (green, from floor 2):** looks like a pile of rubble until you get close, then wakes up as a fast six-legged spider.

Deeper floors have more monsters and fewer torches. The stone and fog shift from warm amber through cold teal to a dull red as you descend.

## How it fits in so few bytes

Nothing is stored as data. The game keeps the recipe for each thing and rebuilds it at runtime:

- **Levels:** a seeded generator places rooms, joins them with corridors and adds pillars. The result is extruded into wall, floor and ceiling quads. The exit is put in the room furthest from the start.
- **Textures:** bricks, flagstones, moss and damp patches are computed in the fragment shader from hash noise. There are no image files.
- **Lighting:** your own torch plus up to ten more lights (the fire in your hand, fireballs and blasts first, then the nearest flickering wall torches and the exit glow), all lit per pixel. The level grid is uploaded as a 40x40 texture, and the shader marches through it to cast shadows and to darken corners.
- **Models:** every monster, and the mage's hand, is a few dozen boxes. Angled corner normals give the hand and monsters softer highlights without extra triangles. Fireballs are tumbling boxes of flame. Their limbs are jointed and animated with sine waves rather than keyframes.
- **Audio:** the Web Audio API with oscillators and a noise buffer. That covers the fireball's whoosh and blast, footsteps, a low drone, dripping water, and a generative music loop driven by the seed.
- **Enemy pathfinding:** a breadth-first flow field from the player's cell, recomputed when you move into a new cell.

It's plain JavaScript in a single HTML file: no libraries, frameworks or assets.

## Building the packed version

The readable `index.html` is the source. To produce the size-optimised build:

```sh
npm install
npm run build        # full Roadroller search: slower, smallest output
npm run build:fast   # skip the search
```

This writes `dist/index.html` and `dist/game.zip` and prints the size at each stage:

```
source         41906 bytes  40.92 KB
minified       28812 bytes  28.14 KB
packed html    18022 bytes  17.60 KB
zipped         13100 bytes  12.79 KB

212 bytes left of the 13312-byte (13 KB) budget
```

The pipeline:

1. Strip the debug hooks (`window._dbg`, used for testing from the console).
2. Strip shader comments, inline known WebGL2 constants and minify with [Terser](https://terser.org).
3. Pack with [Roadroller](https://github.com/lifthrasiir/roadroller), which turns the JavaScript into a smaller self-decompressing script.
4. Remove quotes around simple attributes and collapse whitespace in the surrounding HTML and CSS.
5. Zip at maximum compression.

Full builds fail if the ZIP exceeds 13,312 bytes. Roadroller search results can vary between builds. Fast builds report the size without enforcing the limit.

## Automated checks

Run `npm test` with Node.js 20 or newer. It checks connectivity and placement on all 13 floors for 1,000 seeds and verifies replay consistency for `ember`. Use `SEEDS=5000 npm test` for a larger sample. The test extracts the generator from `index.html` before mesh creation. Update the boundaries in `tests/levels.test.mjs` if you reorganise that code.

For browser tests, run these commands from the project root in a Python virtual environment.

```sh
npm ci
python3 -m pip install playwright
python3 -m playwright install chromium
npm run test:gameplay
```

The harness uses `CHROMIUM_PATH` if set, then system `chromium`, then Playwright's browser. Skip the browser download if you already have Chromium. The command builds the game, checks the ZIP against the 13 KB target and tests controls, seed navigation and daily challenges in both versions. Source-only checks use debug hooks to trigger death, retry and all 13 floor transitions through victory. One check skips to each exit. A second walks all 13 floors without ordinary enemies, then fights the full-health guardian with automated aiming. Combat fixtures check hand motion, cast timing, flight, wall impacts, splash damage, per-target Multicast limits and all four Lifedrain ranks. The Hunt fixture checks 104, 105 and 106 kills and independent record updates. 

To reuse the harness in another Python script under `tests/`, import `game` from `gameplay` and supply a Playwright Chromium browser.

```python
with game(browser, seed="ember") as page:
    page.mouse.click(240, 160)
    page.keyboard.down("w")
    page.evaluate("tick(5)")  # five 40 ms frames
    page.keyboard.up("w")
    print(page.evaluate("_dbg.s()"))
```

Use `packed=True` to load the ZIP with debug hooks stripped. Frame stepping controls input timing. Random combat events and audio still use their own timing or randomness.

Run `python3 tests/benchmark.py` to measure frame times and static triangle counts in three fixed scenes and one walking route. 

## Project layout

```
index.html    the whole game, readable
build.mjs     minify, pack, zip and report sizes
package.json  build dependencies (Terser, Roadroller, JSZip)
docs/         screenshots for this README
```

## Known issues and ideas

- Monsters don't cast torch shadows; they only get a faint soft shadow underneath.
- The shadow tracing is heavy per-pixel work and hasn't been profiled on low-end GPUs.
- Monsters are flat-coloured. A skin texture would need an extra vertex attribute.
- Possible additions include keys and explosive barrels.

![The exit stairs beyond a ghoul](docs/exit.jpg)
