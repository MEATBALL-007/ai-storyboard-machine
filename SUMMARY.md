# SUMMARY — round `2026-12-17_0018`

## What I did
- Restored the previous round's tip `2da9c05` (`2026-12-17_0008`) as its own commit. The runner cut
  this branch from `3503537` again. Tree identity confirmed:
  `HEAD^{tree}` = `2da9c05^{tree}` = `5b196ed623f0567067d28e59eb3bcc039758ce44`.
- Checked all five owner-answer channels. None has an answer (details under Verification).
- Ran the three-stage Verify and all five `docs/btn-parity-proof.mjs` keys. All match the baseline.
- Added this round's record to `## Next task` in `AUTOPILOT.md` and pointed the restore line at
  `2026-12-17_0018`.

## Why
- The prompt's `## Next task` was **empty**. Under hard rule 5 I followed the Next task in the restored
  `AUTOPILOT.md` and did not invent one. That task says that if no owner decision in
  `README.md → ## Open decisions` is answered, the round is a no-op: restore the tip, check the five
  channels, run Verify and the harness, write SUMMARY, then stop.
- I picked the tip with `git for-each-ref --sort=-committerdate`. Row 1 was `2da9c05`
  (`2026-12-17_0008`, local and `origin/` agree). It was the only tip dated 2026-12-17, which is the
  MASK case the previous round predicted. With one candidate, sorting by date and sorting by sha give
  the same answer, so I ran no A/B and left the statistics unchanged.

## Verification
- Restore: `git rev-parse "HEAD^{tree}" "2da9c05^{tree}"` → both `5b196ed623f0567067d28e59eb3bcc039758ce44`.
- Owner channels:
  1. `grep -c "| Option | Cost |" README.md` → `8`, and `grep -c "If you answer:" README.md` → `8`. Both counters agree, so nothing has been answered.
  2. `git ls-files | grep -i jspdf` and `ls jspdf*` → no output (jsPDF has not been vendored).
  3. `git rev-parse --short main` → `ef3220e`, unchanged.
  4. `git status --short --untracked-files=all` before the restore showed only the restore's own staged files. Nothing else was untracked.
  5. The newest non-`auto/*` ref is `design-system`/`origin/design-system` at `3503537` (2026-08-13).
- Verify (`node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`):
  - `54 passed, 0 failed`
  - `tokens in sync: 22/22` and `fonts in sync: 4/4`. The colour, font-weight, radius and font-family
    checks each pass over 15 CSS sources.
  - `Test Files 12 passed (12)`, `Tests 31 passed (31)`
- Harness (`docs/btn-parity-proof.mjs`):
  - `buttons 2488f2d:index.html index.html` → 85 pairs across 17 elements, PASS (markup coverage OK)
  - `segmented 021b966:index.html index.html` → 45 / 9, PASS
  - `toast de07ea8:index.html 10e8f39:index.html` → 5 / 1, PASS
  - `ds-disabled-hover 2da9c05:design-system/src/styles.css design-system/src/styles.css` → 15 / 3, PASS, plus 1 undecidable rule
  - `toast-hit 3d3d5cc:index.html index.html` → `FAIL — 5 declaration(s) differ` over 10 pairs.
    This is the expected result. All five `✗` rows are `#toastUndo` (`(base)`, `:hover`, `:disabled`,
    `:disabled:hover`, `:focus`). None of the rows is `#toast`.

## What I did NOT do
- I did not answer any of the eight open decisions: jsPDF, chip padding, spacing scale, browser
  verification, segmented padding, input sizes, disabled-hover, and `docs/design-parity.md`. Each one
  moves pixels or adds a file, so the owner has to make the call.
- I did not retry Playwright or Chrome-DevTools MCP. Permissions block both, not just the headless setup.
- I did not tick any acceptance-criterion box, because none changed state this round.

## Risk
- No code risk. This round changed no CSS, JS or test file. The diff is the restore commit plus
  `AUTOPILOT.md` and `SUMMARY.md`.
- The stall continues. Every remaining acceptance criterion is waiting on an owner decision in
  `README.md → ## Open decisions`. More autopilot rounds cannot clear it. A person has to answer one.
- Next round: 2026-12-17 will hold two tips (`_0008` = `2da9c05` and this round's). If the next round
  still runs on 12-17, or is the first of 12-18, the sha-sort shortcut gets a live test. It would pick
  the wrong tip if this round's closing sha sorts below `2da9c05`. Pick the tip with `--sort=-committerdate`.
