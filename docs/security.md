# 🔐 Security Notes

KidPlanner is designed as a public demo / portfolio project.

It must never contain production secrets, real parent messages, real child names, payment data, private infrastructure details, or private webhook URLs.

---

## 🚫 Never Commit

Do not commit:

- Telegram bot token
- OpenAI API key
- payment provider secret keys
- real Telegram `chat_id` values
- real Telegram `user_id` values
- real parent messages
- real child names
- real payment IDs
- real payment receipts
- PostgreSQL passwords
- PostgreSQL connection strings with passwords
- n8n credentials
- private webhook URLs
- `.env` files with real values
- database backups

---

## ✅ Safe Public Placeholders

Use placeholders like:

```text
DEMO_TELEGRAM_BOT_TOKEN
DEMO_OPENAI_API_KEY
DEMO_SHOP_ID
DEMO_SECRET_KEY
DEMO_USER_ID
DEMO_CHAT_ID
Demo Parent
Demo Child
https://n8n.example.com/webhook/kidplanner
CHANGE_ME_LOCALLY
```

---

## 🧪 Before Making Repository Public

Search for:

```text
token
api_key
password
secret
credential
chat_id
user_id
payment_id
webhook
child
parent
.env
postgres
telegram
openai
```

Also manually inspect screenshots before uploading them.

Review screenshots at full resolution and crop or redact notification previews, account names, IDs, and browser autofill suggestions.

Confirm payment examples use synthetic transaction IDs, amounts, and customer references rather than copied provider payloads.

Confirm screenshot filenames and embedded metadata do not contain child names, account names, or local usernames before publication.

Confirm demo database fixtures use synthetic family names, message text, and payment references only.

Confirm public prompt examples contain synthetic family context only and cannot be traced to real conversations.

Review any exported demo reports separately from source files because generated output may reintroduce identifiers not present in fixtures.

Confirm example AI prompts and responses avoid embedding real timestamps, locations, or family-specific context copied from production conversations. If a future assistant adds stored conversation context to an AI request, review the entire assembled prompt and provider request logs, not just the latest user message; use synthetic history for portfolio examples.

Confirm exported demo conversation bundles contain only synthetic IDs and no provider-specific payment references before publication.

Confirm any portfolio export can be regenerated from documented synthetic fixtures without copying production records.

The [demo schema](../sql/001_schema.sql) includes `message_history_kidplanner.message_text` and `payments_kidplanner.raw_payload`; either may contain sensitive content in a future connected deployment. Review nested payment JSON and free-text conversation fields separately from identifier columns. For portfolio screenshots or exports, generate fresh synthetic rows instead of copying and redacting production records.

Keep temporary demo exports only as long as needed for review, then remove the reviewed temporary copies. Verify generated conversation and payment artifacts separately from source fixtures, and do not attach raw scan results or example conversations copied from production to public issues.

---

## 🧯 If a Secret Was Committed

If a real token, API key, payment secret, or password was committed by mistake:

1. Revoke or rotate it immediately.
2. Replace it locally / in service dashboard.
3. Remove it from repository files.
4. Treat the old secret as compromised.

Do not rely only on deleting the file from GitHub history.
