# Manual testing results

Results for the checks defined in [accessibility-test-plan.md](accessibility-test-plan.md). **No manual check has been run yet**; every result is "Not run". Do not treat this page as evidence of conformance until entries below are completed.

## Test environment (complete before running)

| Field | Value |
|---|---|
| Tester | |
| Date | |
| OS and version | |
| Browser and version | |
| Assistive technology and version | |

## Results

| ID | Steps | Expected result | WCAG target | Result |
|---|---|---|---|---|
| M01 | Reload; press Tab then Enter | Skip link visible; focus moves to main | 2.4.1, 2.4.7 | Not run |
| M02 | Tab through page, reverse with Shift+Tab | Logical focus order and visible focus | 2.4.3, 2.4.7, 2.4.11 | Not run |
| M03 | Submit blank form; then invalid email | Error is visible and associated with focused input | 3.3.1, 3.3.2 | Not run |
| M04 | Use screen reader to navigate form and submit | Label, required state, error and success status available | 4.1.2, 4.1.3 | Not run |
| M05 | Open modal; Tab and Shift+Tab; Escape | Background not operable; dialog closes; focus returns | 2.1.1, 2.1.2, 2.4.3 | Not run |
| M06 | Open modal with screen reader | Dialog role and title announced | 4.1.2 | Not run |
| M07 | Activate Add item with Space | Updated count announced without focus movement | 4.1.3 | Not run |
| M08 | Activate disclosure with keyboard and screen reader | Content toggles; expanded state available | 2.1.1, 4.1.2 | Not run |
| M09 | Zoom to 200%, then 400% at 1280px viewport | No loss of content; no two-dimensional scrolling | 1.4.4, 1.4.10 | Not run |
| M10 | Measure text and UI contrast with a contrast analyser | Normal text 4.5:1, large text 3:1; applicable UI 3:1 | 1.4.3, 1.4.11 | Not run |
| M11 | Inspect intentional failure page | Missing name, low contrast and mouse-only control reproduced | 1.4.3, 2.1.1, 4.1.2 | Not run |

## Failure record

For each failed check record: actual result, user impact, screenshot or recording, issue link and retest outcome.
