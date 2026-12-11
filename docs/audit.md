# Sample accessibility findings and traceability

These are intentionally seeded defects, identified by source inspection. Severity is illustrative; runtime reproduction and remediation verification are pending.

| ID | Finding and reproduction | User impact | WCAG 2.2 | Example remediation | Severity |
|---|---|---|---|---|---|
| A01 | On before.html inspect the unnamed text input | Screen reader users may not know its purpose | 4.1.2 A; also evaluate 3.3.2 A | Explicit associated label in index.html | High |
| A02 | Measure grey text on white in before.html | Low vision users may struggle to read text | 1.4.3 AA | Dark text on white in index.html | High |
| A03 | Tab to the mouse-only control in before.html | Keyboard users cannot operate it | 2.1.1 A; 4.1.2 A | Native button in index.html | High |

## Verification mapping

A01 and A02: automated seeded-failure detection and manual checks M04/M10/M11. A03: manual M02/M07/M11 and keyboard interaction assertion. Additional form, dialog, status and disclosure checks are documented in the manual test plan. No actual screen reader or browser results are claimed.

## Issue template

- Title and affected URL/component
- Environment and assistive technology
- Steps to reproduce
- Actual and expected behaviour
- Disabled user impact
- WCAG criterion and level
- Severity and rationale
- Proposed remediation
- Retest evidence and status
