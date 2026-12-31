![UI Test Automation — engineering portfolio](docs/portfolio-banner.svg)

# E-commerce UI test automation

**Cypress · Cucumber / Gherkin · JavaScript · Allure**

A historical end-to-end testing exercise that models a retail shopping journey with behavior-driven scenarios and reusable step definitions. It is an independent learning project, not an official Trendyol test suite.

## What the repository demonstrates

- Describe the shopping journey as a Gherkin feature file.
- Reuse Cypress step definitions for navigation, product selection and UI assertions.
- Check cart changes, displayed shipping messages and order-summary consistency.
- Configure Cucumber preprocessing and optional Allure reporting.

```mermaid
flowchart LR
  A[Gherkin scenario] --> B[Reusable steps]
  B --> C[Cypress browser]
  C --> D[UI assertions]
  D --> E[Test report]
```

## Repository guide

| Path | Purpose |
| --- | --- |
| [Feature scenario](cypress/e2e/features/TrendyolTest.feature) | Business-readable test sequence |
| [Step definitions](cypress/e2e/step_definitions/TrendyolTest.js) | Cypress implementation |
| [Cypress configuration](cypress.config.js) | Test runner and reporting configuration |
| [Package scripts](package.json) | Runner and report commands |

## Running safely

Install dependencies with `npm ci`. The project includes `npm run cypress:runner` and `npm run cypress:execution`. Review the target URL, test data and selectors first; this historical exercise may no longer match current third-party pages. Only execute against an authorized test environment. Do not send guest checkout data to a live retailer or place real orders.

**Status:** archived-era learning sample retained for portfolio review; current external-site test execution has not been verified.


[Ali Sönmez — engineering portfolio](https://github.com/Alisnmez/Alisnmez)
