# Survivor 51 Fantasy League 🔥

Family league (Allison · Will · Mom · Dad). **Live:** https://wmcgauran.github.io/survivor-51/

Static page, no local state. Everything on it is computed from `data.js`.
Standings, alive counts, T-ties, the ownership board sort and greyed-out rows are
all derived, so they can't drift from the points log.

## Files
- `data.js`: draft, tribes, boot order and the points log. The only file that changes weekly.
- `index.html`: renders the page from `data.js`.
- `validate.mjs`: pre-publish gate (`node validate.mjs`). Nothing is pushed unless it prints PASS.
- `draft.html`, `cast.csv`, `cast.md`: draft-night board and cast reference.

## Weekly routine (after each episode)
1. Research the episode: recaps, news, Reddit and the wiki, that episode only. List every
   scoring event with a source and flag anything uncertain. Resolve flags with Will before editing.
2. Update `data.js`: add the episode to `episodes` (one `survival: true` +1 event covering everyone
   still in), add `boots`, set booted castaways' `current` to `null`, update `current` tribes and
   `tribes` at swaps/merge, and bump `updatedThrough`.
3. `node validate.mjs` → must PASS. It checks 21 castaways, 20 unique picks in snake order, 5 per
   manager, valid tribes, boots consistent with tribes, no points for people already out, and
   survival +1 given to exactly the survivors (per vote when an episode has two).
4. Commit and push `main`. GitHub Pages redeploys automatically.

## Standing rulings
- Boot-order points start at 0 for the first boot (+1 per week survived).
- Castaways on Exile Island still earn the weekly +1.
- Two separate Tribal Councils in one episode that the same people attend (episode 10): +1 for
  each vote survived, as one survival event per vote (`after:` the person that vote sent home).
  Split tribals where each person attends only one (episodes 5 and 8) still pay a single +1.
- An active idol in your pocket when you're voted out: the +5 for finding it is removed.
  Leaving any other way (medevac, quit) doesn't trigger this, and nobody scores for being
  given an idol (Rob kept his +5 and gave his idol to Carter, who earned nothing for it).
  Kristin kept her +5 for the Tethered Idol when she was voted out in episode 8: its rules
  meant she couldn't play it for herself, so it wasn't an idol she could have saved herself with.
  Carter was voted out in episode 10 holding the idol Rob gave him: no −5, since he never
  scored for it.
  Cristian was voted out in episode 11 holding an idol he hadn't scored for: likewise no −5.
- "Beware" advantages count as a disadvantage (−5) if the holder is voted out before activation.
- Points Log shows only points actually assigned.
- Jury +10 is awarded up front: when the first juror is voted out (Brady, episode 7), they and
  everyone still in the game get +10 that week. At the finale, the 1st/2nd/3rd place bonuses are
  each reduced by 10 (so +40 / +15 / +5 on top of the jury points already paid) to offset it.
- Finale (episode 13): Sharonda won 9–0–0, so Devin and Eric tied as co-runners-up. Both get the
  full 2nd place bonus (+25 − 10 = +15 each) and nobody gets 3rd. The final five vote and the
  final four firemaking each pay a survival +1.
