# N8N-001: record the event id before the first effect

Evidence class: author-read, not executed (static reading of public template JSON). Template name and author withheld.

## What the template does

A public n8n template confirms paid event registrations. Its payment branch is triggered by the Stripe event `checkout.session.completed` and then runs, in this order:

1. format the participant (name and email taken from the event);
2. append a row to a spreadsheet;
3. send a confirmation email to the participant;
4. notify the organiser.

## Finding

Nothing in this branch stores or checks the Stripe event id or the checkout session id. Stripe documents that a webhook endpoint can receive the same event more than once and recommends making event processing idempotent. If the same `checkout.session.completed` is delivered twice, this branch appends the participant a second time, sends the participant a second confirmation and notifies the organiser a second time.

The cost is small per incident (a duplicate row and two extra emails), but the spreadsheet is the participant list: a duplicate row can be counted as a second seat.

## Fix pattern

- Take the event id (or the session id) as the key of the operation.
- Before any effect, record the key in a place that enforces uniqueness (a table with a unique constraint, or an upsert on that key). If the key already exists, stop.
- Run the effects only for the first insertion. Send the email after the row is committed, and mark the row as notified so a rerun does not send again.

## What this does not say

It does not say the template is wrong for its stated purpose, that duplicates have occurred in anyone's deployment, or that the trigger node does not already protect against redelivery in some version of n8n. The reading is of the node graph as published.
