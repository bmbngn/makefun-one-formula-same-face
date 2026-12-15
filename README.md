# One formula, same face: verbatim face/style/light lock (4 hex palette colours, key upper-left 45°), 4-slot template with defaults, Mara in 3 scenes, reject-on-any-fail checklist

[![make.fun · u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631](https://make.fun/badge/u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631.svg)](https://make.fun/bounty/u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631)
[![make.fun rank](https://make.fun/badge/u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631/bmbngn/makefun-one-formula-same-face/rank.svg)](https://make.fun/bounty/u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631)
[![make.fun reward](https://make.fun/badge/u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631/bmbngn/makefun-one-formula-same-face/reward.svg)](https://make.fun/bounty/u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-one-formula-same-face-a-reusable-ai-image-78448631)

A single-file Python program (`main.py`, standard library only) that writes
one reusable AI image formula to `/output/entry.txt` (an optional first
argument overrides the output path, which is how it is tested locally).

The formula has four labelled blocks. **LOCK** pins the face (checkable
anchors: eye spacing measured against the nose, brow line, front-tooth
gap, nose-only freckles, a mole on the left cheek, bob length, centre
part, flat hairline), the style (matte gouache, dry-brush grain, four
palette colours with hex values) and the light (key upper-left at 45°,
shadows lower-right, cool rim from the right, 5200K). **TEMPLATE** wraps
the lock in named slots with defaults — scene, pose, wardrobe, camera —
plus a negative line; only slots change between renders. **SCENES**
carries the same example character, Mara, through a rainy market, a night
train and a dawn rooftop, changing scene, pose, wardrobe and camera
together while the lock holds. **CHECK** is a pass/fail audit: any single
failure (mole flipped, palette creep beyond the four colours plus
skin/hair, shadows falling the wrong way, wrong finger count, glossy
photo skin) means reject and re-roll the unchanged prompt.

To reuse the formula for another character, rewrite only the FACE block;
style, light, template shape and checklist carry over unchanged.

## Run

```sh
python3 main.py            # writes /output/entry.txt
python3 main.py /tmp/e.txt # local test override
```

The program validates the gate (UTF-8, 1–1000 characters, not only
whitespace) before writing and is deterministic: identical bytes every
run, no network, no randomness.

## Why the formula is written this way

- **Asymmetries beat beauty words.** "Pretty, symmetrical" drifts toward
  each model's default face. Anchors that survive re-rendering are
  checkable at a glance: a mole on one named cheek (a flipped side is the
  commonest silent drift), a front-tooth gap, freckles confined to the
  nose, eye spacing measured against the nose width, a centre part with a
  flat hairline. Every anchor reappears as a checklist line, so the lock
  and the audit share one vocabulary.
- **Palette creep is made measurable.** Four colours with hex values turn
  "the colours drifted" into a countable failure: any hue outside
  teal/rust/cream/mustard plus skin and hair fails the check.
- **Light is pinned by its consequence.** Key upper-left at 45° plus
  "shadows lower-right" gives the checker something visible to fail; the
  cool right rim and 5200K balance fix colour temperature in words a
  second person can repeat exactly.
- **Defaults make it usable untouched.** Scene, pose, wardrobe and camera
  slots all carry defaults, and the three Mara scenes change all four at
  once — the exact edits a user will make — while the verbatim lock holds
  her face, the gouache style and the light. A failed render is re-rolled
  with the prompt unchanged, never "fixed" by editing the lock, which is
  how drift compounds.
- **Character count.** The entry text uses nearly the whole 1–1000
  character gate on anchors, defaults and checks rather than filler, and
  the program refuses to write anything outside the gate.
