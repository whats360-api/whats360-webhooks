# whats360.live Webhooks (WhatsApp Webhook Guide)

How to get WhatsApp events out of [whats360.live](https://whats360.live) and into your systems, and how to turn events from other systems (Shopify, WooCommerce, n8n, custom apps) into WhatsApp messages.

## Start here

| File | What it covers |
|---|---|
| [Dashboard checklist](dashboard-webhook-checklist.md) | Set up outgoing webhooks and per-device HookURL links, and check what the dashboard confirms |
| [webhooks-guide.md](webhooks-guide.md) | The main guide: outgoing vs incoming webhooks, the four events, outgoing payload fields, Shopify, WooCommerce, n8n, the dashboard templates, testing, and a Node.js receiver |
| [hookurl.md](hookurl.md) | HookURL: one receive link per device, the optional `X-Hook-Secret` header, and the parts the dashboard does not document |
| [node-webhook-receiver.js](node-webhook-receiver.js) | Dependency-free Node.js receiver for an outgoing webhook. Run it behind HTTPS and point your webhook URL at it |
| [llms.txt](llms.txt) | Compact machine-readable index of the developer docs |

## Status

Derived from the webhook guide inside the whats360.live dashboard. No webhook was registered and no request was sent to write these docs. Payload examples use placeholder IDs.

Your receive URL and secret are private to your account. Do not publish them.

## Related

- API reference: [whats360-api-docs](https://github.com/whats360-api/whats360-api-docs)
- Integration examples, WooCommerce, OTP, payment notifications, CRM forwarding, Google Sheets: [whats360-integration-examples](https://github.com/whats360-api/whats360-integration-examples)
- Code examples in PHP, Node.js, Python, Laravel and Flask: [whats360-developer-examples](https://github.com/whats360-api/whats360-developer-examples)

WhatsApp: https://wa.me/whats360.live · Direct chat support: https://wa.me/201030741766 · info@whats360.live · https://whats360.live?utm_source=github&utm_medium=repo_readme&utm_campaign=growth30&utm_content=webhooks-footer

## Contact / التواصل

- Whats360 business WhatsApp: **+201030741766**
- WhatsApp link: **https://wa.me/201030741766**
