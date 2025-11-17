# Part II - Cypress Automation Project

This project implements **Part II (Cypress)** of the exam:

1. Visit Gov.il and write at least 3 automated tests for the search component in the header.
   - Implemented in: `cypress/e2e/partII/govSearch.cy.js`
   - Uses Page Object Model:
     - `cypress/pages/homePage.js`
     - `cypress/pages/searchResultsPage.js`

2. Visit a page and use `cy.intercept` to 3 of its requests and check status code is 200.
   - Implemented in: `cypress/e2e/partII/govIntercept.cy.js`

3. Loop on services page and for each service click on it and check if URL contains `appointment`.
   - Implemented in: `cypress/e2e/partII/servicesLoop.cy.js`
   - Uses a generic selector for service cards; adjust the URL or selector if your exam specifies a different page.

4. Visit a page and change `responseData` of `mainBanner` using `cy.intercept` and a fixture.
   - Implemented in: `cypress/e2e/partII/mainBannerMock.cy.js`
   - Uses fixture: `cypress/fixtures/mainBannerMock.json`

## 📦 Installation

```bash
npm install
```

## ▶️ Run tests in headed mode

```bash
npx cypress open
```

## ▶️ Run tests in headless mode

```bash
npm test
# or
npx cypress run
```

> Note: Selectors for gov.il may need small adjustments depending on the exact HTML at the time of running.
> The structure (POM, intercept, fixtures, and test logic) follows best practices for the exam.