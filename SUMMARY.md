# SUMMARY — round `2026-12-10_0035`

## What I did
- Restored the previous round's tip `51c6664` (`2026-12-10_0025`) onto this branch. The runner cut this
  branch from the stale base `3503537` again. The restore is its own commit, and the trees match:
  `HEAD^{tree}` = `51c6664^{tree}` = `7b60cebe…`.
- Checked all five channels where an owner answer could show up. **None of the 8 open decisions has been answered.**
- Ran the full Verify command and all 5 parity-harness keys. Every result matches the previous rounds.
- Added this round's entry to the `## Next task` block in `AUTOPILOT.md` and pointed the "tip to restore"
  line at `2026-12-10_0035`. This round was a live A/B measurement. 12-10 held 3 tips, and the trap
  ranking (sha + `| sort -r`) puts `73bf331` first, which drops the real tip `51c6664` to row 2/3. Result: **TAILS**,
  and the tally is now 175/269 (175/265).

## Why
- The prompt's `## Next task` arrived **empty**. The restored `AUTOPILOT.md` says that when no owner
  decision has been answered, the round is a no-op: restore, check the channels, verify, write SUMMARY, stop.
  I followed that instead of inventing a task (hard rule 5).
- The restore is needed because the branch starts at `3503537`, which lacks all work since 2026-08-13.
  Skipping it would make the PR look like it deletes every later change.

## Verification
- `git rev-parse HEAD^{tree} 51c6664^{tree}` → both `7b60cebebda2f211c7a044dfef0be292822db298`.
- Owner channels: `grep -c "| Option | Cost |" README.md` → 8; `grep -c "If you answer:" README.md` → 8;
  no `jspdf` file tracked or on disk; `git status --short --untracked-files=all` → clean;
  `main` / `origin/main` / `mac/main` = `ef3220e` (2026-06-27); `design-system` = `3503537` (2026-08-13);
  `origin/hardening-pass` = `592e7c3` (2026-07-20). Nothing newer than 2026-08-13.
- Verify (`node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`), run bare, all green:
  `54 passed, 0 failed`; tokens 22/22, fonts 4/4, and the 4 scan checks across 15 CSS sources all pass;
  vitest `12 passed (12)` files, `31 passed (31)` tests.
- Harness `docs/btn-parity-proof.mjs`:
  - `buttons 2488f2d:index.html index.html` → compared 85 pairs / 17 elements, PASS
  - `segmented 021b966:index.html index.html` → 45 / 9, PASS
  - `toast de07ea8:index.html 10e8f39:index.html` → 5 / 1, PASS
  - `ds-disabled-hover 51c6664:design-system/src/styles.css design-system/src/styles.css` → 15 / 3, PASS + 1 undecidable rule
  - `toast-hit 3d3d5cc:index.html index.html` → `FAIL — 5 declaration(s) differ` across 10 pairs, and all five
    `✗` rows are `#toastUndo` (base, :hover, :disabled, :disabled:hover, :focus). This FAIL is the expected,
    documented result for this key.
- `node -e` hex comparison: `'51c6664' < '73bf331'` → `true`; descending sort → `['73bf331','51c6664','26314ca']`.

## What I did NOT do
- Did not answer or act on any of the 8 open decisions (chip padding, spacing scale, jsPDF, browser
  verification, segmented/input sizes, disabled-hover, `docs/design-parity.md`). Each one changes pixels or
  adds files, so the owner has to decide.
- Did not touch `index.html`, any CSS, tests, the Verify command, or `storyboard-simulator.html`.
- Did not try the browser MCPs again. Earlier rounds found them permission-blocked.
- No acceptance-criterion boxes changed; nothing was completed that would tick one.

## Risk
- Low. The only non-restore change is a text addition to `AUTOPILOT.md` plus this file.
- The project is stalled on owner input. Every round since late August has been a no-op like this one, and
  the runner still cuts each branch from `3503537`. Progress needs one of two things: merge one recent `auto/*` branch, or
  answer a decision in `README.md → ## Open decisions`. More rounds will not help.
- `AUTOPILOT.md` keeps growing by one forecast entry per round. It is large and mostly bookkeeping now.
