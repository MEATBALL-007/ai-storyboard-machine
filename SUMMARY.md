# SUMMARY — round `2026-12-20_0028`

## What I did
- Restored the previous round's tip `875ff67` (`2026-12-20_0018`) as its own commit. The runner cut
  this branch from `3503537` again. Tree identity holds: `HEAD^{tree}` = `875ff67^{tree}` =
  `cfa9c1a4e2eaa2ea784e017a3ae2808be5085849`.
- Checked all five owner-decision channels. None has an answer, so this is a no-op round, as the
  restored `## Next task` says it should be.
- Ran the three-stage Verify command and all five harness keys. Everything matches the established
  baseline.
- Added this round's record to `## Next task` in `AUTOPILOT.md` and pointed the next round at this
  round's tip.

## Why
- The prompt's "Next task" was empty. Following hard rule 5, I followed the `## Next task` in the
  restored `AUTOPILOT.md`: if no owner decision has been answered, restore, check the five channels,
  verify, write SUMMARY and stop. I invented no substitute work.
- Wrong-formula A/B, measured live: `2026-12-20` held two tips (`875ff67` `_0018`, `5443341`
  `_0008`). Ranking by sha descending gives row 1 = `875ff67`, which is the real tip → **HEADS**, as
  `_0018` predicted (`875ff67` > `5443341`). Tally: **tails 196/295 (196/291)**.

## Verification
- `git for-each-ref --sort=-committerdate`: rows 1–2 = `875ff67` `_0018` (local + `origin/`), rows
  3–4 = `5443341` `_0008`, rows 5–6 = `7d257fa` `_0043`. My own ref was still on `3503537`.
- Channels:
  1. `README.md`: `grep -c "| Option | Cost |"` = 8 and `grep -c "If you answer:"` = 8 (they agree,
     so nothing has been answered).
  2. No `jspdf` file is tracked or at the repo root.
  3. `main` / `origin/main` / `mac/main` = `ef3220e` (2026-06-27).
  4. `git status --short --untracked-files=all` is empty.
  5. The newest non-`auto/*` ref is `design-system` at 2026-08-13.
- `node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`:
  - `54 passed, 0 failed`
  - tokens 22/22, fonts 4/4, and all four lint checks clean over 15 CSS sources
  - vitest: `12 passed (12)` files, `31 passed (31)` tests
- Harness (`docs/btn-parity-proof.mjs`):

  | Key | Before → after | Result |
  |---|---|---|
  | `buttons` | `2488f2d:index.html` → live | PASS |
  | `segmented` | `021b966:index.html` → live | PASS |
  | `toast` | `de07ea8:index.html` → `10e8f39:index.html` | PASS |
  | `ds-disabled-hover` | `875ff67:design-system/src/styles.css` → live | PASS + 1 undecidable rule (as always) |
  | `toast-hit` | `3d3d5cc:index.html` → live | `FAIL — 5 declaration(s) differ` over 10 pairs |

  For `toast-hit`, all five `✗` rows are `#toastUndo` (base, `:hover`, `:disabled`,
  `:disabled:hover`, `:focus`), each showing `after : auto <- .toast-act`. This is the expected
  signature of the deliberate 2026-08-24 fix, not a regression.

## What I did NOT do
- I answered none of the eight open decisions in `README.md`. Each one moves pixels or adds a file,
  so each is the owner's call.
- I did not retry the browser MCPs (decision 4). They are blocked by permissions.
- I did not restore `docs/design-parity.md` (decision 8).
- I did not tick any acceptance criterion, because none changed state.

## Risk
- Low: this round contains no code change. The diff beyond the restore is `AUTOPILOT.md` (round
  record) and this file.
- The structural problem is unchanged and needs a person, not another round:
  - every `auto/*` branch is still cut from `3503537`
  - `main` has not moved since 2026-06-27
  - eight owner decisions have gone unanswered for about four months
