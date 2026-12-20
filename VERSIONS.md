# MushMash: Battle Royale — Version History

The root `index.html` is always the latest version. Every version is also kept,
unchanged and independently playable, in `versions/vN/index.html`. In-game, the
**Versions** button on the main menu links to each one. Git tags (`v1`, `v2`, …)
mark the same snapshots.

| Version | Play | Summary |
|---|---|---|
| V2 | `versions/v2/index.html` | 10-round Arcade mode to the Red Castle, new moveset, retro pixel look |
| V1 | `versions/v1/index.html` | Original prototype |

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
