# SUMMARY — round `2026-12-10_0015`

## What I did
- Restored the previous round's tip `73bf331` (`2026-12-10_0005`) onto this branch. The runner cut this
  branch from the stale base `3503537` again. The restore is its own commit, and the trees match:
  `HEAD^{tree}` = `73bf331^{tree}` = `59646a0f…`.
- Checked all five channels where an owner answer could show up. **None of the 8 open decisions has been answered.**
- Ran the full Verify command and all 5 parity-harness keys. Every result matches the previous rounds.
- Added this round's entry to the `## Next task` block in `AUTOPILOT.md`. The round was MASKED: 12-10
  held only one tip, so there was no A/B to measure and the tails count stays at 173/267. I also pointed
  the "tip to restore" line at `2026-12-10_0015`.

## Why
- The prompt's `## Next task` arrived **empty**. The restored `AUTOPILOT.md` says that when no owner
  decision has been answered, the round is a no-op: restore, check the channels, verify, write SUMMARY, stop.
  That's what this round did. I made up no other work (hard rules 1 and 5).
- Every remaining unchecked criterion is blocked on an owner decision in `README.md → ## Open decisions`.
  Decisions 2, 5 and 6 gate element parity, decision 1 (jsPDF) gates `file://`/offline, and decision 4
  (browser permission) gates real-browser verification. Each one either moves pixels or adds a file, so
  each is the owner's call.

## Verification
- `git for-each-ref --sort=-committerdate …` before the restore: row 1 = `73bf331`
  `auto/…/2026-12-10_0005`. Local and `origin/` agree, it was the only tip dated 2026-12-10, and my own
  ref still pointed at `3503537`.
- `git rev-parse HEAD^{tree} 73bf331^{tree}` printed `59646a0fb21551c509953283eee846d371a096f1` twice.
- Owner channels: `grep -c "| Option | Cost |" README.md` = 8, `grep -c "If you answer:" README.md` = 8,
  `git ls-files | grep -i jspdf` printed nothing, and `git status --short --untracked-files=all` was clean.
  `main` = `ef3220e` (2026-06-27). The newest non-`auto/*` ref is `design-system`/`origin/design-system`
  at `3503537` (2026-08-13).
- Verify (`node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`), run bare,
  exited 0:
  - `54 passed, 0 failed`
  - `tokens in sync: 22/22`, `fonts in sync: 4/4`, and the 4 CSS checks passed across 15 CSS sources
  - vitest: `Test Files 12 passed (12)`, `Tests 31 passed (31)`
- Harness (`docs/btn-parity-proof.mjs`):
  - `buttons 2488f2d:index.html index.html`: 85 pairs / 17 elements, PASS
  - `segmented 021b966:index.html index.html`: 45 / 9, PASS
  - `toast de07ea8:index.html 10e8f39:index.html`: 5 / 1, PASS
  - `ds-disabled-hover 73bf331:design-system/src/styles.css design-system/src/styles.css`: 15 / 3, PASS
    plus `1 undecidable rule(s)` (`.pui-menu__item:last-child`)
  - `toast-hit 3d3d5cc:index.html index.html`: `FAIL — 5 declaration(s) differ` across 10 pairs. All 5 ✗
    rows are `#toastUndo` (`(base)`, `:hover`, `:disabled`, `:disabled:hover`, `:focus`), and none is
    `#toast`. This is the expected result: it documents the deliberate 2026-08-24 `pointer-events:auto` fix.

## What I did NOT do
- I didn't answer, apply or work around any of the 8 open decisions (chip/segmented/input padding,
  jsPDF, spacing scale, browser verification, disabled-hover, `docs/design-parity.md`).
- I didn't touch `index.html`, any `.css` file, the test markers or `storyboard-simulator.html`.
- I didn't retry the browser MCPs. They are permission-blocked (decision 4).

## Risk
- Low. This round's diff is the restore commit (tree-identical to `73bf331`) plus doc-only edits to
  `AUTOPILOT.md` and `SUMMARY.md`.
- The underlying problem hasn't changed: every `auto/*` branch is cut from `3503537`, and nothing has been
  merged into `main`. If the runner ever ranks tips by sha instead of commit date, it will drop rounds.
  The next round's A/B entry in `AUTOPILOT.md` tracks this.
- The project stays stalled until the owner answers at least one decision in `README.md → ## Open decisions`.
