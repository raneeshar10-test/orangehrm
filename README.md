# OrangeHRM Playwright Automation

This project contains browser automation tests for the OrangeHRM demo application using Playwright Test and JavaScript.

## Test Coverage

- Login to OrangeHRM and verify the dashboard redirect.
- Create an Admin user.
- Create an ESS user.
- Validate required fields and password mismatch scenarios.
- Validate duplicate username behavior.
- Verify successful user creation.

## Technology Stack

- Playwright Test
- JavaScript
- Node.js
- Chromium
- Page Object Model

## Project Structure

```text
orangehrm/
├── tests/
│   ├── login/
│   │   └── login.spec.js
│   └── admin/
│       ├── admin.spec.js
│       └── ess.spec.js
├── testpom/
│   ├── login.js
│   └── admin.js
├── testdata/
│   ├── login.json
│   ├── adminuser.json
│   └── essusee.json
├── utils/
│   └── commomurl.json
├── playwright.config.js
├── package.json
├── session.json
├── playwright-report/
└── test-results/
```

## Prerequisites

- Node.js 18 or later is recommended.
- npm.
- Internet access to the OrangeHRM demo site.

## Installation

From the project root, install the dependencies:

```powershell
npm install
```

Install the Playwright browser:

```powershell
npx playwright install chromium
```

## Running the Tests

Run the complete configured test suite:

```powershell
npx playwright test
```

Run the login tests:

```powershell
npx playwright test tests/login/login.spec.js
```

Run the Admin user test:

```powershell
npx playwright test tests/admin/admin.spec.js
```

Run the ESS validation scenarios:

```powershell
npx playwright test tests/admin/ess.spec.js
```

Run one project or browser:

```powershell
npx playwright test --project=chromium
```

Open the HTML report:

```powershell
npx playwright show-report
```

## Playwright Configuration

The current [playwright.config.js](playwright.config.js) configuration includes:

- Test directory: `./tests`
- Browser: Chromium desktop
- Worker count: `1`
- Parallel execution: disabled
- HTML reporter
- Headless mode: disabled
- Slow motion: `50 ms`
- Test timeout: `120 seconds`
- Assertion timeout: `10 seconds`
- Action timeout: `10 seconds`
- Navigation timeout: `30 seconds`
- Trace collection: enabled
- Screenshots: enabled
- Video recording: enabled

The browser opens visibly because `headless` is set to `false`.

## Test Data

Test data is stored as JSON files in [testdata](testdata).

- [testdata/login.json](testdata/login.json): login credentials.
- [testdata/adminuser.json](testdata/adminuser.json): Admin user details.
- [testdata/essusee.json](testdata/essusee.json): ESS scenarios and expected validation messages.
- [utils/commomurl.json](utils/commomurl.json): application URLs.

Keep test data values valid for the current demo application. Employee names must correspond to an employee available in the OrangeHRM demo database.

## Page Objects

Reusable page interactions are located in [testpom](testpom).

### LoginPage

[testpom/login.js](testpom/login.js) provides methods for:

- Entering the username.
- Entering the password.
- Clicking the login button.
- Logging in with credentials.

### AdminPage

[testpom/admin.js](testpom/admin.js) provides methods for:

- Opening the Add User form.
- Selecting a user role.
- Selecting a status.
- Selecting an employee through autocomplete.
- Filling username and password fields.
- Saving a user.

Tests should interact with the application through page-object methods when the action is reusable.

## ESS Validation Scenarios

The ESS test reads scenarios from [testdata/essusee.json](testdata/essusee.json). Supported scenarios include:

- Empty username.
- Empty password.
- Empty confirm password.
- Password mismatch.
- Confirm password mismatch.
- Duplicate username.
- Successful user creation.

The success scenario generates a unique username with `Date.now()` to reduce duplicate-user failures on repeated runs.

## Session State

The login test stores browser state in [session.json](session.json) after a successful login. `session.json` is generated application state and should not contain real production credentials or secrets.

## Reports and Artifacts

After a run, Playwright creates:

- `playwright-report/`: HTML report.
- `test-results/`: screenshots, videos, traces, and failure details.

Use the HTML report or `npx playwright show-report` to review failed tests.

## Troubleshooting

### Employee name is not found

Verify that the `empnam` value exists in the demo application's employee directory. Search for an available employee name and update the test data if needed.

### Username already exists

Update the duplicate-user test data or use a unique generated username for the successful scenario. OrangeHRM demo data may persist changes between runs.

### Login fails

Confirm that:

- The demo site is available.
- `Admin` / `admin123` is still valid.
- The login URL in [utils/commomurl.json](utils/commomurl.json) is correct.

### Browser is not installed

Run:

```powershell
npx playwright install chromium
```

### Tests time out

Check the network connection and demo-site availability. Existing action and navigation timeouts are configured in [playwright.config.js](playwright.config.js).

## Maintenance Guidelines

- Keep reusable locators and actions in the Page Object files.
- Keep scenarios and expected values in JSON test-data files.
- Use role and label-based locators where possible.
- Avoid fixed sleeps; use Playwright assertions and automatic waiting.
- Keep credentials and application data out of source control where possible.
