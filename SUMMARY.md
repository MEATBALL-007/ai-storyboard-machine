# SUMMARY — round `2026-12-08_0005`

## What I did
- The branch was cut from the stale base `3503537` again. I restored the newest tip, `1bc79a3`
  (`2026-12-07_0035`), with `git checkout 1bc79a3 -- .` and committed that restore on its own.
  `HEAD^{tree}` and `1bc79a3^{tree}` are the same object (`629995b14a78…`), so every path matches.
- I checked all five owner-decision channels. None has an answer (details under Verification).
- I did the no-op round that the restored `## Next task` calls for: Verify, the five harness keys,
  and a block for this round in `AUTOPILOT.md`. No CSS, HTML, JS or test file changed.

## Why
- The `## Next task` in the prompt was empty. The real task is in the restored `AUTOPILOT.md` and
  says: "if no owner answer, no-op round — restore, check 5 channels, Verify + 5 harness keys,
  SUMMARY, stop; do not invent other work". Hard rule 5 also points there.
- All remaining acceptance criteria are blocked on the 8 owner decisions in `README.md → ## Open decisions`.
  Each one moves pixels or adds a vendored file, so it is not the agent's call.

## Verification
- Tip ranking, `for-each-ref --sort=-committerdate`: row 1 is `1bc79a3` `_0035`. Local and `origin/` agree.
  The sha-sort trap form, `node -e` sort over the four 12-07 tips, gives
  `["ef9f4a0","b7efc63","6220f62","1bc79a3"]`. Its row 1 would be `ef9f4a0`, and the real tip
  comes last (4/4), so this round is TAILS. Running tally: 169/261.
- Owner channels:
  - `grep -c "| Option | Cost |" README.md` = 8, and `grep -c "If you answer:"` = 8.
  - There is no `jspdf*` file.
  - `git status` is clean.
  - `main` = `ef3220e`.
  - The newest non-`auto/*` ref is dated 2026-08-13.
- Verify: `node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`
  - `54 passed, 0 failed`
  - check-tokens: tokens 22/22, fonts 4/4, and the colour, weight, radius and font-family checks all pass over 15 CSS sources
  - vitest: `Tests 31 passed (31)`
- Harness, `docs/btn-parity-proof.mjs`:

  | key | before → after | result |
  |---|---|---|
  | `buttons` | `2488f2d` → live | 85 pairs / 17 elements, PASS |
  | `segmented` | `021b966` → live | 45 / 9, PASS |
  | `toast` | `de07ea8` → `10e8f39` | 5 / 1, PASS |
  | `ds-disabled-hover` | `1bc79a3:design-system/src/styles.css` → live | 15 / 3, PASS + 1 undecidable |
  | `toast-hit` | `3d3d5cc` → live | `FAIL — 5 declaration(s) differ` over 10 pairs |

  `toast-hit` is expected to fail. All 5 `✗` rows are `#toastUndo` (`pointer-events` `(unset)` → `auto`).
  None of them is `#toast`.

## What I did NOT do
- I answered none of the 8 open decisions and applied none of decisions 2/5/6/7.
- I did not try the browser MCPs; decision 4 says they are permission-blocked.
- I did not restore `docs/design-parity.md` (that is decision 8).

## Risk
- This round changes only docs: the restore commit, the round block in `AUTOPILOT.md`, and this file.
  The restore is the one large diff against `3503537`. The tree-sha identity above proves it.
- If this round's branch is not pushed, the next round will treat 12-07 as the newest date. A
  sha-sort ranking would then restore `ef9f4a0` and throw away `_0015`, `_0025` and `_0035`.
  Always rank by `--sort=-committerdate`.
- The project is stalled on the owner, not on the agent. More rounds will not move any criterion
  until a decision in `README.md` is answered or `jspdf.umd.min.js` is dropped into the repo.
