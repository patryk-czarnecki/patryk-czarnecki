# Patryk Czarnecki

I’m building skills in business process automation and system integration. My background in software testing helps me check how workflows behave with invalid data, repeated requests, and failures. I’m also learning how to apply AI to business workflows.

## Selected projects

### [Business Automation Lab #1](https://github.com/patryk-czarnecki/business-automation-lab-01)

A learning project that explores how to receive, store, and process orders reliably. The REST API detects duplicate submissions by external ID, records processing attempts, and schedules retries for temporary failures. The external partner is simulated.

The stack includes JavaScript, Node.js, Express, Zod, Prisma, PostgreSQL, Docker Compose, and GitHub Actions.

In a verified run, **8 unit tests and 7 integration tests passed**. The integration suite uses HTTP and a disposable PostgreSQL database to check duplicate submissions, concurrent processing, retry scheduling, and transaction rollback. [Integration tests](https://github.com/patryk-czarnecki/business-automation-lab-01/blob/main/tests/integration/orders.test.js) · [Successful CI run](https://github.com/patryk-czarnecki/business-automation-lab-01/actions/runs/46254946733)

### [API Testing](https://github.com/patryk-czarnecki/Project3-APITesting)

A Postman collection exercises GET, POST, PUT, and DELETE on the JSONPlaceholder demo API. Newman runs the collection from the command line, and a Jenkins pipeline defines how to run it and publish the HTML report. The repository also contains a JMeter plan for exploring response times.

An archived Newman run from August 2024 shows **5 requests and 17 passing assertions**, including checks of the status codes and fields returned by the simulated create operation. [Collection](https://github.com/patryk-czarnecki/Project3-APITesting/blob/main/postman/collection.json) · [Archived Newman report](https://github.com/patryk-czarnecki/Project3-APITesting/blob/13f32674c689c55bb262b15905dea11c9bf2d011/reports/postman_test_report.html#L30)

### [Cypress End-to-End Testing](https://github.com/patryk-czarnecki/Project-2-Automated-Testing---Cypress)

A JavaScript and Cypress suite defines 10 browser scenarios for registration, login, and cart behavior on an external demo store. Page objects group browser interactions, and login scenarios cover incorrect credentials and missing fields. A GitHub Actions workflow is configured to run the suite on manual dispatch. [Login spec](https://github.com/patryk-czarnecki/Project-2-Automated-Testing---Cypress/blob/main/cypress/e2e/login.cy.js) · [Workflow](https://github.com/patryk-czarnecki/Project-2-Automated-Testing---Cypress/blob/main/.github/workflows/cypress-tests.yml)

### [Manual Testing](https://github.com/patryk-czarnecki/Project1-Manual-Testing)

A functional test exercise covering registration, login, product browsing, and the shopping cart. TestLink exports record expected and actual outcomes and reference Jira defects.

Of the 18 cases in the test matrix for build `0.0.1`, **10 passed, 6 failed, and 2 were blocked**. [TestLink matrix](https://github.com/patryk-czarnecki/Project1-Manual-Testing/blob/main/reports/TestLink-Matrix.pdf) · [Test summary](https://github.com/patryk-czarnecki/Project1-Manual-Testing/blob/main/reports/TestReport.md)

## Education and learning

I graduated in Occupational Health and Safety. My software testing studies include a practical testing bootcamp and coursework in REST API testing with Postman, Cypress, SQL fundamentals with MySQL, and Docker. My introduction to AI tools includes coursework on ChatGPT in software testing.
