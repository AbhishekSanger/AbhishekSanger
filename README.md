# Playwright TypeScript Framework

[![Playwright Tests](https://github.com/AbhishekSanger/PlaywrightTypescriptProject/actions/workflows/playwright.yml/badge.svg)](https://github.com/AbhishekSanger/PlaywrightTypescriptProject/actions/workflows/playwright.yml)

UI test automation for a [practice login page](https://practicetestautomation.com/practice-test-login/), built with Playwright and TypeScript.

## Highlights

- **Page Object Model** keeps locators and actions out of the tests
- **Custom fixtures** deliver a ready-to-use page to each test
- **Data-driven** negative tests
- **Tags** (`@smoke`, `@negative`) for selective runs
- **CI** with GitHub Actions: type check, tests and HTML report artifact
- **Diagnostics**: screenshots on failure, traces on first retry in CI

## Structure

```
├── .github/workflows/playwright.yml   # CI pipeline
├── docs/test-plan.md                  # Functional test cases
├── pages/LoginPage.ts                 # Page object
├── tests/fixtures.ts                  # Custom fixtures
├── tests/login.spec.ts                # Test specs
└── playwright.config.ts
```

## Quick Start

Requires Node.js 22 or later.

```bash
npm ci
npx playwright install chromium
npm test
```

| Command | Purpose |
|---|---|
| `npm run test:smoke` | Run smoke tests only |
| `npm run typecheck` | Check TypeScript types |
| `npm run report` | Open the HTML report |

Set `BASE_URL` to target another environment with the same page structure.

## Coverage

4 of 10 documented [test cases](docs/test-plan.md) are automated.

| ID | Scenario | Tag |
|---|---|---|
| TC-01 | Success message after valid login | `@smoke` |
| TC-02 | Redirect URL after valid login | `@smoke` |
| TC-06 | Incorrect username error | `@negative` |
| TC-07 | Incorrect password error | `@negative` |

## Author

**Abhishek Sanger** · [LinkedIn](https://linkedin.com/in/abhisheksanger)
