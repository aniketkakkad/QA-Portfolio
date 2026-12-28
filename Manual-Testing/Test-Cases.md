# Test Cases – Employee Management Portal

**Project:** Employee Management Portal  
**Document Type:** Functional Test Cases  
**Testing Type:** Manual Testing  
**Status:** Sample Documentation – Not Executed

---

# 1. Login and Authentication

### TC_LOGIN_001 – Login with Valid Credentials

| Field | Details |
|---|---|
| Preconditions | User has an active account. |
| Test Data | Valid registered email and password. |
| Steps | 1. Open the login page. 2. Enter valid email. 3. Enter valid password. 4. Click Login. |
| Expected Result | User should log in successfully and be redirected to the dashboard. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_LOGIN_002 – Login with Invalid Password

| Field | Details |
|---|---|
| Preconditions | User has an active account. |
| Test Data | Valid email and incorrect password. |
| Steps | 1. Open login page. 2. Enter valid email. 3. Enter incorrect password. 4. Click Login. |
| Expected Result | Login should fail and an appropriate error message should be displayed. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_LOGIN_003 – Login with Unregistered Email

| Field | Details |
|---|---|
| Preconditions | Login page is accessible. |
| Test Data | Unregistered email address. |
| Steps | 1. Open login page. 2. Enter an unregistered email. 3. Enter a password. 4. Click Login. |
| Expected Result | User should not be authenticated and an appropriate error message should appear. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_LOGIN_004 – Login with Both Fields Empty

| Field | Details |
|---|---|
| Preconditions | Login page is accessible. |
| Test Data | Empty email and password. |
| Steps | 1. Open login page. 2. Leave both fields empty. 3. Click Login. |
| Expected Result | Required field validation messages should be displayed. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_LOGIN_005 – Login with Empty Email

| Field | Details |
|---|---|
| Preconditions | Login page is accessible. |
| Test Data | Empty email and valid password. |
| Steps | 1. Open login page. 2. Leave email blank. 3. Enter password. 4. Click Login. |
| Expected Result | Email validation should appear and login should not proceed. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_LOGIN_006 – Login with Empty Password

| Field | Details |
|---|---|
| Preconditions | Login page is accessible. |
| Test Data | Valid email and empty password. |
| Steps | 1. Open login page. 2. Enter valid email. 3. Leave password blank. 4. Click Login. |
| Expected Result | Password validation should appear and login should not proceed. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_LOGIN_007 – Verify Password Masking

| Field | Details |
|---|---|
| Preconditions | Login page is accessible. |
| Test Data | Sample password. |
| Steps | 1. Open login page. 2. Enter a password. 3. Observe the password field. |
| Expected Result | Password characters should be masked by default. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_LOGIN_008 – Verify Logout Functionality

| Field | Details |
|---|---|
| Preconditions | User is logged in successfully. |
| Test Data | Active user session. |
| Steps | 1. Log in. 2. Open user menu. 3. Click Logout. |
| Expected Result | User should be logged out and redirected to the login page. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_LOGIN_009 – Verify Session Expiration

| Field | Details |
|---|---|
| Preconditions | Session timeout is configured. |
| Test Data | Active user session. |
| Steps | 1. Log in. 2. Remain inactive until the configured timeout. 3. Attempt to access a protected page. |
| Expected Result | Session should expire and authentication should be required again. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_LOGIN_010 – Verify Protected Page Access After Logout

| Field | Details |
|---|---|
| Preconditions | User has logged in and subsequently logged out. |
| Test Data | Previously accessed protected page URL. |
| Steps | 1. Log in. 2. Open a protected page. 3. Log out. 4. Access the protected URL directly. |
| Expected Result | Protected content should not be accessible without valid authentication. |
| Actual Result | Not Executed |
| Status | Not Executed |

---

# 2. Employee Management

### TC_EMP_001 – Add Employee with Valid Details

| Field | Details |
|---|---|
| Preconditions | Admin user is logged in. |
| Test Data | Valid employee name, email, department, and employee ID. |
| Steps | 1. Open Employee Management. 2. Click Add Employee. 3. Enter all mandatory details. 4. Click Save. |
| Expected Result | Employee should be created successfully and displayed in the employee list. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_EMP_002 – Add Employee with Mandatory Fields Empty

| Field | Details |
|---|---|
| Preconditions | Admin user is logged in. |
| Test Data | Empty mandatory fields. |
| Steps | 1. Open Add Employee. 2. Leave mandatory fields empty. 3. Click Save. |
| Expected Result | Required field validation should appear and employee should not be created. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_EMP_003 – Add Employee with Duplicate Email

| Field | Details |
|---|---|
| Preconditions | An employee already exists with the test email. |
| Test Data | Existing employee email address. |
| Steps | 1. Open Add Employee. 2. Enter an existing email. 3. Complete other mandatory fields. 4. Click Save. |
| Expected Result | Duplicate email should be rejected with an appropriate validation message. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_EMP_004 – Add Employee with Duplicate Employee ID

| Field | Details |
|---|---|
| Preconditions | An employee already exists with the test employee ID. |
| Test Data | Existing employee ID. |
| Steps | 1. Open Add Employee. 2. Enter an existing employee ID. 3. Complete other mandatory fields. 4. Click Save. |
| Expected Result | Duplicate employee ID should be rejected. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_EMP_005 – Edit Existing Employee Details

| Field | Details |
|---|---|
| Preconditions | Employee record exists and admin is logged in. |
| Test Data | Updated employee name or department. |
| Steps | 1. Open Employee Management. 2. Select an employee. 3. Click Edit. 4. Update details. 5. Save changes. |
| Expected Result | Employee details should be updated and the latest information should be displayed. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_EMP_006 – Deactivate Employee

| Field | Details |
|---|---|
| Preconditions | An active employee record exists. |
| Test Data | Existing active employee. |
| Steps | 1. Open Employee Management. 2. Select an active employee. 3. Choose Deactivate. 4. Confirm the action if prompted. |
| Expected Result | Employee status should change to inactive. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_EMP_007 – Verify Unauthorized Employee Modification

| Field | Details |
|---|---|
| Preconditions | Standard user without employee management permissions is logged in. |
| Test Data | Existing employee record. |
| Steps | 1. Log in as a standard user. 2. Open Employee Management. 3. Attempt to edit an employee record. |
| Expected Result | User should not be allowed to modify employee information. |
| Actual Result | Not Executed |
| Status | Not Executed |

---

# 3. Employee Profile

### TC_PROFILE_001 – View Employee Profile

| Field | Details |
|---|---|
| Preconditions | Employee account exists. |
| Test Data | Existing employee account. |
| Steps | 1. Log in. 2. Open Employee Profile. 3. Review displayed information. |
| Expected Result | Correct employee details should be displayed. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_PROFILE_002 – Update Employee Profile

| Field | Details |
|---|---|
| Preconditions | Employee is logged in and profile editing is permitted. |
| Test Data | Updated name and contact details. |
| Steps | 1. Open profile. 2. Click Edit. 3. Update permitted fields. 4. Save changes. |
| Expected Result | Profile should be updated successfully. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_PROFILE_003 – Upload Valid Profile Image

| Field | Details |
|---|---|
| Preconditions | Profile image upload is available. |
| Test Data | Valid JPG or PNG image. |
| Steps | 1. Open profile. 2. Select Change Profile Image. 3. Upload a valid image. 4. Save changes. |
| Expected Result | Image should upload successfully and appear on the profile. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_PROFILE_004 – Upload Unsupported Image Format

| Field | Details |
|---|---|
| Preconditions | Profile image upload is available. |
| Test Data | Unsupported file format. |
| Steps | 1. Open profile. 2. Select Change Profile Image. 3. Upload an unsupported file. |
| Expected Result | Upload should be rejected with an appropriate validation message. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_PROFILE_005 – Verify Profile Image Size Validation

| Field | Details |
|---|---|
| Preconditions | Maximum upload size is configured. |
| Test Data | Image exceeding the configured size limit. |
| Steps | 1. Open profile. 2. Select Change Profile Image. 3. Upload an oversized image. |
| Expected Result | Upload should be rejected with a suitable file-size validation message. |
| Actual Result | Not Executed |
| Status | Not Executed |

---

# 4. Search and Filtering

### TC_SEARCH_001 – Search Employee by Name

| Field | Details |
|---|---|
| Preconditions | Employee records are available. |
| Test Data | Existing employee name. |
| Steps | 1. Open Employee Management. 2. Enter employee name in search. 3. Execute search. |
| Expected Result | Matching employee records should be displayed. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_SEARCH_002 – Search Employee by Employee ID

| Field | Details |
|---|---|
| Preconditions | Employee records are available. |
| Test Data | Existing employee ID. |
| Steps | 1. Open Employee Management. 2. Enter employee ID. 3. Execute search. |
| Expected Result | Employee associated with the entered ID should be displayed. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_SEARCH_003 – Search Employee by Email

| Field | Details |
|---|---|
| Preconditions | Employee records are available. |
| Test Data | Registered employee email. |
| Steps | 1. Open Employee Management. 2. Enter employee email. 3. Execute search. |
| Expected Result | Matching employee record should be displayed. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_SEARCH_004 – Search with No Matching Records

| Field | Details |
|---|---|
| Preconditions | Employee list is accessible. |
| Test Data | Non-existing employee name. |
| Steps | 1. Open Employee Management. 2. Enter a non-existing name. 3. Execute search. |
| Expected Result | No matching records message should be displayed. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_SEARCH_005 – Filter Employees by Department

| Field | Details |
|---|---|
| Preconditions | Employees exist in multiple departments. |
| Test Data | A department with existing employees. |
| Steps | 1. Open Employee Management. 2. Select a department filter. 3. Apply the filter. |
| Expected Result | Only employees belonging to the selected department should be displayed. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_SEARCH_006 – Filter Employees by Status

| Field | Details |
|---|---|
| Preconditions | Active and inactive employee records exist. |
| Test Data | Active or inactive status. |
| Steps | 1. Open Employee Management. 2. Select employee status. 3. Apply the filter. |
| Expected Result | Only employees matching the selected status should be displayed. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_SEARCH_007 – Apply Multiple Filters Together

| Field | Details |
|---|---|
| Preconditions | Employee records exist across departments and statuses. |
| Test Data | Department and employee status. |
| Steps | 1. Open Employee Management. 2. Select department. 3. Select status. 4. Apply filters. |
| Expected Result | Records matching both selected filters should be displayed. |
| Actual Result | Not Executed |
| Status | Not Executed |

---

# 5. User Roles and Permissions

### TC_ROLE_001 – Verify Admin Access

| Field | Details |
|---|---|
| Preconditions | Admin account exists. |
| Test Data | Valid admin credentials. |
| Steps | 1. Log in as admin. 2. Open dashboard. 3. Access employee management and other permitted modules. |
| Expected Result | Admin should have access to all modules permitted by the defined role. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_ROLE_002 – Verify Standard User Access

| Field | Details |
|---|---|
| Preconditions | Standard user account exists. |
| Test Data | Valid standard user credentials. |
| Steps | 1. Log in as standard user. 2. Review dashboard and available modules. |
| Expected Result | Only modules permitted for the standard user should be accessible. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_ROLE_003 – Verify Restricted Actions

| Field | Details |
|---|---|
| Preconditions | Standard user does not have employee modification permission. |
| Test Data | Standard user account. |
| Steps | 1. Log in as standard user. 2. Open employee details. 3. Attempt restricted actions. |
| Expected Result | Restricted actions should not be available or permitted. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_ROLE_004 – Verify Direct URL Access Restrictions

| Field | Details |
|---|---|
| Preconditions | Restricted module URL is known and standard user is logged in. |
| Test Data | Direct URL of a restricted module. |
| Steps | 1. Log in as standard user. 2. Enter the restricted URL directly in the browser. 3. Attempt to access the page. |
| Expected Result | Server-side authorization should prevent unauthorized access. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_ROLE_005 – Verify Permissions After Re-login

| Field | Details |
|---|---|
| Preconditions | User has a defined role and permission set. |
| Test Data | Standard user credentials. |
| Steps | 1. Log in. 2. Verify permitted modules. 3. Log out. 4. Log in again. 5. Verify permissions. |
| Expected Result | User permissions should remain consistent with the assigned role. |
| Actual Result | Not Executed |
| Status | Not Executed |

---

# 6. Dashboard

### TC_DASH_001 – Verify Dashboard Loading

| Field | Details |
|---|---|
| Preconditions | User is successfully logged in. |
| Test Data | Valid user account. |
| Steps | 1. Log in. 2. Open dashboard. 3. Observe dashboard loading. |
| Expected Result | Dashboard should load successfully without unexpected errors. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_DASH_002 – Verify Employee Statistics

| Field | Details |
|---|---|
| Preconditions | Employee records are available. |
| Test Data | Existing employee records. |
| Steps | 1. Open dashboard. 2. Note displayed employee statistics. 3. Compare with employee records. |
| Expected Result | Dashboard statistics should match the underlying employee records and defined calculation rules. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_DASH_003 – Verify Dashboard After Employee Creation

| Field | Details |
|---|---|
| Preconditions | Admin is logged in and dashboard displays employee statistics. |
| Test Data | New employee details. |
| Steps | 1. Note current dashboard statistics. 2. Create a new employee. 3. Return to dashboard. 4. Refresh if required. |
| Expected Result | Dashboard should reflect the newly created employee according to the defined update behavior. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_DASH_004 – Verify Dashboard Responsiveness

| Field | Details |
|---|---|
| Preconditions | Dashboard is accessible. |
| Test Data | Desktop, tablet, and mobile screen sizes. |
| Steps | 1. Open dashboard. 2. Resize browser or use supported device sizes. 3. Review layout and components. |
| Expected Result | Dashboard components should remain readable and usable without unintended layout issues. |
| Actual Result | Not Executed |
| Status | Not Executed |

---

# 7. Session Management

### TC_SESSION_001 – Verify Active Session During Normal Activity

| Field | Details |
|---|---|
| Preconditions | User is logged in. |
| Test Data | Active user session. |
| Steps | 1. Log in. 2. Navigate through permitted modules. 3. Perform normal application activities. |
| Expected Result | Session should remain active according to the configured session policy. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_SESSION_002 – Verify Session Expiration After Inactivity

| Field | Details |
|---|---|
| Preconditions | Session timeout is configured. |
| Test Data | Active user session. |
| Steps | 1. Log in. 2. Remain inactive for the configured timeout period. 3. Attempt an authenticated action. |
| Expected Result | Expired session should not allow authenticated actions. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_SESSION_003 – Verify Redirect After Session Expiration

| Field | Details |
|---|---|
| Preconditions | User session has expired. |
| Test Data | Previously authenticated browser session. |
| Steps | 1. Log in. 2. Allow session to expire. 3. Navigate to a protected page. |
| Expected Result | User should be redirected to the login page or shown an appropriate session-expired message. |
| Actual Result | Not Executed |
| Status | Not Executed |

### TC_SESSION_004 – Verify Browser Back After Logout

| Field | Details |
|---|---|
| Preconditions | User has accessed protected pages and logged out. |
| Test Data | Previously accessed protected page. |
| Steps | 1. Log in. 2. Open a protected page. 3. Log out. 4. Click browser Back. |
| Expected Result | Previously protected content should not become accessible through browser navigation. |
| Actual Result | Not Executed |
| Status | Not Executed |

---

# Test Execution Summary

| Metric | Value |
|---|---|
| Total Test Cases | 40 |
| Executed | 0 |
| Passed | 0 |
| Failed | 0 |
| Blocked | 0 |
| Not Executed | 40 |

**Note:** All test cases are illustrative portfolio examples. They have not been executed against a live application. Update Actual Result and Status only after performing the corresponding tests.

## General Testing Guidelines

- Execute test cases using valid and invalid test data.
- Verify both UI behavior and backend responses where applicable.
- Record actual results accurately.
- Report defects with reproducible steps, expected results, and actual results.
- Perform retesting after defect fixes.
- Include regression testing for impacted modules.
- Verify role-based access at both UI and server levels.
