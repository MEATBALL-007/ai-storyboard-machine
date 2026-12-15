# SUMMARY — round `2026-12-16_0038`

## What I did
- Restored the previous round's tip `7f8ebe0` (`2026-12-16_0028`) as its own commit, because the
  runner again cut this branch from `3503537`. Tree identity confirmed:
  `HEAD^{tree}` = `7f8ebe0^{tree}` = `10f92b888fb6d438c082499e70d7338be498bd07`.
- Checked all five owner-answer channels. None has an answer (details under Verification).
- Ran the three-stage Verify and all five `docs/btn-parity-proof.mjs` keys. All match the baseline.
- Appended this round's record to `## Next task` in `AUTOPILOT.md` and pointed the restore line at
  `2026-12-16_0038`.

## Why
- The prompt's `## Next task` was **empty**. Per hard rule 5, I followed the Next task in the restored
  `AUTOPILOT.md` and did not invent one. It says that if no owner decision in
  `README.md → ## Open decisions` has been answered, the round is a no-op: restore, check the five
  channels, run Verify and the harness, write SUMMARY, and stop.
- I picked the tip with `git for-each-ref --sort=-committerdate`, not by sorting sha strings. On
  2026-12-16 there are three tips (`7f8ebe0`, `4a22644`, `ffa9a4d`). Sorting their shas puts
  `ffa9a4d` first (`node -e` output: `[ 'ffa9a4d', '7f8ebe0', '4a22644' ]`). Restoring that one would
  have discarded rounds `_0018` and `_0028`. The real tip `7f8ebe0` is row 1 by commit date.

## Verification
- Restore: `git rev-parse "HEAD^{tree}" "7f8ebe0^{tree}"` → both `10f92b888fb6d438c082499e70d7338be498bd07`.
- Owner channels:
  1. `grep -c "| Option | Cost |" README.md` → `8`; `grep -c "If you answer:" README.md` → `8` (unanswered, counters agree)
  2. `git ls-files | grep -i jspdf` → no output (no vendored jsPDF)
  3. `main` = `ef3220e` (2026-06-27), unchanged
  4. `git status --short --untracked-files=all` → clean
  5. Newest non-`auto/*` ref is `design-system`/`origin/design-system` at `3503537` (2026-08-13)
- Verify (`node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`):
  - `54 passed, 0 failed`
  - `tokens in sync: 22/22`, `fonts in sync: 4/4`, and the colour / font-weight / radius / font-family
    checks each pass over 15 CSS sources
  - `Test Files 12 passed (12)`, `Tests 31 passed (31)`
- Harness (`docs/btn-parity-proof.mjs`):
  - `buttons 2488f2d:index.html index.html` → 85 pairs / 17 elements, PASS
  - `segmented 021b966:index.html index.html` → 45 / 9, PASS
  - `toast de07ea8:index.html 10e8f39:index.html` → 5 / 1, PASS
  - `ds-disabled-hover 7f8ebe0:design-system/src/styles.css design-system/src/styles.css` → 15 / 3, PASS, plus 1 undecidable rule
  - `toast-hit 3d3d5cc:index.html index.html` → `FAIL — 5 declaration(s) differ` over 10 pairs. This
    is the expected result: all five `✗` rows are `#toastUndo` (`(base)`, `:hover`, `:disabled`,
    `:disabled:hover`, `:focus`) and none are `#toast`.

## What I did NOT do
- I did not answer any of the eight open decisions (jsPDF, chip padding, spacing scale, browser
  verification, segmented padding, input sizes, disabled-hover, `docs/design-parity.md`). Each one
  moves pixels or adds a file, so it is the owner's call.
- I did not retry Playwright or Chrome-DevTools MCP. They are permission-blocked, not just headless.
- I did not tick any acceptance-criterion box. None changed state this round.

## Risk
- None in code: this round changed no CSS, JS, or test file. The diff is the restore commit plus
  `AUTOPILOT.md` and `SUMMARY.md`.
- The stall continues. All remaining acceptance criteria are waiting on owner decisions in
  `README.md → ## Open decisions`. More autopilot rounds cannot clear it; it needs a person to answer one.
- Next round: 2026-12-16 will hold 4 tips. The sha-sort form would pick `ffa9a4d` unless this
  round's closing sha sorts above it. Always pick the tip with `--sort=-committerdate`.
