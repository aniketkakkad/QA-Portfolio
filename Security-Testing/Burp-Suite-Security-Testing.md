
# Security Testing – Burp Suite

## 1. Overview

Security testing evaluates an application's ability to protect sensitive information, prevent unauthorised access, and handle potentially malicious inputs.

This document covers web application security testing concepts, Burp Suite features, HTTP request and response analysis, authentication, authorisation, and common security vulnerabilities.

**Security Testing Tool:** Burp Suite  
**Testing Type:** Web Application Security Testing  
**Reference:** OWASP Top 10

Note: This document contains illustrative examples and security testing methodologies. No confidential application details, credentials, or unverified vulnerability findings are included.

## 2. Objectives

- Identify potential security weaknesses in web applications.
- Validate authentication and authorisation mechanisms.
- Review session management behaviour.
- Identify insecure input handling.
- Understand HTTP requests and responses.
- Validate access restrictions for different user roles.
- Document security observations and findings.

## 3. Introduction to Burp Suite

Burp Suite is a web application security testing platform used to inspect, analyse, and test HTTP and HTTPS communication between browsers and web servers.

### Important Burp Suite Components

| Component | Purpose |
|---|---|
| Proxy | Intercepts and inspects browser traffic. |
| Repeater | Allows manual modification and resending of requests. |
| Intruder | Performs controlled automated request testing. |
| Decoder | Encodes and decodes different data formats. |
| Comparer | Compares requests and responses. |
| Sequencer | Analyses the randomness of session tokens. |
| HTTP History | Displays captured HTTP requests and responses. |
| Target | Organises and displays application scope and discovered endpoints. |

## 4. HTTP Request and Response Analysis

Understanding HTTP communication is important for web application security testing.

### Example HTTP Request

```http
GET /api/profile HTTP/1.1
Host: example.com
Authorization: Bearer <TEST_TOKEN>
Accept: application/json
```

### Example HTTP Response

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 101,
  "name": "Test User",
  "role": "Employee"
}
```

The examples above are illustrative.

### Important HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieves information. |
| POST | Creates or submits information. |
| PUT | Replaces an existing resource. |
| PATCH | Updates selected resource fields. |
| DELETE | Removes a resource. |

### Important HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 301 | Moved Permanently |
| 302 | Found / Redirect |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 500 | Internal Server Error |

## 5. OWASP Top 10 Awareness

OWASP Top 10 highlights important web application security risk categories.

| Security Risk | Description |
|---|---|
| Broken Access Control | Users access resources or actions beyond their permissions. |
| Cryptographic Failures | Sensitive information is not adequately protected. |
| Injection | Untrusted input is interpreted as commands or queries. |
| Insecure Design | Security weaknesses exist in application design. |
| Security Misconfiguration | Incorrect security settings expose application weaknesses. |
| Vulnerable and Outdated Components | Application uses components with known vulnerabilities. |
| Identification and Authentication Failures | Authentication or identity controls are insufficient. |
| Software and Data Integrity Failures | Software or data integrity is not adequately verified. |
| Security Logging and Monitoring Failures | Security events are not properly recorded or monitored. |
| Mishandling of Exceptional Conditions | Application errors and exceptional conditions are handled insecurely. |

## 6. Authentication Testing

Authentication testing verifies whether the application correctly identifies users before granting access.

### Sample Test Scenarios

| ID | Scenario | Expected Result |
|---|---|---|
| SEC-AUTH-001 | Login with valid credentials | User successfully logs in. |
| SEC-AUTH-002 | Login with invalid credentials | Access is denied. |
| SEC-AUTH-003 | Submit empty credentials | Validation is displayed. |
| SEC-AUTH-004 | Access protected page without authentication | User is redirected or access is denied. |
| SEC-AUTH-005 | Use an invalid authentication token | Request is rejected. |
| SEC-AUTH-006 | Use an expired authentication token | Request is rejected. |
| SEC-AUTH-007 | Logout and reuse the previous session | Previous session cannot access protected resources. |

## 7. Authorization Testing

Authorization testing validates whether authenticated users can access only the resources and actions permitted by their assigned roles.

### Sample Test Scenarios

| ID | Scenario | Expected Result |
|---|---|---|
| SEC-AUTHZ-001 | Employee accesses an authorised page | Access is granted. |
| SEC-AUTHZ-002 | Employee accesses an admin-only page | Access is denied. |
| SEC-AUTHZ-003 | User attempts to access another user's restricted record | Access is denied unless explicitly permitted. |
| SEC-AUTHZ-004 | User modifies a resource identifier in a request | Server validates ownership and permissions. |
| SEC-AUTHZ-005 | User attempts an unauthorised administrative action | Request is rejected. |

### Important Security Checks

- Verify permissions on the server side.
- Do not rely only on hiding UI elements.
- Validate ownership of requested resources.
- Check role-based access restrictions.
- Verify permissions for direct API requests.
- Ensure unauthorised requests do not expose sensitive information.

## 8. Session Management Testing

Session management testing checks how an application creates, maintains, and terminates authenticated sessions.

### Sample Test Scenarios

| ID | Scenario | Expected Result |
|---|---|---|
| SEC-SESSION-001 | Verify session creation after login | A valid session is established. |
| SEC-SESSION-002 | Verify session cookie security attributes | Appropriate security attributes are configured. |
| SEC-SESSION-003 | Verify session after logout | Previous session becomes invalid. |
| SEC-SESSION-004 | Verify session timeout | Expired sessions cannot access protected resources. |
| SEC-SESSION-005 | Verify session handling across browser tabs | Session behaviour follows the defined application requirements. |

### Important Cookie Attributes

| Attribute | Purpose |
|---|---|
| Secure | Restricts cookie transmission to secure HTTPS connections. |
| HttpOnly | Prevents JavaScript access to the cookie. |
| SameSite | Helps control cross-site cookie transmission. |
| Domain | Defines the cookie's applicable domain. |
| Path | Defines the cookie's applicable URL path. |
| Expires / Max-Age | Defines cookie expiration. |

## 9. Input Validation Testing

Input validation testing verifies that the application safely handles user-supplied information.

### Sample Test Scenarios

- Submit empty values in mandatory fields.
- Enter values exceeding the allowed length.
- Submit unsupported characters.
- Enter invalid email formats.
- Submit unexpected data types through API requests.
- Validate server-side input restrictions.
- Check whether user input is safely encoded before display.
- Verify that unexpected inputs do not expose internal application errors.

Testing should be performed only in an authorised environment using controlled test data.

## 10. Using Burp Suite for Security Testing

### Step 1: Configure the Proxy

- Open Burp Suite.
- Start a temporary project or use an existing authorised testing project.
- Open the Proxy tab.
- Configure the browser to use the Burp proxy.
- Install the Burp CA certificate in the designated test browser when HTTPS inspection is required.

### Step 2: Capture HTTP Traffic

- Open the authorised test application.
- Perform normal application activities.
- Navigate to HTTP History.
- Review captured requests and responses.
- Identify relevant API endpoints.

### Step 3: Analyse Requests

Review:

- HTTP methods and URLs.
- Request headers.
- Authentication tokens.
- Cookies.
- Request parameters.
- Response status codes.
- Response headers.
- Response body.

### Step 4: Use Repeater

- Select an authorised request.
- Send it to Repeater.
- Review the original request.
- Modify one test parameter at a time.
- Resend the request.
- Compare the response with the original.
- Record observations.

### Step 5: Document Findings

- Record the affected functionality.
- Document the expected and actual behaviour.
- Capture sanitised evidence.
- Assess potential impact.
- Assign severity based on verified risk.
- Share findings with the development team.

## 11. Sample Security Test Case

### Test Case: Verify Role-Based Access Control

**Test Case ID:** SEC-001

**Module:** User Access Control

**Objective:** Verify that a standard employee cannot access an administrative resource without the required permission.

**Preconditions:**
- An authorised test environment is available.
- A standard employee test account exists.
- An administrative resource is available for testing.

**Test Steps:**

1. Log in using the standard employee account.
2. Open Burp Suite and capture the relevant authorised request.
3. Identify the administrative endpoint.
4. Submit a request using the employee's valid session.
5. Review the server response.
6. Verify whether the requested resource or action is accessible.

**Expected Result:**

The server should deny access to the administrative resource and should not expose restricted information.

**Actual Result:** Not Executed

**Status:** Not Executed

## 12. Security Bug Reporting Format

A security defect report should contain:

| Field | Description |
|---|---|
| Bug ID | Unique defect identifier. |
| Title | Short description of the security issue. |
| Module | Affected application module. |
| Environment | Environment where the issue was observed. |
| Severity | Critical, High, Medium, or Low. |
| Preconditions | Required setup before testing. |
| Steps to Reproduce | Detailed reproduction steps. |
| Expected Result | Expected secure behaviour. |
| Actual Result | Observed behaviour. |
| Evidence | Sanitised screenshots or request/response details. |
| Impact | Potential security or business impact. |
| Recommendation | Suggested remediation. |

## 13. Security Testing Best Practices

- Perform testing only with explicit authorisation.
- Define the application scope before testing.
- Use dedicated test accounts and test data.
- Never expose real credentials or authentication tokens.
- Avoid testing against production without approval.
- Do not access or modify other users' real data.
- Validate security controls at the server and API levels.
- Document reproducible findings.
- Use sanitised screenshots and HTTP evidence.
- Retest security fixes after implementation.
- Follow responsible vulnerability disclosure practices.

## 14. Portfolio Summary

This section demonstrates knowledge of web application security testing concepts and Burp Suite, including HTTP request and response analysis, authentication testing, authorisation testing, session management, input validation, and OWASP security awareness.

**Execution Status:** Illustrative security testing documentation. No live vulnerability findings or unverified security results are claimed.
