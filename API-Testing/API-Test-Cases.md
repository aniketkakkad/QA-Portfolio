# API Testing Portfolio

**Tool:** Postman  
**Testing Type:** REST API Testing  
**Project:** Sample Employee Management Portal  
**Status:** Sample Documentation – Not Executed

## 1. Introduction

This document demonstrates API testing practices using Postman for a sample Employee Management Portal.

The objective is to validate API functionality, request and response structures, HTTP status codes, data integrity, authentication, authorization, and error handling.

## 2. API Testing Scope

- HTTP methods and endpoint validation.
- Request headers and parameters.
- Request body validation.
- Response status code validation.
- Response body and data validation.
- Authentication and authorization.
- Positive and negative API testing.
- Boundary value testing.
- Response time validation.
- Data consistency and database validation.

## 3. HTTP Methods

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve information | Fetch employee details |
| POST | Create a resource | Add a new employee |
| PUT | Replace or update a resource | Update employee details |
| PATCH | Partially update a resource | Update employee department |
| DELETE | Remove a resource | Delete an employee |

## 4. Sample API Endpoints

| API | Method | Purpose |
|---|---|---|
| /api/login | POST | Authenticate user |
| /api/employees | GET | Retrieve employee list |
| /api/employees | POST | Create employee |
| /api/employees/{id} | GET | Retrieve employee details |
| /api/employees/{id} | PUT | Update employee |
| /api/employees/{id} | PATCH | Partially update employee |
| /api/employees/{id} | DELETE | Delete employee |

**Note:** These are illustrative endpoint examples, not verified live APIs.

## 5. API Test Cases

### API_TC_001 – Verify Successful Login

| Field | Details |
|---|---|
| Method | POST |
| Endpoint | /api/login |
| Preconditions | Active user account exists. |
| Request Body | Valid email and password. |
| Steps | 1. Open Postman. 2. Select POST. 3. Enter login endpoint. 4. Add valid credentials in JSON body. 5. Send request. |
| Expected Result | API should authenticate the user and return the expected success response and authentication token. |
| Status | Not Executed |

### API_TC_002 – Verify Login with Invalid Password

| Field | Details |
|---|---|
| Method | POST |
| Endpoint | /api/login |
| Request Body | Valid email and incorrect password. |
| Steps | 1. Configure login request. 2. Enter incorrect password. 3. Send request. |
| Expected Result | Authentication should fail with an appropriate error response. |
| Status | Not Executed |

### API_TC_003 – Verify Login with Missing Required Fields

| Field | Details |
|---|---|
| Method | POST |
| Endpoint | /api/login |
| Request Body | Empty email and password. |
| Steps | 1. Configure login request. 2. Send an empty JSON body. |
| Expected Result | API should reject the request with appropriate validation errors. |
| Status | Not Executed |

### API_TC_004 – Retrieve Employee List

| Field | Details |
|---|---|
| Method | GET |
| Endpoint | /api/employees |
| Preconditions | Valid authentication token is available. |
| Steps | 1. Configure GET request. 2. Add authorization token. 3. Send request. |
| Expected Result | API should return the employee list with the expected response structure. |
| Status | Not Executed |

### API_TC_005 – Retrieve Employee by Valid ID

| Field | Details |
|---|---|
| Method | GET |
| Endpoint | /api/employees/{id} |
| Test Data | Existing employee ID. |
| Steps | 1. Configure GET request. 2. Replace ID with an existing employee ID. 3. Add authorization. 4. Send request. |
| Expected Result | API should return the correct employee details. |
| Status | Not Executed |

### API_TC_006 – Retrieve Employee Using Invalid ID

| Field | Details |
|---|---|
| Method | GET |
| Endpoint | /api/employees/{id} |
| Test Data | Invalid employee ID. |
| Steps | 1. Configure GET request. 2. Enter an invalid ID. 3. Send request. |
| Expected Result | API should return an appropriate not-found or validation response. |
| Status | Not Executed |

### API_TC_007 – Create Employee with Valid Data

| Field | Details |
|---|---|
| Method | POST |
| Endpoint | /api/employees |
| Request Body | Valid employee name, email, department, and employee ID. |
| Steps | 1. Configure POST request. 2. Add authorization. 3. Enter valid JSON body. 4. Send request. |
| Expected Result | Employee should be created successfully and the response should contain the created resource details. |
| Status | Not Executed |

### API_TC_008 – Create Employee with Missing Mandatory Fields

| Field | Details |
|---|---|
| Method | POST |
| Endpoint | /api/employees |
| Request Body | Missing employee name or email. |
| Steps | 1. Configure POST request. 2. Remove a mandatory field. 3. Send request. |
| Expected Result | API should reject the request with field-level validation errors. |
| Status | Not Executed |

### API_TC_009 – Create Employee with Invalid Email

| Field | Details |
|---|---|
| Method | POST |
| Endpoint | /api/employees |
| Request Body | Employee details containing an invalid email format. |
| Steps | 1. Configure POST request. 2. Enter invalid email. 3. Send request. |
| Expected Result | API should reject invalid email data. |
| Status | Not Executed |

### API_TC_010 – Create Employee with Duplicate Email

| Field | Details |
|---|---|
| Method | POST |
| Endpoint | /api/employees |
| Preconditions | Employee already exists with the same email. |
| Request Body | Employee details containing an existing email. |
| Steps | 1. Configure POST request. 2. Enter duplicate email. 3. Send request. |
| Expected Result | API should reject duplicate email according to business rules. |
| Status | Not Executed |

### API_TC_011 – Update Employee Using PUT

| Field | Details |
|---|---|
| Method | PUT |
| Endpoint | /api/employees/{id} |
| Preconditions | Existing employee record and valid authorization. |
| Request Body | Updated employee details. |
| Steps | 1. Configure PUT request. 2. Enter valid employee ID. 3. Add updated JSON body. 4. Send request. |
| Expected Result | Employee information should be updated according to PUT semantics and API requirements. |
| Status | Not Executed |

### API_TC_012 – Partially Update Employee Using PATCH

| Field | Details |
|---|---|
| Method | PATCH |
| Endpoint | /api/employees/{id} |
| Request Body | Updated department only. |
| Steps | 1. Configure PATCH request. 2. Enter employee ID. 3. Provide only the department field. 4. Send request. |
| Expected Result | Only the specified field should be updated, while other employee details remain unchanged. |
| Status | Not Executed |

### API_TC_013 – Delete Existing Employee

| Field | Details |
|---|---|
| Method | DELETE |
| Endpoint | /api/employees/{id} |
| Preconditions | Existing employee record and valid authorization. |
| Steps | 1. Configure DELETE request. 2. Enter employee ID. 3. Add authorization. 4. Send request. |
| Expected Result | Employee should be deleted or marked deleted according to the application's deletion policy. |
| Status | Not Executed |

### API_TC_014 – Verify API Without Authentication Token

| Field | Details |
|---|---|
| Method | GET |
| Endpoint | /api/employees |
| Test Data | No authorization token. |
| Steps | 1. Configure GET request. 2. Remove authorization header. 3. Send request. |
| Expected Result | Protected API should reject unauthenticated access. |
| Status | Not Executed |

### API_TC_015 – Verify API with Invalid Token

| Field | Details |
|---|---|
| Method | GET |
| Endpoint | /api/employees |
| Test Data | Invalid or malformed token. |
| Steps | 1. Configure GET request. 2. Add invalid token. 3. Send request. |
| Expected Result | API should reject the invalid token. |
| Status | Not Executed |

### API_TC_016 – Verify API with Expired Token

| Field | Details |
|---|---|
| Method | GET |
| Endpoint | /api/employees |
| Test Data | Expired authentication token. |
| Steps | 1. Configure GET request. 2. Add expired token. 3. Send request. |
| Expected Result | API should reject the expired token and require authentication again. |
| Status | Not Executed |

### API_TC_017 – Verify Invalid HTTP Method

| Field | Details |
|---|---|
| Method | Unsupported method for the endpoint. |
| Endpoint | /api/employees |
| Steps | 1. Configure an unsupported HTTP method. 2. Send request. |
| Expected Result | API should return an appropriate method-not-allowed response where applicable. |
| Status | Not Executed |

### API_TC_018 – Verify Response Content-Type

| Field | Details |
|---|---|
| Method | GET |
| Endpoint | /api/employees |
| Steps | 1. Send a valid GET request. 2. Inspect response headers. |
| Expected Result | Response Content-Type should match the documented API format, such as application/json. |
| Status | Not Executed |

### API_TC_019 – Verify Response Structure

| Field | Details |
|---|---|
| Method | GET |
| Endpoint | /api/employees |
| Steps | 1. Send a valid request. 2. Inspect response body. 3. Validate expected fields and data types. |
| Expected Result | Response should contain the documented fields with correct data types and structure. |
| Status | Not Executed |

### API_TC_020 – Verify Response Time

| Field | Details |
|---|---|
| Method | GET |
| Endpoint | /api/employees |
| Steps | 1. Send the request. 2. Observe response time in Postman. 3. Compare it with the defined performance threshold. |
| Expected Result | Response time should meet the agreed API performance requirement. |
| Status | Not Executed |

## 6. Important HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 202 | Accepted |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 409 | Conflict |
| 415 | Unsupported Media Type |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |

Actual status codes depend on the API contract and implementation.

## 7. Sample Postman Test Scripts

### Validate Successful Status Code

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});
```

### Validate Response Time

```javascript
pm.test("Response time is within 2000ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});
```

### Validate JSON Response

```javascript
pm.test("Response is valid JSON", function () {
    pm.response.to.be.json;
});
```

### Validate Response Field

```javascript
pm.test("Response contains employee ID", function () {
    const response = pm.response.json();
    pm.expect(response).to.have.property("id");
});
```

**Note:** These scripts are examples. Adjust status codes, response properties, and thresholds according to the actual API contract.

## 8. API Testing Best Practices

- Validate status codes and response messages.
- Verify request and response headers.
- Validate JSON structure and data types.
- Test positive and negative scenarios.
- Verify authentication and authorization.
- Test invalid, missing, and boundary values.
- Verify data consistency after create, update, and delete operations.
- Check response time against agreed requirements.
- Avoid exposing credentials and authentication tokens in shared collections.
- Use environment variables for base URLs and test credentials.

## 9. Execution Summary

| Metric | Count |
|---|---:|
| Total Test Cases | 20 |
| Executed | 0 |
| Passed | 0 |
| Failed | 0 |
| Blocked | 0 |
| Not Executed | 20 |

**Disclaimer:** This is a sample API testing portfolio document. Endpoints, requests, and test cases are illustrative and have not been executed against a live application.
