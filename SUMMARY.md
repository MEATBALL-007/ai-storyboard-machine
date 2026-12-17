# SUMMARY — round `2026-12-17_0038`

## What I did
- Restored the previous round's tip `18d2a4e` (`2026-12-17_0028`) as its own commit. The runner cut
  this branch from `3503537` again. Tree identity confirmed:
  `HEAD^{tree}` = `18d2a4e^{tree}` = `b32ce23f036ea1fc902716a285a61e776dc1b469`.
- Checked all five owner-answer channels. None has an answer (details under Verification).
- Ran the three-stage Verify and all five `docs/btn-parity-proof.mjs` keys. All match the baseline.
- Recorded this round's A/B measurement in `## Next task` of `AUTOPILOT.md` and pointed the restore
  line at `2026-12-17_0038`.

## Why
- The prompt's `## Next task` was **empty**. Under hard rule 5 I followed the Next task in the restored
  `AUTOPILOT.md` and did not invent one. That task says that if no owner decision in
  `README.md → ## Open decisions` has been answered, the round is a no-op: restore the tip, check the
  five channels, run Verify plus the harness, write this summary, and stop.
- Every remaining acceptance criterion is blocked on one of the eight owner decisions in `README.md`.
  Each one moves pixels or adds a file, so the owner has to make it, not an agent.
- I picked the tip with `for-each-ref --sort=-committerdate`, not by sorting shas. On 2026-12-17 there
  are now three tips. The sha-sorted ("trap") form puts `2da9c05` first. Restoring that would have
  thrown away rounds `_0018` and `_0028`. I compared the hex strings with `node -e`, which printed
  `[ '2da9c05', '18d2a4e', '07869eb' ]`, so the real tip `18d2a4e` comes 2nd of 3. That is TAILS, as
  `_0028` predicted. The record is now **191/287 (191/283)**.

## Verification
- `git for-each-ref --sort=-committerdate` (before restore): row 1 was `18d2a4e` `_0028`, row 3 was
  `07869eb` `_0018` and row 5 was `2da9c05` `_0008`. The local and `origin/` copies match, and my own
  ref still pointed at `3503537`.
- `git rev-parse "HEAD^{tree}" "18d2a4e^{tree}"` printed the same sha twice (`b32ce23f…`).
- Owner channels:
  1. `grep -c "| Option | Cost |" README.md` returned 8, and `grep -c "If you answer:" README.md`
     returned 8. They agree, so nothing has been answered.
  2. `git ls-files | grep -i jspdf` found nothing.
  3. `main` is still `ef3220e`.
  4. `git status --short --untracked-files=all` is clean.
  5. The newest non-`auto/*` ref is `design-system` at 2026-08-13.
- Verify (`node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`)
  passed all three stages:
  - `54 passed, 0 failed`
  - tokens 22/22, fonts 4/4, and four checks over 15 CSS sources all clean
  - `Test Files 12 passed (12)`, `Tests 31 passed (31)`
- Harness keys:
  - `buttons` (`2488f2d:index.html` → live): 85 pairs / 17 elements, PASS.
  - `segmented` (`021b966:index.html` → live): 45 / 9, PASS.
  - `toast` (`de07ea8:index.html` → `10e8f39:index.html`): 5 / 1, PASS.
  - `ds-disabled-hover` (`18d2a4e:design-system/src/styles.css` → live): 15 / 3, PASS, plus 1
    undecidable rule that is identical in both versions.
  - `toast-hit` (`3d3d5cc:index.html` → live): `FAIL — 5 declaration(s) differ` over 10 pairs. This is
    the expected result for that key. All five `✗` rows are `#toastUndo` (`(base)`, `:hover`,
    `:disabled`, `:disabled:hover`, `:focus`), and none is `#toast`.

## What I did NOT do
- I did not answer or apply any of the eight open decisions (jsPDF, chip padding, spacing scale,
  browser verification, segmented padding, inputs, disabled-hover, `docs/design-parity.md`).
- I did not start any other work. Fallback work has been exhausted for months.

## Risk
- None in the code: this round changed only `AUTOPILOT.md` and `SUMMARY.md`.
- The stall continues. The runner still cuts every branch from `3503537`, and nothing has been merged
  into `main`. Only a person can clear it, by answering a decision in `README.md` or fixing the
  runner's base commit.
- Still not verified in a real browser. The browser MCP tools are permission-blocked (decision 4).
