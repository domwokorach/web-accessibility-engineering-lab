# Hiring manager guide

A 10-minute path through this portfolio.

1. **Live site:** https://domwokorach.github.io/web-accessibility-engineering-lab/
2. **Compare:** open `before.html` (intentional failures) beside `index.html` (remediated). See [remediation-log.md](remediation-log.md).
3. **Keyboard only:** use Tab, Shift+Tab, Enter, Space and Escape on the form, dialog, status and disclosure examples.
4. **Audit:** [accessibility-audit.md](accessibility-audit.md), with impact, WCAG criteria and severity per finding.
5. **Traceability:** [wcag-traceability-matrix.md](wcag-traceability-matrix.md).
6. **Code:** `index.html`, `app.js`, `style.css`.
7. **Automated tests:** `npm install && npx playwright install chromium && npm run test:a11y`. Results in [automated-testing-results.md](automated-testing-results.md).
8. **CI:** [GitHub Actions](https://github.com/domwokorach/web-accessibility-engineering-lab/actions).
9. **Honest status:** [known-limitations.md](known-limitations.md). Manual and screen reader testing are planned ([test plan](accessibility-test-plan.md)) but not yet run.
