# Maintenance checklist

Before portfolio demos, verify payment idempotency, request-limit accuracy, daily-tip delivery, and removal of real family or child data.

Review message-history retention and deletion behavior before connecting a new production database.

Use synthetic profiles when testing exports, screenshots, and support logs so no real family details enter repository history.

Before implementing time-limited plans, define expiry and renewal semantics: the [demo user schema](../sql/001_schema.sql) has a tariff and counters but no billing-period start or end fields. Once those rules are implemented, verify expired plans cannot consume paid-request balances contrary to the documented policy, and test quota resets immediately before, at, and after the billing boundary with synthetic timestamps.

Restore a recent synthetic backup in a disposable environment periodically to confirm migrations and recovery instructions still work.

Run one synthetic account-deletion test and confirm related conversation data is removed or anonymized according to the documented retention policy.

After model or prompt updates, use the same synthetic prompt set with the documented model and prompt revision. Review tone, formatting, actionable suggestions, and responses to out-of-scope requests against explicit expectations; compare behavior rather than requiring identical generated wording. Keep the prompts and review notes free of real family details, and mark this check pending until the assistant workflow is connected.

Inspect one test export to confirm child names, birthdays, and message text are omitted or replaced with synthetic values.

Review committed test fixtures periodically to confirm every profile and conversation remains fully synthetic.

Verify a failed payment callback cannot increment balances or extend a synthetic test subscription.

Confirm support logs use synthetic user identifiers and never include full prompt or conversation content by default.

Confirm daily advice generation skips disabled accounts without consuming their request balance.