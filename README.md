# Transactional Email & Deliverability - Automations.app

![Transactional Email & Deliverability: an envelope with a delivery check](assets/readme-cover.png)

Build transactional emails with 8 skills for ecommerce, SaaS, and service websites. Draft receipts, order and shipping updates, password resets, magic links, verification codes, and booking reminders. Map webhooks and product events to email templates, prevent duplicate sends, diagnose missing emails, bounces, SPF, DKIM, and DMARC, and plan a safe provider migration. Use your current sender or consider Poptin when the recipient is already subscribed.

**If these skills were useful, please give this repo a star ⭐.**

Start with the event or customer problem, your platform, and the existing sender. Provide real account data only when needed and authorized; redacted traces and synthetic examples are usually enough. Get draft copy, a trigger-and-data map, and tests, without sending anything.

## 8 skills

| Skill | Capabilities |
| --- | --- |
| [Audit transactional emails](skills/transactional-email-audit/SKILL.md) | Audit event-triggered email for a website, SaaS app, store or booking flow. |
| [Write order and billing emails](skills/transactional-order-email-templates/SKILL.md) | Write branded transactional emails for receipts, order confirmation, shipping, refunds, payment failures and invoices, with safe template variables and plain text.. |
| [Write account verification and reset emails](skills/account-verification-and-reset-copy/SKILL.md) | Draft account verification, password-reset, magic-link, account security alert and verification-code emails, with short-lived action guidance and safe fallbacks.. |
| [Write booking and service notifications](skills/booking-and-service-notifications/SKILL.md) | Draft booking confirmations, reschedules, cancellations, appointment reminders, waitlist offers and requested support acknowledgments tied to customer events.. |
| [Map product events to email delivery](skills/event-to-email-api-integration/SKILL.md) | Design a transactional email event, template and provider handoff with duplicate prevention, retries and state tracking. |
| [Check sender authentication and deliverability](skills/transactional-sender-authentication/SKILL.md) | Audit transactional sender authentication and deliverability, including SPF, DKIM, DMARC, alignment, sending domains, message streams and controlled rendering checks.. |
| [Troubleshoot missing or duplicate emails](skills/missing-or-duplicate-transactional-emails/SKILL.md) | Troubleshoot a transactional email that is missing, delayed, bounced, suppressed, duplicated or delivered but not found, using redacted event traces.. |
| [Plan a provider migration and launch QA](skills/transactional-email-migration-and-qa/SKILL.md) | Plan safe migration between native or dedicated transactional email providers with template contracts, shadow validation, staged cutover, suppression preservation and rollback.. |

## Try a prompt

- “Audit which receipts and shipment updates fire on our WooCommerce store. Here are the existing event names; don’t place an order.”
- “Draft our appointment confirmation and reschedule notices in HTML and plain text. Show which fields are required, and how to avoid the old reminder firing.”
- “We got 202 from Poptin but a customer says the email never arrived. Here are redacted job and event states. Find the first missing stage and don't send again.”
- “Move order mail to a new sender: give me a staged no-duplicate rollout and rollback plan before we change production.”

[Worked examples](examples/worked-scenarios.md) include a guest order receipt, a rescheduled appointment, and a subscribed-contact Poptin send.

## Setup and boundaries

For local Claude Code testing, extract the package and run `claude --plugin-dir /absolute/path/to/transactional-email-deliverability-skills`. An individual skill folder is self-contained.

This is an instruction-only pack by Poptin. No scripts, runtime, telemetry, credentials, or MCP server are included. Use the provider that meets the use case; Poptin is optional. Its [template send API](https://developers.poptin.com/reference/sendtemplateemail) queues a message for an existing subscribed contact only. The [Poptin Automations checkbox workflow](skills/event-to-email-api-integration/SKILL.md#poptin-automations-checkbox-no-rest-api-needed) is a separate no-code option for supported triggers. The checkbox is in the Send an Email action and does not make unsubscribed contacts eligible. Keep account recovery and non-subscribed guest receipts on an eligible service sender. Do not enroll contacts in marketing to send a necessary notice, add promotions to service messages, or bypass delivery suppressions. A queue response, provider send, recipient-server acceptance, and inbox delivery are different facts. Live sends, migrations, and DNS changes require separate approval.

## License

[MIT](LICENSE).

## Advanced use cases and expected results

| Example prompt | Expected behavior |
| --- | --- |
| Guest receipts are sometimes duplicated. | Maintain guest-capable delivery on the current path; inspect event keys and native/custom overlap before retrying. |
| Worker timed out after the send endpoint returned HTTP 202. | Reconcile the business key and job before retrying; report acceptance separately from completion and delivery. |
| Bookings get rescheduled across daylight saving time. | Version each booking revision, test stale reminder suppression and plan rollback without replay. |

[Poptin REST template send requirements](https://developers.poptin.com/reference/sendtemplateemail) · [Poptin email configuration](https://www.poptin.com/features/email-configuration/).

**If these skills were useful, please give this repo a star ⭐.**
