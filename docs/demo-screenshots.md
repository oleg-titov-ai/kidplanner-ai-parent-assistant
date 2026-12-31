# 🖼️ Demo Screenshots

This guide covers existing portfolio images and proposed additional captures. The [README](../README.md) currently links six images; file presence alone does not confirm their privacy or presentation review.

Recommended screenshots:

1. Telegram bot start screen
2. Parent question example
3. AI assistant answer
4. Request limit message
5. Payment offer
6. Payment success message
7. n8n workflow overview
8. PostgreSQL users / tariffs table
9. PostgreSQL message history table
10. Daily parenting tip
11. Vector store records (illustrative; the checked-in [PostgreSQL schema](../sql/001_schema.sql) does not define a vector-store table)

---

## 📁 Recommended Folder

Put screenshots here:

```text
docs/screenshots/
```

Current tracked files:

```text
docs/screenshots/02-ai-parent-question.png
docs/screenshots/07-n8n-workflow.png
docs/screenshots/08-postgresql-users.png
docs/screenshots/09-postgresql-history.png
docs/screenshots/10-daily-tip.png
docs/screenshots/11-vector-store-records.png
```

Suggested future captures (not present in this revision):

```text
docs/screenshots/01-telegram-start.png
docs/screenshots/03-ai-answer.png
docs/screenshots/04-request-limit.png
docs/screenshots/05-payment-offer.png
docs/screenshots/06-payment-success.png
```

---

## 🔐 Screenshot Safety Rules

Capture screenshots from an isolated demo environment with synthetic records from the outset. If a capture contains live values, recreate it with safe fixtures before publishing. Inspect the entire image, including window titles, background tabs, notifications and table rows, for:

- real parent names;
- real child names;
- real Telegram usernames;
- real `user_id` values;
- real `chat_id` values;
- real payment IDs;
- payment receipts;
- webhook URLs;
- n8n domain;
- OpenAI credentials;
- PostgreSQL connection details;
- server IP addresses;
- internal execution data.

Use demo data only.
