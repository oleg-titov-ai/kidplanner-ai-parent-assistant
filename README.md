# 🤖 KidPlanner AI Parent Assistant

AI-powered Telegram assistant for parents with PostgreSQL memory, n8n automation, request limits, daily tips, and payment flow.

> Repository status: the demo SQL schema, sample data, message examples and an inactive, disconnected [n8n scaffold](n8n/workflow-placeholder.json) are provided. The assistant, quota, payment and scheduled-tip flows below are intended capabilities, not a verified running service. See the [setup checklist](docs/setup-checklist.md) for the remaining integration checks.

## 🇬🇧 Short Description

**KidPlanner** is an AI Telegram assistant for parents.

The bot helps parents get quick advice, daily parenting tips, and child-related planning support directly in Telegram. The system stores user context in PostgreSQL, tracks request limits, and can be connected to a payment flow for paid extra requests.

The project is designed as a portfolio-ready automation template built with **Telegram Bot API, n8n, PostgreSQL, OpenAI API, and payment webhooks**.

---

## 🇷🇺 Краткое описание

**KidPlanner** — это AI-помощник для родителей в Telegram.

Целевой сценарий: бот отвечает на вопросы родителей, даёт ежедневные советы, хранит историю обращений в PostgreSQL и учитывает лимиты запросов. Оплата дополнительных запросов предусмотрена архитектурой. Текущий репозиторий содержит демо-схему и неактивную заготовку workflow; для запуска необходимо подключить и проверить компоненты.

Проект подготовлен как портфолио-шаблон автоматизации на базе **Telegram Bot API, n8n, PostgreSQL, OpenAI API и payment webhooks**.

---

## 🖼️ Demo Screenshots

### Telegram AI assistant

![Telegram AI assistant](docs/screenshots/02-ai-parent-question.png)

### Daily parenting tip

![Daily parenting tip](docs/screenshots/10-daily-tip.png)

### n8n workflow overview

![n8n workflow overview](docs/screenshots/07-n8n-workflow.png)

### PostgreSQL users and tariffs

![PostgreSQL users and tariffs](docs/screenshots/08-postgresql-users.png)

### PostgreSQL message history

![PostgreSQL message history](docs/screenshots/09-postgresql-history.png)

### Vector store records

![Vector store records](docs/screenshots/11-vector-store-records.png)

More details: [`docs/demo-screenshots.md`](docs/demo-screenshots.md)

---

## ✨ Features

- Telegram bot interface
- AI answers for parenting questions
- PostgreSQL user memory and message history
- Request limits per user / tariff
- Daily parenting tips
- Payment flow for extra requests
- n8n automation workflow
- Safe demo configuration without real secrets

---

## 🧩 Architecture

```text
Parent in Telegram
        ↓
Telegram Bot
        ↓
n8n Telegram Trigger
        ↓
PostgreSQL user / limit check
        ↓
OpenAI API request
        ↓
Save dialog history
        ↓
Reply to parent
```

```text
Payment Provider Webhook
        ↓
n8n Webhook
        ↓
Validate payment event
        ↓
Update user limits in PostgreSQL
        ↓
Notify user in Telegram
```

More details: [`docs/architecture.md`](docs/architecture.md)

---

## 🛠️ Tech Stack

- Telegram Bot API
- n8n
- PostgreSQL
- OpenAI API
- Payment webhook integration
- Docker-ready environment variables

---

## 📁 Repository Structure

```text
kidplanner-ai-parent-assistant/
├── README.md
├── LICENSE
├── .gitignore
├── .env.example
├── docs/
│   ├── architecture.md
│   ├── setup-checklist.md
│   ├── security.md
│   ├── demo-screenshots.md
│   └── screenshots/
│       ├── 02-ai-parent-question.png
│       ├── 07-n8n-workflow.png
│       ├── 08-postgresql-users.png
│       ├── 09-postgresql-history.png
│       ├── 10-daily-tip.png
│       └── 11-vector-store-records.png
├── sql/
│   ├── 001_schema.sql
│   ├── 002_demo_data.sql
│   └── 003_queries.md
├── n8n/
│   ├── workflow-notes.md
│   └── workflow-placeholder.json
└── bot/
    └── telegram-message-examples.md
```

---

## ⚙️ Setup Outline

1. Create a Telegram bot.
2. Create PostgreSQL database.
3. Run [`sql/001_schema.sql`](sql/001_schema.sql). In an isolated demo database only, load [`sql/002_demo_data.sql`](sql/002_demo_data.sql) and check the demo user and tariff data.
4. Configure n8n credentials locally.
5. Connect Telegram Trigger to n8n.
6. Connect OpenAI API credentials.
7. Configure request limit logic.
8. Configure payment webhook.
9. Test free request flow.
10. Test paid extra request flow.
11. Test daily tips workflow.

---

## 🔐 Security Notes

Never commit:

- Telegram bot token
- OpenAI API key
- payment provider secret keys
- real user IDs
- real chat IDs
- real parent messages
- real child names
- real payment data
- PostgreSQL credentials
- n8n credentials
- webhook URLs with production identifiers

Use `.env.example` with placeholders only.

See: [`docs/security.md`](docs/security.md)

---

## 📌 Project Tagline

**English:**  
AI Telegram assistant for parents with PostgreSQL memory, n8n automation, request limits and payment flow.

**Russian:**  
AI Telegram-помощник для родителей с памятью в PostgreSQL, автоматизацией n8n, лимитами запросов и оплатой.

## Maintenance checklist

The items below describe checks to perform, not completed test results. Record the synthetic fixture, observed result, and tested commit when verifying an item; do not use real family or payment data as public evidence.

Maintenance note: verify a successful payment grants the entitlement exactly once and to the matching user account.

Maintenance note: verify failed or refunded payments never increase the user's request allowance.

Maintenance note: confirm demo conversations contain no real child names or family details before publishing screenshots.

Maintenance note: verify replayed payment webhooks remain idempotent after a workflow restart.

Maintenance note: confirm demo message history is periodically reset so portfolio data never drifts into real-user retention.

Maintenance note: confirm example AI responses avoid presenting medical or diagnostic guidance as professional advice.

Maintenance note: verify demo database cleanup removes expired synthetic conversations without affecting schema examples.

Maintenance note: keep demo payment events clearly separated from production webhook examples and transaction records.

Maintenance note: review demo retention examples after schema changes so cleanup rules still match the documented data model.

Maintenance note: reset demo user limits and synthetic message history before recording portfolio screenshots, then verify the request allowance matches the documented baseline before a new walkthrough.

Maintenance note: verify the daily-tip workflow excludes inactive demo users before sending scheduled portfolio examples.

Maintenance note: confirm portfolio notification screenshots contain only synthetic chat names, IDs, and message content.

Maintenance note: verify empty or failed AI responses fall back to a safe user-facing message without consuming an extra paid request.

Maintenance note: confirm demo payment examples use an explicit synthetic currency and amount so they cannot be mistaken for real transactions.

Maintenance note: replay the same synthetic payment event after a demo reset and confirm entitlement state remains idempotent.

Maintenance note: verify demo cleanup preserves request-limit and payment-state consistency before recording portfolio screenshots.

Maintenance note: confirm demo prompts and screenshots avoid implying consent to store real family data beyond the documented synthetic test scope.

Maintenance note: clear synthetic payment references before each new demo run so portfolio examples cannot inherit stale transaction state.

Maintenance note: confirm daily-tip and AI-response demo flows use only the same synthetic user state and never reference production identities.

Maintenance note: after a synthetic payment demo, verify the displayed request allowance matches the stored entitlement state before capturing screenshots.

Maintenance note: verify a read-only demo preview cannot create payment, quota, or conversation records when optional profile data is absent.

Maintenance note: verify read-only previews leave activity, audit, access, and freshness timestamps unchanged.

Maintenance note: verify read-only previews also leave rate-limit counters and cache state untouched so repeated portfolio checks remain side-effect free.

Maintenance note: run portfolio previews in a database read-only transaction; check quota, history, and queued jobs remain unchanged after success and failure.

Maintenance note: verify a preview timeout rolls back cleanly and leaves no partial quota or history update.

Maintenance note: verify a timed-out preview leaves quota, history, and queued work unchanged before retrying.

Maintenance note: verify a preview timeout emits no deferred notification and leaves the user history unchanged.

Maintenance note: verify read-only preview checks leave request limits and rate-limit counters unchanged.

Maintenance note: verify a failed preview leaves cache state and quota unchanged before a retry.

Maintenance note: verify preview-only requests never update `last_sent_at` or schedule a daily-tip delivery.

Maintenance note: verify a rejected payment webhook cannot change quota, tariff, history, or preview state.

Maintenance note: verify the daily-tip scheduler skips missing or invalid chat IDs without consuming quota or retrying indefinitely.

Maintenance note: verify a permanent Telegram delivery error marks the destination unavailable without consuming user quota or retrying indefinitely.

Maintenance note: verify replaying the same payment event updates quota at most once and returns a consistent acknowledgement.

Maintenance note: document the source of truth for purchased request balances and the reconciliation step used after webhook retries.

Maintenance note: document how concurrent daily-tip delivery and manual requests affect quota accounting and message ordering.

Maintenance note: verify daily request limits reset using the documented user-timezone rule rather than the server timezone.

Maintenance note: document the daily-tip opt-out flow and verify scheduled tips never consume the user's request quota.

Maintenance note: document retention and redaction rules for conversation-history examples used in portfolio demonstrations.

Maintenance note: verify a failed AI-provider request does not consume quota and returns a clear retry-safe response.

Maintenance note: document the fallback when voice transcription is unavailable and verify failed transcription does not consume quota.

Maintenance note: document timeout handling for AI responses so retries preserve conversation order without double-charging quota.

- Document the scope of context clearing: distinguish active AI context from persisted conversation history, specify which is cleared, and verify quotas remain unchanged with a synthetic account. Do not present context clearing as account deletion.

- Document the user-facing behavior when voice transcription succeeds but the downstream assistant response times out; use synthetic confirmed transcription and ambiguous timeout cases to specify the retry prompt, transcript retention boundary, and single quota outcome without displaying or logging family content.

- Document how repeated payment callbacks are handled so purchased request credits are applied exactly once; replay synthetic identical, delayed, and conflicting callbacks under one provider transaction identifier, specifying the final credit balance, idempotency record, and redacted alert for inconsistent amounts without real payment data.

- Document how daily advice scheduling behaves when a user changes timezone close to the scheduled send time; use synthetic changes just before and after queueing to define the effective cutoff, local-date ownership, and deliver, reschedule, or skip decision without producing duplicate guidance.

- Document the fallback shown to users when payment confirmation is delayed but the original payment request is still pending; use synthetic pending, confirmed-late, expired, and unknown provider states to define the user message, refresh path, and prohibition on creating a second charge or crediting quota before verified confirmation.

- Document how quota counters are reconciled if an assistant request finishes after the client has disconnected; use synthetic accepted requests that complete before and after disconnect plus a retry with the same idempotency key, and specify one final quota outcome without retaining family content in diagnostics.

- Document the user-visible status shown when a scheduled tip is generated successfully but delivery is deferred; use synthetic transient outage, quiet-hours, and retry-limit cases to define pending, rescheduled, skipped, and failed states while preserving one tip identity and avoiding repeated user notifications.

- Document context-history trimming with a synthetic conversation just beyond the configured limit; specify which complete message exchanges remain, preserve the latest request, and distinguish excluded model context from records actually deleted from storage.

- Document how concurrent messages from the same user are ordered to keep conversation context predictable; use two synthetic messages whose responses finish in reverse order to specify the ordering rule and verify each reply stays paired with its original request without overwriting newer context.

- Document how the assistant handles unsupported voice-message formats without consuming a request credit; use synthetic unsupported and unreadable attachments to specify a text-resubmission prompt, unchanged quota, and no downstream AI request or retained raw audio in diagnostic logs.

- Document expired payment-session recovery using a synthetic purchase: show expiry, preserve the selected option for review, and revalidate the current amount and currency before explicit confirmation of a new session; do not retry charges or grant credits merely because checkout is reopened.

- Document how refunded or reversed payments adjust purchased request credits without producing a negative balance; use synthetic full, partial, duplicate, and late reversals to define idempotent credit adjustment, a zero-balance floor, and a redacted reconciliation alert when already-used credits exceed the reversible amount.

- Document how delivery resumes safely after a user unblocks the bot without sending missed daily tips in a burst.

- Document the account-deletion workflow for conversation history, scheduled tips, and non-sensitive quota records.

- Document how account deletion requests interact with pending payment callbacks and purchased-credit reconciliation.

- Document how payment records required for reconciliation remain separated from deleted conversation and profile data.

- Document safe defaults and user-visible recovery when stored scheduling or preference values are malformed; use synthetic invalid schedule and opt-in values to define a paused daily-tip outcome and a correction prompt, ensuring an unreadable preference is never interpreted as consent and recovery does not change payment or quota state.

- Document how language changes affect queued daily tips without altering quotas or conversation history; use a synthetic queued tip and language update to define send-time language selection, preserve the delivery key, and verify that preference changes neither consume extra quota nor rewrite saved history.

- Document how invalid or obsolete timezone identifiers are detected and corrected without duplicating scheduled tips; use synthetic invalid and deprecated identifiers to define validation, user confirmation of a replacement, and preservation of the already-delivered date marker during rescheduling.

- Document validation for payment amount and currency mismatches before purchased credits are applied; use synthetic matching, wrong-amount, and wrong-currency events to define comparison with the stored purchase, quarantine mismatches, and verify rejected or replayed events never add credits.

- Document how a daily-tip preference update is resolved when it races with scheduler selection for the same user; use a synthetic job selected before notifications are disabled to specify final preference revalidation and cancellation before send without replaying the cancelled tip on restart.

- Document how notification and consent preferences remain associated with an account after the Telegram username changes; use synthetic renamed and reused usernames to verify stable account-identifier matching preserves preferences without transferring consent or history to another account.

- Document the safe user prompt used when detected voice-message language differs from the saved conversation language; use synthetic mismatched and uncertain detections to specify a language confirmation prompt without echoing the transcript or changing the saved preference before confirmation.

- Document how conversation-history retention changes preserve consent settings and avoid exposing archived family data; use synthetic active and expired history markers to define cleanup eligibility, confirm consent settings remain unchanged, and verify expired context is excluded from later guidance.

- Document the user-visible boundary for age-sensitive parenting guidance and the fallback to general educational information; use synthetic missing, invalid, and out-of-scope age inputs to specify clarification or a general fallback without inventing an age or presenting educational output as individualized professional advice.

- Document redaction of payment references and receipt metadata from user-facing support diagnostics; use synthetic receipts to define allowed status fields and mask transaction identifiers, payer details, and attachment URLs, checking nested error messages as well as the main diagnostic text.

- Document quota-reset boundaries when a family changes its saved timezone near the daily reset time; use synthetic accounts moving east and west across midnight to define the authoritative reset instant and verify a timezone edit cannot grant a second daily allowance.

- Document account-deletion propagation across conversation history, support caches, and scheduled-message queues; use a synthetic account marker to define per-store completion checks, cancellation of queued guidance, and retry behavior for partial failures without reporting deletion complete prematurely.

- Document recovery of linked parent preferences after a restart interrupts an in-progress profile update; use a synthetic interrupted save to specify all-or-nothing preference recovery, preserve the last confirmed values, and verify linked caregivers never see a partially applied update.

- Document how scheduled guidance is suppressed while an account export or deletion request is in progress; use synthetic pending, completed, and failed requests to define pause and resume decisions separately for export and deletion, without replaying missed guidance automatically.

- Document idempotent handling of out-of-order payment status webhooks so request balances remain consistent; replay synthetic duplicate and delayed events to specify accepted state transitions, prevent stale events from reversing newer state, and verify each balance adjustment occurs once.

- Document locale fallback for scheduled guidance when a family profile contains an unsupported language code; use a synthetic unsupported locale to identify the configured fallback, verify delivery language, and confirm the stored preference is not silently rewritten.

- Document conflict resolution when multiple linked caregivers update the same child preferences concurrently; use synthetic simultaneous edits to specify version checks, retry behavior, and the final visible result without retaining family details in diagnostic logs.

- Document age-based guidance recalculation after a child's birthday so scheduled advice uses the current age range; use a synthetic profile crossing an age-band boundary to specify timezone, recalculation point, and one-time schedule update without duplicate guidance.

- Document how archived child profiles are excluded from scheduled guidance without deleting retained account history; use one active and one archived synthetic profile to verify recipient selection and that archiving leaves retained history unchanged.

- Document immediate suspension of generated and scheduled guidance after a caregiver revokes processing consent; use a synthetic account with queued advice to verify a final consent check suppresses unsent messages without logging family context.

- Document strict profile isolation when a caregiver manages guidance and history for multiple children; use two synthetic profiles with distinct history markers to verify switching profiles does not reuse the other child's conversation context.

- Document how scheduled guidance pauses for inactive family accounts and resumes without duplicate delivery; use a synthetic account to specify inactive, reactivated, and already-delivered cases, including whether missed guidance is skipped or rescheduled.

- Document the fallback flow for low-confidence voice transcription before parenting guidance is generated; use synthetic input to specify the clarification prompt and verify that an unconfirmed transcript is not saved as confirmed family context.

- Document how notification preferences are merged when a caregiver relinks an existing family account from a new Telegram profile; use an authorized synthetic relink to define preference precedence, preserve opt-out and quiet hours, and verify the old profile receives no further scheduled guidance.

- Document guardian notification behavior when scheduled advice is generated after the daily usage limit has been reached; cover synthetic accounts just below, at, and above the limit, recording the expected delivery and quota result without family data.

- Document scheduled-guidance and quiet-hour behavior across daylight-saving offset changes; use a named test timezone with synthetic skipped and repeated local times to define one authoritative execution instant, preserve the local delivery-day key, and verify no duplicate advice is sent.

- Document expiry and single-use rules for invitations that link an additional caregiver to a family account; use synthetic valid, expired, replayed, and revoked invitation tokens to specify authorization outcomes without exposing token values or family details in logs.

- Document authorization and confirmation when a child profile shared by multiple caregivers is archived or deleted; use synthetic owner, linked-caregiver, revoked-access, and concurrent-request cases to define who may act, which schedules stop, and how retained history is protected without logging family details.

- Document how missing, partial, or approximate birth-date information maps to age-sensitive guidance; use synthetic exact-date, month-only, age-band, and unknown cases to define the least-specific safe output, avoid inventing precision, and keep raw dates out of operational diagnostics.

- Document user-visible recovery when the AI provider is unavailable after a request is accepted; use synthetic timeout, rate-limit, and malformed-response cases to define bounded retry, quota treatment, and a neutral fallback message without saving partial guidance as confirmed conversation context.

- Document handling of instruction-like text embedded in user-provided family context; use synthetic prompts that request hidden configuration or policy overrides to specify that quoted content remains untrusted data, sensitive instructions are never exposed, and guidance stays within the documented parenting scope.

- Document point-in-time consistency when a caregiver requests an account export while family profiles are being edited; use synthetic concurrent create, update, and delete operations to define one export snapshot boundary, avoid mixed-version records, and keep the archive access-controlled and time-limited.

- Document authorization revalidation when a caregiver role is revoked while an AI response is being generated; use synthetic in-flight completion, timeout, and retry cases to suppress delivery after revocation, avoid saving unauthorized output to shared history, and provide a neutral status to the requester.

- Document conflict handling when two authorized caregivers edit the same routine concurrently; use synthetic stale, matching, and sequential versions to preserve the last confirmed schedule, show a reviewable conflict instead of overwriting silently, and avoid sending reminders from an unconfirmed merge.

- Document recurrence behavior for routines anchored on February 29; use synthetic leap-year, non-leap-year, timezone-change, and caregiver-edit cases to define the fallback date explicitly, preserve one confirmed schedule, and avoid duplicate reminders around month boundaries.

- Document how timezone-database rule updates affect already scheduled family reminders; use synthetic unchanged, shifted, removed, and newly introduced offsets to recompute future occurrences from the stored local intent, preserve delivered history, and avoid replaying or silently skipping a reminder.

- Document reminder behavior when device notification permission or a push token is revoked; use synthetic authorized, denied, expired-token, and restored states to record a non-sensitive delivery status, avoid retry storms, preserve the routine, and resume only future reminders after reauthorization.

- Document behavior when a caregiver device clock differs materially from server time; use synthetic fast, slow, corrected, and unavailable client timestamps to keep reminder scheduling server-authoritative, label user-entered local times clearly, and avoid duplicate or retroactive actions after the clock is fixed.

- Document deduplication when the same push token is registered to multiple caregiver devices or accounts; use synthetic unique, repeated-same-owner, conflicting-owner, rotated, and expired tokens to prevent cross-household delivery, preserve current device consent, and require re-registration on ownership conflict.

- Document reconciliation of offline caregiver changes after household access is revoked; use synthetic queued edits created before revocation and synchronized afterward to revalidate authorization per mutation, reject stale writes without exposing current family data, preserve the last confirmed routine, and avoid scheduling reminders from rejected changes.

- Document privacy-safe local-cache cleanup when a caregiver signs out or removes a device; use synthetic shared-device, offline, interrupted-cleanup, and subsequent-user cases to clear family profiles, generated guidance, and notification metadata while preserving only non-sensitive app settings and preventing stale reminders.

- Document reauthorization after an operating-system or cloud backup restores cached app data onto a device; use synthetic same-caregiver, signed-out, revoked-household, and different-user restores to require fresh authorization before showing family content or scheduling notifications, and clear stale local records on mismatch.

- Document authorization checks when a caregiver opens a deep link from an old reminder or guidance notification; use synthetic current-access, revoked-access, switched-household, expired-link, and replayed-link cases to resolve only after fresh authorization, avoid revealing family context in previews, and leave schedules unchanged on rejection.

- Document transfer of family ownership between authorized caregivers; use synthetic accepted, expired, revoked, concurrent, and incomplete transfer cases to require explicit confirmation from both roles, preserve child profiles and schedules atomically, prevent dual ownership, and keep family details out of operational logs.

- Document quota and delivery behavior when a paid entitlement expires while an AI guidance request is in progress; use synthetic expiry before acceptance, during generation, after persistence, and during retry to define one quota decision, prevent duplicate charging, and suppress output only according to the documented authorization boundary.

- Document deletion tombstones for child profiles and routines synchronized from offline devices; use synthetic delete-then-edit, delayed-create, duplicate-delete, expired-device, and authorized-restore cases to prevent stale clients from resurrecting removed family data or schedules without an explicit confirmed recovery flow.

- Document one-time household invitation acceptance for additional caregivers; use synthetic valid, expired, revoked, replayed, wrong-account, and concurrent-acceptance cases to authorize exactly one membership, reveal no child or routine data before acceptance, and leave existing schedules unchanged on rejection.

- Document reminder and data-access reconciliation when a caregiver role is downgraded or household membership is revoked; use synthetic queued, delivered, offline, concurrent-session, and restored-access cases to cancel unauthorized future reminders, invalidate cached access, preserve family schedules, and reveal no child details after revocation.

- Document creation of a caregiver-requested family data export from one consistent authorization snapshot; use synthetic active, revoked-during-export, concurrent-edit, partial-build, and expired-download cases to include only permitted records, prevent mixed-version schedules, remove temporary packages promptly, and reveal no data after access is revoked.

- Document treatment of profile names, routine notes, and imported text as untrusted content during AI guidance generation; use synthetic instruction-like, markup-heavy, multilingual, oversized, and ordinary values to preserve system and safety boundaries, quote context clearly, and keep prompts and family data out of operational logs.

- Document consent renewal when the privacy notice or family-data policy version changes; use synthetic current, superseded, partially accepted, offline, and revoked-account cases to pause new AI processing until the authorized caregiver confirms the new version, preserve existing schedules safely, and avoid exposing family content on the consent screen.

- Document cancellation of an in-progress AI guidance request; use synthetic cancel-before-start, during-generation, after-persistence, repeated-cancel, and provider-timeout cases to stop delivery where possible, apply one documented quota decision, avoid partial guidance, and keep family context out of cancellation logs.

- Document migration of family routines when the household timezone changes; use synthetic eastward, westward, daylight-saving, pending-reminder, and offline-device cases to require explicit caregiver confirmation, preserve intended local times, prevent duplicate or skipped reminders, and retain the prior schedule until migration commits atomically.

- Document notification-token rotation after reinstall, account restore, or operating-system refresh; use synthetic current, replaced, duplicated, revoked, and delayed-registration tokens to bind one authorized device record, retire stale destinations before scheduling, prevent duplicate reminders, and keep token values out of logs and fixtures.

- Document single-occurrence exceptions for recurring family routines; use synthetic skip, move-one, edit-series, overlapping-change, offline-device, and timezone-boundary cases to identify the intended occurrence, preserve unaffected instances, prevent duplicate reminders, and commit the exception atomically across authorized caregivers.

- Document lock-screen notification privacy for family reminders on shared devices; use synthetic generic, child-name, routine-detail, AI-guidance, locked, and unlocked preview cases to default to the least revealing text, honor caregiver-controlled preview settings, and keep sensitive family context out of notification diagnostics.

- Document calendar-locale changes that alter week start, date formatting, or 12/24-hour display without changing stored routine instants; use synthetic Sunday-first, Monday-first, locale switch, offline-device, and concurrent-edit cases to preserve schedule meaning, render consistently per caregiver, and avoid duplicate reminders.

- Document detection and review of potentially duplicate child profiles created by concurrent or offline caregivers; use synthetic exact-name, similar-name, distinct-child, delayed-sync, merged-household, and revoked-access cases to avoid automatic merging, preserve routine ownership, require authorized confirmation, and prevent duplicate reminders.

- Document transfer of the primary-caregiver role within a family household; use synthetic accepted, declined, expired, concurrent-edit, pending-payment, and last-authorized-caregiver cases to require verified consent from both eligible adults, preserve child routines and billing ownership, revoke superseded privileges atomically, and emit no family details in audit logs.

- Document moving a child profile between family households after separation, consolidation, or setup correction; use synthetic accepted, declined, expired, concurrent-routine-edit, pending-reminder, and revoked-caregiver cases to require authorization from eligible caregivers, transfer only selected records atomically, prevent duplicate schedules, and leave unrelated household data inaccessible.

- Document archiving and restoring an inactive child profile without deleting family history; use synthetic no-routine, active-routine, pending-reminder, shared-caregiver, concurrent-edit, and restored-profile cases to pause future guidance atomically, hide archived data from default views, preserve authorized audit history, and prevent duplicate schedules on restoration.

- Document per-child and per-routine reminder muting without disabling the entire family account; use synthetic active, child-muted, routine-muted, expired-mute, concurrent-caregiver, and pending-job cases to compute one authorized final preference, cancel only affected future reminders, preserve unrelated guidance, and avoid replaying missed items when unmuted.

- Document time-limited temporary-caregiver access for travel, childcare, or emergencies; use synthetic accepted, declined, expired, revoked-early, offline-device, and concurrent-edit cases to grant only reviewed child and routine scopes, enforce expiry atomically, cancel future reminders to the temporary caregiver, and keep unrelated household data inaccessible.

- Document caregiver device and session revocation after loss, replacement, or account security review; use synthetic current-device, remote-device, offline, already-revoked, token-refresh, and concurrent-edit cases to invalidate selected access atomically, cancel only that device's future notifications, preserve authorized routine changes, and keep device identifiers out of audit output.

- Document behavior when one caregiver travels and their device timezone changes while the household schedule remains fixed; use synthetic eastward, westward, daylight-saving, offline, concurrent-edit, and return-home cases to display both relevant local context and the authoritative household time clearly, preserve stored routine instants, and prevent duplicate reminders.

- Document caregiver account recovery without bypassing household authorization; use synthetic verified, expired-link, reused-link, changed-contact, revoked-caregiver, last-authorized-caregiver, and concurrent-session cases to restore only the reviewed identity, revoke superseded sessions atomically, preserve family routines, and keep recovery secrets and household details out of diagnostics.

- Document an authorized family-data export for portability and caregiver review; use synthetic single-child, multi-child, archived-profile, revoked-caregiver, concurrent-edit, oversized, and expired-download cases to include only reviewed household scopes, bind one immutable snapshot and schema version, expire access promptly, and exclude secrets, payment tokens, and unrelated families.

- Document deletion of an entire family household with a clear review and retention boundary; use synthetic requested, cancelled, grace-period, expired, shared-caregiver, pending-payment, queued-reminder, and restore-attempt cases to require authorized confirmation, stop future processing atomically, separate mandatory records from erasable family content, and prevent cross-household deletion.

- Document review of long-inactive caregiver access without silently deleting a legitimate family member; use synthetic recently-active, inactive, invited-never-used, temporary, sole-caregiver, pending-transfer, and reauthenticated cases to notify through reviewed channels, require authorized confirmation for revocation, preserve child routines, and keep activity metadata out of family-facing messages.

- Document escalation of an undelivered important routine reminder to another authorized caregiver; use synthetic delivered, transient-failure, permanent-failure, quiet-hours, no-backup-caregiver, already-acknowledged, and duplicate-callback cases to follow explicit household preferences, reveal only the minimum routine context, preserve one reminder identity, and avoid repeated alerts.

- Document verified caregiver consent before creating or expanding a child's stored profile; use synthetic granted, declined, withdrawn, scope-changed, duplicate, conflicting-caregiver, and pending-import cases to collect only reviewed fields, stop future processing when consent is withdrawn, preserve mandatory records separately, and never treat a child's message as adult authorization.

- Document per-caregiver notification language without changing the household's canonical routine data; use synthetic preferred, unsupported, missing, changed, mixed-caregiver, fallback, and duplicate-delivery cases to select one reviewed locale per recipient, preserve stable reminder identity, avoid translating user-entered names, and never infer language from a child's profile.

- Document temporary school-holiday and vacation overrides for recurring routines; use synthetic single-day, date-range, overlapping, shortened-day, cancelled, timezone-crossing, and restored cases to pause or shift only the reviewed occurrences, preserve the underlying routine, notify authorized caregivers consistently, and avoid exposing a child's schedule in diagnostics.

- Document an authorized household home-timezone change after relocation; use synthetic eastward, westward, date-line, daylight-saving, pending-reminder, recurring-routine, and rollback cases to show the proposed schedule before confirmation, preserve original instants where intended, prevent duplicate reminders, and keep location details out of diagnostics.

- Document periodic caregiver access review for households with inactive accounts or devices; use synthetic active, dormant, revoked, role-changed, duplicate-device, unreachable-caregiver, and confirmed-access cases to show authorized adults a minimal review summary, preserve routines while decisions are pending, revoke superseded sessions safely, and expose no child schedule details in notifications or logs.

- Document caregiver offboarding when an adult leaves a household; use synthetic voluntary-exit, administrator-removal, disputed-removal, sole-caregiver, pending-reminder, billing-owner, and rejoin cases to require authorized confirmation, transfer or pause owned routines explicitly, revoke sessions atomically, preserve mandatory records, and expose no child schedule details in notifications or logs.

- Document caregiver-authorized correction of a child's profile fields such as display name, birth date, or timezone; use synthetic valid, unsupported, conflicting-caregiver, age-band-change, pending-reminder, duplicate-request, and rollback cases to show downstream schedule effects before confirmation, preserve historical records separately, prevent duplicate guidance, and keep prior values out of routine logs.

- Document splitting one household into two authorized household records; use synthetic agreed, disputed, sole-caregiver, shared-routine, pending-reminder, billing-owner, and rollback cases to require reviewed caregiver decisions, copy or transfer only explicitly selected routines, prevent duplicate notifications, preserve mandatory history, and keep family relationship details out of diagnostics.

- Document merging two authorized household records after duplicate setup or family reconciliation; use synthetic agreed, disputed, overlapping-child, conflicting-routine, duplicate-reminder, billing-owner, and rollback cases to require reviewed caregiver consent, choose canonical profiles explicitly, preserve mandatory history, prevent duplicated schedules or charges, and keep relationship details out of diagnostics.

- Document read-only grace behavior when a household subscription or entitlement expires; use synthetic active, grace-start, payment-recovered, grace-expired, disputed-charge, offline-device, and duplicate-callback cases to preserve caregiver access to existing routines without generating new paid guidance, pause future billing actions safely, show a clear status, and keep family details out of payment diagnostics.

- Document caregiver access to billing history, invoices, or payment receipts without exposing processor secrets; use synthetic paid, pending, refunded, disputed, duplicate, expired-link, and unauthorized-caregiver cases to show only household-authorized records, use bounded download access, separate payment status from family content, preserve one canonical transaction state, and keep full payment identifiers out of routine logs.

- Document the household transition when a child profile reaches the service's configured adulthood boundary; use synthetic before-boundary, boundary-day, delayed-review, disputed-date, multiple-caregiver, billing-owner, and completed-transition cases to require reviewed consent and access decisions, preserve existing routines during review, revoke superseded caregiver privileges atomically, and expose no family details in audit logs.

- Document that an emergency contact record does not automatically grant household or child-profile access; use synthetic contact-only, invited-caregiver, expired-invite, changed-number, duplicate-contact, unavailable-caregiver, and verified-escalation cases to separate notification from authorization, expose only the minimum reviewed message, preserve existing routines, and keep family details out of diagnostics.

- Document recurring-routine review when a school term or academic year changes; use synthetic same-term, new-term, changed-weekdays, holiday-overlap, child-changed-school, delayed-review, and concurrent-caregiver-edit cases to preserve prior history, apply only approved future occurrences, avoid replaying past reminders, and expose no child or school details in logs.

- Document per-caregiver measurement-unit preferences without changing canonical household data; use synthetic metric, imperial, mixed-caregiver, changed-preference, unsupported-unit, offline-cache, and concurrent-edit cases to convert only presentation values, label units explicitly, preserve stored quantities and routine timing, and keep child details out of conversion diagnostics.

- Document a read-only external-calendar export for approved household routines; use synthetic current, revoked, expired-link, changed-timezone, deleted-routine, duplicate-download, and unauthorized-caregiver cases to include only reviewed future occurrences, preserve canonical routine data, invalidate access promptly, avoid embedding private notes, and keep calendar tokens out of logs.

- Document temporary travel-timezone handling for a child profile without silently changing the household's home timezone; use synthetic departure, arrival, overnight-flight, caregiver-stays-home, recurring-routine, early-return, and overlapping-edit cases to apply only reviewed future reminders, preserve original instants and history, avoid duplicate catch-up sends, and keep location details out of diagnostics.

- Document a caregiver-authorized printable weekly routine summary; use synthetic current, future-change, revoked-caregiver, expired-download, mixed-timezone, missing-routine, and duplicate-request cases to render only reviewed schedule fields, exclude private notes and internal identifiers, preserve canonical routine data, apply bounded access, and keep generated-content details out of routine logs.

- Document reminder acknowledgement when more than one caregiver is authorized for the same routine; use synthetic first-acknowledgement, second-caregiver, simultaneous, snoozed, expired, revoked-caregiver, and offline-device cases to define whether acknowledgement is per-caregiver or household-wide, preserve one routine occurrence, avoid duplicate reminders, and expose no child details in notification metadata.

- Document synchronization when a routine completion is recorded offline by more than one authorized caregiver; use synthetic same-result, conflicting-result, delayed-device, edited-timestamp, revoked-caregiver, deleted-occurrence, and retry cases to apply one reviewed conflict rule, preserve immutable audit history without private notes, avoid duplicate completion side effects or reminders, and expose no child data in sync diagnostics.

- Document household routine exceptions sourced from an approved school or public-holiday calendar; use synthetic ordinary-day, single-holiday, multi-day-break, regional-conflict, timezone-boundary, calendar-revision, and disconnected-source cases to apply only reviewed future exceptions, preserve canonical routines and past history, avoid duplicate reminders, and keep child or school identifiers out of calendar diagnostics.

- Document household behavior when two child profiles have the same display name; use synthetic distinct-IDs, identical-names, renamed-profile, caregiver-limited-access, archived-profile, simultaneous-edit, and reminder-action cases to disambiguate with approved non-sensitive context, bind every routine and completion to stable profile IDs, never merge history by name, and keep child details out of diagnostics.

- Document moving or copying a routine between child profiles; use synthetic explicit-copy, explicit-move, same-name-profiles, completed-history, pending-reminder, unauthorized-caregiver, and concurrent-edit cases to require a reviewed destination ID, keep prior completion history bound to the original profile, regenerate only approved future occurrences, avoid duplicate reminders, and expose no child details in migration diagnostics.

- Document a bounded undo action for an accidentally completed routine occurrence; use synthetic immediate-undo, expired-window, already-reminded, reward-triggered, offline-device, unauthorized-caregiver, and concurrent-update cases to restore only the reviewed occurrence state, preserve immutable audit history without private notes, reverse no external side effect silently, avoid duplicate reminders, and expose no child details in diagnostics.

- Document recording a routine completion retroactively for an earlier date; use synthetic same-day, prior-day, outside-window, timezone-boundary, archived-routine, unauthorized-caregiver, and concurrent-edit cases to require an explicit reviewed occurrence, preserve audit history without private notes, avoid sending past reminders or silently awarding external benefits, and keep child details out of diagnostics.

- Document optional prerequisite relationships between household routines; use synthetic linear-sequence, independent-routines, missing-prerequisite, cyclic-link, skipped-step, archived-routine, unauthorized-edit, and concurrent-completion cases to validate one reviewed acyclic dependency graph, keep each occurrence independently auditable, avoid blocking safety-critical reminders silently, and expose no child details in dependency diagnostics.

- Document versioning of reusable household routine templates; use synthetic unchanged, title-only-change, schedule-change, removed-step, added-step, copied-before-update, archived-template, and concurrent-edit cases to apply revisions only to explicitly selected future instances, preserve existing routine IDs and completion history, avoid silently changing active reminders, and expose no child details in template diagnostics.

- Document an explicit effective date when a caregiver changes a recurring routine schedule; use synthetic immediate, next-occurrence, future-date, timezone-boundary, already-reminded, offline-device, unauthorized-caregiver, and concurrent-edit cases to preserve past occurrences and completion history, regenerate only reviewed future reminders, avoid duplicate or missing notifications, and expose no child details in scheduling diagnostics.

- Document a one-time skip for a single recurring routine occurrence without changing the underlying schedule; use synthetic upcoming, already-reminded, completed, past, timezone-boundary, offline-device, unauthorized-caregiver, and concurrent-edit cases to require an explicit reviewed occurrence, preserve completion history and future cadence, avoid duplicate or catch-up reminders, and expose no child details in skip diagnostics.

- Document temporary delegation of one routine occurrence to another authorized caregiver; use synthetic accepted, declined, expired, already-completed, already-reminded, offline-device, revoked-caregiver, and concurrent-change cases to bind delegation to one explicit occurrence, preserve the recurring routine owner and completion history, avoid duplicate reminders or silent reassignment, and expose no child details in delegation diagnostics.

- Document calculation of optional routine-completion streaks across skipped, paused, and rescheduled occurrences; use synthetic consecutive, missed, one-time-skip, holiday-override, schedule-change, retroactive-completion, timezone-boundary, and concurrent-update cases to derive streaks only from reviewed occurrence states, preserve immutable completion history, avoid turning reminders into punitive scoring, and expose no child details in progress diagnostics.

- Document review of overlapping routines and reminder density before publishing a household schedule; use synthetic independent, same-time, back-to-back, excessive-daily-load, quiet-hours, priority-routine, timezone-change, and concurrent-edit cases to surface conflicts without ranking children or caregivers, require explicit approval for any adjustment, preserve existing completion history, avoid duplicate reminders, and expose no family schedule details in diagnostics.

- Document archiving and restoring an individual household routine without deleting its history; use synthetic no-future-occurrence, pending-reminder, completed-history, delegated-occurrence, archived-template, offline-device, unauthorized-caregiver, and concurrent-edit cases to stop only reviewed future reminders, preserve stable routine and completion IDs, avoid duplicate schedules on restoration, and expose no child details in archive diagnostics.

- Document per-caregiver notification-channel preferences without changing the shared routine schedule; use synthetic Telegram-only, alternate-channel-disabled, all-muted, urgent-reminder, revoked-caregiver, offline-device, pending-notification, and concurrent-preference cases to compute one authorized delivery plan per caregiver, preserve routine and completion history, avoid duplicate cross-channel reminders, and expose no child details in channel diagnostics.

- Document an optional daily household routine digest assembled from already authorized reminder data; use synthetic no-items, one-item, multiple-children, mixed-completion, muted-routine, delegated-occurrence, timezone-boundary, and duplicate-job cases to include each reviewed occurrence once, respect per-caregiver visibility and notification preferences, avoid replacing time-critical reminders silently, and expose no extra child details in digest diagnostics.

- Document batch completion of multiple routine occurrences as one reviewed caregiver action; use synthetic all-pending, mixed-completed, skipped, archived-routine, different-children, offline-device, unauthorized-caregiver, and concurrent-update cases to validate every selected stable occurrence ID before applying changes atomically, preserve individual audit history, avoid duplicate rewards or reminders, and expose no child details in batch diagnostics.

- Document optional routine priority used only for display and reminder ordering; use synthetic equal-priority, high, low, missing, changed-after-reminder, quiet-hours, overlapping-routines, and concurrent-edit cases to require an authorized reviewed value, preserve stable routine and occurrence IDs, avoid changing completion scoring or hiding lower-priority safety reminders, prevent duplicate notifications, and expose no child details in priority diagnostics.

- Document authorized pause and resume behavior for a routine; use synthetic pause-before-reminder, pause-after-reminder, resume-same-day, future-effective, repeated-command, concurrent-edit, expired-routine, and unauthorized-caregiver cases to cancel pending notifications once, preserve routine and occurrence IDs, avoid retroactive completion or score changes, resume from an explicit boundary, and expose no child details in operational diagnostics.

- Document authorized archival and restoration of routines; use synthetic active-with-future-reminders, completed-history, already-archived, restore-same-day, name-conflict, concurrent-edit, expired-plan, and unauthorized-caregiver cases to stop pending notifications once, preserve historical occurrences and stable IDs, avoid retroactive score changes, restore from an explicit effective boundary, and expose no child details in archival diagnostics.

- Document authorized duplication of a routine as a new draft; use synthetic single-step, multi-step, scheduled, archived-source, missing-field, name-conflict, repeated-request, and unauthorized-caregiver cases to copy only reviewed reusable fields, assign new routine and occurrence IDs, leave completion history and scores behind, schedule no reminder until explicit confirmation, and expose no child details in duplication diagnostics.

- Document authorized bulk edits across multiple routines; use synthetic all-valid, one-invalid, mixed-ownership, overlapping-reminders, concurrent-change, repeated-request, partial-timeout, and rollback cases to preview the exact affected set, apply one reviewed atomic policy or report no change, preserve routine and occurrence IDs, recalculate pending reminders without duplicating them, leave completion history and scores unchanged, and expose no child details in diagnostics.

- Document transfer of the primary caregiver role through an explicit reviewed handoff; use synthetic accepted, declined, expired, repeated, concurrent-edit, archived-household, recipient-already-member, and unauthorized-request cases to verify both parties where applicable, preserve child, routine, and occurrence IDs, keep completion history and scores unchanged, revoke superseded privileges promptly, avoid duplicate reminders, and expose no family details in transfer diagnostics.

- Document authorized changes to a routine's reminder channel; use synthetic Telegram-to-email, email-to-push, channel-disabled, unverified-destination, change-after-queueing, quiet-hours, repeated-request, and unauthorized-caregiver cases to verify the new destination before activation, cancel superseded pending notifications once, preserve routine and occurrence IDs, avoid duplicate delivery or score changes, and expose no child or contact details in diagnostics.

- Document caregiver consent withdrawal and related data-handling boundaries; use synthetic immediate, future-effective, repeated, concurrent-reminder, pending-export, shared-household, partial-failure, and unauthorized-request cases to verify authority, stop optional processing and pending outreach once, preserve only records required by an explicit reviewed retention policy, avoid changing historical scores silently, confirm completion without exposing child details, and keep diagnostics free of family content.

- Document bounded retention for uploaded images, voice notes, and other routine attachments; use synthetic unused, referenced, replaced, failed-upload, expired, shared-household, pending-export, and deletion-request cases to classify purpose before storage, keep the shortest reviewed retention period, remove derived copies with the source, preserve routine history without retaining content unnecessarily, prevent duplicate processing, and expose no child, caregiver, or attachment data in diagnostics.

- Document authorized removal of a caregiver from a household; use synthetic pending-reminder, sole-owner, primary-caregiver, repeated-request, concurrent-edit, expired-invite, shared-routine, and unauthorized-request cases to require a reviewed successor when needed, revoke access promptly, cancel only that caregiver's pending notifications, preserve child, routine, occurrence, completion, and score history, avoid duplicate outreach, and expose no family details in removal diagnostics.

- Document reminder delivery failure and optional fallback behavior; use synthetic transient, permanent, blocked-bot, invalid-destination, fallback-available, fallback-unverified, retry-after-success, and quiet-hours cases to classify the failure before retrying, keep one delivery key per occurrence and channel, use only an explicitly authorized fallback, avoid duplicate reminders or score changes, preserve routine and occurrence IDs, and expose no child or contact details in diagnostics.

- Document an explicit reviewed merge for duplicate child profiles; use synthetic exact-duplicate, partial-overlap, conflicting-name, overlapping-routines, shared-caregiver, completed-history, concurrent-edit, and unauthorized-request cases to preview the surviving profile, preserve provenance and stable occurrence IDs, deduplicate pending reminders without changing completion scores, keep ambiguous fields separate for review, support a bounded rollback record, and expose no family details in merge diagnostics.

- Document optional routine groups for organizing related plans without changing completion semantics; use synthetic empty-group, multi-routine, routine-in-two-groups, reordered, archived-routine, deleted-group, concurrent-edit, and unauthorized-caregiver cases to preserve stable routine and occurrence IDs, make grouping changes atomic, keep scores and completion history independent, avoid duplicate reminders, restore ungrouped routines visibly, and expose no child details in diagnostics.

- Document a reviewed profile-split workflow for undoing an accidental child-profile merge; use synthetic separable-history, shared-routine, overlapping-caregiver, ambiguous-event, completed-history, concurrent-edit, interrupted-split, and unauthorized-request cases to preview ownership of each record, preserve stable occurrence IDs and provenance, avoid duplicate reminders or score changes, require manual review for ambiguity, support bounded rollback, and expose no family details in diagnostics.

- Document expiration of temporary caregiver access; use synthetic future-expiry, immediate-expiry, extended, revoked-early, offline-device, pending-reminder, concurrent-edit, and unauthorized-extension cases to stop new access at the authoritative deadline, preserve completed history and stable occurrence IDs, cancel only caregiver-specific pending delivery, avoid duplicate reminders, make renewal explicit, and expose no family details in diagnostics.

- Document a reviewed household-merge workflow for families intentionally combining planning spaces; use synthetic disjoint-children, shared-child, overlapping-caregivers, duplicate-routines, conflicting-timezones, completed-history, concurrent-edit, and unauthorized-request cases to preview the surviving workspace, preserve stable child and occurrence IDs with provenance, deduplicate pending reminders without changing scores, keep ambiguous records separate for review, support bounded rollback, and expose no family details in diagnostics.

- Document school-year or grade-level rollover without rewriting completed history; use synthetic unchanged-grade, promoted-grade, repeated-year, midyear-change, overlapping-routines, archived-plan, concurrent-edit, and unauthorized-request cases to preview future routine changes, preserve stable child and occurrence IDs, keep prior scores and notes attached to their original period, avoid duplicate reminders, require review for ambiguous transitions, and expose no family details in diagnostics.

- Document explicit transfer of routine ownership between authorized caregivers; use synthetic accepted-transfer, declined, expired-invite, owner-removed, shared-routine, pending-reminder, concurrent-edit, and unauthorized-request cases to preserve stable routine and occurrence IDs, keep completed history and scores unchanged, move future edit authority atomically, avoid duplicate reminders, provide bounded rollback for interrupted transfers, and expose no family details in diagnostics.

- Document temporary vacation or holiday schedule overrides without rewriting the base routine; use synthetic one-day-skip, shifted-time, multi-day-pause, partial-routine, timezone-change, overlapping-override, concurrent-edit, and unauthorized-request cases to preview affected future occurrences, preserve stable routine and occurrence IDs, keep completed history and scores unchanged, avoid duplicate reminders, expire overrides automatically, and expose no family details in diagnostics.

- Document reordering steps within a routine without changing completion semantics; use synthetic adjacent-swap, full-reorder, completed-step, archived-step, concurrent-edit, repeated-request, offline-client, and unauthorized-caregiver cases to preserve stable step and occurrence IDs, keep completed history and scores attached to the same steps, update future presentation atomically, avoid duplicate reminders, reject stale reorder versions, and expose no child details in diagnostics.

- Document changes to measurement-unit preferences without rewriting historical entries; use synthetic metric-to-imperial, imperial-to-metric, mixed-household, rounded-display, missing-unit, concurrent-edit, offline-client, and unauthorized-request cases to preserve stored source values and units, convert only future display or explicitly reviewed templates, keep completed history and scores unchanged, avoid silent rounding loss, and expose no family details in diagnostics.

- Document caregiver notification-preference changes independently from routine ownership; use synthetic channel-enabled, channel-disabled, quiet-hours, reminders-only, delivery-failure, caregiver-removed, concurrent-edit, and unauthorized-request cases to update only future caregiver-specific delivery, preserve routines, stable occurrence IDs, completed history, and scores, avoid duplicate reminders during transition, keep another caregiver's settings unchanged, and expose no family details in diagnostics.

- Document correction of a routine occurrence marked complete by mistake; use synthetic immediate-undo, prior-day, scored-occurrence, dependent-routine, reminder-already-cancelled, repeated-request, concurrent-edit, and unauthorized-caregiver cases to require an explicit reviewed occurrence, preserve an auditable state transition and stable IDs, recalculate only directly derived progress, never recreate expired reminders automatically, and expose no child details in diagnostics.

- Document authorized copying of a routine to another household profile without copying history; use synthetic same-household, selected-steps, future-schedule, name-conflict, archived-source, changed-source, repeated-request, and unauthorized-caregiver cases to create new stable routine and occurrence IDs, copy only reviewed template fields, exclude completions, scores, notes, and reminders already sent, keep the source unchanged, and expose no child details in diagnostics.

- Document extending or shortening a routine's future end date without rewriting history; use synthetic extend, shorten-before-next, shorten-after-completion, open-ended, already-expired, reminder-queued, concurrent-edit, and unauthorized-caregiver cases to preview affected future occurrences, preserve stable routine and completed occurrence IDs, cancel or create future reminders exactly once from the reviewed boundary, keep scores unchanged, and expose no child details in diagnostics.

- Document duplicate-routine detection before creating a new plan; use synthetic exact-match, renamed-copy, same-steps-different-schedule, archived-match, shared-template, concurrent-create, repeated-request, and unauthorized-caregiver cases to show a reviewable warning without blocking legitimate variants, create at most one routine per confirmed request, preserve stable IDs and existing history, avoid copying completed occurrences or scores, and expose no child details in diagnostics.

- Document renaming a routine without changing its completion semantics; use synthetic unique-name, duplicate-name, whitespace-only, localized-name, archived-routine, reminder-queued, concurrent-edit, and unauthorized-caregiver cases to update one reviewed display label, preserve stable routine, step, and occurrence IDs, keep completed history and scores unchanged, avoid duplicate reminders, and expose no child details in diagnostics.

- Document renaming a step within a routine without changing completion history; use synthetic unique-name, duplicate-name, whitespace-only, localized-name, completed-step, archived-step, reminder-queued, concurrent-edit, and unauthorized-caregiver cases to update one reviewed display label, preserve stable step and occurrence IDs, keep completed history and scores attached to the same step, avoid duplicate reminders, and expose no child details in diagnostics.

- Document removal or retirement of a step from future routine occurrences without deleting history; use synthetic unused-step, completed-step, scored-step, final-step, dependent-step, reminder-queued, concurrent-edit, repeated-request, and unauthorized-caregiver cases to require a reviewed effective boundary, preserve stable historical step and occurrence IDs, cancel future step reminders exactly once, keep completed history and scores unchanged, and expose no child details in diagnostics.

- Document changing an estimated step duration without changing completion semantics; use synthetic shorter, longer, zero-or-missing, localized-unit, completed-step, timer-in-progress, reminder-queued, concurrent-edit, and unauthorized-caregiver cases to update only reviewed future guidance, preserve stable step and occurrence IDs, keep completed history and scores unchanged, avoid rescheduling unrelated reminders, and expose no child details in diagnostics.

- Document interruption and resumption of an optional step timer without changing completion state; use synthetic pause, resume, app-restart, device-offline, concurrent-device, duration-edited, timer-expired, repeated-command, and unauthorized-caregiver cases to keep one authoritative timer state, preserve stable step and occurrence IDs, never mark completion or award scores from elapsed time alone, avoid duplicate reminders, and expose no child details in diagnostics.

- Document reactivating a previously retired step for future routine occurrences without rewriting history; use synthetic same-name, renamed-step, completed-history, scored-history, dependent-step, reminder-queued, concurrent-edit, repeated-request, and unauthorized-caregiver cases to require a reviewed effective boundary, preserve the historical step identity while creating future occurrences exactly once, keep past completions and scores unchanged, avoid duplicate reminders, and expose no child details in diagnostics.

- Document resetting an optional step timer without marking the step incomplete or complete; use synthetic active-timer, paused-timer, expired-timer, already-reset, app-restart, concurrent-device, duration-edited, repeated-command, and unauthorized-caregiver cases to require an explicit reviewed action, preserve stable step and occurrence IDs, clear elapsed timer state exactly once, keep completion history and scores unchanged, avoid duplicate reminders, and expose no child details in diagnostics.

- Document updates to a shared routine template after household copies already exist; use synthetic unchanged-copy, opted-in-update, declined-update, locally-edited-copy, archived-copy, completed-history, concurrent-update, repeated-request, and unauthorized-caregiver cases to preview a field-level change set, apply only explicitly approved future template fields, preserve stable local routine and occurrence IDs, never overwrite local history, scores, notes, or reminders already sent, and expose no child details in diagnostics.

- Document validation of imported routine definitions before they become active; use synthetic valid, duplicate-step-ID, missing-reference, dependency-cycle, invalid-timezone, unsupported-version, oversized-input, partial-upload, repeated-import, and unauthorized-caregiver cases to stage and preview one normalized routine, reject the import atomically on ambiguity, create no occurrences or reminders before approval, preserve existing routines and history unchanged, and expose no child details or imported content in diagnostics.

- Document exporting a routine definition for reuse without exporting child history; use synthetic empty-routine, multi-step, optional-step, dependency-order, localized-label, archived-routine, concurrent-edit, repeated-request, and unauthorized-caregiver cases to include only reviewed reusable structure, preserve stable schema versioning without child or household identifiers, exclude completions, scores, notes, and reminder history, produce one deterministic artifact, and expose no exported content in diagnostics.

- Document reordering steps within a routine without changing step identity or history; use synthetic move-first, move-last, adjacent-swap, optional-step, dependent-step, completed-occurrence, reminder-queued, concurrent-edit, repeated-request, and unauthorized-caregiver cases to preview and apply one valid future order, preserve stable step and occurrence IDs, keep completed history and scores unchanged, avoid duplicate reminders, and expose no child details in diagnostics.

- Document archiving a routine so that no new occurrences are generated while history remains available; use synthetic unused-routine, active-occurrence, completed-history, scored-history, reminder-queued, already-archived, concurrent-edit, repeated-request, and unauthorized-caregiver cases to require an explicit reviewed effective boundary, preserve stable routine, step, and occurrence IDs, cancel future reminders exactly once, keep past completions and scores unchanged, and expose no child details in diagnostics.

- Document restoring an archived routine for future use without recreating past occurrences; use synthetic no-history, completed-history, scored-history, locally-edited, reminder-queued, already-active, concurrent-edit, repeated-request, and unauthorized-caregiver cases to require a reviewed effective boundary, preserve stable routine and step IDs, generate future occurrences exactly once, keep past completions and scores unchanged, avoid duplicate reminders, and expose no child details in diagnostics.

- Document temporarily pausing a routine without archiving it or rewriting history; use synthetic one-day, date-range, open-ended, active-occurrence, completed-history, reminder-queued, overlapping-pause, concurrent-edit, repeated-request, and unauthorized-caregiver cases to require a reviewed effective interval, suppress only future occurrences and reminders within that interval, preserve stable routine and step IDs plus past completions and scores, resume exactly once, and expose no child details in diagnostics.

- Document skipping one future routine occurrence without pausing or editing the routine; use synthetic next-occurrence, later-occurrence, already-completed, reminder-queued, dependent-steps, already-skipped, concurrent-edit, repeated-request, and unauthorized-caregiver cases to require an explicit reviewed occurrence identity, suppress that occurrence and its pending reminders exactly once, preserve stable routine and step IDs plus all other occurrences, keep history and scores unchanged, and expose no child details in diagnostics.

- Document rescheduling one future routine occurrence without changing the recurring template; use synthetic earlier, later, cross-midnight, timezone-boundary, reminder-queued, already-completed, dependent-steps, concurrent-edit, repeated-request, and unauthorized-caregiver cases to require an explicit reviewed occurrence identity and target time, move only that occurrence and its pending reminders exactly once, preserve stable routine, step, and occurrence IDs plus all other schedule entries, keep history and scores unchanged, and expose no child details in diagnostics.

- Document restoring a previously skipped future occurrence without recreating or duplicating it; use synthetic still-future, reminder-was-cancelled, reminder-window-passed, routine-paused, routine-archived, already-restored, concurrent-edit, repeated-request, and unauthorized-caregiver cases to require the same stable occurrence identity, restore only when current routine state permits it, schedule pending reminders at most once, preserve all other occurrences plus history and scores, and expose no child details in diagnostics.

- Document changing the household display locale without rewriting routine structure or history; use synthetic supported-locale, unsupported-locale, partial-translation, custom-labels, reminder-queued, active-occurrence, concurrent-edit, repeated-request, and unauthorized-caregiver cases to update only reviewed interface and future system-generated text, preserve user-entered labels plus stable routine, step, and occurrence IDs, keep past completions and scores unchanged, avoid duplicate reminders, and expose no child details in diagnostics.

- Document caregiver permission revocation or role reduction while a routine edit is in progress; use synthetic revoked-before-save, revoked-after-preview, owner-to-viewer, household-removed, active-timer, reminder-queued, concurrent-authorized-edit, repeated-save, and stale-session cases to recheck current authorization at commit time, reject unauthorized writes atomically, preserve stable routine, step, and occurrence IDs plus history and scores, avoid duplicate reminders, and expose no child or caregiver details in diagnostics.

- Document editing a shared instruction note attached to a routine step without changing completion semantics; use synthetic add-note, edit-note, clear-note, localized-note, oversized-note, completed-step, reminder-queued, concurrent-edit, repeated-request, and unauthorized-caregiver cases to update one reviewed future-facing instruction, preserve stable routine, step, and occurrence IDs, never copy private caregiver notes into shared text, keep past completions and scores unchanged, avoid duplicate reminders, and expose no note or child content in diagnostics.

- Document changing which authorized caregivers receive future routine reminders; use synthetic add-recipient, remove-recipient, owner-only, multiple-recipients, recipient-revoked, reminder-queued, concurrent-edit, repeated-request, and unauthorized-caregiver cases to require an explicit reviewed recipient set, apply it only to future unsent reminders, preserve stable routine, step, and occurrence IDs plus history and scores, never expose one caregiver's private contact details to another, avoid duplicate sends, and expose no child or caregiver details in diagnostics.

- Document adding, changing, or removing prerequisites between routine steps without rewriting history; use synthetic add-dependency, remove-dependency, reorder-compatible, direct-cycle, indirect-cycle, completed-occurrence, active-occurrence, reminder-queued, concurrent-edit, repeated-request, and unauthorized-caregiver cases to validate one acyclic future step graph before commit, preserve stable routine, step, and occurrence IDs, keep past completions and scores unchanged, avoid duplicate reminders, and expose no child details in diagnostics.

- Document transferring routine ownership between authorized caregivers without changing child history; use synthetic current-owner, eligible-new-owner, viewer-ineligible, outgoing-owner-removed, active-occurrence, reminder-queued, concurrent-edit, repeated-request, and unauthorized-caregiver cases to require explicit confirmation from currently authorized roles, update one stable ownership record atomically, preserve routine, step, and occurrence IDs plus completions and scores, revalidate future reminder recipients without duplicate sends, and expose no child or caregiver details in diagnostics.

- Document reverting one recent routine edit without restoring an entire historical snapshot; use synthetic label-change, step-order-change, reminder-change, dependency-change, later-edit-present, completed-occurrence, active-occurrence, repeated-request, and unauthorized-caregiver cases to preview the inverse field-level change against current state, reject conflicts atomically, preserve stable routine, step, and occurrence IDs plus completions and scores, never resurrect deleted private notes or duplicate reminders, and expose no child or history content in diagnostics.

- Document unsaved routine-edit drafts separately from committed routine state; use synthetic new-draft, autosaved-draft, discard-draft, expired-draft, app-restart, concurrent-committed-edit, preview-only, repeated-save, and unauthorized-caregiver cases to bind a draft to one authorized editor and base version, show a field-level conflict preview before commit, never generate occurrences or reminders from draft content, preserve stable committed routine, step, and occurrence IDs plus history and scores, and expose no child or draft content in diagnostics.

- Document changing a routine recurrence pattern without recreating historical occurrences; use synthetic daily-to-weekly, weekly-to-daily, selected-weekdays, interval-change, start-boundary, end-boundary, active-occurrence, reminder-queued, concurrent-edit, repeated-request, and unauthorized-caregiver cases to preview one reviewed future schedule, preserve stable routine and step IDs plus completed occurrence history and scores, create or cancel only future occurrences after the effective boundary, avoid duplicate reminders, and expose no child details in diagnostics.

- Document date-specific exceptions to a recurring routine without changing its base recurrence rule; use synthetic skip-date, added-one-off-date, holiday-range, duplicate-exception, past-date, timezone-boundary, active-occurrence, reminder-queued, concurrent-edit, repeated-request, and unauthorized-caregiver cases to preview one reviewed exception set, create or suppress only affected future occurrences after the effective boundary, preserve stable routine and step IDs plus completed history and scores, avoid duplicate reminders, and expose no child details in diagnostics.

- Document caregiver invitation expiry and acceptance without granting access from stale or replayed links; use synthetic active, expired, revoked, already-accepted, wrong-household, role-changed, repeated-request, concurrent-revocation, timezone-boundary, and unauthorized-actor cases to validate one reviewed invitation state at acceptance time, grant only the current approved role, preserve household and routine history, keep the operation idempotent, and expose no child, caregiver, token, or household details in diagnostics.

- Document resending or replacing a pending caregiver invitation without leaving multiple usable links; use synthetic pending, expired, revoked, already-accepted, role-updated, wrong-household, repeated-resend, concurrent-acceptance, delivery-failure, and unauthorized-actor cases to invalidate the superseded invitation before issuing one reviewed replacement, preserve household and routine history, grant no access until authoritative acceptance, keep retries idempotent, and expose no child, caregiver, token, or household details in diagnostics.

- Document declining or cancelling a pending caregiver invitation without changing existing household access; use synthetic pending, expired, already-revoked, already-accepted, repeated-decline, concurrent-acceptance, wrong-household, role-changed, delivery-pending, and unauthorized-actor cases to transition only the reviewed invitation, preserve current caregiver roles plus household and routine history, issue no replacement implicitly, keep retries idempotent, and expose no child, caregiver, token, or household details in diagnostics.

- Document rate limits and abuse controls for caregiver invitation creation and resend operations; use synthetic normal-use, rapid-repeat, many-recipients, repeated-delivery-failure, expired-invitation, accepted-invitation, concurrent-request, limit-boundary, cooldown-complete, and unauthorized-actor cases to enforce one reviewed household-scoped policy without revealing whether an address or account exists, preserve valid invitations plus household and routine history, issue no extra links on retry, and expose no child, caregiver, token, address, or household details in diagnostics.

- Document changing or correcting the delivery destination for a pending caregiver invitation; use synthetic verified-destination, unverified-destination, typo-correction, different-recipient, expired, revoked, already-accepted, repeated-change, concurrent-acceptance, and unauthorized-actor cases to invalidate the prior link before sending one reviewed replacement, reveal no account-existence signal, preserve household and routine history, grant no access until authoritative acceptance, keep retries idempotent, and expose no child, caregiver, token, address, destination, or household details in diagnostics.

- Document retention and cleanup of expired, revoked, declined, and accepted caregiver invitations without removing household audit history; use synthetic pending, recently-expired, retention-expired, accepted, revoked, declined, replacement-issued, cleanup-restart, repeated-cleanup, and legal-hold cases to remove only reviewed token-bearing artifacts after their lifecycle ends, preserve minimal non-sensitive transition evidence plus household and routine history, keep cleanup idempotent, and expose no child, caregiver, token, address, destination, or household details in diagnostics.

- Document reminders for pending caregiver invitations without extending or duplicating their validity; use synthetic pending, near-expiry, expired, revoked, declined, already-accepted, delivery-failure, repeated-reminder, quiet-hours, concurrent-acceptance, and unauthorized-actor cases to send only one reviewed reminder for the current invitation state, preserve the original expiry and role, reveal no account-existence signal, keep retries idempotent, and expose no child, caregiver, token, address, destination, or household details in diagnostics.

- Document optional household-owner approval for caregiver invitations before access is granted; use synthetic approval-not-required, approval-pending, approved, rejected, expired, revoked, role-changed, concurrent-acceptance, repeated-approval, owner-unavailable, and unauthorized-actor cases to validate one reviewed invitation and approval state at the grant boundary, preserve existing caregiver roles plus household and routine history, issue no replacement implicitly, keep retries idempotent, and expose no child, caregiver, approver, token, destination, or household details in diagnostics.

- Document invitation localization and language fallback without changing the approved role, household, or expiry; use synthetic household-locale, recipient-locale, unsupported-locale, missing-translation, right-to-left, locale-changed-after-send, resend, concurrent-acceptance, and unauthorized-actor cases to render one reviewed content-equivalent invitation from the current invitation state, never infer language from sensitive profile data or create a new token solely for formatting, keep retries idempotent, and expose no child, caregiver, locale, token, destination, or household details in diagnostics.

- Document caregiver account merges without transferring invitation authority or household access implicitly; use synthetic same-person-reviewed, unrelated-accounts, pending-invitation, accepted-invitation, conflicting-roles, multiple-households, subscription-mismatch, concurrent-acceptance, repeated-merge, rollback, and unauthorized-actor cases to require one explicit identity decision, preserve household and routine history plus least-privilege roles, invalidate superseded tokens where reviewed, keep retries idempotent, and expose no child, caregiver, account, token, destination, subscription, or household details in diagnostics.

- Document caregiver invitation acceptance from a new device or session without binding access to unverified device signals; use synthetic known-session, new-session, expired-session, replayed-link, concurrent-acceptance, already-accepted, revoked, role-changed, step-up-confirmation-required, confirmation-failed, and unauthorized-actor cases to validate the current invitation and one reviewed confirmation policy at the grant boundary, preserve household and routine history plus least-privilege roles, keep retries idempotent, and expose no child, caregiver, account, device, session, token, destination, or household details in diagnostics.

- Document household notifications after caregiver invitation acceptance without exposing invitation tokens or child details; use synthetic accepted, already-accepted, expired, revoked, role-changed, notification-delayed, delivery-failed, duplicate-worker, household-notification-disabled, and unauthorized-actor cases to notify only reviewed current household members about the authoritative role grant, preserve household and routine history, avoid reopening or extending the invitation, keep delivery idempotent, and expose no child, caregiver, recipient, account, token, destination, or household details in diagnostics.

- Document channel selection and fallback for invitation-acceptance household notifications; use synthetic in-app-preferred, Telegram-preferred, email-preferred, channel-disabled, destination-unverified, delivery-failure, duplicate-worker, quiet-hours, preference-changed, and unauthorized-actor cases to deliver one content-equivalent non-sensitive notice through the currently reviewed channel, never reveal invitation tokens or child details or fall back to an unverified destination, preserve household and routine history, keep delivery idempotent, and expose no child, caregiver, recipient, channel, token, destination, or household details in diagnostics.

- Document versioning of invitation-acceptance notification templates without changing the authoritative role grant; use synthetic current-template, queued-old-template, corrected-template, missing-translation, locale-change, channel-change, duplicate-worker, delayed-delivery, resend-request, and unauthorized-editor cases to bind each notice to one reviewed content version and current non-sensitive household event, never regenerate invitation tokens or include child details because a template changes, preserve household and routine history, keep delivery idempotent, and expose no child, caregiver, recipient, locale, channel, template, token, destination, or household details in diagnostics.

- Document delivery receipts and acknowledgements for invitation-acceptance household notifications without treating them as access-control state; use synthetic delivered, read, failed, delayed, duplicate, unknown-recipient, channel-mismatch, preference-changed, notification-disabled, and unauthorized-actor cases to update only the reviewed notification record, never grant, revoke, extend, or reopen caregiver access from a receipt, preserve the authoritative role grant plus household and routine history, keep processing idempotent, and expose no child, caregiver, recipient, channel, receipt, token, destination, or household details in diagnostics.

- Document household notifications when an existing caregiver role is reduced or removed without exposing child details; use synthetic role-downgraded, access-removed, unchanged-role, owner-protected, pending-invitation, notification-delayed, delivery-failed, duplicate-worker, household-notification-disabled, and unauthorized-actor cases to notify only reviewed current household members about the authoritative access change, never apply or reverse permissions from notification state, preserve household and routine history, keep delivery idempotent, and expose no child, caregiver, recipient, role, destination, account, or household details in diagnostics.

- Document caregiver account suspension and restoration separately from household role changes; use synthetic active-account, suspended-account, restored-account, role-already-removed, pending-invitation, multiple-households, active-session, delayed-worker, duplicate-event, and unauthorized-actor cases to deny access from the authoritative account state while preserving reviewed household roles for an explicit restoration decision, never delete child or routine history or restore access from notification state, keep transitions idempotent, and expose no child, caregiver, account, session, role, destination, or household details in diagnostics.

- Document invalidation of active caregiver sessions after role reduction, access removal, or account suspension; use synthetic no-active-session, one-session, multiple-devices, stale-session, offline-device, refresh-token-race, delayed-worker, duplicate-event, role-restored, and unauthorized-actor cases to revoke only sessions covered by the authoritative access change, never delete household or routine history or restore access from a cached session, require fresh authorization after an explicit restoration, keep revocation idempotent, and expose no child, caregiver, account, session, token, device, role, or household details in diagnostics.

- Document non-sensitive forced-sign-out notifications after caregiver session invalidation; use synthetic immediate-delivery, delayed-delivery, offline-device, multiple-devices, duplicate-worker, stale-session, role-restored, account-restored, notifications-disabled, and unauthorized-actor cases to explain only that fresh authorization is required under the authoritative access state, never include child details, tokens, role history, or household activity or restore access from delivery state, keep notifications idempotent, and expose no child, caregiver, account, session, token, device, destination, role, or household details in diagnostics.

- Document a caregiver-facing active-session inventory and explicit sign-out controls without exposing device fingerprints; use synthetic current-session, second-session, stale-session, expired-session, unknown-session, offline-session, sign-out-one, sign-out-all-others, duplicate-request, and unauthorized-actor cases to show only reviewed coarse session metadata and revoke exactly the selected authoritative sessions, never reveal tokens, precise locations, network addresses, or another caregiver's sessions, preserve household and routine history, keep revocation idempotent, and expose no child, caregiver, account, session, token, device, network, or household details in diagnostics.

- Document idle and absolute lifetime limits for caregiver sessions and refresh credentials; use synthetic active-recent, idle-expired, absolute-expired, refresh-near-expiry, refresh-expired, clock-skew, offline-device, concurrent-refresh, duplicate-worker, and unauthorized-actor cases to require fresh authentication whenever the authoritative lifetime boundary is crossed, never extend access from notification delivery, cached activity, or a stale refresh response, preserve household and routine history, keep expiry processing idempotent, and expose no child, caregiver, account, session, token, device, timestamp, network, or household details in diagnostics.

- Document refresh-credential rotation and reuse detection for caregiver sessions; use synthetic first-refresh, valid-rotated-refresh, old-token-reuse, concurrent-refresh-race, copied-token-reuse, expired-family, revoked-family, offline-device, duplicate-response, and unauthorized-actor cases to invalidate the affected authoritative credential family under one reviewed policy and require fresh authentication, never expose tokens or revoke unrelated caregivers solely from an ambiguous race, preserve household and routine history, keep handling idempotent, and expose no child, caregiver, account, session, token, device, timestamp, network, or household details in diagnostics.

- Document recent or step-up authentication for sensitive household and caregiver actions; use synthetic fresh-authentication, stale-authentication, role-change, ownership-transfer, session-sign-out-all, invitation-revoke, billing-view, routine-edit, offline-device, duplicate-request, and unauthorized-actor cases to require a fresh reviewed authentication boundary only for configured high-impact operations, never accept notification delivery, cached activity, or possession of an invitation as proof of reauthentication, preserve household and routine history, keep challenges idempotent, and expose no child, caregiver, account, session, token, device, action, billing, or household details in diagnostics.

- Document a reviewed concurrent-session limit for caregiver accounts without exposing device fingerprints; use synthetic below-limit, at-limit, above-limit, new-session-with-oldest-expiry, new-session-rejected, current-session-protected, stale-session, offline-session, concurrent-login-race, and unauthorized-actor cases to apply one explicit policy against authoritative session state, never revoke another caregiver's sessions or choose by device fingerprint, preserve household and routine history, keep admission and revocation idempotent, and expose no child, caregiver, account, session, token, device, timestamp, network, or household details in diagnostics.

- Document rate limits and abuse handling for recent-authentication challenges without locking out unrelated household members; use synthetic first-failure, repeated-failure, successful-retry, cooldown-active, cooldown-expired, concurrent-devices, copied-session, offline-device, duplicate-response, and unauthorized-actor cases to apply one reviewed account-scoped challenge policy with a safe recovery path, never reveal whether a caregiver or destination exists or extend access from a failed challenge, preserve household and routine history, keep counters idempotent, and expose no child, caregiver, account, session, token, device, destination, network, challenge, or household details in diagnostics.

- Document a caregiver-visible recent security activity view for authentication and session changes without exposing sensitive telemetry; use synthetic login-success, login-failure, step-up-success, step-up-failure, session-created, session-revoked, refresh-reuse-detected, password-changed, duplicate-event, and unauthorized-viewer cases to show only reviewed coarse event type, approximate time, and current-account relevance, never reveal tokens, precise locations, network addresses, device fingerprints, or another caregiver's activity, preserve household and routine history, keep event ingestion idempotent, and expose no child, caregiver, account, session, token, device, network, challenge, or household details in diagnostics.

- Document non-sensitive alerts for newly created caregiver sessions and unusual account activity; use synthetic familiar-session, first-new-session, concurrent-session, restored-session, refresh-only-event, failed-login-burst, delayed-delivery, duplicate-worker, notifications-disabled, and unauthorized-actor cases to notify only the affected authoritative account through a reviewed verified channel, never include child details, tokens, precise location, network address, device fingerprint, or another caregiver's activity or treat delivery as access control, preserve household and routine history, keep alerts idempotent, and expose no child, caregiver, account, session, token, device, destination, network, or household details in diagnostics.

- Document acknowledgement and dismissal of caregiver security alerts without changing the underlying security event; use synthetic unread-alert, read-alert, dismissed-alert, duplicate-acknowledgement, stale-alert, alert-for-other-account, session-already-revoked, delayed-worker, notifications-disabled, and unauthorized-actor cases to update only the affected account's reviewed presentation state, never restore access, clear risk state, delete audit history, or reveal another caregiver's activity because an alert is read or dismissed, preserve household and routine history, keep processing idempotent, and expose no child, caregiver, account, session, token, device, destination, network, alert, or household details in diagnostics.

- Document retention, expiry, and cleanup of caregiver security-activity records separately from household and routine history; use synthetic within-retention, retention-expired, active-investigation, account-export-pending, legal-hold, duplicate-event, delayed-cleanup, partial-cleanup, policy-version-change, and unauthorized-actor cases to remove only records covered by one reviewed authoritative policy, never delete active access-control state, household history, or another caregiver's records or imply that alert dismissal shortens retention, keep cleanup idempotent, and expose no child, caregiver, account, session, token, device, destination, network, event, hold, or household details in diagnostics.

- Document privacy-safe export of a caregiver's own security activity without exposing household or other-account data; use synthetic empty-history, current-events, expired-events, paginated-history, duplicate-event, export-retry, active-investigation, account-export-pending, mixed-household-events, and unauthorized-actor cases to include only reviewed event types and coarse timestamps retained for the authoritative account, never export tokens, precise locations, network addresses, device fingerprints, child details, or another caregiver's activity, preserve household and routine history, keep exports idempotent, and expose no child, caregiver, account, session, token, device, network, event, export, or household details in diagnostics.

- Document expiry, download limits, and revocation of caregiver security-activity exports; use synthetic fresh-link, expired-link, first-download, repeated-download, revoked-link, replaced-export, partial-download, delayed-generation, account-suspended, and unauthorized-actor cases to deliver only the reviewed export for the authoritative account through a short-lived bounded mechanism, never expose another caregiver's history, extend retention, or restore access because an export exists, preserve household and routine history, keep generation and revocation idempotent, and expose no child, caregiver, account, session, token, device, network, event, export, destination, or household details in diagnostics.

- Document caregiver security-alert channel preferences and verified-channel fallback without weakening account protection; use synthetic primary-channel-available, primary-channel-unverified, primary-delivery-failed, verified-fallback-available, no-verified-fallback, notifications-disabled, delayed-delivery, duplicate-worker, preference-changed-mid-flight, and unauthorized-actor cases to send at most one reviewed non-sensitive alert through an eligible destination, never disclose child or household details, silently enroll a new destination, or treat alert delivery as access control, preserve household and routine history, keep routing idempotent, and expose no child, caregiver, account, session, token, device, destination, network, alert, or household details in diagnostics.

- Document correction and supersession of an erroneous caregiver security alert without deleting the underlying security event; use synthetic wrong-event-label, incorrect-approximate-time, delivery-to-valid-account, delivery-to-wrong-account-blocked, duplicate-correction, correction-after-dismissal, stale-alert, event-still-under-review, delayed-worker, and unauthorized-actor cases to publish one reviewed linked correction only to the affected authoritative account, never erase audit history, restore access, reveal another caregiver's activity, or imply that a correction resolves account risk, preserve household and routine history, keep processing idempotent, and expose no child, caregiver, account, session, token, device, destination, network, alert, or household details in diagnostics.

- Document temporary suppression and later reconciliation of caregiver security alerts during an active account-recovery review; use synthetic recovery-started, verified-recovery, rejected-recovery, alert-before-review, alert-during-review, high-severity-alert, delayed-worker, duplicate-alert, recovery-expired, and unauthorized-actor cases to hold only explicitly eligible non-urgent notifications under one reviewed policy while preserving authoritative security events, never suppress access-control actions, silently discard alerts, reveal child or household details, or notify an unverified destination, preserve household and routine history, keep reconciliation idempotent, and expose no child, caregiver, account, session, token, device, destination, recovery, alert, or household details in diagnostics.

- Document generation, use, rotation, and revocation of one-time caregiver account-recovery codes; use synthetic fresh-code, valid-use, duplicate-use, expired-code, revoked-code, rotated-set, partial-set-loss, concurrent-use, recovery-already-complete, and unauthorized-actor cases to restore access only after one reviewed authoritative verification path, never store plaintext codes, reveal whether an account exists, grant household access from a code alone, or invalidate unrelated caregivers, preserve household and routine history, keep redemption idempotent, and expose no child, caregiver, account, recovery, code, session, device, destination, or household details in diagnostics.

- Document expiry, cancellation, and single-use binding of caregiver account-recovery sessions; use synthetic session-created, challenge-completed, session-expired, user-cancelled, support-cancelled, recovery-code-rotated, concurrent-session, session-from-other-device, completion-after-expiry, and unauthorized-actor cases to allow recovery only within one reviewed authoritative session boundary, never extend expiry silently, transfer proof between sessions, reveal whether an account exists, or grant household access from partial progress, preserve household and routine history, keep completion and cancellation idempotent, and expose no child, caregiver, account, recovery, session, challenge, device, destination, or household details in diagnostics.

- Document rate limits and abuse handling for caregiver account-recovery attempts without locking out unrelated household members; use synthetic first-attempt, repeated-invalid-proof, valid-retry, cooldown-active, cooldown-expired, concurrent-sessions, rotated-code, delayed-worker, duplicate-request, and unauthorized-actor cases to apply one reviewed account-scoped recovery policy with a safe support path, never reveal whether an account exists, extend a recovery session from failed proof, invalidate another caregiver, or block routine household access solely from recovery traffic, preserve household and routine history, keep counters idempotent, and expose no child, caregiver, account, recovery, session, code, device, destination, network, or household details in diagnostics.

- Document non-sensitive notification of completed or rejected caregiver account recovery to previously verified channels; use synthetic successful-recovery, rejected-recovery, cancelled-recovery, expired-recovery, channel-changed-during-review, prior-channel-unavailable, duplicate-worker, delayed-delivery, another-caregiver-unaffected, and unauthorized-actor cases to send at most one reviewed status notice without child or household details, never include recovery proof, codes, session tokens, precise device or network data, or let delivery determine access, preserve household and routine history, keep notification idempotent, and expose no child, caregiver, account, recovery, session, code, device, destination, network, or household details in diagnostics.

- Document post-recovery revocation of pre-existing caregiver sessions and refresh-credential families; use synthetic successful-recovery, rejected-recovery, current-recovery-session, old-browser-session, offline-mobile-session, concurrent-refresh, already-revoked-family, another-caregiver-session, duplicate-completion, and unauthorized-actor cases to invalidate only the recovered account's prior authoritative credentials under one reviewed boundary while preserving the newly established session, never revoke unrelated caregivers, rely on notification delivery as revocation, or expose token or device details, preserve household and routine history, keep revocation idempotent, and expose no child, caregiver, account, recovery, session, token, device, destination, or household details in diagnostics.

- Document role restoration after caregiver account recovery independently from authentication success; use synthetic unchanged-caregiver-role, previously-suspended-role, removed-caregiver, expired-invitation, transferred-household-ownership, pending-role-review, duplicate-completion, stale-role-cache, another-caregiver-unaffected, and unauthorized-actor cases to restore only the current authoritative household role under one reviewed policy, never recreate removed membership, reverse an ownership transfer, accept cached permissions, or expose another caregiver's role history, preserve household and routine history, keep reconciliation idempotent, and expose no child, caregiver, account, recovery, role, invitation, session, device, or household details in diagnostics.

- Document a caregiver-visible recovery review entry after account-recovery completion, rejection, cancellation, or expiry; use synthetic completed-recovery, rejected-recovery, user-cancelled, support-cancelled, expired-session, role-not-restored, sessions-revoked, duplicate-event, delayed-event, and unauthorized-viewer cases to show only a reviewed coarse outcome and approximate time to the affected authoritative account, never expose proof factors, codes, tokens, precise device or network data, support notes, or another caregiver's activity, preserve household and routine history, keep event ingestion idempotent, and expose no child, caregiver, account, recovery, session, code, device, network, reviewer, or household details in diagnostics.

- Document retention, minimization, and cleanup of caregiver account-recovery artifacts separately from household and routine history; use synthetic active-session, completed-recovery, rejected-recovery, cancelled-recovery, expired-session, evidence-within-review-window, review-window-expired, active-security-investigation, duplicate-cleanup, and unauthorized-actor cases to retain only one reviewed minimum status and audit linkage for the required period, never retain plaintext codes, challenge answers, tokens, precise device or network data, or delete active evidence prematurely, preserve household and routine history, keep cleanup idempotent, and expose no child, caregiver, account, recovery, session, code, evidence, device, network, or household details in diagnostics.

- Document localization and accessibility of caregiver account-recovery instructions without changing verification strength; use synthetic supported-language, unsupported-language, language-change-mid-session, right-to-left-layout, screen-reader-flow, larger-text, voice-instructions-unavailable, plain-text-fallback, expired-session, and unauthorized-actor cases to present one reviewed equivalent recovery path with clear status and error wording, never reveal whether an account exists, weaken proof requirements for a locale, expose child or household details, or embed secrets in translated text, preserve household and routine history, keep challenges idempotent, and expose no child, caregiver, account, recovery, session, code, language, accessibility-setting, device, or household details in diagnostics.

- Document a privacy-preserving support handoff for caregiver account-recovery cases that cannot complete automatically; use synthetic proof-exhausted, accessibility-blocker, verified-channel-unavailable, support-requested, support-declined, duplicate-handoff, expired-session, reviewer-assigned, reviewer-unavailable, resolved-without-access, and unauthorized-actor cases to create only one reviewed opaque case reference with the minimum coarse status, never transfer proof factors, codes, tokens, child or household details, precise device or network data, or grant access from the handoff itself, preserve household and routine history, keep case creation and closure idempotent, and expose no child, caregiver, account, recovery, session, case, reviewer, device, network, or household details in diagnostics.

- Document coarse support-case status and controlled reviewer reassignment for caregiver account-recovery handoffs; use synthetic queued-case, assigned-reviewer, reviewer-unavailable, approved-reassignment, unapproved-reassignment, duplicate-event, stale-status, case-cancelled, case-closed, expired-recovery-session, and unauthorized-viewer cases to show the affected account only a reviewed non-sensitive state and keep one authoritative case owner, never reveal reviewer identity, internal notes, proof factors, child or household details, precise device or network data, or let reassignment grant access, preserve household and routine history, keep status changes idempotent, and expose no child, caregiver, account, recovery, session, case, reviewer, device, network, or household details in diagnostics.

- Document a bounded appeal path for rejected caregiver account-recovery decisions without reusing prior proof; use synthetic appeal-requested, appeal-declined, eligible-rejection, ineligible-expiry, new-proof-required, prior-proof-unavailable, duplicate-appeal, appeal-window-expired, independent-reviewer-assigned, decision-upheld, decision-reversed, and unauthorized-actor cases to open at most one reviewed appeal tied to the affected account's coarse outcome, never reveal rejection rules, copy proof factors or support notes, bypass current verification, expose child or household details, or let appeal submission grant access, preserve household and routine history, keep appeal transitions idempotent, and expose no child, caregiver, account, recovery, appeal, case, reviewer, device, network, or household details in diagnostics.

- Document non-sensitive notification of caregiver account-recovery appeal milestones to previously verified channels; use synthetic appeal-opened, review-started, more-proof-required, appeal-withdrawn, decision-upheld, decision-reversed, channel-changed-during-review, prior-channel-unavailable, duplicate-delivery, delayed-delivery, and unauthorized-actor cases to send at most one reviewed coarse status notice per milestone without child or household details, never include proof factors, rejection rules, reviewer identity, support notes, codes, tokens, or precise device or network data, never let delivery determine access, preserve household and routine history, keep notifications idempotent, and expose no child, caregiver, account, recovery, appeal, case, reviewer, device, destination, network, or household details in diagnostics.

- Document retention, minimization, and cleanup of caregiver account-recovery appeal artifacts separately from household and routine history; use synthetic active-appeal, withdrawn-appeal, upheld-decision, reversed-decision, appeal-window-open, appeal-window-expired, evidence-within-review-window, legal-hold-active, duplicate-cleanup, restored-backup, and unauthorized-actor cases to retain only one reviewed minimum status and audit linkage for the required period, never retain plaintext proof, codes, tokens, support notes, reviewer identity, precise device or network data, or delete active evidence prematurely, preserve household and routine history, keep cleanup idempotent, and expose no child, caregiver, account, recovery, appeal, case, reviewer, evidence, device, network, or household details in diagnostics.

- Document caregiver withdrawal or cancellation of an account-recovery appeal before final decision; use synthetic appeal-open, withdrawal-requested, withdrawal-confirmed, duplicate-withdrawal, withdrawal-after-decision, withdrawal-during-review, stale-client-state, concurrent-review-completion, notification-delayed, another-caregiver-unaffected, and unauthorized-actor cases to close only the affected authoritative appeal under one reviewed boundary, never erase required audit evidence, reopen the original recovery session, restore access, reveal reviewer activity, or alter another caregiver, preserve household and routine history, keep cancellation idempotent, and expose no child, caregiver, account, recovery, appeal, case, reviewer, device, destination, or household details in diagnostics.

- Document appeal review windows, inactivity expiry, and deadline communication for caregiver account recovery; use synthetic appeal-opened, review-window-active, deadline-approaching, more-proof-requested, extension-approved, extension-denied, inactivity-expired, decision-before-deadline, delayed-worker, duplicate-expiry, stale-client-state, and unauthorized-actor cases to apply one reviewed authoritative deadline and show only coarse status to the affected account, never extend a deadline silently, reveal reviewer workload or rejection rules, revive an expired recovery session, expose child or household details, or let timing alone grant access, preserve household and routine history, keep expiry transitions idempotent, and expose no child, caregiver, account, recovery, appeal, case, reviewer, deadline, device, or household details in diagnostics.

- Document localization and accessibility of caregiver account-recovery appeal instructions without changing review or verification strength; use synthetic supported-language, unsupported-language, language-change-mid-appeal, right-to-left-layout, screen-reader-flow, larger-text, plain-text-fallback, translated-deadline, translated-status, expired-appeal, and unauthorized-actor cases to present one reviewed equivalent appeal path with clear coarse status and deadlines, never reveal rejection rules, reviewer identity, proof factors, child or household details, weaken requirements for a locale, or embed secrets in translated text, preserve household and routine history, keep appeal transitions idempotent, and expose no child, caregiver, account, recovery, appeal, case, reviewer, language, accessibility-setting, device, or household details in diagnostics.

- Document concurrent and repeated caregiver account-recovery appeal requests against one authoritative decision; use synthetic first-appeal, duplicate-submit, second-device-submit, concurrent-submit, already-open-appeal, withdrawn-then-resubmitted, expired-window, decision-already-final, stale-client-state, delayed-worker, another-caregiver-unaffected, and unauthorized-actor cases to maintain at most one active reviewed appeal per eligible decision, never merge appeals across accounts, extend the appeal window from duplication, expose reviewer state, reopen an expired recovery session, or let concurrency grant access, preserve household and routine history, keep creation and deduplication idempotent, and expose no child, caregiver, account, recovery, appeal, case, reviewer, device, or household details in diagnostics.

- Document a caregiver-visible account-recovery appeal history with coarse milestones only; use synthetic appeal-opened, review-started, more-proof-requested, appeal-withdrawn, appeal-expired, decision-upheld, decision-reversed, duplicate-event, delayed-event, stale-client-cache, another-caregiver-unaffected, and unauthorized-viewer cases to show one reviewed ordered status timeline to the affected authoritative account, never expose proof factors, rejection rules, reviewer identity, support notes, precise device or network data, child or household details, or another caregiver's activity, preserve household and routine history, keep event ingestion idempotent, and expose no child, caregiver, account, recovery, appeal, case, reviewer, device, network, or household details in diagnostics.

- Document append-only correction of inaccurate caregiver-visible account-recovery appeal history entries; use synthetic wrong-coarse-status, wrong-approximate-time, duplicate-event, delayed-authoritative-event, correction-issued, correction-repeated, correction-for-unknown-entry, stale-client-cache, decision-unchanged, another-caregiver-unaffected, and unauthorized-actor cases to add one reviewed correction linked to the affected authoritative timeline entry, never rewrite or erase original audit events, expose proof factors, reviewer identity, support notes, precise device or network data, child or household details, or let a display correction change access, preserve household and routine history, keep correction ingestion idempotent, and expose no child, caregiver, account, recovery, appeal, case, reviewer, correction, device, network, or household details in diagnostics.

### Privacy-safe appeal summary export

If caregivers can export an appeal summary, keep it limited to coarse milestones such as submitted, acknowledged, decided, and closed. Require an explicit request from an affected caregiver, omit reviewer notes and child or household evidence, and issue a short-lived, single-purpose export rather than a reusable record bundle.

### Age-band transitions

When a child moves into a new activity age band, ask an authorized caregiver to confirm the change before adapting recommendations. Store only the minimum age-band state needed for planning, avoid exposing or inferring an exact birth date, preserve existing household permissions, and make the transition reversible if the profile was configured incorrectly.

### Lock-screen notification privacy

Keep push and lock-screen previews generic when they relate to a child profile, household routine, appeal, or saved activity. Reveal details only after the authorized caregiver opens the app, respect device-level preview settings, avoid names and sensitive context in notification payloads, and provide a clear option to disable these notifications.

### App-switcher snapshot privacy

Mask child names, household routines, appeal details, and generated activity content before the app enters the background or appears in the system app switcher. Restore the normal view only after the authorized session is active, avoid writing the snapshot to analytics or logs, and keep the protection effective during interrupted sign-in and device rotation.

### Clipboard and share-sheet privacy

Require an explicit caregiver action before copying or sharing generated activities, routines, or appeal summaries. Share only the selected redacted content, clear temporary clipboard data when the platform supports it, omit child and household identifiers, and never expose hidden notes or authorization tokens through previews or share extensions.

### Voice assistants and shortcuts

Voice assistants, shortcuts, and system search should expose only generic actions until an authorized caregiver unlocks the app. Do not place child names, household routines, generated stories, appeal details, or access tokens in invocation phrases, suggestions, spoken confirmations, or shortcut metadata; provide an option to disable integrations.

### Widget and Live Activity privacy

Home-screen widgets, lock-screen widgets, and Live Activities should display only generic planning status unless an authorized caregiver explicitly enables richer previews. Omit child names, household routines, generated content, appeal details, and deep-link tokens; refresh safely after logout and offer a clear way to disable each surface.

### Deep-link authorization

Validate every universal link, notification link, and custom URL against an allowlist before navigation. Require the active caregiver session again for child profiles, household settings, exports, or appeals; ignore unrecognized parameters, avoid placing sensitive data in URLs, and never let a link switch household context silently.

### Device-backup privacy

Exclude short-lived exports, cached appeal evidence, session tokens, notification payloads, and temporary generated content from device backups. Encrypt any necessary persisted preferences, restore them only into an authorized caregiver session, and clear obsolete local data after logout, profile removal, or household transfer.

### Background-refresh privacy

Background refresh and silent notifications should fetch only the minimum generic state needed to schedule authorized updates. Do not generate child-specific content, download appeal evidence, switch household context, or place sensitive fields in background payloads; cancel pending work after logout, permission loss, or profile removal.

### External input and dictation privacy

When external keyboards, dictation, speech recognition, or input-method extensions are active, keep child and household fields protected by normal authorization and redaction rules. Do not copy sensitive text into suggestions, telemetry, or reusable transcripts, and provide clear feedback before any microphone-backed input begins.

## Privacy check — print workflow

Print only content the authorized user explicitly selects after applying the same child-data redaction rules used for export. Exclude hidden notes, internal safety metadata, and unrelated household details; explain when the operating-system print service receives the document, and remove app-owned preview and spool files after completion, cancellation, timeout, or failure.

## Privacy check — screen capture and recording

When the operating system reports an active screenshot or screen-recording session, protect child names, schedules, location details, private notes, and safety-review content using the platform's supported obscuring controls. Do not attempt to bypass system capture indicators, clearly explain any hidden fields, restore the view after capture ends, and record no captured pixels or capture-session identifiers.

## Privacy check — system photo picker

Request only the photos or videos a parent explicitly selects through the operating-system picker, without broad library access when limited selection is available. Apply child-data redaction before analysis or export, strip unnecessary location and device metadata, avoid retaining picker thumbnails or rejected items, and remove app-owned temporary copies after completion, cancellation, timeout, or failure.

## Privacy check — calendar access

Request calendar permission only when a parent explicitly chooses to add or review an activity, and prefer event-scoped write access where the platform supports it. Show the exact title, time, notes, and reminder before saving; do not read unrelated calendars, infer household routines, or include child details by default, and remove app-owned draft data after cancellation or failure.

## Privacy check — contacts access

Request contact access only after a parent explicitly chooses a contact-based action, and prefer the operating system's single-contact picker over broad address-book permission. Show which name or delivery field will be used, do not import unrelated contacts or infer family relationships, avoid adding child notes to contact records, and remove app-owned contact drafts after cancellation, timeout, or failure.

## Privacy check — nearby-device permissions

Do not request Bluetooth or nearby-device access unless a parent explicitly starts a reviewed accessory feature that requires it. Explain the immediate purpose before the system prompt, avoid background scanning and device-name collection, keep child profiles and activity history independent of discovered hardware, and clear app-owned discovery state after completion, cancellation, timeout, permission denial, or disconnect.

## Privacy check — reminder permissions

Request reminder access only after a parent explicitly chooses to create or manage a reminder, and prefer item-scoped write access where supported. Show the exact title, date, notes, recurrence, and notification behavior before saving; omit child names and private context by default, do not read unrelated lists, and remove app-owned drafts after cancellation, denial, timeout, or failure.

## Privacy check — motion and fitness access

Do not request motion or fitness sensor access unless a parent explicitly starts a reviewed activity feature that requires it. Explain the immediate purpose before the system prompt, prefer an on-device derived result over raw samples, keep child profiles independent of sensor history, and clear app-owned motion data after completion, cancellation, timeout, permission denial, or feature disablement.

## Privacy check — camera access

Request camera permission only after a parent explicitly starts a reviewed capture feature, and keep the preview local until the user confirms a specific image. Do not record in the background, retain rejected frames, infer identity, or include location and device metadata by default; apply child-data redaction before analysis or export and remove app-owned temporary files after completion, cancellation, timeout, or denial.

## Privacy check — health-data access

Do not request Health data access unless a parent explicitly starts a reviewed wellness feature whose purpose cannot be met with manual input. Request only the minimum read or write types for that action, keep child profiles and activity suggestions independent of unrelated records, never infer diagnoses or family relationships, and remove app-owned health drafts after completion, cancellation, denial, timeout, or feature disablement.

## Privacy check — local-network access

Do not request local-network permission unless a parent explicitly starts a reviewed device-discovery or sharing feature that requires it. Explain the immediate purpose before the system prompt, limit discovery to the selected protocol and session, keep child profiles independent of host information, and clear app-owned addresses, service names, and discovery state after completion, cancellation, denial, timeout, or disconnect.

## Privacy check — media-library writes

Write an image or video to the system media library only after a parent explicitly confirms the exact redacted artifact and destination action. Request add-only permission where supported, omit child names, location, device, and hidden safety metadata by default, avoid scanning unrelated library items, and remove app-owned export files after success, cancellation, denial, timeout, or failure.

## Home data permission boundary

Core planning features must not request Home data or HomeKit access. Any future smart-home integration should be a separate, explicit opt-in with narrowly scoped permissions, a clear revocation path, and no inference about household membership, occupancy, or routines. Declining or revoking access must leave schedules, reminders, and existing family data fully usable.

## Focus status boundary

Core planning features must not require access to a user's Focus status or infer family availability from Do Not Disturb behavior. Notifications should respect operating-system delivery controls while schedules and reminders remain usable when Focus sharing is unavailable or disabled. Any future Focus-aware feature should be explicit, optional, reversible, and avoid storing historical Focus patterns.

## Screen Time permission boundary

Core planning features must not request Family Controls, Screen Time, or Managed Settings authorization. Any future parental-control integration should be a separate explicit opt-in, explain exactly which apps or schedules it can manage, and provide immediate revocation without deleting family plans. Declining access must leave ideas, routines, reminders, and existing child profiles fully usable.

## Bluetooth permission boundary

Core planning, stories, reminders, and activity ideas must not request Bluetooth access or scan for nearby devices. Any future accessory integration should be separately opt-in, explain the device data used, stop discovery when disabled, and avoid using proximity to infer attendance or household routines. Denying or revoking access must leave all existing family plans fully usable.

## Tracking authorization boundary

Core planning, stories, reminders, and activity ideas must not depend on App Tracking Transparency authorization or access an advertising identifier. Analytics should remain first-party, minimal, and disconnected from cross-app profiling, especially for child-related activity. Declining tracking must not reduce functionality, and any future advertising integration should require a separate privacy review and age-appropriate consent design.

## Critical Alerts boundary

Core reminders must not request Critical Alerts entitlement or bypass Focus and mute settings. If a future safety-specific feature has a legitimate need, it should undergo a separate product and privacy review, require explicit opt-in, use narrowly defined event types, and provide immediate revocation. Ordinary activities, stories, schedules, and parenting reminders must continue using standard notification delivery.

## Nearby Interaction boundary

Core planning, stories, reminders, and activity ideas must not request Nearby Interaction access or use Ultra Wideband ranging. Any future accessory feature should be separately opt-in, explain what proximity data is processed, stop ranging when disabled, and avoid inferring attendance, room presence, or household routines. Denying or revoking access must leave all existing family plans fully usable.

## Biometric authentication boundary

Core planning, stories, reminders, and activity ideas must not require Face ID, Touch ID, or other biometric enrollment. A future optional profile lock should use the operating system's authentication result without reading or storing biometric templates, provide a device-passcode fallback, and explain recovery behavior. Disabling biometrics must not delete family plans or expose child-related data.

## NFC permission boundary

Core planning, stories, reminders, and activity ideas must not request NFC access or start Core NFC scanning sessions. Any future tag-based activity feature should be separately opt-in, explain the tag data used, stop scanning immediately after the user action, and avoid using tag identifiers to track children or household routines. Denying or revoking access must leave all existing family plans fully usable.

## Contacts permission boundary

Core planning, stories, reminders, and activity ideas must not request Contacts access or read the device address book. A future family-invite feature should prefer a user-initiated system picker, process only the selected recipient, and avoid retaining unrelated names, numbers, email addresses, or relationship metadata. Denying or revoking access must leave all existing family plans fully usable.

## Network Extension boundary

Core planning, stories, reminders, and activity ideas must not request Network Extension privileges, install VPN configurations, or inspect device traffic. Any future connectivity feature should use ordinary outbound HTTPS and require a separate security and privacy review before introducing packet-tunnel or content-filter capabilities. Declining such access must leave all existing family plans fully usable.

## Sensitive Content Analysis boundary

Core planning, stories, reminders, and activity suggestions must not invoke Sensitive Content Analysis or inspect family photos, videos, or messages for intimate material. If a future safety feature genuinely needs such analysis, make it separately opt-in, process the minimum content on device where supported, explain retention clearly, and provide a fully functional path when access is unavailable or declined.

## Wallet entitlement boundary

Core planning, stories, reminders, and activity suggestions must not require Wallet access, enumerate passes, or create payment-related passes. If a future feature offers an optional event or membership pass, isolate it from family profiles, include only user-approved non-sensitive details, and require a separate entitlement and privacy review. Declining Wallet access must leave all existing planning features fully usable.

## CarPlay boundary

Core planning, stories, reminders, and activity suggestions must not require CarPlay access or present interaction-heavy experiences while driving. Any future in-car feature should be separately reviewed, limited to brief audio-first actions, avoid displaying family details, and respect platform driving-safety constraints. Declining or lacking CarPlay access must leave all existing planning features fully usable.

## App Intents boundary

Core planning, stories, reminders, and activity suggestions must remain fully usable without App Intents, Shortcuts, or voice-trigger integrations. Any future intent should expose only a narrow, user-invoked action, avoid returning private family details in system surfaces, confirm destructive changes, and use neutral placeholders in examples. Disabling the integration or removing donated shortcuts must not delete plans or change family profiles.

## Health Records boundary

Core planning, stories, reminders, and activity suggestions must not request access to clinical Health Records or use diagnoses, medications, or test results to personalize content. Any future health-related integration requires a separate privacy, safety, and regulatory review, explicit user initiation, strict data minimization, and a non-medical fallback. Declining access must leave all existing family planning features fully usable.

## Matter accessory boundary

Core planning, stories, reminders, and activity suggestions must not discover, commission, or control Matter accessories. Any future smart-home activity should be a separately reviewed opt-in integration with explicit household approval, narrow device scope, local-first processing where practical, and a clear disconnect path. Declining accessory access must leave all family plans and suggestions fully usable.

## Multicast networking boundary

Core planning, stories, reminders, and activity suggestions must not require multicast entitlements, advertise local services, or discover nearby devices. Synchronization and updates should use ordinary authenticated connections without scanning the household network. If a future companion-device feature needs multicast, make it separately opt-in, minimize retained topology, and ensure denial leaves all family planning features fully usable.

## System Extension boundary

Core planning, stories, reminders, and activity suggestions must not install or activate a System Extension, change network policy, or require administrator approval. All normal features should remain inside the signed application and its documented storage. If a future capability genuinely needs an extension, ship it as a separately reviewed opt-in component with clear removal steps, and ensure denial leaves family planning fully usable.

## DriverKit boundary

Core planning, stories, reminders, and activity suggestions must not install DriverKit extensions, communicate with custom hardware drivers, or require elevated device approval. Standard application APIs should cover all normal family experiences. If a future educational accessory needs DriverKit, make it a separately reviewed opt-in component with narrow device scope and ensure denial leaves planning fully usable.

## Background Assets boundary

Core planning, stories, reminders, and activity suggestions must not depend on privileged Background Assets downloads or silently fetch large content bundles. Optional offline packs should be user-initiated, integrity-checked, size-bounded, removable, and safe to postpone on constrained networks or storage. Disabling background downloads must leave existing plans and lightweight online features fully usable.

## Managed Settings boundary

Core planning, stories, reminders, and activity suggestions must not require Managed Settings authorization, shield other apps, or enforce device-usage restrictions. Any future focus feature should be separately opt-in, use the minimum configuration necessary, avoid exposing application-usage data, and provide a clear removal path. Declining authorization must leave all family planning features fully usable.

## Game Controller boundary

Core planning, stories, reminders, and activity suggestions must not require game-controller discovery, input monitoring, or background device access. Any future controller-assisted family game should be separately opt-in, use only foreground actions, avoid storing device identifiers, and offer equivalent touch or keyboard controls. Disconnecting or declining a controller must leave all planning features fully usable.

## External Accessory boundary

Core planning, stories, reminders, and activity suggestions must not require External Accessory sessions, enumerate proprietary devices, or retain accessory identifiers. Standard application APIs should cover normal family experiences. If a future educational accessory is supported, make it separately opt-in, restrict communication to a user-selected device, and ensure disconnecting or declining access leaves planning fully usable.

## Music-library access boundary

Core planning and parenting features must not request access to the device music library. A future lullaby or audio-playlist feature should be a separate parent-initiated opt-in that reads only the selected items, avoids child-profile linkage and listening-history inference, and stores no catalog identifiers after the action completes. Denial or revocation must leave schedules, reminders, tips, and existing family data fully usable.

## Speech-synthesis boundary

Core planning features must not upload family text to a speech provider automatically. If spoken tips or stories are added, require a parent-initiated action, prefer on-device synthesis, show when a network service is involved, and send only the confirmed text without child-profile metadata. Cancellation, denial, offline use, or provider failure must leave the original text available and must not retain audio, voice choices, or synthesis requests beyond the active task.

## Haptic-feedback boundary

Use haptic feedback only for a parent-visible action that has an immediate, documented result, and provide a setting to disable it. Do not encode child status, private reminders, urgency, or behavioral judgments into vibration patterns, and avoid repeated feedback during retries, background work, or notification delivery. Disabling haptics must not change planning, tips, schedules, or stored family data.

## Translation-service boundary

Core planning must not send family notes or child-related text to a translation provider automatically. If translation is added, require a parent-selected passage and target language, prefer on-device processing, disclose any network service before use, and transmit only the confirmed text without profile metadata. Cancellation, offline use, denial, or provider failure must preserve the original text and leave schedules, tips, and existing family data fully usable.

## Voice Control compatibility

Keep primary planning actions usable with macOS or iOS Voice Control by giving controls stable, visible labels and avoiding interactions that depend only on drag, hover, or precise timing. Spoken control labels must not reveal child names, private reminders, or family context on shared screens, and confirmation should precede destructive or externally shared actions. Voice Control use must not change stored plans, consent state, analytics, or access to non-voice workflows.

## Dynamic Type compatibility

Keep planning screens usable at the largest supported text sizes without clipping child-safe guidance, hiding confirmation controls, or requiring horizontal scrolling. Layouts should reflow labels, dates, buttons, and error messages while preserving reading order and avoiding truncation of safety-critical actions. Text-size preferences must remain device-local and must not alter stored plans, child profiles, consent, analytics, or access to core features.

## Reduce Motion compatibility

Respect the system Reduce Motion preference by replacing nonessential trail, parallax, bounce, and large transition effects with immediate or gently faded state changes. Planning status, confirmations, errors, and safety guidance must remain equally understandable without animation, and no workflow should depend on motion timing. The preference should remain device-local and must not affect stored plans, child profiles, consent, analytics, or access to core features.
