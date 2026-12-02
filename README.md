# Lapsed: architecture

[Lapsed](https://lapsed.dev) watches TLS certificates and domain registrations and sends an alert before either one lapses: when a certificate's renewal is overdue, when a domain is close to expiry, or when its registry status or nameservers change. Alerts go to email, webhooks, Slack, Discord, ntfy or Telegram. It is priced for individual developers: pay per use, $0.20 per watch per month with two free watches, bought in $5 top-ups, with no subscription or monthly minimum.

This repository describes how Lapsed is designed and run. The application source is private.

## Process

Dan Laskarzewski defined the requirements (products, pricing, refund policy, launch order), approved the service selection, and reviewed, corrected and approved each design document and implementation plan that [Claude Code](https://claude.com/claude-code) worked from. Dan set up the AWS Organization and runs every change to AWS and production.

## Architecture

```mermaid
flowchart LR
  user([Browser, CLI, API client])

  subgraph cloudflare[Cloudflare]
    dns[DNS only, not proxied]
  end

  subgraph aws[AWS account: lapsed-prod, us-east-2]
    cf[CloudFront<br/>ACM certificate]
    s3[(S3<br/>site, docs, dashboard)]
    apigw[API Gateway<br/>HTTP API]
    api[api Lambda]
    ddb[(DynamoDB<br/>one table)]
    sched[EventBridge Scheduler]
    tick[tick Lambda]
    qchecks[[SQS: checks + DLQ]]
    check[check Lambda]
    qdeliv[[SQS: deliveries + DLQ]]
    deliver[deliver Lambda]
    daily[daily Lambda<br/>billing, summaries]
    ses[SES]
    eb[EventBridge<br/>bounces, complaints]
    sesev[ses-events Lambda]
    ssm[(SSM Parameter Store<br/>secrets)]
    cw[CloudWatch alarms] --> sns[SNS email]
  end

  polar[Polar<br/>merchant of record]
  targets([Watched hosts, RDAP, WHOIS,<br/>Certificate Transparency])
  channels([Webhook, Slack, Discord,<br/>ntfy, Telegram])

  user --> dns --> cf
  cf -- "/ and /app" --> s3
  cf -- "/api" --> apigw --> api
  api <--> ddb
  api -- checkout, refunds --> polar
  polar -- webhooks --> cf

  sched -- every 5 min --> tick --> qchecks --> check
  check --> targets
  check -- state changed --> qdeliv --> deliver
  deliver --> channels
  deliver --> ses
  deliver -- long retries --> sched
  sched -- nightly --> daily --> polar

  ses --> eb --> sesev --> ddb
  api --> ses
  check & deliver & daily & tick & sesev <--> ddb
  api & check & daily --> ssm
```

### Request path

- **Routing:** CloudFront serves the landing page and docs from S3 at `/`, the dashboard (a static single-page app) at `/app`, and forwards `/api/*` to API Gateway. The dashboard and API share an origin, so no CORS configuration is needed and session cookies are first-party.
- **Origin protection:** API Gateway has a public URL, so CloudFront adds a shared secret header and the API refuses any request without it. The smoke test checks that the direct URL returns 403.
- **Client IP:** CloudFront forwards its viewer-address header, which the API's rate limits use.
- **DNS:** Cloudflare, with every record set to DNS only so CloudFront terminates TLS. The stack publishes the records it needs (the site, three SES DKIM records, MAIL FROM, DMARC) as an output; after each deploy a script makes the Cloudflare zone match that list and then verifies it.

### Checks and alerts

- **Scheduling:** EventBridge Scheduler invokes the `tick` function every five minutes. It claims the watches that are due from a DynamoDB index and queues one message per target.
- **Deduplication:** checks run per target, not per customer. One check of a hostname serves every account watching it, so cost grows with the number of distinct hosts.
- **Alert rules:** the `check` function gathers facts (the certificate chain on every IPv4 address, RDAP or WHOIS registration data, Certificate Transparency logs), and a pure `detect()` function compares them with the last known state. Anti-noise rules are part of `detect()`, so they are unit tested without network calls.
- **Delivery:** a state change becomes a delivery per channel on a second SQS queue. Short retries use the queue's visibility timeout; retries longer than fifteen minutes become one-time EventBridge Scheduler schedules. Every attempt is written to a delivery log the customer can read.
- **Failure limits:** each queue has a dead-letter queue with an alarm on its depth. Lambda concurrency on the queue consumers is capped, which bounds the cost of a bug.

### Email

- SES sends sign-in links, receipts, account notices and alerts from the product's own domain with DKIM, SPF and DMARC.
- Two configuration sets: alert mail is suppressed after a bounce or a complaint, account mail only after a bounce, so someone who marks one alert as spam can still sign in.
- Bounces and complaints go through EventBridge to the `ses-events` function, which disables the affected email channels. An alert address other than the account's own must be confirmed through an emailed link before it receives anything.

### Billing

- **Merchant of record:** Polar, which handles card payments, sales tax and VAT. Customers buy $5 credit top-ups; Polar's webhooks credit the account.
- **Ledger:** integer micro-dollars (1 USD = 1,000,000), never floating point, in DynamoDB. A nightly function charges each account a day's usage, sends a low-balance notice with a one-click top-up link, and polls Polar for lost disputes, because Polar sends no webhook for them.
- **Refunds:** unused credit is refunded on request without support involvement. Polar has no idempotency key for refunds, so each refund records its intent before calling Polar, and a retry does not refund twice.

### Data

- One DynamoDB table per product: on-demand billing, single-table design with one secondary index and TTL for logs.
- In production the table has point-in-time recovery and deletion protection, and is retained if the stack is removed.
- Secrets (the Polar token, the webhook secret, the operator key's hash) are SSM parameters, and each function's role can read only the parameters its job needs. Customer API keys are stored only as hashes.

## Why these services

The same serverless stack used in other projects, applied to a product priced at $0.20 per watch per month. Every core service bills per request and has no idle servers, so cost is proportional to use.

| Service | Why |
|---|---|
| **API Gateway (HTTP API)** | Pay per request, managed TLS and scaling, and a direct integration with Lambda. HTTP APIs cost $1.00 per million requests against $3.50 for REST APIs and cover every feature this API uses. |
| **Lambda** | No servers to patch. Six functions, each with its own role and only the permissions its job needs. At current volume the monthly free tier covers all of it. |
| **DynamoDB** | On-demand pricing with no minimum, and no connection pool to manage from Lambda. Access patterns are known in advance (by account, by target, by due time), which suits a single-table design. |
| **SQS** | Separates checking from sending, so a slow webhook does not delay a check. Built-in retries, dead-letter queues and batch partial failures, all pay per message. |
| **SES** | Transactional email from the product's own domain at about $0.10 per thousand messages, with bounce and complaint events that disable the affected channels. |

EventBridge Scheduler replaces a cron server, CloudFront and S3 serve everything static, and CloudWatch alarms email the operator through SNS.

## AWS Organization

```mermaid
flowchart TB
  mgmt[Management account<br/>billing, Organization, Identity Center]
  idc[Identity delegated admin account]
  sandbox[Sandbox account<br/>test stacks for every product]
  lp[lapsed-prod]
  mgmt --- idc
  mgmt --- sandbox
  mgmt --- lp
```

- **One production account per product:** each product is deployed, billed and secured separately, so one can be shut down or sold without affecting the others. Code is shared through internal packages; deployments are never shared.
- **Sandbox:** one shared account holds test stacks for every product and no customer data.
- **Access:** sign-in through IAM Identity Center with MFA, into a read-only or an admin role; read-only is the default. No long-lived credentials exist, and member accounts have no root credentials.
- **Guardrails on the Organization root:** a region lock (workloads run in us-east-2; us-east-1 only for global services such as IAM and the CloudFront certificate), a policy that stops accounts from leaving or being closed, a policy against using the root user, and a data perimeter so principals outside the Organization cannot reach its data.
- **Budgets in every member account:** alerts at $5 and $20 a month, plus daily cost anomaly detection.
- **Scripts:** shell scripts create the accounts, guardrails, access, budgets and deploy roles. Each checks for existing resources before creating, so re-runs are idempotent, and a read-only audit script verifies the setup.

## CI/CD

```mermaid
flowchart LR
  push[Push to GitHub] --> ci[CI: typecheck,<br/>1,200+ tests]
  ci -- green on main --> sbx[Deploy to sandbox<br/>GitHub Actions + OIDC]
  sbx --> samples[Run every docs code sample<br/>against the sandbox]
  main[Clean, pushed main] --> prod[Prod deploy script<br/>CDK, then DNS sync and check]
  prod --> smoke[Smoke test]
```

- **Infrastructure:** AWS CDK in TypeScript. One reusable product stack defines the runtime; each product passes in its own functions, site and configuration.
- **CI:** runs the type checker and the test suite on every push: unit tests, plus DynamoDB tests against a local container.
- **Sandbox deploys:** automatic after CI passes on `main`. GitHub Actions requests a signed OIDC token, which AWS exchanges for one-hour credentials; no AWS keys are stored in GitHub.
- **Documentation samples:** every code sample in the documentation runs against the newly deployed sandbox, and a failing sample fails the workflow.
- **Production deploys:** only from `main`, enforced by AWS rather than GitHub. The production deploy role trusts only tokens issued for `main`, and a workflow verifies that a token from any other branch is refused. Production is deployed by a script that runs only from a clean working tree equal to the pushed `main`, then deploys, syncs DNS and verifies it. A smoke test then checks the live site end to end.

## Cost at low volume

The target was under about $2 a month per product in AWS, excluding the domain. November 2026, the first month in production (live from November 7, before any paying customers), from Cost Explorer for the production account, before AWS credits:

| Service | Cost |
|---|---|
| CloudWatch (alarms and custom metrics) | $1.01 |
| SQS | $0.12 |
| S3 | $0.004 |
| DynamoDB | $0.002 |
| SES | $0.001 |
| Lambda, API Gateway, CloudFront, EventBridge Scheduler | under $0.001 (free tier) |
| **Total** | **$1.14** |

AWS credits covered the full amount; the November bill was $0.00.

- **Monitoring, $1.01 (89%):** 17 CloudWatch alarms (dead-letter queues, function errors, email bounce and complaint rates, and billing events such as a payment that could not be credited), several on custom metrics. Alarms beyond the free ten and custom metrics are billed monthly, independent of customer count.
- **SQS, $0.12:** the Lambda event sources long-poll the queues continuously, which is billed even when the queues are empty.
- **Usage-based services:** compute, requests, storage and email, under $0.01 combined, within the free tiers.
- **Growth:** check cost scales with the number of distinct hosts watched, and email with message count at $0.10 per thousand. Polar's fee on a $5 top-up is $0.75 (5% + $0.50).

## What is not here

Account and Organization IDs, ARNs, secrets and the application source are omitted.
