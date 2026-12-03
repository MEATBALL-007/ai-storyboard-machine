# SUMMARY — round 2026-12-04_0009

## What I did
- Restored the previous round's tip `d5a97e7` (`2026-12-03_0039`) onto this branch's stale base
  (`3503537`) as its own commit (`52e7da5`). `HEAD^{tree}` and `d5a97e7^{tree}` both print
  `b31db6d99a17…`, so the trees match on every path.
- Checked all five owner-answer channels. Nobody has answered (details under Verification).
- Ran the full three-stage Verify command and all five `docs/btn-parity-proof.mjs` keys.
- Added this round's block to `## Next task` in `AUTOPILOT.md` and pointed it at this round's
  tip (commit `e0037c3`).

## Why
- The prompt's "Next task" was **empty**, so I followed the one in the restored `AUTOPILOT.md`.
  It says that if no decision in README's `## Open decisions` has been answered, the round is a
  no-op: restore, check the channels, run Verify and the harness, write the summary, stop.
  Hard rule 5 forbids inventing a substitute task, so I didn't.
- I chose which tip to restore with `for-each-ref --sort=-committerdate`, not by sorting sha
  text. `2026-12-03` held 4 tips. Sorting the shas also put the real tip `d5a97e7` in row 1, so
  this round's A/B is **heads**. Running record for the sha-sort method: tails 161 of 249
  (161/245).

## Verification
- `git for-each-ref --sort=-committerdate …`: row 1 = `d5a97e7` `_0039`, with local and
  `origin/` agreeing. This branch's own ref still pointed at `3503537` when I read the list.
- `git rev-parse HEAD^{tree} d5a97e7^{tree}` printed the same sha twice: `b31db6d99a1704f6ad5fba53dbbbb02016032b3a`.
- Owner channels:
  - `grep -c "| Option | Cost |" README.md` printed 8, and `grep -c "If you answer:"` printed 8.
  - No `jspdf` file is tracked.
  - `git status --short --untracked-files=all` printed nothing.
  - `main` is still `ef3220e`.
  - No non-`auto/*` ref is newer than 2026-08-13 (`design-system` / `origin/design-system` = `3503537`).
- Verify (`node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`)
  passed: `54 passed, 0 failed`; tokens 22/22, fonts 4/4, and all four scans clean across 15 CSS
  sources; vitest `12 passed (12)` files, `31 passed (31)` tests.
- Harness:
  - `buttons 2488f2d:index.html index.html`: PASS, 85 pairs across 17 elements.
  - `segmented 021b966:index.html index.html`: PASS, 45/9.
  - `toast de07ea8:index.html 10e8f39:index.html`: PASS, 5/1.
  - `ds-disabled-hover d5a97e7:design-system/src/styles.css design-system/src/styles.css`: PASS,
    15/3, plus 1 undecidable rule.
  - `toast-hit 3d3d5cc:index.html index.html`: `FAIL — 5 declaration(s) differ` across 10 pairs.
    This is the expected result: all five ✗ rows are `#toastUndo` (`(base)`, `:hover`,
    `:disabled`, `:disabled:hover`, `:focus`), and none is `#toast`.

## What I did NOT do
- I didn't answer any of the eight open decisions in README. They move pixels, add files or
  concern git history, so the owner has to make them.
- I didn't try the browser MCPs (decision 4). They are blocked by permissions, not just by the
  headless setup.
- I didn't change any CSS, JS, tests or the Verify command.

## Risk
- Low for this round's own changes: they are a pure restore plus documentation. The tree matches
  the previous tip exactly.
- The project is still stalled. Every round since late August has been a no-op because nobody has
  answered the eight decisions in `README.md → ## Open decisions`. More rounds will not unblock
  it; a person has to answer.
- The runner still cuts every branch from `3503537` instead of from the previous round's tip.
  If a future round skips the restore, it will look finished on a stale tree and lose work.
