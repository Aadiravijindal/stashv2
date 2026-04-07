# STASH — Full Product Specification

## Product Identity

- **Name:** STASH
- **Tagline:** *Save anything. Find everything.*
- **Mission:** Turn high-value internet moments into a searchable, actionable personal library.
- **Positioning:** A personal memory layer between users and the internet—not a bookmarking app, note app, or generic productivity tool.
- **One-line pitch:** STASH appears in every share sheet so users can save any content and retrieve it later with AI search.

## Problem Statement

Users save content across social apps, then fail to retrieve it when needed. Existing solutions are fragmented, link-dependent, and weak for short-form media.

### Core pains

1. **Video is unreadable to most tools** (no transcript/frame-level understanding).
2. **Social content is often reduced to dead links** instead of durable content snapshots.
3. **Saved items do not resurface** at useful times.
4. **Personal and work saves are mixed** in one noisy context.
5. **Pricing/value mismatch** in current market options.

## Target Users

Primary audience: Gen Z and young professionals who consume high volumes of social content and need later retrieval.

- **Founder/Student mode:** startup, investing, and strategy content.
- **Lifestyle/Creator mode:** fashion, skincare, travel, food, and visual inspiration.
- **Builder mode:** technical research, repos, product inspiration.

## UX Principles

- One-tap-first interactions.
- Dark mode default.
- Gesture-first navigation.
- Visual card-based presentation over link lists.
- Instant feedback via micro-interactions.
- AI organization with minimal user setup.

## Core Experience

### 1) Capture

- Share-sheet native save flow (iOS + Android).
- Save confirmation in under ~4 seconds.
- Optional note + vault selection (Personal/Work).

### 2) Understand

Background pipeline:
- Content parsing (text + metadata).
- Video transcription (Whisper).
- Frame-level image analysis (Claude Vision).
- On-screen text extraction (OCR).
- AI summary, tags, category, and vault suggestion.

### 3) Retrieve

- Conversational semantic search over all saved data.
- Video transcript + visual context searchability.
- Real-time search suggestions and topic chips.

### 4) Activate

- Convert saved items into reminder / to-do / calendar / shopping actions.
- Nudges that resurface content based on behavior and timing.

## Main App Screens

1. **Home (“Your Stash”)**: masonry feed of saved cards.
2. **Search**: natural language query + AI suggestion chips.
3. **Share-Sheet Save UI**: preview + vault + quick note + one-tap save.
4. **Full Save View**: type-specific renderers (video/article/thread/image).
5. **Vault Toggle**: Personal vs Work context switch.
6. **Profile + Stats**: usage metrics and resurfacing insights.

## Onboarding (First 60 seconds)

1. Welcome
2. Social sign-in (Apple / Google)
3. Pick accent color (“vibe”)
4. Share-sheet tutorial
5. First save action

**Aha moment:** first save followed by AI-generated tags/summary notification within seconds.

## Feature Set (Priority Ordered)

1. **Video Brain** (transcribe + frame analysis + OCR + summary)
2. **Social-native share extension**
3. **Conversational AI search**
4. **Smart nudge engine**
5. **Dual vault system (Personal/Work)**
6. **Stash-to-Action conversion**
7. **Chat with your Stash (RAG)**
8. **Screenshot saver + OCR**
9. **Shared stashes (team/friends)**
10. **Offline mode**

## AI Architecture

- **Primary model:** Claude Sonnet for tagging, summarization, query understanding, nudge copy, and chat synthesis.
- **Video pipeline:** Whisper transcription + Claude Vision frame analysis.
- **Search pipeline:** natural language query interpretation -> structured retrieval.
- **Chat pipeline:** vector retrieval over saved corpus -> grounded generation.

## Recommended Tech Stack

| Layer | Technology |
|---|---|
| Mobile | React Native + Expo |
| Backend | Supabase (Postgres, auth, storage, realtime) |
| AI Core | Anthropic Messages API |
| Video AI | Whisper + Claude Vision |
| Semantic retrieval | pgvector (Supabase) |
| Embeddings | text-embedding-3-small |
| Notifications | Expo Notifications |
| Share extension | Expo Share Intent |
| Payments | RevenueCat |
| Analytics | PostHog |
| State | Zustand |

## Data Model (Initial)

- `users`: profile, plan, personalization.
- `saves`: normalized save record + AI metadata + vector embedding.
- `actions`: reminders/tasks/calendar/shopping actions.
- `shared_stashes`: collaborative collections.
- `nudge_log`: delivery and engagement tracking.

## Pricing

- **Free ($0):** 500 saves/mo, basic AI tagging/search, personal vault.
- **Pro ($4.99/mo):** unlimited saves, video intelligence, advanced AI search/chat, daily nudges, work vault, offline.
- **Team ($7.99/mo):** Pro + shared stashes, invites, comments, team nudges.

## Product Success Criteria (MVP)

- First-save completion rate > 70% in onboarding.
- Median share-sheet save time < 4s.
- Search success rate > 85% on natural-language queries.
- Weekly resurfacing open rate > 20%.
- 30-day retention uplift driven by nudge + retrieval loop.

