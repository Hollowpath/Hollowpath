# Hi, I'm Faizal Akhtar Bin Azhar

I'm a software engineer based in Shah Alam, Malaysia, focused on Java and Spring Boot back ends, React and TypeScript interfaces, and cloud infrastructure on AWS. My projects emphasise permissions, audit trails and automated testing. I recently completed a Bachelor of Information Technology (Honours) at IIUM and a six-month internship covering Flutter development, QA/UAT and application support.

## Featured projects

All three use synthetic data.

### Payroll Insight

Monthly payroll for a supported 2026 Malaysian profile, with Payroll Officer, Admin and employee roles.

- Each calculation is an immutable, checksummed revision, and approval binds to the revision reviewed.
- Roles are enforced in URL rules and method security, and the app's database role cannot change the schema.
- "Explain my pay" is written from saved payslip figures. An optional Amazon Bedrock adapter, off by default, only orders approved statements and is sent no amounts. It has been exercised in manual live API smoke tests.
- About 1,000 backend tests and 320 frontend tests, as recorded in local runs; GitHub Actions CI also passes on `main`. Separately, a temporary AWS deployment exercised all three roles; the test suites did not run there.

<img src="https://raw.githubusercontent.com/Hollowpath/payroll-insight/main/docs/screenshots/employee-explain-my-pay-desktop-light.png" alt="Payroll Insight: Explain my pay for a February payslip" width="520">

[Source code](https://github.com/Hollowpath/payroll-insight) · [Demo walkthrough](https://github.com/Hollowpath/payroll-insight/blob/main/docs/demo-walkthrough.md) · [Release v0.1.0](https://github.com/Hollowpath/payroll-insight/releases/tag/v0.1.0)

### Counterline POS

A multi-outlet point-of-sale demo. One Spring Boot and PostgreSQL API serves a cashier till, a customer display and a back-office dashboard.

- Retrying a payment request returns the original sale instead of recording a second payment. Payments are recorded, not processed.
- Manager approvals for discounts, voids and refunds are single-use, and each app has its own token channel.
- Tests run against real PostgreSQL with Testcontainers, plus Playwright smoke tests on the packaged Docker image.

<img src="https://raw.githubusercontent.com/Hollowpath/counterline-pos/main/docs/screenshots/pos-sale.png" alt="Counterline POS: a sale in progress at the till" width="520">

[Source code](https://github.com/Hollowpath/counterline-pos) · [Docker walkthrough](https://github.com/Hollowpath/counterline-pos#try-the-central-flow) · [Releases](https://github.com/Hollowpath/counterline-pos/releases)

### ClaimFlow

An expense claims app built with React, TypeScript and AWS. Employees submit claims with receipts, managers review them, and finance administrators mark approved claims as paid.

- Permissions are enforced on the server, and every accepted change is recorded with its actor and timestamp in a history whose entries are never edited.
- The AWS stack is defined with CDK: Cognito sign-in, Lambda and DynamoDB, and S3 for receipts. Receipt cleanup is event-driven, using DynamoDB Streams, EventBridge and SQS with a dead-letter queue.

<img src="https://raw.githubusercontent.com/Hollowpath/claimflow/main/docs/screenshots/claim-under-review.png" alt="ClaimFlow: a manager reviewing a submitted claim" width="520">

[Source code](https://github.com/Hollowpath/claimflow) · [Five-minute local demo](https://github.com/Hollowpath/claimflow#five-minute-demo-no-aws-no-sign-in) · [Releases](https://github.com/Hollowpath/claimflow/releases)

## Tools

Java, TypeScript, SQL, Dart · Spring Boot, PostgreSQL, DynamoDB · React, Flutter · AWS CDK, Cognito, Lambda, Bedrock · JUnit, Testcontainers, Vitest, Playwright, Docker, GitHub Actions
