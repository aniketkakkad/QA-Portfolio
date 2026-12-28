
# Automation Testing – Playwright with JavaScript

## 1. Overview

Automation testing uses scripts and tools to execute test cases automatically, validate application behaviour, and reduce repetitive manual testing efforts.

This document covers Playwright automation concepts, JavaScript basics, framework structure, test scenarios, execution, and reporting.

**Automation Tool:** Playwright  
**Programming Language:** JavaScript  
**Testing Framework:** Playwright Test  
**Application Type:** Web Applications

Note: This document demonstrates automation testing knowledge and sample implementation approaches. Examples are illustrative and are not claimed as completed executions against a live application.

## 2. Objectives

- Automate repetitive functional test cases.
- Validate critical application workflows.
- Reduce manual regression testing efforts.
- Improve test execution consistency.
- Identify application issues through automated checks.
- Generate execution reports for test analysis.

## 3. Why Playwright?

Playwright is an open-source browser automation framework used for end-to-end testing.

It supports:
- Chromium, Firefox, and WebKit browsers.
- Cross-browser testing.
- Automatic waiting for elements.
- Page interaction and navigation.
- Screenshots and video recording.
- API testing.
- Parallel test execution.
- HTML test reports.

## 4. JavaScript Concepts Used in Automation

| Concept | Usage |
|---|---|
| Variables | Store test data and element values. |
| Functions | Organise reusable automation logic. |
| Async/Await | Handle asynchronous browser operations. |
| Conditional Statements | Apply conditional test logic. |
| Arrays | Store multiple test data values. |
| Objects | Organise test data and configurations. |
| Classes | Structure reusable page objects. |
| Modules | Separate and reuse code across files. |

## 5. Playwright Framework Structure

A suggested project structure:

```text
Automation-Testing/
│
├── tests/
│   ├── login.spec.js
│   ├── employee.spec.js
│   └── dashboard.spec.js
│
├── pages/
│   ├── LoginPage.js
│   └── EmployeePage.js
│
├── test-data/
│   └── testData.js
│
├── playwright.config.js
│
└── README.md
```

### Folder Responsibilities

| Folder/File | Purpose |
|---|---|
| tests | Contains automated test scripts. |
| pages | Contains reusable page objects and actions. |
| test-data | Stores test data. |
| playwright.config.js | Defines browser and test configuration. |
| README.md | Contains project setup and execution instructions. |

## 6. Important Playwright Concepts

### Locators

Locators identify elements on a web page.

Common locator methods:

```javascript
page.getByRole('button', { name: 'Login' });

page.getByText('Welcome');

page.getByLabel('Email');

page.getByPlaceholder('Enter email');

page.locator('#username');

page.locator('.submit-button');
```

### Assertions

Assertions validate whether the actual application behaviour matches the expected result.

```javascript
await expect(page).toHaveURL(/dashboard/);

await expect(page.getByText('Welcome')).toBeVisible();

await expect(page.getByRole('button', { name: 'Login' })).toBeEnabled();
```

### Waiting

Playwright automatically waits for many element actions and assertions.

Example:

```javascript
await page.getByRole('button', { name: 'Login' }).click();

await expect(page.getByText('Dashboard')).toBeVisible();
```

Avoid unnecessary fixed waits when a locator or assertion can wait for the required condition.

## 7. Sample Automation Test Cases

| ID | Scenario | Expected Result |
|---|---|---|
| AUTO-001 | Verify login with valid credentials | User successfully logs in. |
| AUTO-002 | Verify login with invalid password | Appropriate error message appears. |
| AUTO-003 | Submit login form with empty fields | Required-field validation appears. |
| AUTO-004 | Verify password visibility | Password visibility changes correctly. |
| AUTO-005 | Verify forgot-password navigation | User reaches the password recovery page. |
| AUTO-006 | Verify dashboard after login | Dashboard loads successfully. |
| AUTO-007 | Verify employee list | Employee records are displayed. |
| AUTO-008 | Create a new employee | Employee is created successfully. |
| AUTO-009 | Search for an employee | Matching employee records are displayed. |
| AUTO-010 | Logout from application | User is redirected to the login page. |

## 8. Sample Playwright Automation Script

### Login Test

```javascript
const { test, expect } = require('@playwright/test');

test('Verify successful login', async ({ page }) => {

    await page.goto('https://example.com/login');

    await page.getByLabel('Email').fill('test@example.com');

    await page.getByLabel('Password').fill('Password123');

    await page.getByRole('button', { name: 'Login' }).click();

    await expect(page).toHaveURL(/dashboard/);

    await expect(
        page.getByText('Dashboard')
    ).toBeVisible();

});
```

Note: Replace the example URL and credentials with authorised test-environment values. The script is illustrative and has not been executed against this example URL.

## 9. Form Validation Automation

Example test for login form validation:

```javascript
const { test, expect } = require('@playwright/test');

test('Verify login form validation', async ({ page }) => {

    await page.goto('https://example.com/login');

    await page.getByRole('button', { name: 'Login' }).click();

    await expect(
        page.getByText('Email is required')
    ).toBeVisible();

    await expect(
        page.getByText('Password is required')
    ).toBeVisible();

});
```

## 10. Page Object Model (POM)

Page Object Model is a design pattern used to maintain reusable and organised automation code.

It separates page locators and actions from test scripts.

### Example: LoginPage.js

```javascript
class LoginPage {

    constructor(page) {
        this.page = page;

        this.email = page.getByLabel('Email');

        this.password = page.getByLabel('Password');

        this.loginButton = page.getByRole('button', {
            name: 'Login'
        });
    }

    async login(email, password) {

        await this.email.fill(email);

        await this.password.fill(password);

        await this.loginButton.click();

    }
}

module.exports = { LoginPage };
```

### Benefits of POM

- Improves code reusability.
- Reduces duplicate code.
- Makes maintenance easier.
- Separates test logic from page interactions.
- Improves framework organisation.

## 11. Test Execution Commands

Install Playwright Test:

```bash
npm init playwright@latest
```

Run all tests:

```bash
npx playwright test
```

Run a specific test file:

```bash
npx playwright test tests/login.spec.js
```

Run tests in headed mode:

```bash
npx playwright test --headed
```

Run tests in a specific browser:

```bash
npx playwright test --project=chromium
```

Open the HTML report:

```bash
npx playwright show-report
```

## 12. Reporting and Debugging

Playwright provides multiple ways to analyse test execution.

| Feature | Purpose |
|---|---|
| HTML Report | Displays test execution results. |
| Screenshots | Captures application state. |
| Video Recording | Records test execution. |
| Trace Viewer | Helps investigate failed tests. |
| Console Logs | Helps identify browser-side errors. |

Useful debugging command:

```bash
npx playwright test --debug
```

## 13. Automation Best Practices

- Use reliable locators.
- Prefer user-facing locators such as getByRole and getByLabel.
- Use meaningful test names.
- Maintain reusable functions and page objects.
- Keep test data separate from test scripts.
- Avoid unnecessary hard-coded waits.
- Validate both positive and negative scenarios.
- Keep automated tests independent wherever possible.
- Use environment variables for sensitive configuration.
- Never commit passwords, tokens, or private credentials.
- Review failed test reports before raising defects.

## 14. Portfolio Summary

This section demonstrates knowledge of browser automation using Playwright and JavaScript, including locator strategies, assertions, asynchronous operations, Page Object Model, test execution, reporting, and debugging.

**Execution Status:** Illustrative documentation. No live application execution results are claimed.
