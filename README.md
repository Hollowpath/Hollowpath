# Hi, I'm Faizal Akhtar Bin Azhar

I'm a software engineer in Shah Alam, Malaysia. I build Java/Spring Boot and React/TypeScript applications on PostgreSQL and AWS, with an emphasis on permissions, audit trails and tests. I recently completed a Bachelor of Information Technology (Honours) at IIUM and a six-month internship in Flutter development, QA/UAT and application support.

## Featured projects

<table>
  <tr>
    <td width="34%" valign="top">
      <a href="https://github.com/Hollowpath/payroll-insight"><img src="https://raw.githubusercontent.com/Hollowpath/payroll-insight/main/docs/screenshots/employee-explain-my-pay-desktop-light.png" alt="Payroll Insight: Explain my pay for a February payslip" width="100%"></a>
    </td>
    <td valign="top">
      <b><a href="https://github.com/Hollowpath/payroll-insight">Payroll Insight</a></b><br>
      Monthly payroll demo for a supported 2026 Malaysian profile, with Officer, Admin and employee roles.
      <ul>
        <li>Immutable payroll revisions and role-based approvals enforced through Spring Security</li>
        <li>Optional Amazon Bedrock integration prioritises approved statements without sending payroll amounts to the model</li>
        <li>Approximately 1,000 backend and 320 frontend tests recorded locally, with a separately verified temporary AWS deployment</li>
      </ul>
      <sub>Java · Spring Boot · PostgreSQL · React · TypeScript · AWS</sub><br>
      <a href="https://github.com/Hollowpath/payroll-insight">Source</a> · <a href="https://github.com/Hollowpath/payroll-insight/blob/main/docs/demo-walkthrough.md">Walkthrough</a> · <a href="https://github.com/Hollowpath/payroll-insight/releases/tag/v0.1.0">Release</a>
    </td>
  </tr>
  <tr>
    <td width="34%" valign="top">
      <a href="https://github.com/Hollowpath/counterline-pos"><img src="https://raw.githubusercontent.com/Hollowpath/counterline-pos/main/docs/screenshots/pos-sale.png" alt="Counterline POS: a sale in progress at the till" width="100%"></a>
    </td>
    <td valign="top">
      <b><a href="https://github.com/Hollowpath/counterline-pos">Counterline POS</a></b><br>
      Multi-outlet point-of-sale demo: one API serving a till, a customer display and a back-office dashboard.
      <ul>
        <li>Idempotent payment recording: a retried request returns the original sale</li>
        <li>Single-use manager approvals for voids, refunds and discounts</li>
        <li>Testcontainers against PostgreSQL; Playwright smoke tests on the Docker image</li>
      </ul>
      <sub>Java · Spring Boot · PostgreSQL · React · TypeScript · Docker · AWS CDK</sub><br>
      <a href="https://github.com/Hollowpath/counterline-pos">Source</a> · <a href="https://github.com/Hollowpath/counterline-pos#try-the-central-flow">Docker walkthrough</a> · <a href="https://github.com/Hollowpath/counterline-pos/releases">Releases</a>
    </td>
  </tr>
  <tr>
    <td width="34%" valign="top">
      <a href="https://github.com/Hollowpath/claimflow"><img src="https://raw.githubusercontent.com/Hollowpath/claimflow/main/docs/screenshots/claim-under-review.png" alt="ClaimFlow: a manager reviewing a submitted claim" width="100%"></a>
    </td>
    <td valign="top">
      <b><a href="https://github.com/Hollowpath/claimflow">ClaimFlow</a></b><br>
      Serverless expense-claims app for employees, managers and finance administrators.
      <ul>
        <li>Server-enforced permissions and a history whose entries are never edited</li>
        <li>Event-driven receipt cleanup with DynamoDB Streams, EventBridge and SQS</li>
        <li>Cognito sign-in, Lambda, DynamoDB and S3, defined with AWS CDK</li>
      </ul>
      <sub>React · TypeScript · Lambda · DynamoDB · AWS CDK</sub><br>
      <a href="https://github.com/Hollowpath/claimflow">Source</a> · <a href="https://github.com/Hollowpath/claimflow#five-minute-demo-no-aws-no-sign-in">Local demo</a> · <a href="https://github.com/Hollowpath/claimflow/releases">Releases</a>
    </td>
  </tr>
</table>

All projects use synthetic data. Test results, deployment records and known limits are in each repository's README.

Also: Flutter, Dart, JUnit, Vitest, Playwright, GitHub Actions.
