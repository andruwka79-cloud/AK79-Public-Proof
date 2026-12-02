# Findings: duplicate effects in public n8n templates

Short, open write-ups of reliability findings found by reading the public JSON of workflow templates published on n8n.io.

## Scope and limits

- Method: static reading of the template JSON (nodes, parameters, connections, node settings). The templates were not run, and no third-party system was contacted.
- Evidence class: author-read, not executed. These are reading findings, not incident reports; no duplicate was observed in a running system.
- Template names and authors are withheld. The authors of the templates behind these examples were told privately in November 2026.
- Parameters of some nodes are empty in the public JSON; where a conclusion rests on structure alone, the write-up says so.
- Nothing here is a claim about any author's production deployments.

## Write-ups

- [N8N-001: record the event id before the first effect](N8N-001-event-id-before-effects.md): an at-least-once payment event feeds an append, a confirmation email and an organiser notification, with no event key.
- [N8N-002: retry on a create that cannot be recognised](N8N-002-retry-on-unrecognisable-create.md): `retryOnFail` on a POST that creates a record, with nothing that lets a second attempt be recognised.

## Three questions to ask of any automation

1. What uniquely identifies this event or request, and does the workflow keep it?
2. Where is that identifier recorded, and is it recorded before the first outside effect?
3. If this step is retried after the remote side already succeeded, what happens?

Author: Andrii Kalchuk, independent engineer, Limassol, Cyprus. AK79 is an R&D project; see https://wizardak79.com/go . A fixed-price written review of one of your own automations is described at https://wizardak79.com/services/ .
