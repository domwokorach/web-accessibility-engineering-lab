# Accessibility test plan

Manual checks for the demo pages, aligned to WCAG 2.2 A/AA. Record outcomes in [manual-testing-results.md](manual-testing-results.md) and [screen-reader-testing.md](screen-reader-testing.md). Automated coverage is in [automated-testing-results.md](automated-testing-results.md).

Record browser/version, OS, assistive technology/version, tester and date. Use NVDA with Firefox or Chrome, and VoiceOver with Safari where available.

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

For each failed check record actual result, user impact, screenshot or recording if appropriate, issue link and retest outcome. Do not enter real personal information.
