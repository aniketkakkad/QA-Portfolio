# Test Cases – Employee Management Portal

## Module: Login and Authentication

### TC_LOGIN_001 – Login with Valid Credentials

| Field | Details |
|---|---|
| Preconditions | User has an active account. |
| Test Data | Valid registered email and password |
| Steps | 1. Open the login page. 2. Enter valid email. 3. Enter valid password. 4. Click Login. |
| Expected Result | User should log in successfully and be redirected to the dashboard. |
| Actual Result | To be updated during execution. |
| Status | Not Executed |

### TC_LOGIN_002 – Login with Invalid Password

| Field | Details |
|---|---|
| Preconditions | User has an active account. |
| Test Data | Valid email and incorrect password |
| Steps | 1. Open the login page. 2. Enter valid email. 3. Enter incorrect password. 4. Click Login. |
| Expected Result | Login should fail and an appropriate error message should be displayed. |
| Actual Result | To be updated during execution. |
| Status | Not Executed |

### TC_LOGIN_003 – Login with Unregistered Email

| Field | Details |
|---|---|
| Preconditions | Login page is accessible. |
| Test Data | Unregistered email address |
| Steps | 1. Open the login page. 2. Enter an unregistered email. 3. Enter a password. 4. Click Login. |
| Expected Result | User should not be authenticated and an appropriate error message should appear. |
| Actual Result | To be updated during execution. |
| Status | Not Executed |

### TC_LOGIN_004 – Login with Empty Fields

| Field | Details |
|---|---|
| Preconditions | Login page is accessible. |
| Test Data | Email and password left blank |
| Steps | 1. Open the login page. 2. Leave both fields empty. 3. Click Login. |
| Expected Result | Required field validation messages should be displayed. |
| Actual Result | To be updated during execution. |
| Status | Not Executed |

### TC_LOGIN_005 – Login with Empty Email

| Field | Details |
|---|---|
| Preconditions | Login page is accessible. |
| Test Data | Empty email and valid password |
| Steps | 1. Open the login page. 2. Leave email blank. 3. Enter a password. 4. Click Login. |
| Expected Result | Email validation should be displayed and login should not proceed. |
| Actual Result | To be updated during execution. |
| Status | Not Executed |

### TC_LOGIN_006 – Login with Empty Password

| Field | Details |
|---|---|
| Preconditions | Login page is accessible. |
| Test Data | Valid email and empty password |
| Steps | 1. Open the login page. 2. Enter a valid email. 3. Leave password blank. 4. Click Login. |
| Expected Result | Password validation should be displayed and login should not proceed. |
| Actual Result | To be updated during execution. |
| Status | Not Executed |

### TC_LOGIN_007 – Verify Password Masking

| Field | Details |
|---|---|
| Preconditions | Login page is accessible. |
| Test Data | Any sample password |
| Steps | 1. Open the login page. 2. Enter a password. 3. Observe the password field. |
| Expected Result | Password characters should be masked by default. |
| Actual Result | To be updated during execution. |
| Status | Not Executed |

### TC_LOGIN_008 – Verify Logout Functionality

| Field | Details |
|---|---|
| Preconditions | User is successfully logged in. |
| Test Data | Active user session |
| Steps | 1. Log in. 2. Open the user menu. 3. Click Logout. |
| Expected Result | User should be logged out and redirected to the login page. |
| Actual Result | To be updated during execution. |
| Status | Not Executed |

### TC_LOGIN_009 – Verify Session Expiration

| Field | Details |
|---|---|
| Preconditions | User is logged in and session timeout is configured. |
| Test Data | Active user session |
| Steps | 1. Log in. 2. Remain inactive until the configured timeout. 3. Attempt to access a protected page. |
| Expected Result | Session should expire and the user should be required to authenticate again. |
| Actual Result | To be updated during execution. |
| Status | Not Executed |

### TC_LOGIN_010 – Verify Protected Page Access After Logout

| Field | Details |
|---|---|
| Preconditions | User has logged in and then logged out. |
| Test Data | Previously accessed protected page URL |
| Steps | 1. Log in. 2. Open a protected page. 3. Log out. 4. Try accessing the protected URL directly. |
| Expected Result | Protected content should not be accessible without valid authentication. |
| Actual Result | To be updated during execution. |
| Status | Not Executed |

---

**Note:** These are sample test cases for a portfolio application. Actual results and execution status must be updated after testing.
