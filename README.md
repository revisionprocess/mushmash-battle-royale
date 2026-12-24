# MushMash: Battle Royale 🍄

A four-mushroom arcade platform fighter that runs in the browser. It's a single self-contained HTML file with no installs, accounts or downloads, and it works on desktop and mobile.

**▶ Play now: https://revisionprocess.github.io/mushmash-battle-royale/**

## How to play

| Input | Action |
|---|---|
| ← → | Move (hold to run) |
| ↑ | Jump (press again in the air to double jump) |
| ↓ | Block (always beats attacking) |
| Space | Quick punch |
| ← / → + Space | Kick that way |
| ↑ + Space | Uppercut |
| Hold Space, release | Charged attack (10, or 15 at full charge) |
| ↓ ↓ in the air | Dive bomb |
| Land on a head | Head stomp (20, unblockable) |
| Esc / Enter | Pause / confirm |

On phones and tablets, touch controls appear automatically: a movement pad (swipe right or left and your mushroom keeps running that way until you swipe back; tap the pad to stop), **JUMP**, **A** to attack (hold to charge) and **B** for down (block; B+A drops through a platform; B B in the air dives). Hold JUMP while pressing A for an uppercut. Pause is the small pill at the bottom. Sideways, the controls sit beside the game, so the whole arena is always visible. Upright, the game sits on top and the controls below. Playing alone on a computer, WASD and game controllers work too.

- **Arcade:** 10 rounds of tougher opponents, Boredom Storms and Bombs, and a lava-filled finale at the Red Castle. Your high score is saved in the browser.
- **Quick Battle:** a single 3-minute free-for-all.
- **Versus (local multiplayer):** up to 4 players on one screen, with CPUs filling any empty spots. A win tally carries over between rematches.

| Player | Move / jump / block | Attack |
|---|---|---|
| P1 | W A S D | Space |
| P2 | Arrow keys | / |
| Controllers | Stick or d-pad; A jumps; shoulders block | X or B (Start pauses) |

In the Versus screen, press your attack key to join, left/right to pick a mushroom, and down to leave.
- **Power-ups:** A Giant · B Blaster · C Sword · D Speed & Super Jump.

## Project layout

```
index.html              the latest version of the game (everything is in this one file)
versions/vN/index.html  every earlier version, kept unchanged and playable
VERSIONS.md             changelog, design decisions and test notes for each version
```

The public site is served by GitHub Pages from the `gh-pages` branch. After changing `main`, push the same commit to `gh-pages` too (`git push origin main:gh-pages`) so the live game updates.

All balance values (damage, timings, AI per round, hazards, scoring) are in the `CONFIG` block near the top of `index.html`.

## Run locally

Open `index.html` in a browser. For the in-game **Versions** links, serve the folder instead:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.
