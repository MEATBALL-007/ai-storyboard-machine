# SUMMARY — round `2026-12-18_0038`

## What I did
- Restored the previous round's tip `b256d54` (`2026-12-18_0028`) as its own commit (`44014ba`), because the
  runner cut this branch from `3503537` again. The tree identity matches:
  `HEAD^{tree}` = `b256d54^{tree}` = `22675956facdacf377c644431c6e9ed993741a6e`.
- Checked all five owner-answer channels. None has an answer (details under Verification).
- Ran the three-stage Verify and all five `docs/btn-parity-proof.mjs` keys. Every result matches the baseline.
- Added this round's record to `## Next task` in `AUTOPILOT.md` and pointed the restore line at `2026-12-18_0038`.

## Why
- The prompt's `## Next task` was **empty**. Under hard rule 5 I followed the Next task in the restored
  `AUTOPILOT.md` and did not invent one. That task says a round with no answered owner decision is a
  no-op: restore the tip, check the five channels, run Verify and the harness, write this summary, and stop.
- Every remaining acceptance criterion depends on one of the eight owner decisions in `README.md`.
  Each of those decisions either moves pixels or adds a file, so the owner has to make it. An agent shouldn't.
- I picked the tip with `for-each-ref --sort=-committerdate` and checked it by refname. Sorting by sha
  (the "trap form") would have restored the wrong commit this round: `node -e` ranks
  `["f177e2f","b256d54","42a7b6f"]`, so row 1 is `f177e2f` (`_0008`). That would have silently thrown away
  `_0018` and `_0028`. This is a live measurement, and the tally is now **tails 193/290 (193/286)**.

## Verification
- Tip selection: `for-each-ref` rows 1–2 = `b256d54` `_0028`, rows 3–4 = `42a7b6f` `_0018`, rows 5–6 =
  `f177e2f` `_0008`. The local and `origin/` copies agree, and this round's own ref was still on `3503537`.
- Owner channels:
  1. `README.md`: `grep -c "| Option | Cost |"` → **8**, `grep -c "If you answer:"` → **8**. Both counts agree, so nothing has been answered.
  2. `git ls-files | grep -i jspdf` → no output.
  3. `main` = `ef3220e` (2026-06-27), unchanged.
  4. `git status --short --untracked-files=all` → clean.
  5. The newest non-`auto/*` ref is `design-system` / `origin/design-system` at `3503537` (2026-08-13), unchanged.
- Verify (`node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`):
  `54 passed, 0 failed`. Tokens 22/22, fonts 4/4, and the four literal checks over 15 CSS sources all OK.
  Vitest: `12 passed (12)` files and `31 passed (31)` tests.
- Harness:
  - `buttons` (`2488f2d:index.html` → `index.html`): PASS on 85 pairs across 17 elements.
  - `segmented` (`021b966:index.html` → `index.html`): PASS on 45 pairs across 9 elements.
  - `toast` (`de07ea8:index.html` → `10e8f39:index.html`): PASS on 5 pairs across 1 element.
  - `ds-disabled-hover` (`b256d54:design-system/src/styles.css` → live): PASS on 15 pairs across 3 elements,
    plus 1 undecidable rule that the harness lists itself.
  - `toast-hit` (`3d3d5cc:index.html` → `index.html`): `FAIL — 5 declaration(s) differ` on 10 pairs. All five
    `✗` rows are `#toastUndo` (`(base)`, `:hover`, `:disabled`, `:disabled:hover`, `:focus`), each going from
    `pointer-events` `(unset)` to `auto <- .toast-act`, and `#toast` has no rows. This is the expected result,
    because it records the deliberate 2026-08-24 Undo-button fix.

## What I did NOT do
- I didn't answer, apply or partially apply any of the eight open decisions, including the chip, segmented
  and input padding, jsPDF, and the browser check.
- I didn't retry the Playwright or Chrome-DevTools MCPs. They are blocked by permissions, and that hasn't changed.
- I didn't restore `docs/design-parity.md` (decision 8).
- I didn't touch `index.html`, any CSS, the tests, the PURE-LOGIC/TESTS markers or `storyboard-simulator.html`.

## Risk
- The commits only touch docs (`AUTOPILOT.md` and `SUMMARY.md`) on top of a verified tree-identical restore.
  No code changed.
- The project has stalled. Every acceptance criterion that is still open waits on a person answering
  `README.md → ## Open decisions`, and further rounds can't change that.
- The runner keeps cutting branches from `3503537`. If a round skipped the restore, or ranked tips by sha,
  it would lose work without any visible sign. This round avoided both.
