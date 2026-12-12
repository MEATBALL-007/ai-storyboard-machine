# SUMMARY — round `2026-12-13_0018`

## What I did
- Restored the previous round's tip `eceaf7b` (`2026-12-13_0008`) onto this branch. The runner cut this
  branch from the stale base `3503537` again. The restore is its own commit, and the trees match:
  `HEAD^{tree}` = `eceaf7b^{tree}` = `5d9926cb…`.
- Checked all five channels where an owner answer could show up. **None of the 8 open decisions has been answered.**
- Ran the full 3-stage Verify command and all 5 parity-harness keys. Every result matches the previous rounds.
- Added this round's entry to the `## Next task` block in `AUTOPILOT.md` and pointed the "tip to restore"
  line at `2026-12-13_0018`. As `_0008` forecast, this round was **MASKED**: `2026-12-13` held only one tip,
  so the right and wrong ranking formulas agree by construction. I ran no A/B and the tally stays at 178/273.

## Why
- **The prompt's `## Next task` was empty.** The real task is in the restored `AUTOPILOT.md`. It says that if no
  owner decision has been answered, the round is a no-op: restore, check the channels, verify, write SUMMARY,
  and stop. I did not invent any other work (hard rule 5).
- Every remaining acceptance criterion is blocked on an owner choice in `README.md → ## Open decisions`
  (jsPDF vendoring, chip/segmented/input sizes, spacing scale, browser verification, disabled-hover, and the
  `docs/design-parity.md` question). Each of those moves pixels or adds a file, so an agent must not decide it.

## Verification
- `git rev-parse HEAD^{tree} eceaf7b^{tree}` printed `5d9926cb44a640139a0a645174f17d13ca41d6d7` twice.
- Channels: `grep -c "| Option | Cost |" README.md` → 8 and `grep -c "If you answer:"` → 8; no `jspdf` in
  `git ls-files`; `git status` clean; `main` = `ef3220e`; the newest non-`auto/*` ref is still 2026-08-13 (`design-system` `3503537`).
- Verify (`node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`), exit 0:
  `54 passed, 0 failed`; tokens 22/22, fonts 4/4, and the 4 literal checks each passed on 15 CSS sources;
  vitest `12 passed (12)` files, `31 passed (31)` tests.
- Harness (`docs/btn-parity-proof.mjs`):
  - `buttons 2488f2d:index.html index.html`: 85 pairs / 17 elements, PASS
  - `segmented 021b966:index.html index.html`: 45 / 9, PASS
  - `toast de07ea8:index.html 10e8f39:index.html`: 5 / 1, PASS
  - `ds-disabled-hover eceaf7b:design-system/src/styles.css design-system/src/styles.css`: 15 / 3, PASS, plus the
    known undecidable `.pui-menu__item:last-child`
  - `toast-hit 3d3d5cc:index.html index.html`: `FAIL — 5 declaration(s) differ` across 10 pairs. All five `✗` rows
    are `#toastUndo` (`pointer-events` `(unset)`→`auto`) and none are `#toast`. This is the expected result.

## What I did NOT do
- I did not answer or act on any open decision. I did not touch any `.css`, `.html` or test file.
- I did not retry the browser MCPs (decision 4: they are permission-blocked).

## Risk
- This round changed docs only (`AUTOPILOT.md`, `SUMMARY.md`) on top of a byte-identical restore. Nothing affects the app.
- The next round is a **live** A/B if it stays on 12-13. After it drops its own ref, 12-13 will hold 2 tips and
  the comparand is `eceaf7b`. Ranking by sha instead of by commit date would discard this round only if this
  round's closing sha < `eceaf7b`. The next round must read the tip from
  `git for-each-ref --sort=-committerdate` and not by sorting shas.
- The stall is the real risk. Nothing has moved since 2026-08-24, and only an owner answer in README can unblock it.
