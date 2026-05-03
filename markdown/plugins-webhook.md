[Plugins](https://docs.keeperhub.com/plugins)

Send HTTP requests to any external URL. No credentials required — authentication is handled per-request via headers.

Send an HTTP request to an external service.
Inputs: URL, Payload (JSON, supports {{NodeName.field}} variables)

`{{NodeName.field}}`

Outputs: success, error

`success`

`error`

When to use: Trigger external systems (CI/CD, Slack incoming webhooks, PagerDuty), push data to analytics platforms, integrate with custom APIs, chain with other automation tools.
Example workflow:

`Schedule (every 15 min) -> Read Contract: getPrice() -> Condition: price changed > 5% -> Webhook: POST to analytics API with price data -> Discord: "Price alert: {{ReadContract.result}}"`

`Schedule (every 15 min) -> Read Contract: getPrice() -> Condition: price changed > 5% -> Webhook: POST to analytics API with price data -> Discord: "Price alert: {{ReadContract.result}}"`

[SendGrid](https://docs.keeperhub.com/plugins/sendgrid)
[Keeper Runs](https://docs.keeperhub.com/keeper-runs)