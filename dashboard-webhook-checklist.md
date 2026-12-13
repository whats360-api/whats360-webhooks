# Dashboard checklist: outgoing webhooks and HookURL

| Direction | Where to set it up | What it does |
|---|---|---|
| Whats360 to your system | Webhooks | Sends selected dashboard events to an endpoint you operate |
| Your system to Whats360 | HookURL | Accepts external events at a receive link tied to one device |

## Outgoing events

Open Webhooks and choose New. Enter the receiver URL, select the device and the events you need, and review the dashboard's security options before saving. The visible event filters were incoming message, outgoing message, send failure, and subscription expiry. Preset templates and an n8n guide are available on the page. See [the webhook guide](webhooks-guide.md) for the existing event and payload reference.

Use a receiver that belongs to your team, accepts HTTPS, and does not leak event bodies into shared logs. A dashboard setup check is not a delivery or retry test. In the reviewed UI, deleting a webhook removed the selected entry without a separate confirmation. Verify the name and the device before deleting anything.

## Incoming events

Open HookURL and choose New Link. Name the link for its intended integration and select the device. Use the optional secret where your sender can set the `X-Hook-Secret` header, and keep both the receiving URL and the secret out of repositories and logs. Verify the link's device before putting it in a store or workflow. The dashboard displays the request count and last use; a count alone does not prove a downstream rule ran.

For setup, limits of the documented behavior, and open questions, see [the HookURL guide](hookurl.md). Do not assume that outgoing webhooks, HookURL, and form webhooks share a payload or signature scheme. This checklist describes dashboard controls, not an end-to-end test or a new payload specification.
