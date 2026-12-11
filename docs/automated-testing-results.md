# Automated testing results

Playwright with axe-core (`@axe-core/playwright`), run against a local static server. Source: [`tests/accessibility.spec.cjs`](../tests/accessibility.spec.cjs). Run with `npm run test:a11y`.

## Latest results

- **Local run (2026-12-11):** 6 passed, 0 failed.
- **GitHub Actions (2026-12-11, push to `master`):** passed. See the [Actions tab](https://github.com/domwokorach/web-accessibility-engineering-lab/actions).

## Tests

| # | Test | What it asserts | Related manual check |
|---|---|---|---|
| 1 | Remediated page has no detected violations | axe finds no violations on `index.html` | M10 |
| 2 | Failure fixture detects label and contrast issues | axe reports `label` and `color-contrast` on `before.html` | M11 |
| 3 | Skip link moves focus to main | First Tab focuses the skip link; Enter focuses `main` | M01 |
| 4 | Invalid form identifies error and restores input focus | Blank submit focuses the input, shows the error text, sets `aria-invalid`; valid submit shows success status | M03 |
| 5 | Dialog opens with focus and Escape restores it | Dialog is visible, close button focused, axe clean, Escape closes and returns focus | M05 |
| 6 | Status updates without moving focus | Space on Add item updates the count text; focus stays on the button | M07 |

## What these results do not show

- Zero axe violations is not WCAG conformance. Automated tools detect only a subset of issues.
- Test 6 checks the status text changes, not that a screen reader announces it (M07).
- Focus trapping (M05), zoom and reflow (M09) and contrast measurement (M10) are not asserted automatically.
- `before.html` is intentionally inaccessible and excluded from the zero-violation assertion.
