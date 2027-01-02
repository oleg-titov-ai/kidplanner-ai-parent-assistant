# Public Demo Notes

Use this note when preparing a public demo of the repository.

## Demo Goals

- Show the parent-facing value clearly.
- Explain the automation flow using the [architecture](architecture.md) and inactive [n8n placeholder](../n8n/workflow-placeholder.json). The public placeholder is not a connected deployment.
- Use the [Telegram message examples](../bot/telegram-message-examples.md) to illustrate request limits and payment confirmation. Label payment examples as simulated; do not initiate real charges or reuse production family conversations for a demonstration.
- Use demo values only.
- Keep privacy notes visible.

## Before Sharing

- Check that the README is current.
- Check that screenshots are safe.
- Check that examples do not reveal private family data.
- Check that product notes match the current scope. For a payment walkthrough, start with a fresh isolated database and inspect the synthetic user's remaining allowance and successful-payment aggregate using the [SQL examples](../sql/003_queries.md). The initial allowance is 3 even though the seed records a successful payment with 50 extra requests; the payment row is an illustrative fixture, not evidence that crediting occurred. Compare actual allowance changes and payment records separately, and label any untested retry behavior explicitly. Never grant requests or create payments in a production account for a portfolio capture.
