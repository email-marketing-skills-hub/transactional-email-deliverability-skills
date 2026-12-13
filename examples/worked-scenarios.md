# Transactional email: worked scenarios

All data is synthetic. These are drafts and QA examples, not sends.

## 1. Guest order confirmation

**Inputs:** `order.paid`; order `DEMO-1042`; USD 48.50; destination is the guest address already on the order.

**Draft**
- Subject: Payment confirmed for order {{order_number}}
- Preheader: Your receipt and next steps.
- Body: “We’ve received your payment of {{total_display}} for order {{order_number}}. You’ll get a separate update when it ships.”
- CTA: “View order,” pointing to the platform’s approved customer-facing order link. If no valid link can be produced, omit the button and provide the established support route.

**Contract:** order number and currency total are required; tracking appears in the shipping message, not this one. Use the store's existing service sender if it is already responsible for guest confirmations. One expected send per canonical paid-order event. With a missing total, route the render to a human review queue rather than substituting a value.

## 2. Appointment moved; old reminder must not send

**Inputs:** Booking `DEMO-221`, revision 2, updated from Tuesday 10:00 to Thursday 14:00 Europe/London.

**Draft**
- Subject: Your appointment moved to Thursday at 2:00 p.m.
- Body: “Your appointment has been moved to {{new_local_date_time_with_zone}}. Your previous time is no longer booked.”
- CTA: “Manage appointment.”

**Test matrix:** Revision 2 confirmation emits once; a repeated event has no effect; revision 1 reminder is canceled; the new reminder checks the active revision when it runs; cancellation stops both future reminders. Do not include private reasons for the change.

## 3. Poptin template accepted, recipient did not report delivery

**Inputs:** Existing eligible subscribed test contact, verified From domain, approved existing template UID, one synthetic product event. No real token, address or key is shared.

- Record the business event key before submitting to the approved provider path. On 202, persist Poptin's returned job identifiers and poll the documented job status rather than sending the same request again.
- Report “queued” until a terminal outcome. “Done” is not proof of inbox delivery. Check available authorized delivery evidence, confirmed destination, suppressed or bounced state, and the recipient's inbox context before choosing the next step.
- Compare the recipient eligibility to the event’s obligations. A guest, an unsubscribed account holder, or a password-reset recipient cannot become subscribed just to use the Poptin endpoint. Keep an eligible dedicated service sender for those flows.

**No-code alternative for the same message:** When the chosen event is an available automation trigger, configure the Send an Email action in Poptin, check Transactional in that email's setup, and validate the enrolled contact is eligible. This is separate from the REST test above; neither flow changes marketing subscription state.
