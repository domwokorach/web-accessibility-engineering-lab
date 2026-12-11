# WCAG 2.2 traceability matrix

Maps each targeted success criterion to its implementation, automated coverage and manual check. "Not run" means the manual check is defined but has not been performed.

| SC | Level | Component | Automated coverage | Manual check | Manual status |
|---|---|---|---|---|---|
| 1.4.3 Contrast (Minimum) | AA | Text | axe `color-contrast` (tests 1, 2) | M10, M11 | Not run |
| 1.4.4 Resize Text | AA | Page | None | M09 | Not run |
| 1.4.10 Reflow | AA | Page | None | M09 | Not run |
| 1.4.11 Non-text Contrast | AA | UI components | None | M10 | Not run |
| 2.1.1 Keyboard | A | Controls, dialog, disclosure | Tests 3, 5, 6 | M05, M08, M11 | Not run |
| 2.1.2 No Keyboard Trap | A | Dialog | Test 5 (Escape closes) | M05 | Not run |
| 2.4.1 Bypass Blocks | A | Skip link | Test 3 | M01 | Not run |
| 2.4.3 Focus Order | A | Page, dialog | Test 5 (initial focus) | M02, M05 | Not run |
| 2.4.7 Focus Visible | AA | Page | None | M01, M02 | Not run |
| 2.4.11 Focus Not Obscured (Minimum) | AA | Page | None | M02 | Not run |
| 3.3.1 Error Identification | A | Form | Test 4 | M03 | Not run |
| 3.3.2 Labels or Instructions | A | Form | axe `label` (tests 1, 2) | M03 | Not run |
| 4.1.2 Name, Role, Value | A | Form, dialog, disclosure | axe rules (tests 1, 2, 5) | M04, M06, M08, M11 | Not run |
| 4.1.3 Status Messages | AA | Form status, item count | Tests 4, 6 (text only) | M04, M07 | Not run |

Seeded defects A01–A03 are traced to these criteria in [accessibility-audit.md](accessibility-audit.md).
