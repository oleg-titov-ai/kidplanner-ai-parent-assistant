# 🧩 Architecture

KidPlanner's reference architecture has three main automation flows. See the [n8n workflow notes](../n8n/workflow-notes.md) for recommended node order and the public workflow placeholder. These diagrams describe the intended integration, not a verified production deployment:

1. Telegram AI assistant flow
2. Payment / limit extension flow
3. Daily parenting tips flow

---

## 🤖 Telegram AI Assistant Flow

```text
Parent sends message in Telegram
        ↓
Telegram Bot
        ↓
n8n Telegram Trigger
        ↓
Normalize message
        ↓
Check user profile and request limits in PostgreSQL
        ↓
If limit is available: send request to OpenAI
        ↓
Save question and answer in PostgreSQL
        ↓
Increment request counter
        ↓
Reply to parent in Telegram
```

When no requests remain, route to the limit message and payment offer instead of calling OpenAI. Before deployment, verify concurrent requests cannot exceed the available quota; checking the counter before a separate increment is not by itself a concurrency guarantee. The demo schema also defines integer quota counters without non-negative check constraints. Define and test the allowed counter ranges and atomic quota updates with synthetic users before connecting the assistant; a stored integer alone does not establish a valid remaining allowance.
---

## 💳 Payment Flow

```text
Parent requests extra messages
        ↓
Bot sends payment link or payment button
        ↓
Payment provider processes payment
        ↓
Payment webhook calls n8n
        ↓
n8n validates payment event
        ↓
PostgreSQL updates user request balance
        ↓
Bot notifies parent in Telegram
```

The [demo schema](../sql/001_schema.sql) stores payment status as text (default `pending`) and allows a missing `provider_payment_id`; there is no unique constraint on provider/payment identity. A payment row alone does not establish that the webhook was authenticated or that extra requests were credited exactly once. Define the event identity and allowed status transitions, then verify duplicate and out-of-order synthetic events in an isolated database before enabling this flow.

---

## 🌅 Daily Tips Flow

```text
n8n Schedule Trigger
        ↓
Select active users from PostgreSQL
        ↓
Generate or select parenting tip
        ↓
Send daily tip to Telegram user
        ↓
Update last_sent_at in PostgreSQL
```

---

## 🗄️ PostgreSQL Role

In the [demo schema](../sql/001_schema.sql), the user profile contains `last_sent_at`, while the tips table contains content, language, age group and an active flag. The user profile has no language or age-group preference fields; the schema does not yet support matching tips to those preferences. Define explicit defaults and verify selection with fictional profiles before describing delivery as personalized. There is no separate per-user, per-date delivery ledger. A timestamp alone cannot establish duplicate protection or track failed sends; verify the planned delivery-state design with synthetic users before enabling the scheduler.

PostgreSQL stores:

- user profiles;
- tariff / request limit data;
- message history;
- payment records;
- daily tip delivery state.

The message-history and payment tables reference users by a text `telegram_user_id`, but the checked-in schema has no foreign keys from these tables to the user profile. Deleting a profile does not automatically remove dependent rows. Define a retention and deletion policy for conversation history separately from payment reconciliation; test the policy with an isolated synthetic user and verify unrelated records remain unchanged before describing account deletion as supported.

---

## 🔐 Security Model

Production secrets must be stored only in local environment variables or n8n credentials.

Never publish:

- Telegram bot tokens;
- OpenAI API keys;
- payment provider secret keys;
- real chat IDs;
- real user messages;
- real child names;
- private webhook URLs.
