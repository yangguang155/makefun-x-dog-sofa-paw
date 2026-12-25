# Session log — x-dog-sofa-paw

Contest: One Image: Dog Pretending It Never Touched the Sofa Cushion
(`u-bryanphan-one-image-dog-pretending-it-never-touched-d6a9d5c1`),
$2.01, 10 places, free, deadline 2026-12-26T07:45:00Z.

Gate: program writes `/output/entry.png`, one original square image
1024x1024 PNG/JPG. Image completely wordless, no holiday props
(mechanism deliberately different from a Christmas-dinner dog).

Judge order (no explicit weights; assumed): (1) instant laugh;
(2) story at a glance incl. 160px thumbnail; (3) fake-innocence
expression; (4) craft. Image class with >=5 places = A-tier;
caught-in-the-act with evidence is a proven strong type.

## Concept selection (quality gate v2.3, image A-tier)

Three concepts (A proud sit, fluff hat, cat witness; B looking away
at ceiling, fluff beard; C fluff-mountain throne, cushion-cover
cape) plus three decoys (D1 cute golden on tidy sofa, no mess;
D2 warm sunset sleeping golden; D3 strong exploded-fluff innocent
benchmark), anonymised and blind-judged pairwise by a spawned judge
(15 pairs, full + 160px): A 5-0 (9.2), D3 4-1 (9.0), B 3-2 (8.7),
C 2-3 (8.4), D2 1-4 (2.0), D1 0-5 (1.8). Winner A beat all decoys
including the strong benchmark, so no redo was needed.

## Mutation round

Five variants of A (V1 tighter crop/bigger face, V2 cat paw pointing
accusingly, V3 raised "wasn't me" paw + fluff beard, V4 owner
hands-on-hips shadow confrontation, V5 side-eye blaming the cat)
blind-judged by a fresh judge with original A and D3 (21 pairs):
V3 6-0 (9.2), V2 5-1 (8.9), V4 4-2 (8.6), V5 3-3 (8.3),
V1 2-4 (7.9), D3 1-5 (7.4), A 0-6 (7.0).

Final: V3 — golden retriever on a saturated blue sofa wearing
exploded cushion stuffing as a wig and beard, one paw raised in
denial, huge innocent eyes, gutted cushion in the foreground,
clean tabby cat witness on the armrest. Inspected full-size and
at 160px; all three beats read at thumbnail size.
Palette-quantised to 436,132 bytes, 1024x1024, under 1 MiB.

## Build / status

- `main.py` (stdlib only) copies shipped `entry.png` byte-for-byte
  to `/output/entry.png` (or `$MAKEFUN_OUTPUT_DIR`), verifying
  1024x1024 and gate size. Tested locally.
- Public repo yangguang155/makefun-x-dog-sofa-paw with three
  make.fun badges for this slug.
- Status at preparation: prepared up to submission only. Nothing
  submitted, signed, or paid; submission steps remain for a later
  run after the owner releases the blocked kit CLI.
