# Bug Reports – Employee Management Portal

## 1. Introduction

This document demonstrates sample defect reporting practices for an Employee Management Portal.

All examples are illustrative and have not been reported against a live application.

## 2. Bug Report Format

| Field | Description |
|---|---|
| Bug ID | Unique defect identifier |
| Bug Title | Short description of the issue |
| Module | Affected application module |
| Environment | Browser, device, and environment |
| Severity | Impact of the defect |
| Priority | Urgency of fixing the defect |
| Preconditions | Conditions required to reproduce |
| Steps to Reproduce | Detailed reproduction steps |
| Expected Result | Expected application behavior |
| Actual Result | Observed application behavior |
| Status | Current defect status |

## 3. Sample Bug Reports

### BUG_001 – Login Allows Submission with Empty Credentials

| Field | Details |
|---|---|
| Module | Login |
| Severity | High |
| Priority | High |
| Environment | Web – Chrome |
| Preconditions | Login page is accessible. |
| Steps | 1. Open login page. 2. Leave email and password empty. 3. Click Login. |
| Expected Result | Required field validations should appear. |
| Actual Result | Illustrative: Login request is submitted without client-side required-field validation. |
| Status | Sample – Not Verified |

### BUG_002 – Duplicate Employee Email Accepted

| Field | Details |
|---|---|
| Module | Employee Management |
| Severity | High |
| Priority | High |
| Environment | Web – Chrome |
| Preconditions | An employee already exists with the test email. |
| Steps | 1. Log in as admin. 2. Open Add Employee. 3. Enter an existing email. 4. Submit the form. |
| Expected Result | Duplicate email should be rejected. |
| Actual Result | Illustrative: A duplicate employee record is created. |
| Status | Sample – Not Verified |

### BUG_003 – Employee Search Returns Incorrect Results

| Field | Details |
|---|---|
| Module | Search |
| Severity | Medium |
| Priority | Medium |
| Environment | Web – Chrome |
| Preconditions | Multiple employee records exist. |
| Steps | 1. Open Employee Management. 2. Search for a specific employee name. 3. Review the results. |
| Expected Result | Only matching employee records should be displayed. |
| Actual Result | Illustrative: Unrelated employee records are displayed in the search results. |
| Status | Sample – Not Verified |

### BUG_004 – Dashboard Statistics Not Updated

| Field | Details |
|---|---|
| Module | Dashboard |
| Severity | Medium |
| Priority | Medium |
| Environment | Web – Chrome |
| Preconditions | Admin is logged in and employee statistics are available. |
| Steps | 1. Note dashboard employee count. 2. Create a new employee. 3. Return to dashboard. 4. Review employee count. |
| Expected Result | Dashboard statistics should reflect the latest employee records according to the application's update behavior. |
| Actual Result | Illustrative: Dashboard continues displaying the previous employee count. |
| Status | Sample – Not Verified |

### BUG_005 – Protected Page Accessible After Logout

| Field | Details |
|---|---|
| Module | Authentication / Session Management |
| Severity | Critical |
| Priority | High |
| Environment | Web – Chrome |
| Preconditions | User has accessed a protected page and logged out. |
| Steps | 1. Log in. 2. Open a protected page. 3. Log out. 4. Attempt to access the protected page again. |
| Expected Result | Protected information should not be accessible after logout. |
| Actual Result | Illustrative: Previously protected content remains accessible through browser navigation. |
| Status | Sample – Not Verified |

## 4. Severity Classification

| Severity | Description |
|---|---|
| Critical | Major security risk, data compromise, or complete system failure. |
| High | Major functionality is broken with significant business impact. |
| Medium | Functionality is partially affected or a workaround exists. |
| Low | Minor UI, cosmetic, or usability issue. |

## 5. Priority Classification

| Priority | Description |
|---|---|
| High | Requires immediate attention. |
| Medium | Should be resolved in the planned development cycle. |
| Low | Can be scheduled for a later release. |

## 6. Defect Lifecycle

New → Assigned → In Progress → Fixed → Ready for Retest → Retest Passed → Closed

If the issue persists after a fix, the defect can be Reopened.

## 7. QA Best Practices

- Provide clear and reproducible steps.
- Include relevant test data without exposing sensitive information.
- Attach screenshots or recordings when appropriate.
- Mention the environment and browser details.
- Set severity based on technical and business impact.
- Set priority based on urgency and release requirements.
- Retest fixes and perform regression testing.

**Note:** All five defect examples are hypothetical. They demonstrate documentation format and do not represent verified application defects.
