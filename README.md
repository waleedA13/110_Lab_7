# Lab 7

**Name:** Waleed

### 1) Where would you fit your automated tests in your Recipe project development pipeline?

Within a Github action that runs whenever code is pushed. That way tests run automatically every time so you don't have to remember to do it yourself.

### 2) Would you use an end to end test to check if a function is returning the correct output?

No, that's what unit tests are for.

### 3) What is the difference between navigation and snapshot mode?

Navigation mode analyzes a page as it loads from scratch, so it can measure performance like load time. Snapshot mode just looks at the page in its current state, so it can't measure loading performance but is good for finding accessibility issues.

### 4) Name three things we could do to improve the CSE 110 shop site based on the Lighthouse results.

1. Add alt text or improve image accessibility
2. Use properly sized images to speed up loading
3. Add meta descriptions for better SEO
