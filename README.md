# Hi, I'm Faizal Akhtar Bin Azhar

I'm a full-stack software developer and IT graduate based in Malaysia. I build web applications with Java, Spring Boot, React, TypeScript, PostgreSQL, and AWS. My internship work included Flutter development, QA and user acceptance testing, and application support.

[![XERJ Corpus Hub contributor](https://hub.xerj.org/contributors/Hollowpath/badge.svg)](https://hub.xerj.org/contributors/Hollowpath)

## Featured projects

### Counterline POS

A multi-outlet retail point-of-sale demo. One Spring Boot and PostgreSQL API serves a cashier till, customer display, and back-office dashboard built with React and TypeScript.

- I built the checkout flow so retrying a payment request returns the original sale without recording a second payment. The demo records payments using synthetic data.
- I separated permissions across the three apps and made manager approvals for discounts, voids, and refunds single-use.
- I test against real PostgreSQL with Testcontainers and run Playwright smoke tests against the packaged app. The Docker walkthrough takes you from a sale at the till to the sales overview in the dashboard.

[Source code](https://github.com/Hollowpath/counterline-pos) · [Docker walkthrough](https://github.com/Hollowpath/counterline-pos#try-the-central-flow) · [Releases](https://github.com/Hollowpath/counterline-pos/releases)

### ClaimFlow

An expense claims app built with React, TypeScript, and AWS. Employees submit claims and attach receipts, managers review assigned claims, and finance administrators mark approved claims as paid.

- I enforce permissions on the server and record each accepted workflow change in an append-only history with its actor and timestamp.
- The local demo includes seeded claims and sample users. You can open a receipt, approve or reject a claim with a comment, and see the decision in its history.
- I defined the AWS infrastructure with CDK, using Cognito for sign-in, Lambda and DynamoDB for the API, and S3 for receipts. The hosted site requires an administrator-created account.

[Source code](https://github.com/Hollowpath/claimflow) · [Five-minute local demo](https://github.com/Hollowpath/claimflow#five-minute-demo-no-aws-no-sign-in) · [Releases](https://github.com/Hollowpath/claimflow/releases) · [Hosted sign-in](https://d3vq4pyeoivioy.cloudfront.net)

## Tools I work with

- **Languages and interfaces** — Java, TypeScript, JavaScript, SQL, Dart, React, Flutter
- **Back end and data** — Spring Boot, Spring Security, PostgreSQL, DynamoDB, REST APIs
- **Testing and delivery** — JUnit, Testcontainers, Vitest, Playwright, Docker, GitHub Actions, AWS CDK
