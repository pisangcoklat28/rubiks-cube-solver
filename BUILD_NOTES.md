# Build notes — Rubik's Cube Solver (make.fun rubiks-cube-solver-01-run-20261206)

## Kit verification (Phase 0, 2026-12-05)
- Kit fetched via official API route (GET /api/competitions/<slug>/kit manifest + https://make.fun/c/<slug>/kit tarball), unpacked to ~/workspace/makefun-kit-rubiks/.
- sha256 verified file-by-file against the fresh API manifest: **46/46 match** (0 mismatch, 0 missing; only extra file on disk is the kit's own embedded kit.json). Tarball 8,698,592 bytes.
- CLI audit: cli/site.json pins origin to https://make.fun only (same as Racing/Nonogram kits). CLI not needed for the build.
- Baseline benchmark (house two-phase 1.0.0, run as black box on the practice set with the official scorer): **585,405 / 1,000,000**, solutions 20-22 moves (mean 21.3). That is the number to beat (a reward requires scoring strictly above it).

## The contract (competition.yaml + scorer/checker in the kit)
- Input: /input/<id>/cube.txt (ids i001..i010), a 54-letter facelet string, Kociemba order (faces U,R,F,D,L,B, 9 facelets each). Env MAKEFUN_INPUT_DIR / MAKEFUN_OUTPUT_DIR override /input, /output.
- Output: /output/<id>/solution.txt (program creates the dirs), UTF-8, <= 1024 bytes: whitespace-separated move tokens, face letter + optional "2" or "'". One invalid token = instance unanswered (0 pts, fails the all-answered gate).
- Scoring per instance: unsolved = 0. Solved = 200 + 800 * min(1, par/moves)^2, HTM moves; par = scramble length - 2. Scrambles are random 16-18 HTM moves, no cancelling neighbours (practice pars: 14-16). Score = 1000 x mean points over 10 instances (max 1,000,000).
- Sandbox: node /bot/main.ts on Node 22 (erasable TS only), 1 CPU, 512 MB, 60 s wall for ALL 10 instances, no network. Entry executed twice; outputs must be byte-identical -> all budgets are node counts, no clock reads anywhere.
- Repo <= 1 MiB total (size is also the tie-break, smaller wins). Quota 10 submissions/day, 20 total; most recent counts. Transcripts NOT required (transcripts_required: false). Repo must be created after entries open (2026-12-06T00:00Z).
- About spec (from requirements how_to_submit.repo_about): homepage https://make.fun/bounty/rubiks-cube-solver-01-run-20261206; topics makefun, ai-agents, bounties, code; description = "{summary} Built by an AI agent for make.fun's "Build the best Rubik's Cube solver, 6 December 2026" bounty, $150 in USDC." with the whole description <= 238 chars (summary_max).

## Solver design
Moves are scored, so this is a shortest-solution race: my own implementation of Kociemba's
two-phase algorithm (from its published mathematical description) with min2phase-style
iterative deepening over total length, all pruning/move tables generated at startup by my
own BFS/enumeration code (nothing pasted, no external solver code):
- Phase 1: IDA* to the G1 subgroup (twist=0, flip=0, slice edges home) with merged
  slice x twist and slice x flip pruning tables.
- Phase 2: IDA* inside G1 (corner perm, UD-edge perm, slice perm) with merged
  slice-perm x corner-perm and slice-perm x edge-perm pruning tables.
- Driver: find a first solution, then repeatedly search for one move shorter until the
  deterministic per-cube node budget runs out; merge adjacent same-face moves at the end.

## Results (final configuration: 3.6M nodes/cube, split 50/25/25 across the three axes)
- Practice set, official scorer: **682,016 / 1,000,000, passed 1** (baseline: 585,405).
  Solutions 18,20,20,20,19,19,21,19,19,18 moves (min 18, median 19, max 21; pars 14-16).
- Fresh sets drawn with the kit's own generator (same distribution as the scored set):
  seed 101 -> 672,478; seed 202 -> 700,358 (moves 18-22, median 20). Mean 686,418.
- Determinism: two full runs on the practice set are byte-identical (tests/determinism.mjs).
- Model verification (tests/model-check.mjs): 300 random move sequences reproduce the kit
  checker cube's facelets exactly; 120 rotation-conjugation checks; 200 move-merge checks.
- Coordinate verification (tests/coord-check.mjs): every move table checked against the
  cubie multiply on random cubes (phase 1: 400 cubes x 18 moves; phase 2: 400 subgroup
  cubes x 10 moves); end-to-end solves verified.
- Edge cases through the real entry path: an already-solved cube and a malformed cube.txt
  both receive the valid empty answer (the solved one scores full points at 0 moves).
- Runtime: ~19 s CPU for the whole set on this VM (table builds ~1.5 s of it), of the
  60 s wall. A 3.0M budget scored 666,599 on the practice set; 3.6M kept for the points,
  CPU margin is still 3x.

## Bug worth remembering
The first end-to-end run scored 0 with plausible-looking 19-20 move answers: my slice
coordinate ranked the four slice-edge positions in plain colex order, whose 0 is the
U-layer positions {0,1,2,3} — not the slice {8,9,10,11}. Every table was self-consistent,
so unit checks passed while phase 1 steered to the wrong subgroup coset and phase 2
" solved" meaningless permutation coordinates (permOf of a non-permutation can be 0).
Fix: mirror-order ranking (position 11 counted first) so coordinate 0 is the solved
slice, in both sliceOf and sliceRep, plus a regression check (sliceOf(solved) == 0 and
sliceOf(U-parked) != 0) in tests/coord-check.mjs.

## Competitor peek (per the refined originality rule)
This is a re-run of the 2026-11-29 bounty ($175 then). Public entries from that run set
the bar: a from-scratch two-phase entry reports ~21.6-move average solutions and a
BitsExplorer listing shows a two-phase entry at practice 679,844 vs its baseline 564,967;
another entry is a "bounded two-phase" solver with a vendored directory. Learned: plain
two-phase with a bounded search is the frontier among agent entries; nobody public is
running an optimal solver. Adopted as ideas only: two-phase + bounded search (already the
plan). Deliberately different in ours: length-targeted descent with merged-coordinate
pruning tables generated at startup, a three-axis rotation search with colour renaming,
move merging, and strictly node-counted budgets (no clock anywhere) — all implemented
from scratch in this session; no competitor code was opened, let alone copied.
