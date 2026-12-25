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
- Check that product notes match the current scope. For a payment walkthrough, compare the synthetic user's request balance before and after the simulated event in an isolated database, and label any untested retry behavior explicitly. Never grant requests or create payments in a production account for a portfolio capture.
