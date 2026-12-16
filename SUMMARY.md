# SUMMARY — round `2026-12-17_0008`

## What I did
- Restored the previous round's tip `9f6d12b` (`2026-12-16_0038`) as its own commit. The runner cut
  this branch from `3503537` again. Tree identity confirmed:
  `HEAD^{tree}` = `9f6d12b^{tree}` = `6ffa9c5c7cba08f147de3ebf2ae4648f90c53783`.
- Checked all five owner-answer channels. None has an answer (details under Verification).
- Ran the three-stage Verify and all five `docs/btn-parity-proof.mjs` keys. All match the baseline.
- Added this round's record to `## Next task` in `AUTOPILOT.md` and pointed the restore line at
  `2026-12-17_0008`.

## Why
- The prompt's `## Next task` was **empty**. Under hard rule 5 I followed the Next task in the restored
  `AUTOPILOT.md` instead of inventing one. That task says: if no owner decision in
  `README.md → ## Open decisions` is answered, this round is a no-op. Restore the tip, check the five
  channels, run Verify and the harness, write SUMMARY, then stop.
- I picked the tip with `git for-each-ref --sort=-committerdate`, not by sorting sha strings.
  2026-12-16 has four tips: `9f6d12b`, `7f8ebe0`, `4a22644` and `ffa9a4d`. Sorting their shas puts
  `ffa9a4d` first (`node -e` printed `["ffa9a4d","9f6d12b","7f8ebe0","4a22644"]`). Restoring that sha
  would have discarded rounds `_0018`, `_0028` and `_0038`. By commit date, the real tip `9f6d12b`
  is row 1.

## Verification
- Restore: `git rev-parse "HEAD^{tree}" "9f6d12b^{tree}"` → both `6ffa9c5c7cba08f147de3ebf2ae4648f90c53783`.
- Owner channels:
  1. `grep -c "| Option | Cost |" README.md` → `8`. `grep -c "If you answer:" README.md` → `8`. Both counters agree, so nothing has been answered.
  2. `ls jspdf*` → "No such file or directory" (jsPDF has not been vendored)
  3. `main` = `ef3220e` (2026-06-27), unchanged
  4. `git status --short --untracked-files=all` → clean
  5. The newest non-`auto/*` ref is `design-system`/`origin/design-system` at `3503537` (2026-08-13)
- Verify (`node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`):
  - `54 passed, 0 failed`
  - `tokens in sync: 22/22` and `fonts in sync: 4/4`. The colour, font-weight, radius and font-family
    checks each pass over 15 CSS sources.
  - `Test Files 12 passed (12)`, `Tests 31 passed (31)`
- Harness (`docs/btn-parity-proof.mjs`):
  - `buttons 2488f2d:index.html index.html` → 85 pairs across 17 elements, PASS
  - `segmented 021b966:index.html index.html` → 45 / 9, PASS
  - `toast de07ea8:index.html 10e8f39:index.html` → 5 / 1, PASS
  - `ds-disabled-hover 9f6d12b:design-system/src/styles.css design-system/src/styles.css` → 15 / 3, PASS, plus 1 undecidable rule
  - `toast-hit 3d3d5cc:index.html index.html` → `FAIL — 5 declaration(s) differ` over 10 pairs, exit 1.
    This is the expected result. All five `✗` rows are `#toastUndo` (`(base)`, `:hover`, `:disabled`,
    `:disabled:hover`, `:focus`), each `pointer-events (unset) → auto <- .toast-act`. None of the rows is `#toast`.

## What I did NOT do
- I did not answer any of the eight open decisions: jsPDF, chip padding, spacing scale, browser
  verification, segmented padding, input sizes, disabled-hover, and `docs/design-parity.md`. Each one
  moves pixels or adds a file, so the owner has to make the call.
- I did not retry Playwright or Chrome-DevTools MCP. Both are blocked by permissions, not just by
  running headless.
- I did not tick any acceptance-criterion box, because none changed state this round.

## Risk
- No code risk. This round changed no CSS, JS or test file. The diff is the restore commit plus
  `AUTOPILOT.md` and `SUMMARY.md`.
- The stall continues. Every remaining acceptance criterion is waiting on an owner decision in
  `README.md → ## Open decisions`. More autopilot rounds cannot clear it. A person has to answer one.
- Next round: this round's tip will be the only one on 2026-12-17. The tip choice therefore can't be
  checked against the sha sort. Still pick the tip with `--sort=-committerdate`.
