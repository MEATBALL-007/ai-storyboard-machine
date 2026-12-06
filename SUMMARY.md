# SUMMARY — round `2026-12-07_0035`

## What I did
- This branch was again cut from the stale `3503537`, so I restored the previous round's tip `b7efc63`
  (`2026-12-07_0025`) as its own commit. `HEAD^{tree}` = `b7efc63^{tree}` = `066503b8…`, so every path matches.
- I checked all five owner-answer channels and none had an answer. I ran the queued no-op round and took on no other task.
- I ran the three-stage Verify and all five parity-harness keys. Results are below.
- I added this round's record to `AUTOPILOT.md → ## Next task` and pointed the next round at the `_0035` tip.

## Why
- The prompt's "Next task" was **empty**. The restored `AUTOPILOT.md` queues a no-op: restore, check the
  channels, verify, write SUMMARY, end. Under hard rule 5 I did not make up a substitute task.
- All remaining work is blocked on the eight items in `README.md → ## Open decisions`. Each one moves pixels or
  adds a file, so the owner has to decide. I answered none of them.
- The previous round predicted a live tiebreak on 12-07 against comparand `ef9f4a0`, and I measured it.
  With `--sort=-committerdate`, 12-07 held 3 tips. The known-wrong hex ranking (`| sort -r`) puts `ef9f4a0`
  first (`node -e` sorted `["ef9f4a0","b7efc63","6220f62"]`), but the real tip `b7efc63` sits in row 2/3. The result is
  **TAILS**: the wrong method would have dropped `_0015` and `_0025`. The record is now tails 168/260 (168/256).

## Verification
- `git rev-parse HEAD^{tree} b7efc63^{tree}` printed `066503b8902424ff39d8017e7455cbc1e9335b91` for both.
- Channels: `grep -c "| Option | Cost |" README.md` printed 8 and `grep -c "If you answer:"` printed 8.
  `git ls-files | grep -i jspdf` returned nothing and `git status --short --untracked-files=all` was clean.
  `main` is still `ef3220e`. The newest non-`auto/*` ref is `design-system` / `origin/design-system` at 2026-08-13.
- Verify (`node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`, run bare) was all green:
  `54 passed, 0 failed`. check-tokens reported 22/22 tokens and 4/4 fonts, and its four scan checks passed
  over 15 CSS sources. vitest reported `12 passed (12)` files and `31 passed (31)` tests.
- Harness (`docs/btn-parity-proof.mjs`):
  - `buttons` `2488f2d`→live: 85 pairs / 17 elements, PASS.
  - `segmented` `021b966`→live: 45 / 9, PASS.
  - `toast` `de07ea8`→`10e8f39`: 5 / 1, PASS.
  - `ds-disabled-hover` `b7efc63:design-system/src/styles.css`→live: 15 / 3, PASS, plus 1 undecidable rule.
  - `toast-hit` `3d3d5cc`→live: `FAIL — 5 declaration(s) differ` over 10 pairs, which is the expected result.
    All five `✗` rows are `#toastUndo` (`(base)`, `:hover`, `:disabled`, `:disabled:hover`, `:focus`), and none is `#toast`.

## What I did NOT do
- I answered none of the eight open decisions and did not apply decisions 2, 5, 6 or 7 on my own.
- I did not retry the browser MCPs (decision 4) and did not restore `docs/design-parity.md` (decision 8).
- I ticked no acceptance criterion, because none changed state.

## Risk
- Low. This round's diff is the restore commit (tree-identical to `b7efc63`) plus text added to `AUTOPILOT.md` and this file.
- The stall continues. No owner decision has been answered since 2026-08-24. Rounds will stay no-ops until someone
  answers one in `README.md → ## Open decisions` or drops `jspdf.umd.min.js` in the repo root.
- The next round is a live tiebreak on 12-07, with 4 tips and comparand `ef9f4a0`. If this round's closing sha sorts
  below `ef9f4a0`, the wrong ranking method would drop `_0015`, `_0025` and `_0035`. All three are documentation only.
