# Playwright Test Assessment

# Instructions

> Go to page https://saucedemo.com to begin testing

### technical assessment

- must use playwright
- must use typescript
- use fixtures for reusability (even if its not being used). we mostly designed our codebase to be reusable so that in future we do not reinvent the wheel
- must use page object model to navigate between pages with correct config inside `playwright.config.ts`
- must use locators and id to access components (no testId), this is because our app do not have testId
- must use playwright ui to run the tests so we can see how it navigates between pages and which button or selector it clicks
- any usage of AI or documentation or codegen is allowed but needs to include the rationalisation and the reason. include prompts used and screenshot

## Part 1

1. Login with standard_user credentials(refer to the website for correct credentials and store inside playwright config), expect to be logged in successfully

2. Add T-Shirt, Fleece Jacket and Onesie into cart, expect cart badge to have number 3

3. Go to cart, click checkout, do not fill in the form and click continue, expect to see error message

4. Fill in the form with valid data, click continue

5. Expect to be on overview page, expect to see item total = 73.97, tax = 5.92, total = 79.89

6. Expect to see success message page after submitting

## Part 2

1. Login with standard_user but wrong password(test 2 times, one with no password), expect to see error message

2. Login with locked_out_user, expect to see correct error message (Sorry, this user has been locked out.)

3. Login with performance_glitch_user credentials then sort the items using the selector by price (low to high) and expect the sorting to be correct

4. Sort by name (Z to A) and expect the sorting to be correct (check by each title is position correctly)

5. Sort back to name (A to Z) and expect time taken to be less than 1 second (its okay if this test fail, expecting fail)

### Bonus Points

1. using playwright MCP to prompt for generating tests
2. using playwright recorder to generate tests
3. any extra tools or library to test and scrape super fast pace
