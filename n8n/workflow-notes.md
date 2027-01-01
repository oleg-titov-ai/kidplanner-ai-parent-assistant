# ⚙️ n8n Workflow Notes

This document describes the recommended n8n workflow structure for KidPlanner.

Do not publish production n8n exports with credentials, webhook IDs, real URLs, or internal instance metadata.

---

## 🤖 Telegram AI Assistant Branch

Recommended node order:

```text
Telegram Trigger
Normalize Telegram Message
PostgreSQL: Upsert User
PostgreSQL: Check Request Limit
IF: Has Available Requests
OpenAI: Generate Answer
PostgreSQL: Save User Message
PostgreSQL: Save Assistant Answer
PostgreSQL: Increment Request Counter
Telegram: Send AI Answer
IF: Limit Reached
Telegram: Send Limit Message
Telegram: Send Payment Offer
```

The inactive [workflow placeholder](workflow-placeholder.json) returns a fixed demo identity and a constant balance of 3 in its quota query; the history node contains only an SQL comment and the Telegram answer node has fixed text. Connecting the nodes alone would not demonstrate quota enforcement, persisted conversation history, or forwarding the generated AI response. Replace those fixtures locally and verify each handoff with synthetic input before enabling the branch.

---

## 💳 Payment Webhook Branch

Recommended node order:

```text
Webhook: Payment Provider Event
Verify Provider Signature
Normalize Payment Event
IF: Payment Succeeded and Expected Package Matches
PostgreSQL: Save Payment and Add Extra Requests (one transaction)
Telegram: Notify User About Successful Payment
Respond to Webhook
```

This is the recommended design, not a confirmation of implementation. The disconnected placeholder normalizes every payment to a fixed successful demo event with 50 extra requests; its crediting SQL is a comment, and the webhook expects a response node that is not present. It therefore demonstrates neither signature verification nor webhook acknowledgement or crediting. The [demo schema](../sql/001_schema.sql) currently has a nullable `provider_payment_id` without a uniqueness constraint, so a transaction alone does not establish duplicate-payment protection. Durable provider/event identity and atomic crediting remain implementation requirements. In an isolated demo, replay one valid synthetic payment event and verify the request balance increases only once; invalid signatures must not change either payment or balance state. See the [setup checklist](../docs/setup-checklist.md) for payment acceptance criteria.

---

## 🌅 Daily Tips Branch

Recommended node order:

```text
Schedule Trigger
PostgreSQL: Select Active Users
PostgreSQL: Select Daily Tip
Telegram: Send Daily Tip
PostgreSQL: Update last_sent_at
```

The disconnected placeholder has a 24-hour interval trigger and a Telegram node with a single fixed demo chat and message. It does not select eligible users or tips, persist delivery state, or establish a local-time delivery schedule. Before connecting it, define the timezone and delivery-day key; test two synthetic recipients, including one ineligible recipient, and a repeated trigger for the same delivery day.

---

## 🧠 Example Telegram Message Normalization

```javascript
const msg = $json.message || {};
const from = msg.from || {};
const chat = msg.chat || {};

return {
  json: {
    telegram_user_id: String(from.id || 'DEMO_USER_ID'),
    telegram_chat_id: String(chat.id || 'DEMO_CHAT_ID'),
    username: from.username || null,
    first_name: from.first_name || null,
    last_name: from.last_name || null,
    message_text: msg.text || '',
    message_date: msg.date || null
  }
};
```

---

Before a connected workflow upserts a user, validate that the Telegram update has a usable user ID and chat ID. The fallback strings in this normalization example are synthetic placeholders only; persisting them for missing identities would merge unrelated requests under the same demo user (the schema makes `telegram_user_id` unique). Test an incomplete synthetic update and require no user upsert, quota change, history write, or AI provider call. The disconnected scaffold does not enforce this validation.

The example also omits the original Telegram update identity, and the demo message-history schema has no unique external message key. Define replay protection before connecting the flow: replay the same synthetic update and verify that it does not consume quota twice or create duplicate conversation history.

---

## 🔐 Public Demo Rules

Before publishing any n8n export:

- remove credentials;
- remove webhook IDs;
- remove production URLs;
- remove real Telegram IDs;
- remove real OpenAI credentials;
- remove payment provider credentials;
- remove server IPs;
- remove internal execution data.

Use `n8n/workflow-placeholder.json` as a safe public placeholder.
