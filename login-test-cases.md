# Test Cases: Login and Logout

**Module:** Login
**URL:** https://www.saucedemo.com
**Tester:** Sharon Chelangat

| ID | Title | Preconditions | Steps | Expected result | Actual result | Status | Priority |
|---|---|---|---|---|---|---|---|
| TC-LOGIN-001 | Login with valid credentials | On login page | 1. Enter `standard_user` 2. Enter `secret_sauce` 3. Click Login | User lands on the Products page | | | High |
| TC-LOGIN-002 | Login with wrong password | On login page | 1. Enter `standard_user` 2. Enter `wrong` 3. Click Login | Error message shown, user stays on login page | | | High |
| TC-LOGIN-003 | Login with wrong username | On login page | | | | | High |
| TC-LOGIN-004 | Login with empty username | On login page | | | | | High |
| TC-LOGIN-005 | Login with empty password | On login page | | | | | High |
| TC-LOGIN-006 | Login with both fields empty | On login page | | | | | Medium |
| TC-LOGIN-007 | Login with locked out user | On login page | | | | | High |
| TC-LOGIN-008 | Username is case sensitive | On login page | | | | | Medium |
| TC-LOGIN-009 | Username with leading/trailing spaces | On login page | | | | | Medium |
| TC-LOGIN-010 | Logout from the menu | Logged in | | | | | High |
| TC-LOGIN-011 | Back button after logout | Logged out | | | | | High |
| TC-LOGIN-012 | Access Products page URL without logging in | Not logged in | | | | | High |

**Status values:** Pass / Fail / Blocked / Not run

_TC-LOGIN-001 and 002 are filled in as examples. Complete the rest, and record the real actual result for each one._
