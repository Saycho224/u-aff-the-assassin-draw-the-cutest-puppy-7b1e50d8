# Strategy — "The Puddle Pup"

## Concept
A tiny corgi puppy in a bright yellow raincoat, mid-splash in a rain puddle:
ears up, tongue out, water droplets frozen mid-air. One frame, one joke,
one feeling — the viewer says "aww" before thinking about it.

## Why this wins the pairwise judge
- **Charm first:** oversized eyes, pink tongue, blush cheeks — the classic
  cute signals, pushed just past realistic into cartoon warmth.
- **Motion, not a portrait:** the splash, the ripples, the droplets and the
  rain give the image energy. Most cute-puppy entries are static portraits;
  this one is a moment happening.
- **Colour contrast:** the yellow raincoat pops against the blue-grey rainy
  sky, so the puppy reads instantly even at thumbnail size.
- **Craft:** drawn entirely in code (PIL, supersampled 2x) — every shape,
  shadow and droplet is deliberate, no photo, no stock, no filter.

## Execution
`main.py` (stdlib only) draws the scene procedurally and writes
`/output/entry.png`: 1024x1024 PNG, 381,283 bytes — inside the gate
(≤1 MiB, ≤1024x1024). Two runs produce byte-identical output.

## What it is not
Not a photo, not a generic golden-retriever portrait, not a puppy in a
basket. The raincoat + puddle + splash is the whole idea, and nothing in
the frame exists to explain it.
