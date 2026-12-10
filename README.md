# SpeedTalk: Final Report

- [Initial design](docs/initial_design.md)
- [Project log](PROJECT_LOG.md) (41.25 hours)

## Project summary

SpeedTalk is a Windows dictation app: double-tap a key, talk, and clean, punctuated text is typed into whatever app you are using, usually within a tenth of a second of when you stop. A second key turns it into a voice assistant that carries out spoken commands on the PC ("open Spotify and play lofi", "write an email to Sam saying I'll be late"). For this final project I built **SpeedTalk Cloud**, the hosted backend with a Postgres database that lets people sign in, get free dictation and commands each month and upgrade to a paid plan, with no API keys of their own.

## Demo

![SpeedTalk demo, sped up 6 times](docs/demo.gif)

The GIF is sped up 6 times and has no sound. **[Download the full 3-minute demo with sound](https://github.com/RiceChips1000/speedtalk-final-project/raw/main/docs/demo.mp4)**: dictating an email (filler words removed, my name spelled right), then command mode opening YouTube to the latest video of a channel, drawing a circle in Desmos and writing an email draft. In the video I call the app Dictator, its newer name. My inbox and browser tabs are blurred for privacy.

## Diagrams

### System

```mermaid
flowchart TB
    subgraph PC["User's PC"]
        MIC[Microphone] --> VAD[Speech detector]
        VAD --> APP[SpeedTalk app]
        APP -->|types text| TARGET[Any app:<br/>Word, Gmail, VS Code...]
        APP -->|command mode tools| PCAPPS[Browser, Spotify,<br/>volume, files]
    end
    EXT[Chrome extension] --> API
    APP -->|audio, signed-in session| API[SpeedTalk Cloud API<br/>TypeScript, Hono]
    WEB[Website: sign in, plans, account] --> API
    API -->|1st choice| GROQ[Groq speech-to-text]
    API -->|fallback| OAI[OpenAI speech-to-text<br/>and text cleanup]
    API -->|commands| CLAUDE[Claude]
    API --> DB[(Postgres<br/>row-level security)]
    API --> STRIPE[Stripe billing]
```

### Data model

The entity-relationship diagram is in the [initial design](docs/initial_design.md#initial-erd). Each organisation (a person's own, or a team) owns its members, policy, shared dictionary and usage; every table that belongs to an organisation is protected by a Postgres row-level security policy.

### One dictation, end to end

```mermaid
sequenceDiagram
    participant U as User
    participant A as SpeedTalk app
    participant S as SpeedTalk Cloud
    participant DB as Postgres
    participant P as Speech-to-text
    U->>A: double-tap the key and talk
    A->>A: capture audio, detect pauses
    U->>A: stop
    A->>S: POST /v1/dictate (audio, session token)
    S->>DB: reserve the clip's seconds on the meters (one transaction, rows locked)
    S->>P: transcribe (Groq, then OpenAI if Groq fails)
    P-->>S: raw text
    S->>S: optional AI cleanup (raw text kept if it fails)
    S->>DB: settle the reservation (or release it if every provider failed)
    S-->>A: final text, minutes left
    A->>U: text typed at the cursor
```

### Signing an app in

```mermaid
sequenceDiagram
    participant A as Windows app or Chrome extension
    participant W as Website
    participant S as SpeedTalk Cloud
    A->>W: open the browser with a PKCE code challenge
    W->>S: signed-in user asks for a one-time link code
    S-->>A: code sent to the app's local callback (valid 60 s)
    A->>S: code + code verifier + device info
    S-->>A: 1-hour access token + one-use refresh token, bound to this device
```

## What I learned

1. **Speed comes from what happens after you stop talking, and you have to measure it.** My first version recorded, then uploaded, then transcribed, so the wait grew with the length of what you said. Streaming the audio while you talk, committing each sentence as you finish it and typing the text in one call cut the median wait from 223 ms to 97 ms. I only knew which changes helped because I built a benchmark that plays recorded clips through the real app and times every step.
2. **Every AI call is a cost decision.** Racing two providers at once is fastest but doubles the bill; Groq transcribes for about a ninth of OpenAI's price per minute. That led to the Cheap and Fancy speed modes, to skipping the AI cleanup on short dictations, to doing simple spoken commands (volume, pause music, open an app) without any AI at all, and to a daily spending limit on the free plan, so that a free tier cannot run up an unlimited bill.
3. **Security between customers belongs in the database, not only in the code.** With teams, one bug in a query could leak another team's dictionary. Postgres row-level security makes the database itself refuse rows from another organisation, and the API answers "not found" for any id that belongs to someone else, so it does not even reveal that the id exists.
4. **Concurrent requests break naive metering.** If someone with one minute left sends two dictations at the same moment, "check the balance, then subtract" lets both through. Reserving the time first, inside one transaction that locks the rows, and settling it afterwards fixes that. A request that fails releases its reservation, so nobody pays for a failure.
5. **AI output needs guardrails.** The cleanup model sometimes added words or "fixed" my name into someone else's. Deterministic rules now handle fillers and stutters first, the model is told to keep the speaker's wording, and a personal dictionary with sound-alike matching protects names.

## Does the project integrate with AI?

Yes, in four places:

- **Speech-to-text:** Whisper-family models from Groq (`whisper-large-v3-turbo`) and OpenAI turn audio into text. A local mode runs recognition on the PC for free, at lower accuracy.
- **Text cleanup:** an AI model turns long, rambling dictation into finished, punctuated prose in the speaker's own voice, and follows spoken corrections ("no, make that Thursday").
- **Command mode:** Claude gets the spoken request and a set of tools (open an app or website, type, click, read the screen), plans the steps and carries them out, with a safety gate, a 12-step and 90-second limit, and a cancel key that stops it at once.
- **Personal dictionary:** names and terms the user corrects are learned and matched by sound, so the same mishearing is fixed next time.

## How I used AI to build the project

I used Claude Code as a coding agent, and it wrote most of the code. I set the goals and the design, described each feature (usually by dictating it with SpeedTalk itself), tested every change on my own PC, reported what broke, and made the product decisions: what to build next, which providers to use, the prices and plans, and the name. For bigger pieces, like the Chrome extension, the Mac version and the accounts backend, it worked on several separate branches in parallel, and I merged them once they passed their tests.

What I learned from working this way: AI is fast at writing code and tests, but its claims need checking. I asked for benchmarks and automated tests so that "it's faster" or "it works" was backed by a number, and a lot of the real bugs (the shortcut not firing, the same text being repeated, my name spelled wrong) only showed up when I used the app every day.

## Why this project is interesting to me

<!-- TODO (owner): rewrite in your own words -->
I talk much faster than I type, and the dictation tools I tried were either slow, expensive, or kept getting my name and my words wrong. I wanted one that is as fast as the paid apps, learns how I talk, and can also just do things on my computer when I ask. Building it also meant solving real product problems I had not dealt with before: speed, cost per user, accounts and payments.

## Failover, scaling, performance, authentication and concurrency

**Status:** the backend runs locally, and its 409 automated tests (19 files covering every route) pass against a real Postgres database. It is not deployed to a public server yet; that and connecting a real Stripe account are the next steps.

- **Failover.** Speech-to-text tries Groq first and falls back to OpenAI if Groq errors or takes more than 8 seconds; an organisation's policy can limit which providers its audio may go to. If the AI cleanup fails or times out, the raw transcript is returned, so a dictation is never lost to the second step. If every provider fails, nothing is charged and the app keeps the audio and offers to retry or transcribe it locally.
- **Scaling.** The API is stateless: all state lives in Postgres, so more API instances can run behind a load balancer. Audio is processed in memory and not kept, unless a user opts in to contribute recordings, which are then stored encrypted. The usage and audit tables are indexed by organisation and time. The free plan has a daily spending ceiling across all users, and every account has a fair-use daily cap, so costs cannot grow without limit as users join.
- **Performance.** Measured with my benchmark on 26 recorded clips: the median time from pressing stop to text appearing is 97 ms, and 19 ms when the key is pressed at a normal pace after speaking. Recording uses 3 to 5 % of one CPU core and about 80 MB of memory. Hosted dictation returns timings for each step so slow requests can be spotted.
- **Authentication.** People sign in on the website. Apps get a one-time code through a PKCE hand-off, then a 1-hour access token tied to one device and a refresh token that works once; reusing an old refresh token signs that device out. Users can see and remove their devices. Secrets come from environment variables only.
- **Concurrency.** Each dictation reserves its seconds on the account, device and network meters in one transaction with the rows locked, then settles or releases the reservation. Each session can run at most 2 requests at once and 30 a minute. Stripe webhooks are idempotent, and an older event arriving late does not undo a newer one.

## Plans

| Plan | Dictation | Commands | Price |
|---|---|---|---|
| Free | 60 minutes a month | 60 a month | free |
| Pro | unlimited (fair use) | unlimited (fair use) | 49 USD a month, 7-day free trial |
