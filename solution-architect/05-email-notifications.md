# AWS email and customer notifications

## Services

| Service | Purpose | Example |
| --- | --- | --- |
| [Amazon SES](https://docs.aws.amazon.com/ses/latest/dg/getting-started.html) (Simple Email Service) | Transactional and marketing email delivery | Order confirmations, invoices, welcome emails, ticket updates |
| [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html) (Simple Notification Service) | Publish/subscribe messaging and internal email alerts | CloudWatch alarm sent to an operations team |
| [Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-email.html) | Authentication-related email | Account verification, password recovery, email MFA |
| [AWS End User Messaging](https://aws.amazon.com/end-user-messaging/) | SMS, mobile push, voice and WhatsApp messaging | Delivery updates, mobile notifications |

Amazon Pinpoint engagement features reached end of support on October 30, 2026. Use SES for new email integrations and AWS End User Messaging for supported non-email channels. See the [migration guide](https://docs.aws.amazon.com/pinpoint/latest/userguide/migrate.html).

## Amazon SES

Managed email delivery through the AWS SDK/API or SMTP.

- HTML and plain-text messages, personalized templates and attachments.
- Verified sender email address or custom domain (e.g. notifications@example.com).
- Delivery, bounce and complaint events.
- New accounts start in a regional sandbox; request production access to send to unverified recipients.

## SES vs SNS

| Capability | SES | SNS email |
| --- | --- | --- |
| Customer-facing transactional email | Yes | Not intended |
| HTML formatting and templates | Yes | No |
| Custom sender domain | Yes | No |
| Recipient subscription confirmation | Not required after SES production access | Required |
| Internal infrastructure alerts | Possible | Intended |

## Architecture examples

### Direct delivery

```mermaid
flowchart LR
    API[Backend API] --> SES[Amazon SES] --> User[Customer]
```

Suitable when simplicity matters and the application can tolerate synchronous dependency on the email service.

### Event-driven delivery

```mermaid
flowchart TD
    API[Order service] -->|OrderCreated| EB[EventBridge]
    EB --> Q[SQS notification queue]
    Q --> L[Lambda notification worker]
    L --> SES[Amazon SES]
    SES --> User[Customer]
    Q -. repeated failures .-> DLQ[SQS DLQ]
```

EventBridge routes business events; SQS buffers notification tasks; Lambda resolves recipients and renders templates; SES submits the email for delivery. Queue processing is at least once: retry transient failures and design for duplicate notifications. Track SES bounces and complaints separately from submission failures. A successful SES API response does not guarantee inbox delivery.

For reliable event publication from a database-backed application, consider a transactional outbox.

## Exam decision criteria

- Personalized customer email: **SES**.
- Internal operational alarms sent to a mailing list: **SNS**.
- Authentication messages: **Cognito**, optionally configured to use SES.
- Reliable asynchronous customer notifications: **SQS + Lambda + SES**; add EventBridge when event routing is needed.
