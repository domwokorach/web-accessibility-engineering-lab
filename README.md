# Web Accessibility Engineering Lab

A starter portfolio demonstrating accessible development, defect reproduction, remediation and regression testing against selected WCAG 2.2 A/AA criteria.

## Hiring manager: 10-minute review

1. Open the deployed site (or open `index.html` directly in a browser).
2. Use Tab, Shift+Tab, Enter, Space and Escape to exercise the form, dialog, status and disclosure examples.
3. Follow the intentional failures link; compare accessible names, contrast and keyboard operation.
4. Read [manual test instructions](docs/manual-testing.md) and the [sample audit](docs/audit.md).
5. Review `app.js`, `index.html` and `tests/accessibility.spec.cjs` for implementation and assertions.
6. Open the GitHub Actions tab to inspect actual workflow results once the repository has been pushed.

## Run locally

Requires Node.js 22 and npm. The static demos also work without installing dependencies.

```sh
npm install
npx playwright install chromium
npm run test:a11y
```

Playwright launches the local server automatically. To browse manually, run `npm start` and visit http://127.0.0.1:4173. View the report with `npx playwright show-report`.

## Publish on GitHub

Create a public repository, upload the contents of this folder (including `.github`), and enable GitHub Pages under Settings → Pages → Deploy from a branch → main / (root). Add the actual deployed URL to this README. Run the accessibility workflow and commit the generated package-lock.json; then change the workflow install command to `npm ci` for reproducibility.

## Scope and evidence

This is a starter implementation, not a completed accessibility audit or a conformance claim. The failure page is intentionally excluded from the zero-violation assertion; it has its own positive detection test. Automated checks cannot verify all WCAG requirements or actual assistive technology announcements. Record your own test environment and results before presenting this portfolio as verified work. Do not claim tools or assistive technologies you have not personally used.

Reference: [WCAG 2.2](https://www.w3.org/TR/WCAG22/).
# web-accessibility-engineering-lab
