# Lapsed: architecture

[Lapsed](https://lapsed.dev) watches TLS certificates and domain registrations and sends an alert before either one lapses: when a certificate's renewal is overdue, when a domain is close to expiry, or when its registry status or nameservers change. Alerts go to email, webhooks, Slack, Discord, ntfy or Telegram. It is priced for individual developers: pay per use, $0.20 per watch per month with two free watches, bought in $5 top-ups, with no subscription or monthly minimum.

This repository describes how Lapsed is built and run. The application source is private.

## How it was built

Dan Laskarzewski chose the products, pricing and launch order, reviewed and approved each design and implementation plan, and runs every change to AWS and production. The design documents and the application code were written with [Claude Code](https://claude.com/claude-code).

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

- **One domain, one origin.** CloudFront serves the landing page and docs from S3 at `/`, the dashboard (a static single-page app) at `/app`, and forwards `/api/*` to API Gateway. Because the dashboard and API share an origin, there is no CORS and session cookies stay simple.
- **The API cannot be reached around CloudFront.** API Gateway has a public URL, so CloudFront adds a shared secret header and the API refuses any request without it. The smoke test checks that the direct URL returns 403.
- **The client IP survives the hop.** CloudFront forwards its viewer-address header, which the API's rate limits use.
- **DNS lives on Cloudflare,** set to DNS only so CloudFront terminates TLS. The stack publishes the records it needs (the site, three SES DKIM records, MAIL FROM, DMARC) as an output, and a script makes the Cloudflare zone match exactly that list after each deploy, then checks it.

### Checks and alerts

- **A scheduler, not a server.** EventBridge Scheduler invokes the `tick` function every five minutes. It claims the watches that are due from a DynamoDB index and queues one message per target.
- **Checks are deduplicated by target, not by customer.** One check of a hostname serves every account watching it, so cost grows with the number of distinct hosts, not the number of customers.
- **Rules are pure functions.** The `check` function gathers facts (the certificate chain on every IPv4 address, RDAP or WHOIS registration data, Certificate Transparency logs), and a pure `detect()` step compares them with the last known state. Anti-noise rules live there, which keeps them easy to test.
- **Delivery is its own queue.** A state change becomes a delivery per channel on a second SQS queue. Short retries use the queue's visibility timeout; retries longer than fifteen minutes become one-time EventBridge Scheduler schedules. Every attempt is written to a delivery log the customer can read.
- **Nothing retries forever.** Each queue has a dead-letter queue with an alarm on its depth. Lambda concurrency on the queue consumers is capped, so a bug cannot scale cost without limit.

### Email

- SES sends sign-in links, receipts, account notices and alerts from the product's own domain with DKIM, SPF and DMARC.
- Two configuration sets: alert mail is suppressed after a bounce or a complaint, account mail only after a bounce, so someone who marks one alert as spam can still sign in.
- Bounces and complaints flow through EventBridge to a small function that disables the affected email channels. An alert address other than the account's own must be confirmed through an emailed link before it receives anything.

### Billing

- **Polar is the merchant of record,** so it handles card payments, sales tax and VAT. Customers buy $5 credit top-ups; Polar's webhooks credit the account.
- **The ledger is integer micro-dollars** (1 USD = 1,000,000), never floating point, in DynamoDB. A nightly function charges each account a day's usage, sends a low-balance notice with a one-click top-up link, and polls Polar for lost disputes, because Polar sends no webhook for them.
- **Refunds of unused credit are automatic** and need no support request. Polar has no idempotency key for refunds, so each one records its intent before calling Polar, which makes a retry safe.

### Data

- **One DynamoDB table per product,** on-demand billing, single-table design with one secondary index and TTL for logs.
- In production the table has point-in-time recovery and deletion protection, and is retained if the stack is removed.
- Secrets (the Polar token, the webhook secret, the operator key's hash) are SSM parameters, and each function's role can read only the parameters its job needs. Customer API keys are stored only as hashes.

## Why these services

The same serverless stack used in other projects, applied here to a product whose price depends on running costs staying near zero. Every core service bills per request, with no idle servers, so an unused product costs almost nothing and cost grows only with use.

| Service | Why |
|---|---|
| **API Gateway (HTTP API)** | Pay per request, managed TLS and scaling, and a direct integration with Lambda. The HTTP API flavour costs a fraction of the REST API and covers everything the API needs. |
| **Lambda** | No servers to patch or keep running. Six small functions, each with its own role and only the permissions its job needs. At this volume the monthly free tier covers almost all of it. |
| **DynamoDB** | On-demand pricing with no minimum, and no connection pool to manage from Lambda. Access patterns are known in advance (by account, by target, by due time), which suits a single-table design. |
| **SQS** | Separates checking from sending, so a slow webhook never delays a check. Built-in retries, dead-letter queues and batch partial failures, all pay per message. |
| **SES** | Transactional email from the product's own domain at about $0.10 per thousand messages, with bounce and complaint events that the product reacts to automatically. |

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

- **One production account per product.** Each product is deployed, billed and secured on its own, so any one could be shut down or sold without touching the others. Code is shared through internal packages; deployments are never shared.
- **One shared sandbox account** holds test stacks for every product. It never holds customer data.
- **No long-lived credentials.** People sign in through IAM Identity Center with MFA and use either a read-only or an admin role; read-only is the default. Member accounts have no root credentials at all.
- **Guardrails on the Organization root:** a region lock (workloads run in us-east-2; us-east-1 only for global services such as IAM and the CloudFront certificate), a policy that stops accounts from leaving or being closed, a policy against using the root user, and a data perimeter so principals outside the Organization cannot reach its data.
- **Budgets in every member account:** alerts at $5 and $20 a month, plus daily cost anomaly detection.
- **Everything is scripted.** Shell scripts create the accounts, guardrails, access, budgets and deploy roles. Each script looks before it creates, so a re-run is safe, and a read-only audit script checks the whole setup.

## CI/CD

```mermaid
flowchart LR
  push[Push to GitHub] --> ci[CI: typecheck,<br/>1,200+ tests]
  ci -- green on main --> sbx[Deploy to sandbox<br/>GitHub Actions + OIDC]
  sbx --> samples[Run every docs code sample<br/>against the sandbox]
  main[Clean, pushed main] --> prod[Prod deploy script<br/>CDK, then DNS sync and check]
  prod --> smoke[Smoke test]
```

- **Infrastructure is AWS CDK in TypeScript.** One reusable product stack builds the whole runtime; each product passes in its own functions, site and configuration.
- **CI** runs the type checker and the test suite on every push: unit tests, plus DynamoDB tests against a local container.
- **The sandbox deploys itself** after CI passes on `main`. GitHub Actions asks GitHub for a signed OIDC token and AWS exchanges it for one-hour credentials, so no AWS keys are stored in GitHub.
- **The docs test themselves.** Every code sample in the documentation is run against the freshly deployed sandbox, so a sample that stops working fails the build.
- **Production deploys only from `main`.** AWS enforces this, not GitHub: the production deploy role trusts only tokens issued for the `main` branch, and a workflow proves that a token from any other branch is refused. Day to day, production is deployed by a script that refuses to run unless the working tree is clean and equals the pushed `main`, then deploys, syncs DNS and checks it. A smoke test then exercises the live site end to end.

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

AWS credits covered the whole amount, so the bill was $0.00.

- **Almost all of it is fixed cost: monitoring.** The stack has 17 CloudWatch alarms (dead-letter queues, function errors, email bounce and complaint rates, and billing events such as a payment that could not be credited), several of them on the product's own custom metrics. Alarms beyond the free ten and custom metrics are billed monthly. That is the price of being told when something breaks, and it stays the same whether the product has one customer or a thousand.
- **SQS is the other fixed part.** The Lambda event sources long-poll the queues around the clock, which costs a little even when the queues are empty.
- **Everything else scales with use** and is still inside the free tiers: compute, requests, storage and email together cost under a cent.
- **What grows with customers:** checks scale with the number of distinct hosts watched, not with customers, and email costs about $0.10 per thousand messages. The payment processor's fee on each $5 top-up is far larger than the AWS cost of serving that customer.

## What is not here

Account and Organization IDs, ARNs, secrets and the application source are left out on purpose.
