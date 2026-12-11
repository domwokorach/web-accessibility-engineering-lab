# Known limitations

- **Starter scope.** Small demo set (form, dialog, status message, disclosure, skip link). Not a full audit of a real product, and no conformance claim is made.
- **Manual testing not run.** All checks M01–M11 are "Not run". See [manual-testing-results.md](manual-testing-results.md).
- **No screen reader results.** NVDA and VoiceOver testing has not been performed. See [screen-reader-testing.md](screen-reader-testing.md).
- **Audit by source inspection.** Findings A01–A03 were identified by reading the source and are confirmed only by automated detection, not runtime reproduction with assistive technology. Severity ratings are illustrative.
- **Automated coverage is partial.** axe-core finds a subset of issues. Zoom, reflow, focus visibility, focus trapping and screen reader output are not asserted automatically.
- **Single browser.** Playwright runs Chromium only.
- **Intentional failures.** `before.html` is deliberately inaccessible; do not treat it as a model.
