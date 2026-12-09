# Patryk Czarnecki

I’m learning to automate business processes and integrate systems through REST APIs. My background in software testing helps me check what happens when inputs are invalid, requests are repeated, or an integration fails. I’m exploring how AI tools can support learning and day-to-day technical work, and where they can help with business workflows.

## Selected projects

### [Business Automation Lab #1](https://github.com/patryk-czarnecki/business-automation-lab-01)

A learning project that receives orders through a REST API, stores them in PostgreSQL, and sends them to a simulated partner. It validates amounts before storing them as integer cents, deduplicates submissions by external ID, uses a conditional update to claim an order for processing, and records each attempt in database transactions. A worker schedules retries after temporary failures.

The suite passed **10 unit tests and 12 integration tests**. The integration tests use a disposable PostgreSQL database to check amount boundaries, duplicate submissions, concurrent processing, rollback, and retries. [Integration tests](https://github.com/patryk-czarnecki/business-automation-lab-01/blob/main/tests/integration/orders.test.js) · [GitHub Actions run](https://github.com/patryk-czarnecki/business-automation-lab-01/actions/runs/48297546946)

### [API Testing](https://github.com/patryk-czarnecki/Project3-APITesting)

A Postman collection run with Newman against a controlled local posts API. **All 30 assertions passed across 10 requests**, covering CRUD operations, invalid input, and reads that verify what was stored. Two regression checks confirmed that the suite detects an incorrect resource ID and a stale update response. Newman produces JUnit XML, the Jenkinsfile defines how to publish it, and a separate JMeter plan covers response timing. [Collection](https://github.com/patryk-czarnecki/Project3-APITesting/blob/main/postman/collection.json) · [Jenkinsfile](https://github.com/patryk-czarnecki/Project3-APITesting/blob/main/Jenkinsfile) · [JMeter plan](https://github.com/patryk-czarnecki/Project3-APITesting/blob/main/jmeter/test_plan.jmx)

### [Cypress End-to-End Testing](https://github.com/patryk-czarnecki/Project-2-Automated-Testing---Cypress)

**All 10 E2E scenarios passed in GitHub Actions** against a local shop simulator. The tests cover registration, login, session persistence, and cart contents, quantities, totals, and removal. The suite uses the Page Object Model and publishes JUnit reports in CI. [Cypress specs](https://github.com/patryk-czarnecki/Project-2-Automated-Testing---Cypress/tree/main/cypress/e2e) · [GitHub Actions run](https://github.com/patryk-czarnecki/Project-2-Automated-Testing---Cypress/actions/runs/48286926016)

### [Manual Testing](https://github.com/patryk-czarnecki/Project1-Manual-Testing)

The TestLink reports record **18 historical cases for build `0.0.1` — 10 passed, 6 failed, and 2 were blocked**. I used Jira defect references and the test outcomes to assess business impact, severity, priority, and release readiness. The report recommends holding that build. The proposed retests are still pending. [Test report](https://github.com/patryk-czarnecki/Project1-Manual-Testing/blob/main/reports/TestReport.md) · [Defect review](https://github.com/patryk-czarnecki/Project1-Manual-Testing/blob/main/reports/DefectReview.md)

## Technical Skills

- **Automation and integration** — JavaScript, Node.js, Express, REST APIs, input validation, deduplication, and retry scheduling
- **Data and local environments** — PostgreSQL, Prisma, and Docker Compose
- **Testing and CI** — Postman, Newman, Cypress, node:test, GitHub Actions, JUnit reporting, TestLink, and Jira defect tracking

## Education and learning

I graduated in Occupational Health and Safety. My software testing studies include a practical testing bootcamp and coursework in REST API testing with Postman, Cypress, SQL fundamentals with MySQL, Docker, and ChatGPT in software testing.
