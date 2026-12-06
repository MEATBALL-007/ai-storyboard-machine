# SUMMARY — round `2026-12-07_0005`

## What I did
- Restored the previous round's tip `af22014` (`2026-12-06_0035`) as its own commit, because this branch was
  again cut from the stale `3503537`. `HEAD^{tree}` = `af22014^{tree}` = `ee979667…`, so every path matches.
- Checked all five owner-answer channels. None has an answer, so I ran the queued no-op round and took no other task.
- Ran the three-stage Verify and all five parity-harness keys. Results are below.
- Added this round's record to `AUTOPILOT.md → ## Next task` and pointed the next round at the `_0005` tip.

## Why
- The prompt's "Next task" arrived **empty**. The restored `AUTOPILOT.md` queues a no-op: restore, check the
  channels, verify, write SUMMARY, end. Under hard rule 5 I did not invent a substitute task.
- All remaining work is blocked on the eight `README.md → ## Open decisions` items. Each one moves pixels or
  adds a file, so the owner has to decide. I answered none of them.
- I picked the restore target with `git for-each-ref --sort=-committerdate`, which put `af22014` (`_0035`) in
  row 1. Sorting the four 12-06 shas by hex (the known-wrong method) puts `d446e1c` first, which would have
  dropped `_0035`'s work. The previous round predicted that outcome, and this round measured it.

## Verification
- `git rev-parse HEAD^{tree} af22014^{tree}` → both `ee979667eabac1e55558b2efa8043f26542b42a3`.
- Owner channels: `grep -c "| Option | Cost |" README.md` → 8, `grep -c "If you answer:"` → 8 (they agree);
  `git ls-files | grep -i jspdf` → nothing; `git status --short --untracked-files=all` → clean;
  `main` / `origin/main` / `mac/main` = `ef3220e`; newest non-`auto/*` ref is `design-system` at 2026-08-13.
- Verify `node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`:
  `54 passed, 0 failed`; check-tokens reported 22/22 tokens, 4/4 fonts, and 4 checks clean across 15 CSS sources;
  vitest `12 passed (12)` files, `31 passed (31)` tests. All exited 0.
- Harness `docs/btn-parity-proof.mjs`:
  - `buttons 2488f2d:index.html index.html` → 85 pairs / 17 elements, PASS, markup coverage OK
  - `segmented 021b966:index.html index.html` → 45 / 9, PASS, markup coverage OK
  - `toast de07ea8:index.html 10e8f39:index.html` → 5 / 1, PASS
  - `ds-disabled-hover af22014:design-system/src/styles.css design-system/src/styles.css` → 15 / 3, PASS + 1 undecidable (`.pui-menu__item:last-child`)
  - `toast-hit 3d3d5cc:index.html index.html` → `FAIL — 5 declaration(s) differ` across 10 pairs. All five ✗ rows are
    `#toastUndo` (`(base)`, `:hover`, `:disabled`, `:disabled:hover`, `:focus`), `pointer-events (unset)→auto <- .toast-act`,
    and there are none on `#toast`. This FAIL is the expected result: the key records a deliberate behaviour fix and is not a regression guard.

## What I did NOT do
- I changed no CSS, HTML, JS, or test file. The only edits are `AUTOPILOT.md` (the Next task record) and this file.
- I did not answer any of the eight open decisions, restore `docs/design-parity.md` (decision 8), or retry the browser MCPs (decision 4).

## Risk
- Low. The diff is documentation only, plus the restore commit, which is tree-identical to `af22014`.
- The stall still needs a person. No round can unblock the remaining acceptance criteria until the owner answers
  something in `README.md → ## Open decisions`.
