# Voice surveys

English | [Español](README.es.md)

**An AI agent that phones customers, runs a survey and returns structured data.**

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/voice-en-dark.svg"><img src="assets/voice-en-light.svg" width="100%" alt="An AI agent that phones customers, runs a survey and returns structured data"></picture>

> The source code is private. This page explains the project without client data or infrastructure details.

Built for a call center, this agent phones people who asked for a quote and did not buy. It holds a natural conversation in Spanish, follows the approved survey script and ends the call politely. The transcript then becomes a fixed set of 20 fields that feed a results dashboard.

## How it works

```mermaid
flowchart LR
    PH["Customer's phone"] <--> PBX["Phone exchange (Asterisk)"]
    PBX <-->|live audio| BR["Voice bridge"]
    BR <-->|live audio| AI["Speech-to-speech model"]
    BR -->|transcript| EX["Extraction: 20 typed fields"]
    EX --> DB["Dashboard"]
    BR -->|with consent| HU["Human operator"]
```

## What makes it interesting

- **Speech in, speech out.** Audio goes straight to a real-time voice model, with no separate transcription step in the conversation.
- **Telephone audio is hard.** The model speaks at 24 kHz and the phone line carries 8 kHz. A custom filter converts it, keeping its state for each call to avoid clicks between fragments.
- **Transfers need a clear yes.** A small state machine passes the call to a person only after the customer agrees. If the answer is unclear, the agent asks again or cancels.
- **Calls survive a dropped connection.** If the link to the model breaks, the session resumes with its context.
- **Answers must agree with each other.** The extraction applies rules between fields, so someone who did not buy cannot have purchase details.
- **Attacked every night.** Scheduled tests try prompt injection, connection abuse and unauthenticated access.

## Stack

TypeScript, Node.js, Express, WebSockets, Asterisk, Gemini Live, Next.js, SQLite, Prisma, GitHub Actions, Semgrep.

[More projects by Andrey Gonzalez](https://github.com/vaskiax)
