# 🤖 Telegram Message Examples

Safe demo copy for KidPlanner Telegram bot.

No real parent messages, real child names, user IDs, chat IDs, or private data.

These are illustrative messages for the intended connected workflow. The [demo seed](../sql/002_demo_data.sql) initializes a free limit of 5, 2 used requests and 0 extra requests (3 remaining under the proposed allowance calculation). The schema contains counters but does not implement a daily reset, so the wording about tomorrow is a planned policy, not current behavior. The same seed also inserts a synthetic succeeded payment row for 50 extra requests while the user balance remains initialized with 0 extra requests; these are independent fixtures, not a reconciled purchase. Show payment success only after a validated demo event has durably granted the extra requests exactly once and the resulting allowance is reconciled; the sample message is not proof of payment processing.

---

## /start Message

```text
Hi! I am KidPlanner — your AI assistant for everyday parenting questions.

You can ask me about routines, sleep, behavior, development, activities, and family planning.

Free plan: 5 demo requests per day.
```

---

## Parent Question Example

```text
My child does not want to go to bed on time. What can I do?
```

---

## AI Answer Example

```text
Try creating a predictable evening routine: quiet play, bath, short story, lights out at the same time every day.

Avoid screens before bedtime and keep the tone calm. The goal is not to force sleep immediately, but to make bedtime predictable and safe.
```

---

## Request Limit Message

```text
You have reached your free request limit for today.

You can wait until tomorrow or buy extra requests to continue using KidPlanner now.
```

---

## Payment Offer Message

```text
Extra requests package:

50 additional AI requests
Price: DEMO_PRICE

Tap the payment button to continue.
```

---

## Payment Success Message

```text
Payment successful ✅

50 extra requests have been added to your account.
You can continue asking KidPlanner questions.
```

---

## Daily Tip Example

```text
Daily parenting tip 🌱

Spend 10 minutes today giving your child focused attention without phone or distractions.
Small moments of full attention often work better than long lectures.
```

---

## Russian Demo Examples

### Start

```text
Привет! Я KidPlanner — AI-помощник для родителей.

Ты можешь задавать вопросы про режим, сон, поведение, развитие, занятия и семейное планирование.

Бесплатный демо-лимит: 5 запросов в день.
```

### Limit

```text
Бесплатный лимит запросов на сегодня закончился.

Можно подождать до завтра или купить дополнительные запросы.
```

### Payment Success

```text
Оплата прошла успешно ✅

На твой аккаунт добавлено 50 дополнительных запросов.
Можно продолжать пользоваться KidPlanner.
```

Before publishing screenshots, review all example text for accidental real names or identifiers.
