# Product Overview

## What KidPlanner Solves

Parents often need quick, practical help with everyday questions: routines, sleep, activities, behavior, learning, meals, and family planning. Searching through many articles takes time, while generic chatbots usually do not remember context or enforce usage limits.

KidPlanner is designed as a structured Telegram-based assistant with conversation history, limits, automation, and optional paid usage.

## Target Users

- parents of preschool and school-age children;
- busy families who prefer Telegram over a separate mobile app;
- parenting communities;
- family coaches and consultants;
- small educational projects that need an AI support layer.

## Main User Scenarios

### 1. Ask a Parenting Question

```text
Parent sends a question
        ↓
Telegram bot receives message
        ↓
n8n checks user and request limit
        ↓
AI generates a practical answer
        ↓
Conversation is saved to PostgreSQL
        ↓
Answer is returned in Telegram
```

### 2. Receive a Daily Tip

```text
Scheduled n8n workflow
        ↓
Select active users
        ↓
Generate or retrieve parenting tip
        ↓
Send tip in Telegram
        ↓
Save delivery result
```

The [demo schema](../sql/001_schema.sql) stores `last_sent_at` on the user and a catalog of tips, but has no per-recipient delivery-history table. Treat delivery auditing and retry tracking as planned functionality; one timestamp alone cannot reconstruct delivery attempts or their outcomes.

### 3. Buy Extra Requests

```text
User reaches free limit
        ↓
Bot offers paid requests
        ↓
Payment provider sends webhook
        ↓
n8n validates event
        ↓
PostgreSQL limit is updated
        ↓
User receives confirmation
```

## Core Product Modules

- Telegram interface;
- user and tariff management;
- request limit control;
- AI answer generation;
- PostgreSQL conversation memory;
- optional vector storage for contextual retrieval (not implemented by the checked-in demo schema);
- daily tips scheduler;
- payment webhook handling;
- delivery and error logging.

## Business Value

KidPlanner can be used as:

- a standalone subscription bot;
- a lead magnet for parenting specialists;
- a support tool for educational communities;
- a white-label automation template;
- a demo of an AI product built with low-code orchestration and a relational database.

## Current MVP Status

The portfolio repository contains a demo PostgreSQL schema, synthetic seed data, screenshots, and [workflow notes](../n8n/workflow-notes.md). Its [n8n placeholder](../n8n/workflow-placeholder.json) is inactive and has no node connections; the full business flow requires local configuration, connection, and testing.

Intended integration capabilities:

- Telegram conversations;
- AI responses;
- request limits;
- PostgreSQL storage;
- tariff logic;
- daily tips;
- payment event processing;
- safe screenshots and demo configuration.

## Recommended Next Steps

1. add multilingual prompt profiles;
2. add parental preference settings;
3. add structured child profiles without storing unnecessary sensitive data;
4. add admin dashboard and usage analytics;
5. improve payment retry and idempotency handling;
6. add automated workflow tests;
7. prepare a white-label deployment guide.
