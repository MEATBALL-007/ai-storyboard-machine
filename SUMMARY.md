# SUMMARY — round `2026-12-12_0018`

## What I did
- Restored the previous round's tip `b4c67a9` (`2026-12-12_0008`) onto this branch. The runner cut this
  branch from the stale base `3503537` again. The restore is its own commit, and the trees match:
  `HEAD^{tree}` = `b4c67a9^{tree}` = `18640a20…`.
- Checked all five channels where an owner answer could show up. **None of the 8 open decisions has been answered.**
- Ran the full 3-stage Verify command and all 5 parity-harness keys. Every result matches the previous rounds.
- Added this round's entry to the `## Next task` block in `AUTOPILOT.md` and pointed the "tip to restore"
  line at `2026-12-12_0018`. This round was **MASKED**, as `_0008` predicted: 12-12 held only one tip, so there
  was no A/B to run and the tally stays at 175/270.

## Why
- **The prompt's `## Next task` was empty.** The real task lives in the restored `AUTOPILOT.md`. It says: if no
  owner decision has been answered, run a no-op round (restore, check channels, verify, write the summary) and invent nothing.
  I followed that, per hard rule 5.
- All remaining work on the acceptance criteria is blocked on owner decisions in `README.md → ## Open decisions`:
  1 jsPDF, 2 chip padding, 3 spacing/type scale, 4 browser verification, 5 segmented padding, 6 input sizes,
  7 disabled-hover, 8 `docs/design-parity.md`. Each one either moves pixels or adds a file, so it isn't the agent's call.

## Verification
- `git rev-parse HEAD^{tree} b4c67a9^{tree}` printed the same sha twice, `18640a20464386021c3bfdf02edb12adbff046e6`.
- Five owner-answer channels:
  - `grep -c "| Option | Cost |" README.md` printed 8, and `grep -c "If you answer:"` printed 8.
  - `git ls-files | grep -i jspdf` printed nothing.
  - `git status --short --untracked-files=all` showed a clean tree.
  - `main` and `origin/main` are both at `ef3220e`.
  - The newest non-auto ref (`design-system` / `origin/design-system`) is dated 2026-08-13.
- `node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test` passed:
  - `54 passed, 0 failed`
  - tokens 22/22, fonts 4/4, plus 4 checks across 15 CSS sources, all OK
  - `Tests 31 passed (31)`
- Harness (`docs/btn-parity-proof.mjs`):
  - `buttons 2488f2d:index.html index.html`: 85 pairs / 17 elements, PASS
  - `segmented 021b966:index.html index.html`: 45/9, PASS
  - `toast de07ea8:index.html 10e8f39:index.html`: 5/1, PASS
  - `ds-disabled-hover b4c67a9:design-system/src/styles.css design-system/src/styles.css`: 15/3, PASS, plus 1 undecidable (`.pui-menu__item:last-child`)
  - `toast-hit 3d3d5cc:index.html index.html`: `FAIL — 5 declaration(s) differ` across 10 pairs. All five ✗ rows are
    `#toastUndo` (`(base)`, `:hover`, `:disabled`, `:disabled:hover`, `:focus`) and none is `#toast`. This is the expected
    result; it records the deliberate `pointer-events:auto` fix.

## What I did NOT do
- I didn't answer, apply or remove any of the 8 open decisions, didn't touch any CSS or JS, and didn't retry the browser
  MCPs. They are permission-blocked, which is decision 4.

## Risk
- Low. This round changed only `AUTOPILOT.md` and `SUMMARY.md`; the rest is the byte-identical restore of `b4c67a9`.
- The real risk is still the runner: every round branch is cut from `3503537`, so any round that skips the restore loses work.
  **The project is stalled until a person answers at least one decision in `README.md`.**
- Next round (if it is still 12-12) is a live A/B. It comes up tails only if this round's closing sha sorts below `b4c67a9`.
  Resolve it from `for-each-ref` and compare with `node -e`.
