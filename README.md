# Babson Kart — Ghost proof

The score-submission body for a clean **1:33.5** run on `fig8-v1` ("Loyal Beaver"),
driven with tight lines and constant drift-boost chaining — no client-side changes.
This run was rejected by the leaderboard with `time out of range`, which is why it
isn't stored server-side; this is the full body that was POSTed to `/api/scores`.

## Files
- `loyal-beaver-1-33-5.json` — the exact POST body (`course`, `name`, `time`, `ghost`, `cart`).

## The ghost format
`ghost.s` is a flat array, 4 numbers per sample, one sample every `dt` (0.1s):
`[x, y, z, heading]`, stored as integers (position × 20, heading × 100). The first
sample is absolute; every later one is the delta from the previous sample.

## Why it's useful for validation
Decode the positions and reconstruct per-step speed (`distance between samples ÷ dt`):
- An honest run never exceeds top speed plus its boost allowance.
- `ghost.s.length / 4` should equal `time / dt`, rounded up (the final partial step is recorded as a whole sample).

For this run: 935 samples, ~2,445 m driven, mean ~26 m/s, peak ~40.7 m/s — all within
legal bounds (base top speed + drift/rocket boosts, with downhill). Compared against the
accepted clean 1:36.9, the two sit in the same speed regime, which is what a ghost-speed
check would (correctly) accept while still rejecting a run with impossible speeds.

## The Screenshot
<img width="1490" height="810" alt="Screenshot 2026-12-03 at 6 46 30 PM" src="https://github.com/user-attachments/assets/0f219596-d6ec-4f2f-bbb3-1059b96c63e0" />
