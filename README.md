# Toolshop QA: Manual Testing Project

Manual testing of the **with-bugs** version of [Practice Software Testing](https://testsmith-io.github.io/practice-software-testing/) (the Toolshop e-commerce practice application), based on its Sprint 5 user stories. Requirements, test cases, bugs and traceability are documented in Jira and exported to a single workbook.

![Summary sheet](docs/images/summary-sheet.png)

## At a glance

| | |
|---|---|
| Application under test | Practice Software Testing (Toolshop), with-bugs version |
| Reference version | Full v5 site, used to confirm expected behavior |
| Requirements | 11 user stories, 79 acceptance criteria (4 epics) |
| Test cases | 107 (47 passed, 41 failed, 19 blocked) |
| Bugs logged | 37 (1 critical, 14 major, 18 minor, 4 trivial) |
| Test period | 8 Nov 2026 to 13 Dec 2026 |
| Tools | Jira, Excel |

## What is in this repository

| Path | Contents |
|---|---|
| `Toolshop_QA.xlsx` | The main deliverable: summary, user stories, acceptance criteria, test cases, bugs, screenshots, traceability and discrepancies |
| `docs/test-plan.md` | Scope, approach, environment, severity rules and limitations |
| `docs/test-summary-report.md` | Results, findings and recommendations |
| `docs/images/` | Screenshots of the Jira setup and the workbook |
| `screenshots/` | Evidence for each bug, with the same file names as in the workbook |

## Workbook sheets

| Sheet | What it shows |
|---|---|
| Summary | Scope, key figures, results by epic, discrepancy counts and limitations |
| Epics | The four epics |
| User Stories | The eleven stories, with counts of acceptance criteria, test cases and bugs |
| Acceptance Criteria | Every criterion in Given / When / Then form |
| Test Cases | Pre-conditions, steps with data and expected results, post-conditions, status and actual results |
| Bugs | Severity, priority, steps to reproduce, expected and actual results, and screenshot names |
| Screenshots | The evidence images, one row per image |
| Traceability | Each acceptance criterion linked to its test cases and bugs |
| Discrepancies | Where the documentation and the application differ |

## How I worked

1. **Requirements.** Took the Sprint 5 user stories and wrote each acceptance criterion in Given / When / Then form.
2. **Test design.** Wrote test cases for every criterion using equivalence partitioning, boundary value analysis and negative testing, plus a few observed cases for behavior the documentation does not cover.
3. **Execution.** Ran every case on the with-bugs site and compared failures with the full v5 site to find out whether a defect is specific to with-bugs.
4. **Defect reporting.** Logged each defect in Jira with steps to reproduce, expected and actual results, severity, priority and screenshots, and linked it to its test case and user story.
5. **Traceability.** Linked every story to its test cases (`tests`) and every bug to its story and test cases (`relates to`).
6. **Reporting.** Summarized the results and listed where the documentation and the application disagree.

## Jira setup

- A custom **Test Case** work type with pre-conditions, steps, post-conditions, actual results and test type fields.
- A test workflow with the statuses Ready for Test, In Progress, Passed, Failed and Blocked.
- A **Bug** work type with steps to reproduce, expected result, actual results, severity and environment fields.
- Severity (Critical, Major, Minor, Trivial) and priority are set on every bug, using the rules in the [test plan](docs/test-plan.md#9-severity-and-priority).

## Results by epic

| Epic | Stories | Test cases | Passed | Failed | Blocked | Bugs |
|---|---|---|---|---|---|---|
| Authentication | 3 | 29 | 12 | 10 | 7 | 11 |
| Product Catalog | 2 | 30 | 19 | 9 | 2 | 7 |
| Cart & Checkout | 4 | 33 | 10 | 15 | 8 | 12 |
| Customer Account | 2 | 15 | 6 | 7 | 2 | 7 |
| **Total** | **11** | **107** | **47** | **41** | **19** | **37** |

## Notable findings

- **Critical:** after a successful password change, neither the old nor the new password lets the user log in.
- **Security:** accounts are never locked after repeated failed logins, and registering with an existing email shows that account's password hint.
- **Core flows:** sorting returns results in reverse order, the price range slider does not filter, the cart's delete button does nothing, and the profile update fails with "Resource not found".
- **Payment:** the form shows the same two fields for every payment method, so card, installment and gift card details cannot be entered.

The full list is in the [summary report](docs/test-summary-report.md).

## Limitations

- Email delivery could not be verified on the hosted sites, so steps that need an email are marked Blocked.
- No discounted products were available, so the discount display cases are Blocked.
- Two-factor authentication and Google login are not part of the with-bugs version and have no test cases.
- Bugs were not retested, because the application is a third-party practice site.
- API, performance, mobile and security testing were out of scope.

## About

Prepared by **Basel Abdullah** as a first QA portfolio project. [baselabdulla7@gmail.com]
