# SUMMARY — round `2026-12-14_0028`

## What I did
- **Restored the previous round's tip.** This branch was cut from the stale base `3503537` again.
  I restored `fad2858` (`2026-12-14_0018`). It is the newest ref by `for-each-ref --sort=-committerdate`,
  and its local and `origin/` copies match. I used `git checkout fad2858 -- .` and committed the restore on its own.
  Tree identity: `HEAD^{tree}` = `fad2858^{tree}` = `44e26803…`.
- **Checked all five owner-decision channels. None has an answer.** README still has 8 `| Option | Cost |` tables
  and 8 `If you answer:` lines. There is no `jspdf` file, `git status` is clean, `main` is still `ef3220e`,
  and the newest non-`auto/*` ref is from 2026-08-13.
- **Ran the queued no-op task from `AUTOPILOT.md`'s `## Next task`:** the full Verify command and all five harness keys.
- **Measured `_0018`'s forecast live: HEADS.** `2026-12-14` held 2 tips. `node -e` sorts them `["fad2858","eeb35d3"]`,
  so the wrong ranking form (sha + `| sort -r`) would also have picked the real tip `fad2858`. Record: tails 181/277 (181/273).
- Added this round's record to the top of `## Next task` in `AUTOPILOT.md` and pointed the
  "tip to restore" line at `2026-12-14_0028`.

## Why
- The prompt's `## Next task` arrived empty. The task lives in the restored `AUTOPILOT.md`, which says:
  if no owner decision is answered, run a no-op round. Hard rule 5 forbids inventing a substitute task.
- All remaining acceptance criteria are blocked on the 8 open decisions in `README.md → ## Open decisions`.
  Every one of them moves pixels or adds a file, so the owner has to make the call, not the agent.

## Verification
- `node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test` → exit 0:
  `54 passed, 0 failed`; tokens 22/22, fonts 4/4, and 4 checks across 15 CSS sources all pass; vitest `31 passed (31)`.
- `git rev-parse HEAD^{tree} fad2858^{tree}` → both `44e268030ed8f8ae27e1ff573042cb3b4f08eb89`.
- Harness (`docs/btn-parity-proof.mjs`):
  - `buttons 2488f2d:index.html index.html` → 85 pairs / 17 elements, PASS
  - `segmented 021b966:index.html index.html` → 45 / 9, PASS
  - `toast de07ea8:index.html 10e8f39:index.html` → 5 / 1, PASS
  - `ds-disabled-hover fad2858:design-system/src/styles.css design-system/src/styles.css` → 15 / 3, PASS + 1 undecidable (`.pui-menu__item:last-child`)
  - `toast-hit 3d3d5cc:index.html index.html` → `FAIL — 5 declaration(s) differ` across 10 pairs. All five `✗` rows are
    `#toastUndo` (`pointer-events` unset→`auto`). That is the expected result; this key records a deliberate behaviour change.

## What I did NOT do
- Did not answer or act on any of the 8 open decisions (jsPDF, chip/segmented/input sizing, spacing scale,
  browser verification, disabled-hover, `docs/design-parity.md`). They are the owner's call.
- No CSS, JS or test changes. No browser verification: the browser MCPs are permission-blocked.

## Risk
- Low. This round's diff is the restore commit (identical tree to `fad2858`) plus documentation in `AUTOPILOT.md` and this file.
- The stall continues. Nothing in the integration can move until the owner answers a decision in `README.md`.
- Next round: if it is still 12-14, it faces 3 tips with comparand `fad2858`. It is TAILS only if this round's closing sha < `fad2858`.
