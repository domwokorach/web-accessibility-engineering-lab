# Web Accessibility Engineering Portfolio

## About this portfolio

This portfolio demonstrates my approach to web accessibility engineering, inclusive development, accessibility testing and technical remediation against WCAG 2.2 Level AA.

## Explore the portfolio

- Accessibility audits and WCAG evaluation
- Accessible UI component development
- Manual accessibility testing
- Automated accessibility testing
- Screen reader test plan (results pending)
- Accessibility defect identification and remediation
- CI/CD accessibility integration

## Hiring Manager Review Guide

To evaluate my technical accessibility capabilities:

1. Open the live demonstration website: [domwokorach.github.io/web-accessibility-engineering-lab](https://domwokorach.github.io/web-accessibility-engineering-lab/) (or open `index.html` directly in a browser).
2. Compare inaccessible and remediated components.
3. Navigate the website using only a keyboard.
4. Review the [manual and screen reader test plan](docs/accessibility-test-plan.md). Manual results are recorded as "Not run" until I complete them.
5. Inspect the [sample audit findings](docs/accessibility-audit.md): three seeded defects found by source inspection, each mapped to a remediation.
6. Review the source code and remediation decisions.
7. Execute the automated accessibility test suite.
8. Review GitHub Actions test results ([Actions tab](https://github.com/domwokorach/web-accessibility-engineering-lab/actions)).

## Run locally

Requires Node.js 22 and npm. The static demos also work without installing dependencies.

```sh
npm install
npx playwright install chromium
npm run test:a11y
```

Playwright launches the local server automatically. To browse manually, run `npm start` and visit http://127.0.0.1:4173. View the report with `npx playwright show-report`.

## Documentation index

- [Hiring manager guide](docs/hiring-manager-guide.md)
- [Accessibility audit](docs/accessibility-audit.md)
- [Test plan](docs/accessibility-test-plan.md)
- [Manual testing results](docs/manual-testing-results.md)
- [Screen reader testing](docs/screen-reader-testing.md)
- [Automated testing results](docs/automated-testing-results.md)
- [WCAG traceability matrix](docs/wcag-traceability-matrix.md)
- [Remediation log](docs/remediation-log.md)
- [Known limitations](docs/known-limitations.md)

## Accessibility Testing Methodology

My approach combines automated testing, manual inspection, assistive technology testing and WCAG-based evaluation.

Automated testing is used to identify detectable accessibility violations and prevent regressions. Manual and assistive technology testing are used to evaluate accessibility requirements that cannot be reliably assessed through automation alone.

## Accessibility Documentation

Each demonstration is documented with:

- Accessibility issue description
- Impact on disabled users
- WCAG success criteria
- Severity and prioritisation
- Steps to reproduce
- Recommended remediation
- Code implementation
- Verification results

## Current status

- **Automated:** 6 Playwright and axe-core tests pass locally. They cover the remediated page (zero detected violations), detection of the seeded failures, the skip link, form error handling, dialog focus and Escape, and status announcements without focus movement.
- **Manual and assistive technology:** the test plan is written (M01–M11) but not yet run. No screen reader results are claimed.
- **Audit:** three sample findings, identified by source inspection. Runtime reproduction and remediation verification are pending.

Automated checks cannot verify all WCAG requirements. The intentional-failure page is excluded from the zero-violation assertion. Reference: [WCAG 2.2](https://www.w3.org/TR/WCAG22/).

## Objective

To demonstrate practical accessibility engineering capabilities and the integration of accessibility throughout the software development lifecycle.
