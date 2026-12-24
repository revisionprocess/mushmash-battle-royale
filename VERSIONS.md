# MushMash: Battle Royale — Version History

The root `index.html` is always the latest version. Every version is also kept,
unchanged and independently playable, in `versions/vN/index.html`. In-game, the
**Versions** button on the main menu links to each one. Git tags (`v1`, `v2`, …)
mark the same snapshots.

| Version | Play | Summary |
|---|---|---|
| V9 | `versions/v9/index.html` | Movement touchpad (swipe to run, direction stays until you swipe back, tap to stop) |
| V8 | `versions/v8/index.html` | Touch layout from the user's sketch (arrows, B down, A attack, wide JUMP); landscape always shows the whole arena |
| V7 | `versions/v7/index.html` | Touch controls after play-testing: no Up on the d-pad, equal A (attack) and B (jump), pause pill at the bottom |
| V6 | `versions/v6/index.html` | New touch controls (d-pad, A attack, B pause) and a Game Boy-style portrait layout |
| V5 | `versions/v5/index.html` | Versus: local multiplayer for up to 4 players (keyboard halves and game controllers) |
| V4 | `versions/v4/index.html` | Charged attacks, dive bomb, Boredom Storms and Bombs, high score and results screen |
| V3 | `versions/v3/index.html` | Directional combat: punch, kicks, uppercut, head stomp, block priority, Sword and Super Jump |
| V2 | `versions/v2/index.html` | 10-round Arcade mode to the Red Castle, new moveset, retro pixel look |
| V1 | `versions/v1/index.html` | Original prototype |

---

## V9 — Movement touchpad

### Changelog (from the user's second sketch)
- **The ◀ ▶ buttons became one large touchpad,** like the pad on a PS5 controller. In portrait it is
  a square on the left, as tall as the B/A row plus JUMP. B, A and JUMP stay on the right, and PAUSE
  stays at the bottom. Landscape uses the same pad in the left column.
- **How it works:**
  - **Swipe right** and your mushroom keeps running right after you lift your thumb, until you
    swipe left.
  - **Swipe left** works the same way in the other direction.
  - **Tap** the pad to stop.
- **Portrait is the main mobile layout.** It's used whenever a phone is upright.

### Design decisions to review (the "pro" touches)
- **You can reverse without lifting your thumb.** Reversal is measured from the furthest point the
  thumb reached, so it takes a deliberate swipe back, about 7% of the pad's width (at least 14 px).
  Small wobbles don't flip direction.
- **What counts as a tap:** a touch shorter than 0.3 s that moves less than 12 px. A long press
  doesn't stop you, so resting your thumb on the pad is safe.
- **Feedback:** the active side glows and its arrow lights up, a dot follows your thumb, and the pad
  shows "SWIPE · TAP TO STOP". On Android phones there's a light buzz on each change (iPhones don't
  allow web pages to vibrate).
- **Pausing, a new round, or switching apps stops a run,** so nobody runs off a ledge after
  unpausing.
- **Attacking while running gives a kick in that direction,** the same as holding an arrow + Space on
  a keyboard. Tap the pad to stop first if you want a punch.

### Testing (headless Chromium, emulating iPhone 13 and SE in both orientations)
- After a swipe right, the mushroom keeps moving once the thumb lifts. A swipe left reverses, and a
  tap stops (0 px of movement afterwards).
- One stroke going right then left switches direction. A 6 px wobble against the direction doesn't
  flip it, and a long press doesn't stop the run.
- A while running left gives a left kick. Pausing and resuming leaves the mushroom stopped.
- No control overlaps another, and in landscape none covers the game.
- Desktop regressions: the Versus suite, the single-player keyboard tests and the V4 combat checks
  (5 / 15 / 20) pass. No JavaScript errors.

---

## V8 — Touch layout from the user's sketch

### Changelog
- **Portrait follows the sketch.**
  - The health panels sit on top, with the round counter between the top two.
  - The game is underneath.
  - The control area has ◀ ▶ on the left and **B** and **A** side by side on the right, with a
    wide **JUMP** button under B and A. The PAUSE pill is at the bottom.
- **Landscape uses the same controls.** ◀ ▶ are on the left side of the screen. On the right are
  B and A, with JUMP under them. The pause pill is at the bottom centre.
- **What the buttons do:**
  - **A** attacks (hold to charge).
  - **B** is the down arrow: hold to block, B + A drops through a platform, and tapping B twice in
    the air dive-bombs.
  - **JUMP** jumps (press again in the air to double jump). Holding JUMP while pressing A gives an
    uppercut.
  - **◀ ▶** move. They are one touch zone, so a thumb can slide from one arrow to the other without
    lifting.
- **Landscape always shows the whole arena.** The controls now sit in a column on each side, with
  the pause pill in a strip along the bottom, and the game is scaled to fit the space between them.
  No control ever covers the game, including the health bars.

### Design decisions to review
- **Removed decorations:** the V6/V7 MushMash logo and speaker-grill stripes in the portrait
  control area are gone, because the sketch doesn't have them and the buttons need the room.
- **JUMP is dark grey** rather than magenta like A and B, so the three buttons are easy to tell
  apart.
- **Side columns are 22% of the screen width** each, between 150 and 220 px. On a small phone (an
  iPhone SE held sideways) that makes the game quite small (268×151 px). It is the price of never
  covering any of the arena.
- **Computers are unchanged:** this layout only applies on touch devices.

### Testing (headless Chromium, emulating iPhone 13 and SE in both orientations, Pixel 7 and iPad
Mini landscape)
- ◀ ▶ move, and sliding from ▶ to ◀ reverses direction.
- JUMP jumps, B blocks, A attacks, JUMP + A gives an uppercut, B B in the air dives, and the pill
  pauses.
- No control overlaps another. The pill is at least 46 px from the nearest button.
- In landscape, the whole 1600×900 arena is on screen with no control covering it, on all four
  devices.
- Desktop regressions: the Versus suite, the single-player keyboard tests and the V4 combat checks
  (5 / 15) pass. No JavaScript errors.

---

## V7 — Touch controls, play-test pass

### Changelog (requested after play-testing on a phone)
- **The d-pad has no Up arm.** It now has left, right and down: down blocks, and pressed twice in
  the air it dive-bombs.
- **Jump has its own button.** A and B are now the same size.
  - **A = attack**, as in V6 (tap for a quick hit, hold to charge).
  - **B = jump** (press again in the air to double jump).
- **Pause moved to a small "PAUSE" pill at the bottom centre**, well away from the d-pad and the A/B
  buttons, so it's hard to hit by accident.
  - In portrait it sits at the bottom of the console, where a Game Boy's Start button would be.
  - In landscape it sits at the bottom middle of the screen, between the two thumbs.

### Design decisions to review
- **A stays attack, and B becomes jump.** A was already attack in V6. B stays in the classic Game Boy
  spot, down and to the left of A.
- **B works like the Up key.** Holding B while pressing A gives the uppercut, the same as Up + Space
  on a keyboard. Without this, removing Up from the d-pad would have left phones with no uppercut.
- **Touching the top of the d-pad does nothing now.** Left and right still respond across the whole
  width of the pad.

### Testing (headless Chromium, emulating iPhone 13 portrait and landscape and iPhone SE portrait)
- The d-pad moves right and blocks with down, and touching where Up used to be does nothing.
- B jumps, A attacks, B held + A gives an uppercut, right + A gives a right kick, and the pill
  pauses the game.
- A and B are the same size (94 / 77 / 96 px), and the buttons don't overlap each other or the
  d-pad.
- The pause pill sits 40–170 px away from the nearest button. No JavaScript errors.

---

## V6 — Mobile controls & portrait (Game Boy) layout

### Changelog
- **New touch controls.** They replace V5's JUMP / BOP / BLOCK / DROP buttons.
  - **Cross d-pad** on the left, like a PlayStation pad. Up jumps, down blocks (and, pressed twice
    in the air, dive-bombs), and left/right move. Diagonals work, so up-right jumps while moving.
    Each direction also aims attacks, the same way the arrow keys do.
  - **A** (big) attacks, like the Space bar: tap for a quick hit, hold to charge. Up + A gives an
    uppercut, and Down + A on a platform drops through it.
  - **B** (small) pauses and resumes.
- **Portrait phones are now supported.** V5 asked you to turn the phone sideways. Upright, the
  game now uses a Game Boy-style layout:
  - The top half is the game screen inside a dark bezel. The four health panels sit in a 2×2 grid
    above the arena so they stay readable.
  - The bottom half is the console body, with the MushMash logo, the d-pad on the left, A and B on
    the right (A larger), and speaker-grill stripes.
  - All menus and results screens are resized for narrow screens. Taller ones (How to Play, the
    Versus screen) scroll.
- In landscape, the d-pad sits bottom-left and the big A bottom-right, with the small B beside it.
- How to Play has a new line explaining the touch controls.

### Design decisions to review
- **B pauses.** The request said B "dictates space bar", the same as A. Two attack buttons would be
  redundant, and the landscape request asked for a small pause button next to the attack button,
  so B is the pause button in both orientations.
- **Removed buttons:** jump moved to d-pad up, block to d-pad down, and drop-through to Down + A
  (which already worked on the keyboard). Nothing the touch controls could do before was lost.
- **When the Game Boy layout is used:** on touch devices whose screen is at least 15% taller than
  it is wide. Computers keep the normal layout even in a tall window.
- **The canvas pause button** (top right) is hidden in portrait, because B does the same job there.

### Testing (headless Chromium with iPhone 13 and iPhone SE emulation)
- In both orientations: each d-pad arm moves, jumps and blocks, and the up-right diagonal jumps
  while moving. A attacks, holding A charges to full and fires a level-2 attack, Up + A gives an
  uppercut, and B pauses and resumes.
- Portrait: menu, How to Play, Versus screen, Quick Battle results and Game Over all fit the
  screen width at 390 and 320 px.
- Desktop regressions: the Versus suite and single-player keyboard tests pass, and the V4 combat
  suite gives 5 / 15 / 20 as before. No JavaScript errors.

---

## V5 — Local Multiplayer (Versus)

### Changelog
**New Versus mode** (main menu → *Versus*). Up to four players fight on one screen. CPUs fill any
empty spots, and you can click a spot to switch its CPU on or off.

| Player | Move / jump / block | Attack |
|---|---|---|
| P1 | W A S D | Space |
| P2 | Arrow keys | / |
| Game controllers (up to 4) | Stick or d-pad; A/Y jump; shoulders or Down block | X/B (Start pauses) |

- **Joining:** press your attack key (or A on a controller) to join. Left/right picks a mushroom
  and down leaves. Enter or Start begins the fight. You need at least one player and two
  mushrooms in total.
- **Rules:** a match plays like Quick Battle (3 minutes, last mushroom standing, sudden death on a
  tie), and the CPU level comes from the Easy/Normal/Hard buttons.
- **Labels:** every human gets a P1–P4 marker over their head and in the HUD, and CPUs are
  labelled CPU. The announcer calls out who is out and who wins.
- **Results:** shows the winner ("P2 wins!"), each mushroom's stats, and a **win tally** that
  carries over between rematches. The tally resets when the line-up changes.
  - *Play Again* (or Enter, or A on a controller) starts a rematch with the same players.
  - *Change Players* goes back to the Versus screen.
- **Single player gains extra controls:** WASD and game controllers now also work in Arcade and
  Quick Battle. The arrow keys and Space work exactly as before.

### Design decisions to review
- **P2 attacks with `/`, not Cmd** (the request suggested Cmd).
  - Cmd+W closes the tab and Cmd+Q quits the browser, which is easy to hit mid-fight.
  - macOS also stops reporting other keys' releases while Cmd is held, so moves would stick.
  - `/` sits right above the arrow keys on most keyboards.
  - The keys are listed in `CONFIG.controls.keysets`, so they can be changed in one place.
- **Controllers were added** so 3–4 players can play, and because two people on one laptop keyboard
  can hit "ghosting", where the keyboard drops some keys while many are held. The Versus screen
  mentions this.
- **Controller tap-jump:** pushing the stick up jumps, the same as ↑ on the keyboard, so Up +
  attack still gives the short-hop uppercut. A/Y also jump without aiming.
- **Press-to-join lobby** instead of fixed seats: whoever presses first becomes P1, then P2, and
  so on. Each player's controls are shown on their card.
- **Versus uses the Quick Battle rules and arena**, including power-ups and Boredom hazards
  scaled to the chosen CPU level. With 2 or 3 fighters they start spread out across the arena.
- **The match continues when one player is knocked out.** The "You're out" bar and its restart
  shortcut only appear once every human is out, so nobody can restart a fight that others are
  still playing.
- **Touch** drives P1 in Versus. Versus is designed for keyboard and controllers.

### Testing (headless Chromium, real key presses; controllers simulated through the Gamepad API)
- Lobby: joining with Space, / and controller A; picking mushrooms with A/D, the arrows and the
  stick; leaving with Down; clicking spots between CPU and empty. Starting with nobody joined
  shows a hint.
- In a match:
  - P1 (WASD) and P2 (arrows) move in opposite directions at the same time.
  - ↑ jumps only P2.
  - Space attacks only P1, and / attacks only P2.
  - Controllers move (stick and d-pad), attack (X), jump (A) and block (RB). Start pauses and
    resumes.
- Knocking out one player keeps the match going with no spectator bar. The last one standing
  gets "P3 WINS!", the results show P1/P2/P3/CPU labels, and the tally reads 1, then 1–1 after a
  rematch. *Change Players* keeps the lobby; Esc returns to the menu.
- Single player: arrows, WASD and touch all move and attack. Quick Battle shows "YOU WIN!", the
  spectator bar and Play Again.
- The V4 and V3 combat suites give identical results: 5 / 10 / 15 damage, power-ups, dive bomb,
  bomb and storm timings. Older versions still load. No JavaScript errors.
- Layout: the lobby fits at 1366×768, 1024×600 and 740×360 (phone held sideways).

---

## V4 — Advanced Combat & Environmental Expansion

### Changelog
**Charged attacks (hold Space).** Pressing Space still throws the quick attack instantly. Keep holding
to charge, then let go to unleash it. The arrow held *at release* picks the punch, left or right
kick, or uppercut.

| Attack | Hold | Damage | Extra |
|---|---:|---:|---|
| Quick | tap | 5 | unchanged |
| Partial charge | 0.5 s | 10 | ×1.45 knockback, +0.25 s recovery |
| Full charge | 1.25 s | 15 (cap) | ×1.9 knockback, +0.40 s recovery, bigger freeze (KAPOW!) |

- **While charging:** you walk at 60% speed.
- **What cancels a charge:**
  - Pressing Down cancels it and blocks.
  - Taking damage cancels it, including environmental damage.
  - After a cancel, Space has to be pressed again to charge.
- **Charged attacks never repeat on their own.**
- **Feedback:** inward-gathering energy, a soft glow that brightens, a small meter above the head
  (notch = partial, full bar = 15) and a step sound. Full charge has its own chime.
- **Power-ups:** Blaster charged shots are bigger projectiles, and Sword charges sweep wider. Damage
  is always 5/10/15/20, with no power-up multipliers.

**Dive bomb (Down, Down in the air, within 0.3 s).**
- Drops you at 2000 px/s with little steering.
- One dive per time in the air; it resets when you land.
- A dive that lands on a head is a normal 20 HP stomp (CRASH!) with a bounce.
- A miss gives a small dust impact and 0.35 s of landing recovery, with no damage.
- These never dive:
  - holding Down
  - a double-tap on the ground
  - a second tap that comes too late
- A single Down still blocks.
- Touch: double-tap the BLOCK button in the air.

**Boredom Storms** (sustained): swirling black-and-purple vortices on the floor or a platform.
- 1.2 s fade-in warning with no damage.
- 5 HP/s while inside, 5–8 s life.

**Boredom Bombs** (sudden):
- **Warning:** a pulsing purple ring, a shrinking timer ring, a 2–1 countdown and speeding-up
  beeps for 2 s.
- **Explosion:** 25 HP and knockback away from the centre, KABOOM! and moderate shake. It hits
  each character once and can't be blocked.
- **Residue:** corrupted ground with rising pixel smoke, 10 HP/s for 4 s, then it's gone.

All damage over time is dealt in 0.2 s steps, never per frame. Players and AI both take it.

**Hazard rules:**
- Total coverage stays at or below 25% of the arena; a single bomb is at or below 8%.
- Hazards never overlap.
- At least 2 floors or platforms always stay completely clear.
- In Round 10, coverage is measured against the platform area, not the screen.

**Hazards by round:**

| Rounds | Storms | Bombs |
|---|---|---|
| 1 | none | none |
| 2 | small and rare | none |
| 3–4 | small, then moderate | rare |
| 5–6 | medium, then longer | occasional |
| 7–8 | more frequent, then larger | more frequent |
| 9 | up to two at once | frequent |
| 10 | on the lava, platforms only | on the lava, platforms only |

**Computer opponents** use the same buttons and timings: they hold Space, can be interrupted, and
double-tap Down.
- **New per-round settings:**
  - `charge`: how often they charge.
  - `dive`: how often they dive-bomb.
  - `hazard`: the chance they notice a hazard and step out.
  - `interrupt`: the chance they rush a charging opponent.
- **Early rounds:** rarely charge, often stand in hazards.
- **Middle rounds:** charge into openings (stunned targets, landing lag) and occasionally dive.
- **Late rounds:** interrupt chargers and dive onto heads. In Round 10 they only dive onto someone
  standing on a platform. They avoid almost every hazard.

**High score.** Final score = round reached × 100 + your own KOs + 100 for clearing Round 10. The
values are in `CONFIG.score`. Example: defeated in Round 7 with 16 KOs = 716; clearing with 30 KOs
= 1,130. The best score is saved in localStorage and shown on the menu. Arcade only.

**Results screen** (Game Over and Victory):
- The final score is the biggest element, with a bar out of 1,200.
- Personal best.
- 8 stat tiles: round, KOs, head stomps, dive bombs, charged hits landed, damage dealt, survival
  time, best round.
- A new best shows a wobbling NEW HIGH SCORE! badge, a fanfare and confetti.
- Try Again / Change Character buttons.

**Also:** new KAPOW!/CRASH!/KABOOM! bursts and sounds, a war-drum loop in Round 10, and How to Play
updated.

### Design decisions to review
1. **The quick attack fires on press, and the charge builds on hold.** That means a charged attack
   is always preceded by a quick one. Firing the quick attack on release instead would add delay to
   every tap, which hurts the "just press Space" experience. The charged hit is a separate swing and
   its damage stays 10/15.
2. **Boredom Storms are new in V4.** Your brief calls them existing, but no earlier version had them
   (the same as in V3), so I built them from the brief's description. I don't have the previous
   "MushMash Arena" game, so the Boredom Bomb was also designed from your description alone.
3. **"Intensified music":** the game had no music, so Round 10 now has a simple synthesized
   war-drum loop. It follows the Sound setting.
4. **Giant's knockback bonus was removed** (×1.25 → ×1), in the spirit of "no power-up
   multipliers". It still takes less knockback (×0.7) and has more reach.
5. **The first Down of a dive is a block,** as the brief requires. A double-tap therefore shows a
   blink of block before the dive.
6. **Bombs land near someone's feet 60% of the time,** to punish standing still; otherwise they land
   on a random floor.
7. **Charged hits are counted only when they do damage** (blocked ones don't). **Dive bombs** count
   only dives that land a stomp.
8. Hazards are kept modest: in simulations they peaked at about 5% coverage, and the player-bot took
   little hazard damage. They can be made fiercer in `CONFIG.rounds[n].storm/bomb` and `CONFIG.hazards`.

### Testing (headless Chromium, real key presses where it matters)
**Charging:**
- A tap deals 5. Holding 0.65 s gives a partial charge, and holding about 1.4 s and releasing
  deals 15.
- Charged right kick, charged left kick (target behind) and charged uppercut each deal 10.
- Getting hit while charging cancels it. Still holding builds no new charge, and releasing does
  nothing.
- Down while charging cancels and blocks. Releasing Down while still holding Space doesn't resume
  the charge.

**Power-ups:** Giant, Sword and Super Jump deal exactly 5 quick and 15 charged. The Blaster's quick
shot deals 5; its charged-shot test also counted the quick shot fired by the first press, so it
showed 20.

**Dive bomb:**
- Down, Down in the air dives; a miss gives landing lag.
- Holding Down in the air, Down, Down on the ground, and two taps 0.4 s apart do not dive.
- A dive onto a head deals 20 (stomps +1, dives +1), and a second dive in the same airtime is
  refused.

**Hazards:**
- Bomb timeline: 2 s warning with no damage, then exactly 25 once, even through a block. Residue
  deals about 10/s for 4 s, then disappears.
- Storm: 15 HP after 4.2 s (1.2 s fade-in, then 5/s).

**Full arcade simulations:**
- Peak hazard coverage about 5%, and at least 4 floors always clear.
- The computer opponents used charges in every round and dives from Round 4.
- Strong bot: rounds 6–8. Average bot: rounds 2–6 (mean about 3.2; V3 was about 3.4).
- Round 10 started fresh: cleared 3 of 6 attempts by the strong bot and 2 of 6 by the top-preset
  bot.

**Scores:** 716 and 1,130 match the brief's formula examples. The high score saves, and NEW HIGH
SCORE! shows.

**Regressions:** castle, champion, game over, Enter-restart, Quick Battle, Versions links, and the
phone layout of the menu and results screens all pass. No JavaScript errors.

**Not verified:** feel on a real keyboard or touchscreen (especially double-tapping the touch BLOCK
button), how the new sounds actually sound, and real devices.

---

## V3 — Directional Combat Expansion

### Changelog
**Attacks (still only arrows + Space).** The arrow held when Space is pressed picks the attack.

| Input | Attack | Damage | Character |
|---|---|---|---|
| Space | Quick Punch (POP!) | 5 | Fastest (0.22 s cooldown), short reach, light knockback, alternates hands |
| Left/Right + Space | Kick (WHAM!) | 5 | Longer reach, big sideways knockback, slower recovery (0.40 s); works running or in the air; turns you that way |
| Up + Space | Uppercut (POW!) | 5 | Hits in front and above, launches the target upward (0.45 s recovery); works in the air |
| Down | Block (CLANG!) | 0 | Always wins: cancels your swing, blocks new attacks and buffered presses, restricts movement; works in the air |
| Land on a head | Head Stomp (BOOM!) | 20 | Unblockable; you bounce off. An uppercut that is already swinging beats it (COUNTER!) |

- **Input rules:** Down > Up+Space > Left/Right+Space > Space. If Left and Right are both held, the
  one pressed last counts. An arrow pressed up to 0.06 s *after* Space still upgrades the punch (people
  rarely hit both keys on the same millisecond). Each swing damages each target at most once.
- **Up + Space on the ground** gives a short-hop uppercut instead of a full jump, so it connects with
  someone standing next to you. Uppercuts give no height in the air, so they can't be chained into
  extra jumps.
- Down + Space on a platform still drops through it.
- Blocked standard attacks now deal **0** damage (V2: 80% less).

**Power-ups (white mystery boxes A–D)**
- **A Giant:** keeps all four attacks, and reach grows with size. Damage is no longer boosted.
- **B Blaster:** Space fires where you face; Left/Right + Space fires that way; Up + Space fires
  straight up. 5 damage (ZAP!).
- **C Sword (new):** Space slashes forward, Left/Right + Space slashes that way, Up + Space slashes
  overhead. Longest reach, 5 damage (SWISH!).
- **D Speed & Super Jump:** keeps all four attacks; faster movement, much higher jumps, an extra air
  jump and slightly quicker recovery.
- Head stomps stay at 20 whatever the power-up. Down blocks with every power-up.

**Feedback:** each attack has its own animation (snap-out kick, rising uppercut with speed lines,
sword swing, upward blaster), a motion-trail arc, its own hit sound and its own coloured comic
starburst word. Words are anchored above the heads and kept small, so they don't cover the fight.

**Computer opponents use the same buttons and rules.** New per-round settings:
- **kick / upper:** how often a close attack is a kick or an uppercut.
- **combo:** chance of punch, punch, uppercut, then jump and kick.
- **counter:** chance to uppercut someone falling onto their head.
- **seek:** chance to go for a head stomp, three times as likely against a blocker.

What that looks like across the rounds:
- **Rounds 1–2:** mostly punches, occasional kicks. These opponents steer away from heads they didn't
  aim for, so beginners aren't flattened by accident.
- **Rounds 3–6:** more kicks, uppercuts and aerial attacks; combos begin.
- **Rounds 7–10:** combos, counter-uppercuts against stomps, deliberate stomps on blockers, and
  (Round 10 / smart AI) kicks aimed at knocking people off platform edges.

### Design decisions to review
1. **C and D changed.** The spec gives A Giant, B Blaster, C Sword, D Speed & Super Jump. V2's C was
   Speed and its D was the Bubble Shield. Speed moved to D, and the **Bubble Shield is out of the box
   rotation**. Its code is kept: add `'S'` to `CONFIG.powerups.pool` to bring it back.
2. **V2's moves are replaced by the spec's set:** the jab-cross-haymaker chain, running kick, spin
   kick, Down+Space dive stomp and landing shockwave are gone. Down is now always block, including in
   the air.
3. **Head stomps must be deliberate:** you must be falling fast (420+) and land roughly on the
   centre of the head. Without this, stomps happened by accident constantly, and early rounds were
   mostly decided by them.
4. **Balance aids raised** because 5-damage hits make fights longer: KO bonus +12 → +15, between-round
   heal +50 → +60. Rounds 1–4 opponents attack a little less and gang up less. Rounds 5–10 were not
   made easier.
5. **Uppercut always faces the swing:** Up + Space hits on the side you're facing, plus above you.
6. **"Boredom Storms" and a "power-up meter"** are named in the request as existing features, but
   neither exists in V1 or V2, so nothing was added for them.

### Testing (headless Chromium)
- Each input checked with real key presses:
  - Punch, left kick, right kick, uppercut and air kick each deal 5.
  - A punch misses at kick range.
  - Down + Space does nothing (Down wins), and no attack fires on release.
  - Blocked hits deal 0.
  - A head stomp deals 20 through a block.
  - An uppercut counters a falling stomper.
  - A late arrow converts a punch into a kick.
  - Holding Right then Left gives a left kick.
- All power-ups checked: Blaster forward and upward, Sword forward and upward, Giant and Super Jump
  punches. Every hit deals 5.
- Balance runs, with a computer player driving your mushroom:
  - Strong bot: reached rounds 6–10 (one run reached the Red Castle).
  - Average bot: reached rounds 1–5 (mean about 3.4; V2 was 3–7).
  - Rounds last longer than V2 (often 40–110 s) because every hit is 5.
- V2 regressions re-checked:
  - Round 10 lava and castle, champion screen, game over, Enter-to-restart.
  - Quick Battle, the Versions links, and the phone menu layout.
  - No JavaScript errors.
- **Not verified:** how it feels with a real keyboard or touchscreen, real devices, and how the new
  sounds actually sound.

---

## V2 — Arcade Fighter update

### Changelog
**Modes**
- New **Arcade** mode (the big PLAY button): 10 rounds of increasing difficulty. Clear a round by
  knocking out all three opponents. Between rounds: ROUND CLEAR banner, +50 health, then a round card
  and READY… GO!
- **Round 10: The Red Castle.** Dark red sky, red castle in the background, lava floor (12 damage and
  a big bounce; can't be stood on), two extra stepping stones, embers, smoke and red lighting.
  Lava exists only in Round 10.
- **Quick Battle** keeps V1's rules (3-minute timer, sudden death, Easy/Normal/Hard, spectate).

**Combat (still only arrows + Space)**
- Space on the ground: jab → cross → haymaker combo (tap 3 times).
- Running + Space: flying kick (lunges forward).
- In the air: Space = spin kick (hits both sides); Down + Space = stomp (slam plus shockwave).
- Down = block (ground only). Down + Space on a platform still drops through.
- Impact freezes (hit-stop), attacker recoil, heavier knockback on big hits, comic POW!/BAM! bursts,
  dust, square pixel particles, screen shake, a white flash, a zoom-punch on knockouts, and KO'd
  fighters launch off spinning.

**Computer opponents**
- Per-round AI settings: reaction time, attack rate, blocking, power-up hunting, air attacks, kicks,
  aggression, navigation, and how much they gang up on the player.
- They now use every move (combos, kicks, stomps, jump attacks). From round 8 they punish missed
  attacks and jump over blockers.
- **Grudges:** a computer mushroom that gets hit usually turns on whoever hit it, so they brawl
  among themselves.
- Lava-aware in Round 10: they stay off the edges, recover to platforms, and don't drop into lava.

**Power-ups:** white mystery boxes with bold black letters. A Giant (×1.9 size, ×1.5 damage, ×1.4
knockback, takes less knockback, dark aura), B Blaster, C Speed (faster, higher jumps, better air
control, extra air jump, trail), D Shield (absorbs 30; flashes red and ticks when about to expire).
Each box has its own activation sound.

**Presentation:** the world is drawn into a half-resolution buffer and scaled up with hard pixels
(DS style); the HUD stays sharp. Banded skies, layered backgrounds with subtle parallax, chunkier
outlines, flat shading, arcade-style HUD and menus, and exaggerated animations.

**Audio:** announcer (READY… GO!, round calls, final-round intro, K.O., victory), an explosive GO,
plus new sounds for kicks, heavy hits, stomps, lava, power-up activation, round clear, the final
round intro, victory and defeat.

**End screens and records:** GAME OVER (round reached, eliminations, damage, best round) and
VICTORY (the lava cools and your color flies on the castle flag, fireworks, stats). Best round, most
KOs, castle clears and fastest clear are saved in localStorage.

### Design decisions to review
1. **Announcer voice** uses the browser's built-in speech synthesis, so the voice depends on the
   device and may sound robotic. Synth stingers always play. No recorded or copied audio.
2. **Directional attacks:** Up can't be an attack direction, because Up is jump. Directions
   therefore come from movement and air state: run → kick, air → spin, air + Down → stomp.
3. **Block is ground-only** now, so that Down + Space in the air can be the stomp.
4. **Balance aids:** +12 health per knockout you land (KO bonus) and +50 between rounds. Opponents
   never get extra health or damage; difficulty comes only from smarter behaviour.
5. **Quick Battle uses round presets:** Easy = round 2 AI, Normal = round 5, Hard = round 8.
6. **Removed keys:** WASD/J alternates from V1 are gone (arrows + Space only). Esc (pause) and
   Enter (start/confirm) are kept for menus.
7. **Countdown:** the V1 "3-2-1-FIGHT" countdown is replaced by "READY… GO!" in both modes.
8. **Round 10 platforms:** two stepping stones were added over the lava so the stage has enough
   safe ground.

### Testing (headless Chromium)
- Every move fires; the full combo lands (8 + 8 + 12); stomp and shockwave work; drop-through works.
- Balance runs, with a computer player driving your mushroom over full 10-round attempts:
  - Strong bot: reached rounds 4–10 (one run reached the Red Castle).
  - Average bot: reached rounds 3–7.
  - Rounds last about 20–60 seconds; none stalled.
- Round 10: opponents touched lava about once each per round.
- Victory, Game Over, Enter-to-restart, Quick Battle, records, the Versions links, and the iPhone 13
  landscape layout all checked. No JavaScript errors.
- **Not verified:** how the audio and announcer actually sound, a real touchscreen, or real devices.

---

## V1 — Original prototype
Four-mushroom free-for-all, 3-minute timer with sudden death, white mushroom power-ups (A–D),
Easy/Normal/Hard AI, menus, victory screen, touch controls.
