# Build Failure Prosecutor

When a GitHub Actions run fails, read its log, strip secrets out of it, and post a short
"indictment" to Slack: the most likely root cause, a suggested fix, and an original meme card.
The comedy is the wrapper. The root cause and the fix are the product, and when the log doesn't
support a cause, it says the evidence is insufficient instead of guessing.

**Status: in progress, not usable yet.** Phase 1 (webhook intake) is done; Phase 2 (the
analysis pipeline) has started. The spec (`SPEC.md`), threat model (`THREAT_MODEL.md`) and
decision log (`DECISIONS.md`) are in Chinese.

## What works today

- A Fastify server that receives `workflow_run` webhooks from a GitHub App
- HMAC-SHA256 signature check with a timing-safe compare, and replay protection
- Deduplication by delivery ID, events stored in SQLite before the server answers
- An in-process queue with retry backoff
- 12 recorded CI-failure fixtures and a test suite (`npm test`)

## Planned

- Fetch the failed job's log and cut it down to the error section
- A sanitizer for 20 kinds of secrets and personal data, run before anything leaves the server
- A structured indictment from a language model, checked against a schema, with a template
  fallback when the model fails
- Slack message with a "was this useful" button, and a weekly summary
- 10 hand-drawn meme scenes, chosen deterministically, rendered as a 1200x630 card

## Design choices worth reading

- Raw logs never reach the language model: the model client only accepts a type that the
  sanitizer alone can construct, so a missed sanitize step fails at compile time.
- Feedback comes from a Slack button, not reactions or thread replies, because reading those
  would need scopes that see every message in the channel.

## Run it

```bash
npm install
npm run dev    # webhook server with reload
npm test
```

Requires Node 22 or later.
