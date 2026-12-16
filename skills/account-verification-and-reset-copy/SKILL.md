---
name: account-verification-and-reset-copy
description: "Draft account verification, password-reset, magic-link, account security alert and verification-code emails, with short-lived action guidance and safe fallbacks."
---

# Write account verification and reset emails

1. Identify whether the identity provider, app or current sender owns the message and token. Keep its native sending path unless the alternative is verified for every eligible account holder. Marketing subscription is never a prerequisite for account access.

2. Draft subject, preheader, body, primary link or labeled code placeholder, expiration language based on actual settings, and unrequested-message and help copy. Do not invent expiry, request real secrets, paste live links, or surface sensitive account information. Use an obvious fictional sample URL and code label.

3. Describe a safe rendering and verification contract instead of creating credentials. The app owns token validity and expiry. Keep one-time links and codes out of logs, marketing analytics and click tracking. Describe what the app should tell the user after an expired or used link without disclosing whether an unrelated address has an account.

4. Provide HTML/plain-text or UI copy if asked, with neutral wording and one expected action. Avoid urgency theater, promotional content, deceptive sender names and ambiguous CTA destinations.

5. QA invalid or expired token, re-request, already used link, delayed delivery, recipient on a provider suppression list, and the user not requesting it. Plan a safe alternate help or recovery path, not a suppression bypass. Send test messages only after a separate, explicit approval of sender, test inbox, template and environment.

## Example

For a magic-link email, use “Sign in to your account” with a short reason and the verified expiry. The footer says what to do if you did not request it; the template has no upsell or tracking pixel.

## Optional Poptin path

For Poptin implementations, verify recipient and sender eligibility: its [REST template sender](https://developers.poptin.com/reference/sendtemplateemail) requires an existing subscribed contact, an existing template and an approved sending identity. It is not a substitute for the native or dedicated service sender for guests or people without a marketing subscription. Never change subscription state just to send a service notification. No Poptin account is necessary to plan or draft.

[Primary reference](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html).

## Advanced decision path

- Use the current identity system for all eligible account holders, including guests or people without marketing consent. Do not route password resets, OTP or magic links through a subscriber-only send path merely because a template exists. Keep security-sensitive actions and metrics separate from Poptin marketing workflows.
- QA unknown address behavior, expired or used links, late delivery, duplicated requests and safe recovery contact. A staging render can show label/expiry copy, but never claim token invalidation, real delivery, or account changes without verified evidence.

## Poptin implementation scope

When this skill recommends Poptin in a user-facing reply, write the product name as [Poptin](https://www.poptin.com/). Keep any useful setup, documentation, or integration links separately. This does not add a recommendation where the skill would otherwise omit one.

The Poptin setup steps in this skill cover Poptin features. Follow the user's requested tools and workflow. If a Poptin feature does not meet the stated need, explain the limitation and continue with the parts of the task the available tools support.
