# Useful SQL Queries

These queries are for local testing and demo inspection in an isolated database initialized with [`002_demo_data.sql`](002_demo_data.sql). The inspection queries can return message text and user or payment identifiers; do not capture their results from a live database for portfolio use.

---

## Check Users and Limits

```sql
SELECT
    telegram_user_id,
    username,
    tariff,
    request_limit,
    requests_used,
    extra_requests,
    is_active,
    created_at
FROM users_tariff_kidplanner
WHERE telegram_user_id = 'DEMO_USER_ID'
ORDER BY created_at DESC;
```

---

## Check Remaining Requests

The arithmetic below reflects the proposed allowance model, not an atomic quota check or a daily reset mechanism. The seeded demo user's initial value is 3 (5 limit + 0 extra − 2 used). A negative result indicates inconsistent or exhausted allowance state to review; it is not an entitlement to a negative number of requests. This query does not filter on `is_active`; positive arithmetic for an inactive profile is not permission to call the AI provider. A missing demo user yields no row, not a zero balance. Handle identity and active status separately in the planned workflow.

```sql
SELECT
    telegram_user_id,
    username,
    tariff,
    request_limit,
    requests_used,
    extra_requests,
    (request_limit + extra_requests - requests_used) AS remaining_requests
FROM users_tariff_kidplanner
WHERE telegram_user_id = 'DEMO_USER_ID';
```

---

## Check Message History

Use the row ID as a deterministic tie-breaker when multiple messages have the same timestamp; it does not establish the order of external delivery events.

```sql
SELECT
    telegram_user_id,
    role,
    message_text,
    tokens_used,
    created_at
FROM message_history_kidplanner
WHERE telegram_user_id = 'DEMO_USER_ID'
ORDER BY created_at DESC, id DESC
LIMIT 50;
```

---

## Check Successful Payments

Use a read-only aggregate for the synthetic user rather than exposing individual payment identifiers. After one seed load into an empty demo database, expect one successful payment row for 199 RUB with 50 recorded extra requests. The seed appends another payment row on every load; compare against the fresh baseline rather than assuming a repeated seed is idempotent. The sum is stored payment metadata, not proof that the user's allowance was credited or that events were processed only once.

```sql
SELECT
    currency,
    COUNT(*) AS payment_rows,
    SUM(amount) AS recorded_amount,
    SUM(extra_requests_added) AS recorded_extra_requests
FROM payments_kidplanner
WHERE telegram_user_id = 'DEMO_USER_ID'
  AND status = 'succeeded'
GROUP BY currency
ORDER BY currency;
```

---

## Check Daily Tips

This lists active catalog entries only; it does not select eligible recipients, match a user's language or age preferences, or establish which tips were sent. Use the row ID as a tie-breaker for repeatable inspection when multiple entries share a creation timestamp.

```sql
SELECT
    id,
    language,
    age_group,
    tip_text,
    is_active,
    created_at
FROM daily_tips_kidplanner
WHERE is_active = TRUE
ORDER BY created_at DESC, id DESC;
```

---

## Reset Demo User Limit

This example resets counters only; it does not delete message history, payment rows, or daily-tip state. It is not a full demo reset or a production entitlement reconciliation.

```sql
UPDATE users_tariff_kidplanner
SET
    requests_used = 0,
    extra_requests = 0,
    updated_at = now()
WHERE telegram_user_id = 'DEMO_USER_ID';
```

---

## Add Extra Demo Requests

This manual demo grant adds 50 requests on every matching execution and is not idempotent. Both counter updates in this guide match the unique demo user ID without checking `is_active`: a missing user causes zero rows to change, while an inactive demo user can still be updated. Check that the intended synthetic profile exists and is active, inspect the affected row count, and compare the allowance before and after the operation. Do not use the grant to process payment webhooks or retry payments.

```sql
UPDATE users_tariff_kidplanner
SET
    extra_requests = extra_requests + 50,
    updated_at = now()
WHERE telegram_user_id = 'DEMO_USER_ID';
```
