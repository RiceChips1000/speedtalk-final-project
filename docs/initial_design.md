# Initial Design: SpeedTalk Cloud

## Purpose and goals

SpeedTalk is my Windows dictation app: hold a key, talk, and the cleaned-up text is typed where your cursor is.
Right now every user needs their own OpenAI or Groq API key.

My final project is **SpeedTalk Cloud**, a hosted backend with a Postgres database. People sign in, get some free
dictation each month, and can pay for more. No API key needed.

```
SpeedTalk app ──audio──► SpeedTalk API ──audio──► speech-to-text (Groq)
      ▲                        │
      └───────text─────────────┤
                               ▼
                 Postgres: users, plans, usage
```

Goals:

1. One account that works in the Windows app and the Chrome extension.
2. A free monthly allowance, then a paid plan through Stripe.
3. Usage is metered correctly, even when requests arrive at the same time.
4. Teams can share a dictionary, and one team can never see another team's data.
5. The database stores usage, never what people said.

## Initial ERD

```mermaid
erDiagram
    USERS ||--o{ MEMBERSHIPS : has
    ORGS ||--o{ MEMBERSHIPS : has
    ORGS ||--|| ORG_POLICIES : has
    ORGS ||--o{ TEAM_DICTIONARY : has
    USERS ||--o{ DEVICES : owns
    DEVICES ||--o{ SESSIONS : has
    USERS ||--o| SUBSCRIPTIONS : has
    PLANS ||--o{ SUBSCRIPTIONS : has
    USERS ||--o{ USAGE_EVENTS : makes
    ORGS ||--o{ USAGE_EVENTS : "billed to"

    USERS {
        uuid id PK
        text email
    }
    ORGS {
        uuid id PK
        text name
        text kind "personal or team"
    }
    MEMBERSHIPS {
        uuid org_id PK, FK
        uuid user_id PK, FK
        text role "owner, admin or member"
    }
    ORG_POLICIES {
        uuid org_id PK, FK
        bool ai_cleanup
        text retention
    }
    TEAM_DICTIONARY {
        uuid id PK
        uuid org_id FK
        text term
    }
    DEVICES {
        uuid id PK
        uuid user_id FK
        text platform
    }
    SESSIONS {
        uuid id PK
        uuid device_id FK
        timestamptz revoked_at
    }
    PLANS {
        text id PK "free or pro"
        int seconds_per_month
        int price_cents
    }
    SUBSCRIPTIONS {
        uuid user_id PK, FK
        text plan_id FK
        text status
    }
    USAGE_EVENTS {
        bigint id PK
        uuid user_id FK
        uuid org_id FK
        numeric audio_seconds
        text status
    }
```

Postgres row-level security keeps each organisation's rows private.

## System design

```mermaid
flowchart LR
    A[Windows app / Chrome extension] -->|audio| API[SpeedTalk API<br/>TypeScript, Fly.io]
    WEB[Website] -->|sign in| AUTH[Supabase Auth]
    API --> DB[(Postgres<br/>Supabase)]
    API --> STT[Groq speech-to-text]
    API --> S[Stripe]
```

## Daily goals

| Date | Goal |
|------|------|
| Mon 11/23 | Initial design; run the backend and tests locally |
| Tue 11/24 | Set up the Supabase database and run the migrations |
| Wed 11/25 | Deploy the API to Fly.io; turn on sign-in |
| Thu 11/26 | Thanksgiving, off |
| Fri 11/27 | Connect the Windows app to the deployed API |
| Mon 11/30 | Stripe test mode: upgrade and cancel |
| Tue 12/1 | Speed up the usage queries with indexes |
| Wed 12/2 | Test that parallel requests can't overspend the allowance |
| Thu 12/3 | Delete old data on a schedule |
| Fri 12/4 | Team invitations |
| Mon 12/7 | Use it myself and set the real prices and limits |
| Tue 12/8 | Prepare the class presentation |
| Wed 12/9 | Fix bugs; draft the final report |
| Thu 12/10 | Final report and demo video |
