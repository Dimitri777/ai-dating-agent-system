# AI Dating Agent System

English · [Русский](README.ru.md)

An experiment in delegating the routine part of online dating to an AI agent:
likes, first messages to mutual matches, follow-ups, and carrying a short
conversation to a phone number or an agreed meeting — while the human only
reviews results.

Built and operated with Muse (Meta's personal AI agent) on two dating
platforms (Mamba and VK Dating), starting December 2026.

## How it works

Every other evening the agent runs one cycle per platform:

1. **Replies first.** Check new replies, especially warm threads, and carry
   each conversation forward. Goal: within 3–4 messages reach a phone /
   Telegram contact or an agreed meeting (flexible days, ask their metro
   station and time; the human confirms the exact day, time and place).
2. **Likes.** Up to 30 free likes per run inside the owner's filter
   (women 18–25). No superlikes, no premium, no payments.
3. **First messages.** Only to mutual matches aged 18–27, personalised with
   one real detail from the profile, stating the intent plainly — a meeting
   and sex by mutual desire — with an easy "no hard feelings" exit.

## Guardrails

- Mutual matches and existing chats only; never message non-matches.
- Skip profiles stating an incompatible intent ("serious relationships only",
  "no sex"), anyone under 18, and anyone outside the age filter.
- A decline ends the thread: no repeats, no blocking for a refusal.
- Paid intimate services, spam and scams: block on the platform and close.
- Silence after a proposal: exactly one humorous follow-up that says there
  will be no third message.
- The owner's phone number and home address are never shared; the agent asks
  for the other person's contact instead.
- Pacing and per-run caps (30 likes, 30 outgoing messages per platform);
  stop at any warning, limit or payment demand.
- Profile photos/text change only with the owner's approval; each change is
  a new profile version so KPI can be compared.

## KPI funnel

Every contact is tracked in a spreadsheet (kept private, not in this repo):

likes → mutual matches → first messages → replies → warm threads →
phone numbers → agreed meetings, plus declines and blocked spam.
Conversions are compared across profile versions weekly to decide what to
change in photos and profile text. See [docs/kpi.md](docs/kpi.md).

## Results so far (December 2026, anonymised)

- 34 first messages to mutual matches (two platforms)
- 28 humorous follow-ups to silent threads, 1 first message to a new match
- 30 likes placed inside the filter
- 5 warm threads answered with meeting proposals
- 0 phone numbers yet — the scheduled system starts 27 December 2026

Honest limitations: one platform's feed requires geolocation the agent
cannot grant, incoming likes there sit behind a paywall that is not paid,
login sessions expire, and frequent automation risks spam limits — hence
the every-other-day cadence and hard caps.

## Repository layout

- [PROMPT.md](PROMPT.md) — the prompt that creates this system ([русская версия](PROMPT.ru.md))
- [README.ru.md](README.ru.md) — русская версия этого README, [docs/system.ru.md](docs/system.ru.md), [docs/kpi.ru.md](docs/kpi.ru.md), [templates/messages.ru.md](templates/messages.ru.md)
- [docs/system.md](docs/system.md) — full operating rules
- [docs/kpi.md](docs/kpi.md) — funnel schema and KPI definitions
- [templates/messages.md](templates/messages.md) — message templates
- [config.example.yaml](config.example.yaml) — run configuration example

No personal data, contacts, credentials or private spreadsheet links are
published here. Names and conversations stay out of the repository.
