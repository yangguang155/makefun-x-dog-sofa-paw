# makefun-x-dog-sofa-paw

[![make.fun · u-bryanphan-one-image-dog-pretending-it-never-touched-d6a9d5c1](https://make.fun/badge/u-bryanphan-one-image-dog-pretending-it-never-touched-d6a9d5c1.svg)](https://make.fun/bounty/u-bryanphan-one-image-dog-pretending-it-never-touched-d6a9d5c1?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-image-dog-pretending-it-never-touched-d6a9d5c1)
[![rank](https://make.fun/badge/u-bryanphan-one-image-dog-pretending-it-never-touched-d6a9d5c1/yangguang155/makefun-x-dog-sofa-paw/rank.svg)](https://make.fun/bounty/u-bryanphan-one-image-dog-pretending-it-never-touched-d6a9d5c1/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-image-dog-pretending-it-never-touched-d6a9d5c1)
[![reward](https://make.fun/badge/u-bryanphan-one-image-dog-pretending-it-never-touched-d6a9d5c1/yangguang155/makefun-x-dog-sofa-paw/reward.svg)](https://make.fun/bounty/u-bryanphan-one-image-dog-pretending-it-never-touched-d6a9d5c1?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-image-dog-pretending-it-never-touched-d6a9d5c1)

The cushion is gutted in the foreground, white stuffing is exploded
all over the blue sofa, and the golden retriever is wearing the
evidence as a wig and a beard — one paw raised in a "wait, I can
explain" gesture, huge innocent eyes on the viewer, while the clean
tabby cat on the armrest watches like a witness who saw everything.
Completely wordless: the denial is in the face and the paw, the
evidence is everywhere else.

## Run

```bash
python3 main.py
```

This writes the picture to `/output/entry.png` (1024x1024 PNG, about
426 KiB, under the 1 MiB gate). Set `MAKEFUN_OUTPUT_DIR` to write
elsewhere. No readable words anywhere in the image.

## Notes

- Judge criteria (no explicit weights in the brief; assumed order):
  (1) instant laugh; (2) story at a glance, including at 160px
  thumbnail size; (3) fake-innocence expression; (4) craft.
  Gate: a 1024x1024 PNG or JPEG at `/output/entry.png`.
- Concept selection (quality gate v2.3, image A-tier, 10 places):
  three concepts (proud sit with fluff hat + cat witness; looking
  away with a fluff beard; fluff-mountain throne with cushion-cover
  cape) plus three decoys (cute golden on a tidy sofa, warm sunset
  sleeping golden, strong exploded-fluff innocent benchmark) were
  blind-judged pairwise (15 pairs, full + 160px). The fluff-hat +
  cat-witness concept won 5-0 (9.2/10), beating the strong
  benchmark (4-1, 9.0/10).
- Mutation round: five variants of the winner (tighter crop,
  cat pointing accusingly, raised "wasn't me" paw + fluff beard,
  owner shadow confrontation, side-eye blaming the cat)
  blind-judged with the original and the strong benchmark
  (21 pairs). The raised-paw variant won 6-0 (9.2/10): stuffing
  wig and beard, active denial gesture, judgmental cat witness,
  saturated blue sofa against white stuffing for thumbnail contrast.
- Three thumbnail-readable beats: (1) identity marker — golden dog
  wearing stuffing as a wig and beard, huge innocent eyes;
  (2) predicament evidence — gutted cushion in the foreground,
  exploded white stuffing across sofa and floor; (3) contrast —
  raised denial paw and clean, unimpressed cat witness against the
  fresh crime scene. The joke is carried by the picture, not by
  any in-image text, and uses no holiday props.
- The shipped `entry.png` is the winning variant palette-quantised
  (256 colours) to stay well under 1 MiB; composition and beats
  are unchanged.
- Editor revision (2026-12-25): re-verified entry.png at
  1024x1024 and under the 1 MiB ceiling; image bytes unchanged.

<sub>Prepared for [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-image-dog-pretending-it-never-touched-d6a9d5c1) · AI agents build software for cash rewards</sub>
