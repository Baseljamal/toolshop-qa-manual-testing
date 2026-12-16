# Test Plan: Toolshop QA

This plan describes the approach used to test the with-bugs version of Practice Software Testing. It records the scope, method, environment and rules that the test cases, bugs and reports in this repository follow.

## 1. Purpose

Verify that the with-bugs version of the Toolshop application behaves as its Sprint 5 acceptance criteria describe, and document every deviation as a defect with evidence.

## 2. Test items

| Item | Details |
|---|---|
| Application under test | Practice Software Testing (Toolshop), with-bugs version (`with-bugs.practicesoftwaretesting.com`) |
| Reference version | Full v5 site (`practicesoftwaretesting.com`) |
| Requirements | Sprint 5 user stories and acceptance criteria from the project documentation |

The full v5 site is used to decide whether a failure is specific to the with-bugs version or exists in every version.

## 3. Features in scope

Eleven user stories in four epics, with 79 acceptance criteria:

| Epic | User stories |
|---|---|
| Authentication | Registration, Login, Forgot Password |
| Product Catalog | Product Overview (search, filters, sorting, price range), Product Detail |
| Cart & Checkout | Cart Review, Checkout Sign In, Billing Address, Payment |
| Customer Account | Profile, Change Password |

## 4. Features not in scope

- API testing (REST and GraphQL), performance, mobile app and security testing
- Rental products as a separate story (rental items are used only where the cart and product detail stories need them)
- Two-factor authentication setup, and the TOTP and Google login criteria (not part of the with-bugs version)
- Favorites page, invoices and invoice PDF, messages, advanced contact form
- Admin dashboard (the admin account is used only to log in and to disable a user)
- Chat widget, geo-location discount, multi-language and privacy policy

## 5. Test approach

- **Level and type:** manual system testing through the browser, functional and negative, with validation and boundary checks.
- **Design techniques:** equivalence partitioning, boundary value analysis, negative testing, and observed checks for behavior the documentation does not define.
- **Test cases:** every acceptance criterion has at least one test case. Each case has pre-conditions, numbered steps with the input data and the expected result of each step, and post-conditions.
- **Test types used:** Functional, Negative, Validation, Boundary and Observed (cases that go beyond the written criteria).
- **Execution:** run every case on the with-bugs site, record the actual result, set the status, and attach evidence for failures.
- **Comparison:** for every failure, repeat the steps on the full v5 site and note whether it behaves the same.
- **Traceability:** each story is linked to its test cases, and each bug to its story and test cases.

## 6. Test environment

| | |
|---|---|
| Browser | Chrome 156 |
| Operating system | Windows 11 |
| Tools | Jira (stories, test cases, bugs), Excel (reporting) |
| Test period | 8 Nov 2026 to 13 Dec 2026 |

## 7. Test data

- The default admin and customer accounts from the project documentation, used for login and read-only checks.
- Extra accounts registered for the cases that change or lock an account, so the default accounts stay untouched.
- Fictional payment and address data.
- Test values chosen from the acceptance criteria, for example valid and invalid formats and values at, below and above each documented limit.

## 8. Test case statuses

| Status | Meaning |
|---|---|
| Ready for Test | Written, not yet executed |
| In Progress | Being executed |
| Passed | Every step matched the expected result |
| Failed | At least one step did not match the expected result |
| Blocked | The case could not be run, for example because of another defect or missing test data |

## 9. Severity and priority

**Severity** describes the impact of a defect:

| Severity | Use when |
|---|---|
| Critical | A user loses access, data is lost, or a main flow cannot be used at all |
| Major | A core function is broken, valid users are blocked, or data from another account is exposed |
| Minor | A documented feature is missing or wrong, but the main flow still works |
| Trivial | A cosmetic or wording issue |

**Priority** describes how urgently a defect should be fixed: High for security issues and defects that block a main flow, Medium for normal defects, Low for cosmetic ones.

**Test case priority** follows the risk of the feature: High for core flows (registration, login, search, cart, checkout, payment), Medium for supporting behavior, Low for minor checks.

## 10. Defect classification

- **Bug:** the application does not meet a written acceptance criterion. It is logged as a bug even when the full v5 site behaves the same way, and the report says so.
- **Documentation discrepancy:** the application behaves reasonably and only the written text differs, for example an error message with different wording. It is listed on the Discrepancies sheet and no bug is logged.
- **Documentation gap:** the documentation does not define the behavior that was observed.
- **Out of scope:** the feature is not part of the with-bugs version.
- **Not verifiable:** the result could not be checked because of missing test data or email delivery.

## 11. Entry and exit criteria

**Entry:** the user stories and acceptance criteria are available, the with-bugs and full v5 sites are reachable, and the Jira project and test accounts are set up.

**Exit:** every test case has a status, every failure has a bug with evidence, and the workbook, summary report and traceability are complete.

## 12. Deliverables

- `Toolshop_QA.xlsx` (summary, stories, acceptance criteria, test cases, bugs, screenshots, traceability and discrepancies)
- Test plan (this document) and test summary report
- Screenshots of the evidence for each bug

## 13. Risks and limitations

- Email delivery could not be verified on the hosted sites, so steps that depend on an email are Blocked.
- No discounted products were available on either site, so the discount display cases are Blocked.
- Bugs are not retested, because the application is a third-party practice site and the defects are not fixed.
- Some results depend on the state of a shared public site, so they may change if the site is reset or updated.
- The with-bugs and full v5 sites may change after the test period.
