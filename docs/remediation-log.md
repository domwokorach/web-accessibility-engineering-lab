# Remediation log

Seeded defects in `before.html` and their fixes in `index.html`. Status reflects what has actually been verified.

| ID | Defect | WCAG | Fix | Automated verification | Manual verification |
|---|---|---|---|---|---|
| A01 | Text input has no accessible name | 4.1.2, 3.3.2 | Explicit `<label>` associated with the input | Test 2 detects `label` on `before.html`; test 1 passes on `index.html` | Pending (M04, M11) |
| A02 | Grey text on white fails contrast | 1.4.3 | Dark text on white | Test 2 detects `color-contrast` on `before.html`; test 1 passes on `index.html` | Pending (M10, M11) |
| A03 | Mouse-only control, not keyboard operable | 2.1.1, 4.1.2 | Native `<button>` | Test 6 operates the button by keyboard | Pending (M02, M07, M11) |

See [accessibility-audit.md](accessibility-audit.md) for impact and severity. Entries move to "verified" only after the manual checks are run and recorded in [manual-testing-results.md](manual-testing-results.md).
