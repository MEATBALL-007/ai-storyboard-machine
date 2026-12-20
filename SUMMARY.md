# SUMMARY — round `2026-12-21_0008`

## What I did
- Restored the previous round's tip `1bb9d9e` (`2026-12-20_0038`) as its own commit. The runner cut
  this branch from `3503537` again. Tree identity holds: `HEAD^{tree}` = `1bb9d9e^{tree}` =
  `2897b45b29ba7142431bb8f9ca8826ec2212e08f`.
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
- Wrong-formula A/B, measured live: `2026-12-20` held four tips (`1bb9d9e` `_0038`, `3d4a9cb`
  `_0028`, `875ff67` `_0018`, `5443341` `_0008`). Ranking by sha descending puts `875ff67` in row 1,
  but the real tip is `1bb9d9e` (row 4/4) → **TAILS**, as `_0038` predicted (`1bb9d9e` < `875ff67`).
  Tally: **tails 198/297 (198/293)**.

## Verification
- `git for-each-ref --sort=-committerdate`: rows 1–2 = `1bb9d9e` `_0038` (local + `origin/`), rows
  3–4 = `3d4a9cb` `_0028`, rows 5–6 = `875ff67` `_0018`, rows 7–8 = `5443341` `_0008`. My own ref was
  still on `3503537`.
- Channels:
  1. `README.md`: `grep -c "| Option | Cost |"` = 8 and `grep -c "If you answer:"` = 8. They agree,
     so nothing has been answered.
  2. No `jspdf` file is tracked (`git ls-files | grep -i jspdf` printed nothing).
  3. `main` = `ef3220e`.
  4. `git status --short --untracked-files=all` is empty.
  5. The newest non-`auto/*` ref is `design-system` / `origin/design-system`, both at 2026-08-13.
- `node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`:
  - `54 passed, 0 failed`
  - tokens 22/22, fonts 4/4, and all four lint checks clean over 15 CSS sources
  - vitest: `12 passed (12)` files, `31 passed (31)` tests
- Harness (`docs/btn-parity-proof.mjs`):

  | Key | Before → after | Result |
  |---|---|---|
  | `buttons` | `2488f2d:index.html` → live | PASS (85 pairs) |
  | `segmented` | `021b966:index.html` → live | PASS (45 pairs) |
  | `toast` | `de07ea8:index.html` → `10e8f39:index.html` | PASS (5 pairs) |
  | `ds-disabled-hover` | `1bb9d9e:design-system/src/styles.css` → live | PASS (15 pairs) + 1 undecidable rule (`.pui-menu__item:last-child`, as always) |
  | `toast-hit` | `3d3d5cc:index.html` → live | `FAIL — 5 declaration(s) differ` over 10 pairs (exit 1) |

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
- Low: this round contains no code change. Beyond the restore commit, the diff is the round record
  in `AUTOPILOT.md` and this file.
- The structural problem is unchanged and needs a person, not another round:
  - every `auto/*` branch is still cut from `3503537`
  - `main` has not moved
  - eight owner decisions have gone unanswered for about four months
