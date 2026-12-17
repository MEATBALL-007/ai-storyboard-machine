# SUMMARY — round `2026-12-18_0028`

## What I did
- Restored the previous round's tip `42a7b6f` (`2026-12-18_0018`) as its own commit (`0b9cf02`), because the
  runner cut this branch from `3503537` again. The tree identity matches:
  `HEAD^{tree}` = `42a7b6f^{tree}` = `46c6268dec6213ca95e093df68dbcc728bb550bf`.
- Checked all five owner-answer channels. None has an answer (details under Verification).
- Ran the three-stage Verify and all five `docs/btn-parity-proof.mjs` keys. Every result matches the baseline.
- Added this round's record to `## Next task` in `AUTOPILOT.md` and pointed the restore line at `2026-12-18_0028`.

## Why
- The prompt's `## Next task` was **empty**. Under hard rule 5 I followed the Next task in the restored
  `AUTOPILOT.md` and did not invent one. That task says a round with no answered owner decision is a
  no-op: restore the tip, check the five channels, run Verify and the harness, write this summary, and stop.
- Every remaining acceptance criterion depends on one of the eight owner decisions in `README.md`.
  Answering any of them would move pixels or add a file, which is the owner's call.
- I picked the tip by `--sort=-committerdate`, not by sorting shas. Sorting shas would have picked the
  wrong commit this round: `node -e` orders the two 12-18 tips as `["f177e2f","42a7b6f"]`, which puts
  the older `_0008` tip first. Restoring that would have thrown away `_0018`. The record of this
  wrong-method check is now **192 wrong picks out of 289 (192/285)**.

## Verification
- `git for-each-ref --sort=-committerdate`: row 1–2 = `42a7b6f` `_0018` (local + `origin/`), row 3–4 = `f177e2f` `_0008`.
  This branch's own ref still pointed at `3503537`.
- Five channels:
  1. `README.md`: `grep -c "| Option | Cost |"` → **8**, `grep -c "If you answer:"` → **8** (they agree, so no answer).
  2. `git ls-files | grep -i jspdf` → nothing.
  3. `main` → `ef3220e` (unchanged).
  4. `git status --short --untracked-files=all` → clean.
  5. Non-`auto/*` refs: the newest is `design-system` / `origin/design-system` at 2026-08-13 (`3503537`).
- `node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`:
  `54 passed, 0 failed`; check-tokens 22/22 tokens, 4/4 fonts, and 4 checks across 15 CSS sources all OK;
  vitest `12 passed (12)` files, `31 passed (31)` tests.
- Harness:
  - `buttons 2488f2d:index.html index.html` → PASS, 85 pairs / 17 elements
  - `segmented 021b966:index.html index.html` → PASS, 45 / 9
  - `toast de07ea8:index.html 10e8f39:index.html` → PASS, 5 / 1
  - `ds-disabled-hover 42a7b6f:design-system/src/styles.css design-system/src/styles.css` → PASS, 15 / 3, plus 1 undecidable rule
  - `toast-hit 3d3d5cc:index.html index.html` → `FAIL — 5 declaration(s) differ` over 10 pairs. All five `✗`
    rows are `#toastUndo` (`(base)`, `:hover`, `:disabled`, `:disabled:hover`, `:focus`), with `pointer-events`
    going from `(unset)` to `auto`. This is the expected result for the 2026-08-24 fix, not a regression.

## What I did NOT do
- I did not answer or apply any of the eight open decisions, and I did not restore `docs/design-parity.md`
  (that is decision 8).
- I did not retry the browser MCPs. They are blocked by permissions, and that is decision 4.
- I did not start any other work. The fallback work is used up.

## Risk
- Low. This round's diff beyond the restore touches only `AUTOPILOT.md` (Next task log) and this file.
- The real issue is outside the repo: the runner keeps cutting branches from `3503537`, and `main` has
  not moved since 2026-06-27. Until the owner answers a decision in `README.md → ## Open decisions` or
  merges a branch, every round will be a no-op like this one.
