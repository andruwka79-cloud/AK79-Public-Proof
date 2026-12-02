# N8N-002: retry on a create that cannot be recognised

Evidence class: author-read, not executed (static reading of public template JSON). Template names and authors withheld. Two templates are described together because they share one structure.

## What the templates do

Template A receives a webhook from a call-recording tool, asks a language model to analyse the call, updates a CRM deal and then creates a note on the deal and the contact. The webhook is answered ("report saved") at the end of the chain. The request payload carries a call id, and the first node copies it, but no later node reads it.

Template B receives a website form, looks up an existing CRM lead by email once, then updates it or creates a new one, and emails a sales inbox for high-quality leads.

## Finding

In both, the node that creates the record (the note in A, the lead in B) has n8n's retry-on-fail setting turned on (two to three attempts), and nothing lets a second attempt be recognised as a repeat:

- If the remote system creates the record but the response is lost or times out, the retry creates a second record. In B the lookup is not repeated inside the retry path.
- In A the webhook is answered only after the language-model call and the CRM writes, so if the sender times out and delivers the call again, the whole chain runs a second time: a second analysis and a second note on the deal and on the contact.
- In B, two submissions with the same email arriving close together can both pass the single lookup before either has created the lead. The retried email to the sales inbox can also be sent twice.

Updates (a PATCH of the same fields) are safe to retry. The risk is specific to creates and sends.

## Fix pattern

- Generate or reuse an idempotency key: the call id in A, a submission id or the normalised email in B.
- Put the key into the created object (in the note body, or an external-id field) and search for it before creating, or use the system's upsert on that field.
- Keep retries on idempotent operations only, or move the lookup inside the retry path.
- Where the sender retries on timeout, answer first and do the work after, from a queue keyed by the same id.

## What this does not say

Parameters of several nodes are empty in the public JSON, so the conclusions rest on the node graph and node settings, not on the contents of requests. No duplicate was observed. Template B is otherwise carefully built (lookup, update-or-create, explicit error responses), and the point here is only the retry placement.
