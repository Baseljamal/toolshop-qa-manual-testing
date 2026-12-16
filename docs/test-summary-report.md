# Test Summary Report: Toolshop QA

**Application:** Practice Software Testing (Toolshop), with-bugs version
**Reference:** full v5 site
**Test period:** 8 Nov 2026 to 13 Dec 2026
**Report date:** 16 Dec 2026
**Environment:** Chrome 156, Windows 11

## 1. Summary

All 107 test cases for the 11 Sprint 5 user stories were executed. 47 passed (44%), 41 failed and 19 were blocked. The testing found 37 defects: 1 critical, 14 major, 18 minor and 4 trivial. Every acceptance criterion except one has at least one test case.

**Overall assessment:** the with-bugs version is not ready for release. A user can lose access to an account after changing the password, accounts are never locked after repeated failed logins, and several core flows (sorting, price filter, cart delete, payment, profile update) do not work.

## 2. Scope

Eleven user stories in four epics, with 79 acceptance criteria. See the [test plan](test-plan.md) for what was in and out of scope.

## 3. Test results

### By epic

| Epic | Stories | Test cases | Passed | Failed | Blocked | Pass rate | Bugs |
|---|---|---|---|---|---|---|---|
| Authentication | 3 | 29 | 12 | 10 | 7 | 41% | 11 |
| Product Catalog | 2 | 30 | 19 | 9 | 2 | 63% | 7 |
| Cart & Checkout | 4 | 33 | 10 | 15 | 8 | 30% | 12 |
| Customer Account | 2 | 15 | 6 | 7 | 2 | 40% | 7 |
| **Total** | **11** | **107** | **47** | **41** | **19** | **44%** | **37** |

### By user story

| Story | Test cases | Passed | Failed | Blocked | Bugs |
|---|---|---|---|---|---|
| Registration | 14 | 5 | 7 | 2 | 8 |
| Login | 10 | 6 | 1 | 3 | 2 |
| Forgot Password | 5 | 1 | 2 | 2 | 1 |
| Product Overview | 16 | 11 | 4 | 1 | 3 |
| Product Detail | 14 | 8 | 5 | 1 | 4 |
| Cart Review | 10 | 1 | 5 | 4 | 4 |
| Checkout Sign In | 5 | 5 | 0 | 0 | 0 |
| Billing Address | 6 | 3 | 3 | 0 | 4 |
| Payment | 12 | 1 | 7 | 4 | 4 |
| Profile | 7 | 1 | 4 | 2 | 4 |
| Change Password | 8 | 5 | 3 | 0 | 3 |

Checkout Sign In is the only story with no defects. Payment (1 of 12 cases passed), Cart Review (1 of 10) and Profile (1 of 7) have the lowest pass rates.

### Blocked cases

| Reason | Cases |
|---|---|
| Blocked by another defect (the feature the case depends on does not work) | 10 |
| No discounted products available | 5 |
| Email delivery could not be verified | 4 |

## 4. Defects

### By severity

| Severity | Count |
|---|---|
| Critical | 1 |
| Major | 14 |
| Minor | 18 |
| Trivial | 4 |
| **Total** | **37** |

All 37 bugs are still open. They were not retested, because the application is a third-party practice site.

### Critical and major defects

| Bug | Severity | Area | Summary |
|---|---|---|---|
| TQ-159 | Critical | Change Password | Account is unusable after a password change: neither the old nor the new password works |
| TQ-48 | Major | Registration | Password requirements list is not displayed |
| TQ-49 | Major | Registration | An 8-character password is rejected although the documented minimum is 8 |
| TQ-52 | Major | Registration | Registering with an existing email displays that account's password hint |
| TQ-53 | Major | Login | Account is not locked after repeated failed login attempts |
| TQ-54 | Major | Login | Unchecking Enabled on the admin edit page does not disable the user |
| TQ-87 | Major | Product Overview | Sorting options return results in the reverse order |
| TQ-88 | Major | Product Overview | Price range slider does not filter the product grid |
| TQ-110 | Major | Cart Review | Delete button in the cart does not remove the item |
| TQ-111 | Major | Cart Review | 15% combined discount is not applied and no subtotal is shown |
| TQ-134 | Major | Payment | Bank name field is not displayed when Bank Transfer is selected |
| TQ-135 | Major | Payment | Bank Transfer fields accept characters that are not allowed |
| TQ-136 | Major | Payment | Payment fields do not change with the selected payment method |
| TQ-137 | Major | Payment | Order confirmation does not show the invoice number |
| TQ-155 | Major | Profile | Updating the profile fails with "Resource not found" |

The minor and trivial defects are mostly validation gaps, wrong or missing labels, and misleading messages. The complete list, with steps to reproduce and screenshots, is on the Bugs sheet of the workbook.

### Defects by epic

| Epic | Bugs |
|---|---|
| Authentication | 11 |
| Product Catalog | 7 |
| Cart & Checkout | 12 |
| Customer Account | 7 |

## 5. Defects that exist in every version

Six defects were reproduced on the full v5 site as well, so they are not specific to the with-bugs version. They were still logged, because the application does not meet the written requirement.

| Bug | Summary |
|---|---|
| TQ-46 | Postal code accepts letters (registration) |
| TQ-53 | Accounts are never locked after repeated failed logins |
| TQ-90 | Maximum quantity is 99, while the acceptance criterion allows 999,999,999 |
| TQ-131 | Street and Postal code do not enforce their maximum length |
| TQ-137 | Order confirmation shows no invoice number, and the order is not listed on the invoices page |
| TQ-157 | Change password fields are not marked as required |

## 6. Documentation discrepancies

Fourteen differences between the documentation and the application are listed on the Discrepancies sheet:

| Classification | Count |
|---|---|
| Documentation discrepancy (wording or detail differs, no bug logged) | 4 |
| Defect in every version (bug logged) | 6 |
| Documentation gap (behavior not specified) | 1 |
| Out of scope (not in the with-bugs version) | 1 |
| Not verifiable (missing test data or email delivery) | 2 |

## 7. Coverage and traceability

- 78 of 79 acceptance criteria have at least one test case. The exception is the two-factor authentication criterion of the Checkout Sign In story, which is not part of the with-bugs version.
- Every test case is linked to its user story, and every bug to its story and test cases. The Traceability sheet shows the full chain from criterion to test case to bug.

## 8. Limitations

- Email delivery could not be verified on the hosted sites, so steps that depend on an email are Blocked.
- No discounted products were available on either site, so the discount display cases are Blocked.
- Two-factor authentication and Google login are not part of the with-bugs version and have no test cases.
- Bugs were not retested and no regression cycle was run.
- API, performance, mobile and security testing were out of scope.

## 9. Recommendations

If this were a release candidate:

1. Fix the critical and major defects first, starting with the password change defect and the missing account lockout.
2. Show the invoice number and list the order after checkout, and make the payment form depend on the selected method.
3. Add input validation for the fields that accept invalid data (postal code, street, account name and number, email length).
4. Correct the acceptance criteria that no longer match the application (for example the maximum quantity and the duplicate email message), so the written requirements and the product agree.
5. Retest every fixed defect and run a regression cycle on the affected stories.

## 10. Conclusion

The testing covered the full set of Sprint 5 criteria for registration, login, search, cart, checkout and the customer account. The pass rate of 44% and the number of major defects show that the with-bugs version is not release-ready. The main risks are in account security, the checkout and payment flow, and data handling in the profile.
