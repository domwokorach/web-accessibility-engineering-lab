# Screen reader testing

**Status: not started.** No screen reader results are claimed anywhere in this portfolio.

## Planned combinations

| Screen reader | Browser | OS | Status |
|---|---|---|---|
| NVDA | Firefox or Chrome | Windows | Not run |
| VoiceOver | Safari | macOS | Not run |

## Checks to perform

These are the screen reader checks from the [test plan](accessibility-test-plan.md):

| ID | Steps | Expected result | WCAG target | Result |
|---|---|---|---|---|
| M04 | Use screen reader to navigate form and submit | Label, required state, error and success status available | 4.1.2, 4.1.3 | Not run |
| M06 | Open modal with screen reader | Dialog role and title announced | 4.1.2 | Not run |
| M07 | Activate Add item with Space | Updated count announced without focus movement | 4.1.3 | Not run |
| M08 | Activate disclosure with keyboard and screen reader | Content toggles; expanded state available | 2.1.1, 4.1.2 | Not run |

## Recording results

Record each result in [manual-testing-results.md](manual-testing-results.md), including the exact announcement heard where it differs from the expected result. Automated tests cannot confirm what a screen reader announces.
