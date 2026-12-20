# MushMash: Battle Royale — Version History

The root `index.html` is always the latest version. Every version is also kept,
unchanged and independently playable, in `versions/vN/index.html`. In-game, the
**Versions** button on the main menu links to each one. Git tags (`v1`, `v2`, …)
mark the same snapshots.

| Version | Play | Summary |
|---|---|---|
| V3 | `versions/v3/index.html` | Directional combat: punch, kicks, uppercut, head stomp, block priority, Sword and Super Jump |
| V2 | `versions/v2/index.html` | 10-round Arcade mode to the Red Castle, new moveset, retro pixel look |
| V1 | `versions/v1/index.html` | Original prototype |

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
