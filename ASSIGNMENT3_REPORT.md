# Assignment 3 - Black-Box Testing and Git Workflow

**Student:** Vinay  
**Student ID:** 5147018  
**Course:** Software Engineering  
**Instructor:** Cathy Chen  
**Project:** Login System

## 1. Scope and test design

Assignment 2 used a username-only login and did not enforce input-length rules. For Assignment 3, the login identity was changed to email because the assignment requires email validation. The application now accepts a valid email address up to 254 characters and a password from 8 to 128 characters. The password is stored as a bcrypt hash.

Equivalence partitions used were: valid and invalid email formats; empty, below-minimum, in-range, and above-maximum passwords; existing and unknown accounts; and matching and non-matching credentials. Boundary value analysis was applied at password lengths 7, 8, 128, and 129 and email lengths 254 and 255.

## 2. Black-box test cases and execution results

| ID | Technique | Input / precondition | Expected result | Actual result | Status |
|---|---|---|---|---|---|
| TC-01 | EP | Login: empty email, `Password1` | 400, email required | 400, email required | Pass |
| TC-02 | EP | Login: `student.example.com`, `Password1` | 400, invalid email | 400, invalid email | Pass |
| TC-03 | BVA | Login: valid email, 7-character password | 400, minimum password error | 400, minimum password error | Pass |
| TC-04 | EP | Login: unknown email, `Password1` | 401, invalid credentials | 401, invalid credentials | Pass |
| TC-05 | EP | Register: `student@example.com`, `Password1` | 201, registration succeeds | 201, registration succeeds | Pass |
| TC-06 | EP | Register the same email again | 409, duplicate account error | 409, duplicate account error | Pass |
| TC-07 | EP | Login valid account with `Password2` | 401, invalid credentials | 401, invalid credentials | Pass |
| TC-08 | EP | Login valid account with `Password1` | 200, login succeeds | 200, login succeeds | Pass |
| TC-09 | BVA | Login valid email, 129-character password | 400, maximum password error | 400, maximum password error | Pass |
| TC-10 | BVA | Register valid email, 8-character password | 201, registration succeeds | 201, registration succeeds | Pass |
| TC-11 | BVA | Register 254-character valid email | 201, registration succeeds | 201, registration succeeds | Pass |
| TC-12 | BVA | Register 255-character email | 400, maximum email error | 400, maximum email error | Pass |

Automated execution command: `npm test` from `backend`. The automated suite executes TC-01 to TC-12 and reported **12/12 passed**.

## 3. Defect report and revision summary

**Defect:** The Assignment 2 login form used a username, while the Assignment 3 specification requires email validation. It also had no server-side email format validation or explicit minimum/maximum password length validation.

**Cause:** Login input was accepted whenever the username and password were merely non-empty.

**Fix:** Added `backend/validation.js`; changed registration and login to use email; added server-side validation (email format/max 254; password min 8/max 128); added matching client-side constraints; retained bcrypt password comparison; and added a duplicate-email response.

**Verification:** TC-01, TC-02, TC-03, TC-05, TC-06, TC-08, TC-09, TC-10, TC-11, and TC-12 verify the revised behavior. The result was 12/12 automated test cases passing.

## 4. Git workflow evidence

Local Git workflow prepared for this submission:

1. Create branch: `git switch -c feature/email-login-blackbox-tests`
2. Commit implementation: `git add . && git commit -m "feat: validate email login credentials"`
3. Commit documentation: `git add . && git commit -m "docs: add black-box test report"`
4. Push and open a pull request after a GitHub repository is available.

Before submitting, capture screenshots of the feature branch, commit history, pull request, and two self-review comments. Add the repository URL below after pushing.

**Repository URL:** _to be added after GitHub push_

## 5. Self-review comments for the pull request

1. `validation.js`: Server-side validation is kept separate from the routes so the same rules can be tested independently and cannot be bypassed by editing browser-side HTML.
2. `server.js`: The login response intentionally uses one generic invalid-credentials message for both unknown emails and wrong passwords, avoiding unnecessary disclosure of whether an account exists.

## 6. Reflection

This assignment showed that testing is more systematic when inputs are grouped into equivalence classes and checked at their boundaries. I found that the original login behavior did not match the email requirement until the test design made that gap explicit. Git branches and small, meaningful commits make the change easier to review and safer to merge because the implementation and evidence are traceable.
