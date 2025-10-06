# Playwright Test Assessment

### To start running the project

1. Install dependencies

```bash
yarn install
```

2. Run tests

```bash
yarn test
```

3. It should open Playwright Test UI, click run all tests to run the tests

# Instructions

> Go to page https://saucedemo.com to begin testing

## Part 1

1. Login with standard_user credentials, expect to be logged in

2. Add T-Shirt, Fleece Jacket and Onesie into cart, expect cart badge to have number 3

3. Go to cart, click checkout, do not fill in the form and click continue, expect to see error message

4. Fill in the form with valid data, click continue

5. Expect to be on overview page, expect to see item total = 73.97, tax = 5.92, total = 79.89

## Part 2

1. Login with standard_user but wrong password, expect to see error message

2. Login with locked_out_user, expect to see correct error message (Sorry, this user has been locked out.)

3. Login with performance_glitch_user credentials then sort the items by price (low to high) and expect the sorting to be correct

4. Sort by name (Z to A) and expect the sorting to be correct

5. Sort back to name (A to Z) and expect time taken to be less than 1 second (its okay if this test fail, expecting fail)

### Key Points

1. leverage AI tools to help you write tests faster (screenshots AI conversations are welcomed)
2. make reusable functions if applicable
3. use reusable auth credentials inside `playwright.config.ts`
4. access components using locators and id (no testId)

### Bonus Points

1. using playwright MCP to prompt for generating tests
2. using playwright fixtures for reusable
3. using page object model
4. using playwright recorder to generate tests
5. add custom scripts to `package.json` to run tests for example recording input

### Deliverables

- tests/_.spec.ts, pages/_.page.ts, fixtures/\*.ts, playwright.config.ts
- Must run in chromium
