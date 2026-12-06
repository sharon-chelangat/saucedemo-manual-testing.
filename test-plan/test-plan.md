# Test Plan: SauceDemo

**Author:** Sharon Chelangat
**Date:** December 2026
**Version:** 1.0

## 1. Introduction
The purpose for this test plan is to outline the testing approach for  SauceDemo (https://www.saucedemo.com), a sample e-commerce web application.

## 2. Objectives
The significant objectives are as follows:
- Verify that the core user flows work as expected
- Find and document defects with clear reproduction steps
- Report test results and quality status

## 3. Scope
**In scope**
- Login and logout
- Product list and sorting
- Add/remove items in the cart
- Checkout (information, overview, completion)

**Out of scope**
- Performance and load testing
- Security testing
- Mobile app testing

## 4. Test Approach
- Test case design: equivalence partitioning, boundary values, negative testing
- Execution with `standard_user`
- Exploratory testing sessions with `problem_user`, `error_user`, `visual_user` and `performance_glitch_user`
- Defects logged in Jira

## 5. Test Environment
| Item | Detail |
|---|---|
| Application URL | https://www.saucedemo.com |
| Browsers | Chrome (latest), Firefox (latest) |Microsoft Edge
| OS | (Windows) |

## 6. Test Data
| Username | Purpose |
|---|---|
| standard_user | Normal flow |
| locked_out_user | Locked account behavior |
| problem_user | Known UI/functional issues |
| performance_glitch_user | Slow response behavior |
| error_user | Error handling |
| visual_user | Visual defects |

Password for all users: `secret_sauce`

## 7. Entry and Exit Criteria
**Entry:** App is accessible, test cases are written.
**Exit:** All planned test cases executed, all defects logged, summary report written.

## 8. Defect Management
The defect management process begins from reporting defect through to its closure
- Tool: Jira
- Severity: Critical / Major / Minor / Trivial
- Priority: High / Medium / Low
- Each bug includes steps, expected vs actual result, environment and screenshot.
- Defect closure once verification is complete.

## 9. Test Deliverables
- Test plan
- Test cases with execution results
- Bug reports
- Test summary report

## 10. Risks
- Demo site behavior may change
- Limited time (one week)
