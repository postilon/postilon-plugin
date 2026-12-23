---
name: postilon
description: Send and receive email with Postilon (postilon.com), through its REST API, SMTP relay or official Node.js, Python, Go and PHP SDKs. Use when adding transactional email to an app (sign-in codes, password resets, receipts, notifications), using @postilon/node or a ps_test_ or ps_live_ API key, verifying a sender domain, sending with templates, batches or a schedule, handling Postilon webhooks (delivered, bounced, complained, received), moving from Resend, or debugging a Postilon error or an email that did not arrive.
license: MIT
---

# Postilon

Postilon sends email from the user's own domain and reports what happens to it. The API is at `https://api.postilon.com`; every request carries `Authorization: Bearer <API key>`.

## Rules

1. **Keep the API key on the server**, in the environment variable `POSTILON_API_KEY`. Never put it in browser or mobile code, in a repository or in the chat. If there is none, ask the user to create one in the dashboard (https://app.postilon.com, **API Keys**) and set the variable themselves.
2. **Build with a test key** (`ps_test_…`). Emails are accepted, rendered and reported like real ones, but nothing is sent and no credits are used, and any `from` address works. A live key (`ps_live_…`) sends real email: do not send with one unless the user asked for it.
3. **Give every send an idempotency key** made from what the email is for, such as `receipt-order-123`, so a retry never sends twice. Use one key per email: the same key with another body answers `409 idempotency_key_reused`.
4. **Send `html` and `text`**, and escape values that come from people before putting them in HTML. Template variables in `{{ name }}` are escaped in the HTML, those in `{{{ name }}}` are not; workspaces from before December 23, 2026 escape neither until they turn it on in Settings.
5. **Send only to people who expect the email.** Never retry a hard bounce, and never send marketing email with `/v1/emails`: broadcasts and automations are for that.

## Send an email

Use the SDK of the project's language. In any other language, call the API directly.

| Language | Install |
| --- | --- |
| Node.js 18+ | `npm install @postilon/node` |
| Python 3.9+ | `pip install postilon` |
| Go | `go get github.com/postilon/postilon-go` |
| PHP | `composer require postilon/postilon-php` |

```js
import { Postilon } from "@postilon/node";

const postilon = new Postilon(process.env.POSTILON_API_KEY);

const email = await postilon.emails.send(
  {
    from: "Acme <hello@acme.com>",
    to: "jane@example.com",
    subject: "Your receipt for order 123",
    html: "<p>Thanks for your order.</p>",
    text: "Thanks for your order.",
  },
  { idempotencyKey: "receipt-order-123" },
);
// { id: "msg_…", status: "queued", … }
```

```python
import os
from postilon import Postilon

postilon = Postilon(os.environ["POSTILON_API_KEY"])

email = postilon.emails.send(
    {
        "from": "Acme <hello@acme.com>",
        "to": "jane@example.com",
        "subject": "Your receipt for order 123",
        "html": "<p>Thanks for your order.</p>",
        "text": "Thanks for your order.",
    },
    idempotency_key="receipt-order-123",
)
```

```bash
curl https://api.postilon.com/v1/emails \
  -H "Authorization: Bearer $POSTILON_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: receipt-order-123" \
  -d '{"from": "Acme <hello@acme.com>", "to": "jane@example.com", "subject": "Your receipt for order 123", "html": "<p>Thanks for your order.</p>", "text": "Thanks for your order."}'
```

`202 Accepted` means queued, not delivered. Follow the email with webhooks, or read its status with `GET /v1/emails/{id}`.

Field names are the same in every SDK but Go's: `cc`, `bcc`, `reply_to`, `headers`, `tags`, `attachments`, `template_id` with `variables`, `scheduled_at` (at most 30 days ahead), `stream`. An email has at most 50 recipients, and everyone in `to` sees the others. To send each person their own email, use a batch (`emails.sendBatch`, `POST /v1/emails/batch`, up to 1,000) and not a long `to` list.

## Webhooks

Postilon sends a signed `POST` for each event, such as `email.delivered`, `email.bounced`, `email.complained` and `email.received`. Verify the signature over the **raw** body, before any JSON parsing. For example, as a Next.js route:

```js
import { verifyWebhookSignature } from "@postilon/node";

export async function POST(request) {
  const body = await request.text();
  if (!verifyWebhookSignature(body, request.headers.get("x-postilon-signature"), process.env.POSTILON_WEBHOOK_SECRET)) {
    return new Response("Invalid signature", { status: 401 });
  }
  const event = JSON.parse(body); // { id: "evt_…", type: "email.bounced", data: { email_id, recipient, … } }
  // Events can arrive twice and out of order: skip an event.id already handled.
  return new Response(null, { status: 204 });
}
```

Python has `verify_webhook_signature(raw_body, header, secret)`. Answer with a `2xx` within 8 seconds and do slow work afterwards. In Express, use `express.raw({ type: "application/json" })` on this route.

## Go live

1. Add the sender domain in the dashboard or with `POST /v1/domains`, and have the user publish the DNS records it returns: DKIM, the return-path CNAME (**DNS only** in Cloudflare) and DMARC. The domain itself needs no SPF record.
2. Verify it with `POST /v1/domains/{id}/verify`. DNS can take a while; try again after a few minutes.
3. Switch `POSTILON_API_KEY` to a live key. Each recipient uses 1 credit.
4. Test bounces with `bounce@simulator.amazonses.com` and spam reports with `complaint@simulator.amazonses.com`, never with made-up addresses, which harm the domain's reputation.

## When something fails

Errors have the body `{"error": {"code", "message"}}`; the message says what to fix. SDKs raise a `PostilonError` with the same `code`.

| Code | What to do |
| --- | --- |
| `401 unauthorized` | The key is wrong, revoked or expired, or the variable is not set where the code runs. |
| `403 domain_not_verified` | Verify the domain of `from`, or use a test key. |
| `402 insufficient_credits` | The user buys credits in the dashboard. |
| `422 template_not_published` | Publish the template; emails use its published version. |
| `422 missing_template_variable` | Send the variable the message names, or give it a fallback value. |
| `429 rate_limit_exceeded` | Wait until `X-RateLimit-Reset`; use batches. |
| `503`, or no answer | Send the same request again with the same idempotency key. |

Do not retry any other `4xx`: the same request fails again.

If an email was accepted but did not arrive, read it with `GET /v1/emails/{id}`. A test key never delivers. `bounced` with `metadata.reason` `suppressed` means the address bounced or complained before.

## More

Read the page you need as Markdown before using something not shown here; do not guess fields or endpoints.

- Every page: https://postilon.com/llms.txt
- Sending, templates, attachments, scheduling, batches: https://postilon.com/docs/sending.md
- Domains and DNS: https://postilon.com/docs/domains.md
- Webhook events and payloads: https://postilon.com/docs/webhooks.md
- Receiving email: https://postilon.com/docs/inbound.md
- Inboxes with threads and drafts: https://postilon.com/docs/inboxes.md; for an agent that reads and answers email, the skill at https://postilon.com/.well-known/agent-skills/postilon-agent-inbox/SKILL.md
- SMTP relay: https://postilon.com/docs/smtp.md
- Every error and limit: https://postilon.com/docs/errors.md
- Marketing email: https://postilon.com/docs/broadcasts.md, https://postilon.com/docs/automations.md
- Moving from Resend: https://postilon.com/docs/migrate-from-resend.md
- Moving from SendGrid: https://postilon.com/docs/migrate-from-sendgrid.md
- Moving from Postmark: https://postilon.com/docs/migrate-from-postmark.md
- Moving from Mailgun: https://postilon.com/docs/migrate-from-mailgun.md
- OpenAPI 3.1: https://postilon.com/openapi.json
- To act in the user's workspace yourself, use the MCP server: https://postilon.com/docs/mcp.md
