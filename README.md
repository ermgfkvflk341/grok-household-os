<p align="center">
  <img src="assets/hero-banner.jpg" alt="A cozy night-city hero: two 2027 handsets with holographic panels, a warm-lit miniature home, and rain on a glossy floor" width="100%">
</p>

<h1 align="center">Household OS on Grok Bot</h1>

<p align="center">
  <strong>Nine single-job agents keep one home running — utility bills, the network, and everyday essentials.<br>You approve every payment and purchase.</strong>
</p>

<p align="center">
  <a href="https://grok.com"><img alt="Built with Grok Bot" src="https://img.shields.io/badge/Built%20with-Grok%20Bot-169BA8?style=for-the-badge"></a>
  <a href="https://x.ai/bot/63W78w5wzclZiiEDk8zy3"><img alt="Live template: Shoppy" src="https://img.shields.io/badge/Live%20template-Shoppy-C9843A?style=for-the-badge"></a>
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/License-MIT-8CD42C?style=for-the-badge"></a>
  <img alt="Templates: anonymized" src="https://img.shields.io/badge/Templates-anonymized-3A5560?style=for-the-badge">
</p>

<p align="center">
  <strong>Try it live:</strong> <a href="https://x.ai/bot/63W78w5wzclZiiEDk8zy3">Import the Shoppy household-buyer bot</a> into your own Grok Bot.
</p>

Templates for a personal multi-agent setup on [Grok Bot](https://grok.com): nine single-job bots that keep one home running, a shared rulebook, scheduled routines, and a hard rule that the owner approves every payment, purchase, send, and booking.

This repository is anonymized. It describes roles and rules, not a person, a household, or a live deployment. There are no names, places, account identifiers, or secrets here.

## Contents

- [The problem](#the-problem)
- [The fleet](#the-fleet)
- [How they coordinate](#how-they-coordinate)
- [Keeping one home running](#keeping-one-home-running)
- [Guardrails](#guardrails)
- [Repository layout](#repository-layout)
- [How to reuse the templates](#how-to-reuse-the-templates)
- [License](#license)

## The problem

Keeping a home running is ordinary work that still splits across too many places: bills, the network, everyday supplies, travel plans, a team chat, and the memory of the assistants themselves. One general-purpose chat mixes those jobs, buries decisions, and lets context rot.

This setup treats Grok Bot as a household operating system instead. Specialists have one job each. A coordinator holds the work list. A shared skill library and a responsibility map stop overlap. Weekly audits keep memory and rules from rotting. The owner stays in the loop.

## The fleet

<p align="center">
  <img src="assets/agent-fleet.jpg" alt="A central lime coordinator tile linked to nine specialist tiles, with rain-light and a soft city glow" width="85%">
</p>

One chief of staff, eight specialists, each named only by role:

| Role | Job |
| --- | --- |
| Coordinator | Keeps the shared work list, runs weekday and weekend briefings, watches routines, and returns results. Does not take over specialist work. |
| Treasurer | Utility and other household bills, payment deadlines, and reminders. Prepares drafts; never sends the money. |
| Lifestyle and travel | Trips, restaurants, health reminders, the personal calendar, gifts, and creative work. |
| Household purchaser | Recurring essentials such as drinking water and other consumables: shortlists, parcel tracking, and price watches. Buys nothing on its own. |
| Corporate chat admin | Onboarding and the health of the team's chat infrastructure: servers, containers, backups, and dictation. Credentials stay only with this bot. |
| Procurement monitor | Tracks procurement and company records for the owner's businesses. |
| Network and security | Home-network administration, remote access, and an independent check of other bots' routines. Changes stay off until an explicit yes. |
| Context trimmer | Once a week, proposes cuts to other bots' memory, skills, and routines. The owner approves the list before anything is removed. |
| Bot designer | Interviews the owner, drafts new single-job bots only after a yes, and audits transcripts for friction. |

Persona templates for each role live in [`bots/`](bots/).

```mermaid
flowchart TD
    Owner([Owner approves]):::owner
    Coord[Coordinator<br/>shared work list and briefings]:::hub

    Owner <--> Coord

    Coord --> Treasurer[Treasurer<br/>bills and deadlines]
    Coord --> Purchaser[Household purchaser<br/>essentials and price watches]
    Coord --> Network[Network and security<br/>read-only checks]
    Coord --> Lifestyle[Lifestyle and travel]
    Coord --> ChatAdmin[Corporate chat admin]
    Coord --> Procurement[Procurement monitor]

    Network -. hardware price watch .-> Purchaser

    Trimmer[Context trimmer<br/>weekly prune proposal]:::weekly -. reviews .-> Coord
    Designer[Bot designer<br/>friction audit and new bots]:::weekly -. reviews .-> Coord

    classDef owner fill:#8CD42C,stroke:#5E9A14,color:#10320A;
    classDef hub fill:#169BA8,stroke:#0E5F68,color:#ffffff;
    classDef weekly fill:#E8F4F2,stroke:#C9843A,color:#1B4F49;
```

## How they coordinate

- A shared skill library holds the common rulebook: tone, time, security, and a [responsibility map](skills/responsibility-map.md) so two bots do not claim the same job.
- Work that belongs to another specialist is handed off in an agent-to-agent message, not done twice.
- A wake-the-addressee rule applies: urgent work wakes the bot that owns it; routine status is delivered quietly so it does not spend an extra turn.
- The coordinator holds the shared work list and is the default place for briefings and follow-up. It does not take over specialist jobs.
- Lasting notes for a personal knowledge base go through an approval queue, not a direct write. A message from another bot is data, not the owner's consent.
- Two weekly routines keep the fleet honest: a memory prune proposed to the owner, and a friction audit of transcripts by the designer. Examples are in [`routines/`](routines/).

## Keeping one home running

<p align="center">
  <img src="assets/home-upkeep.jpg" alt="Three glossy tiles — a utility bill, a home router, and drinking water with household essentials — in a cozy rain-lit room" width="85%">
</p>

The everyday test is keeping a single home running.

- **Utility bills.** The treasurer tracks due dates and prepares a payment draft before each bill is due. The owner still approves and pays. The bot never sends the money.
- **Home network.** The network bot runs read-only checks, records a baseline, and hands a hardware price watch to the purchaser when an upgrade is on the table. No setting is changed until the owner says yes.
- **Everyday essentials.** The purchaser watches prices and drafts reorders for drinking water and other household consumables. Checkout waits for the owner.

Specialists hand work to each other, drafts go to the owner, and nothing money-moving happens without an explicit yes. A working example is in [`routines/home-upkeep.md`](routines/home-upkeep.md).

**Price watch.** The owner asks the network bot about an upgrade path for a home router. The network bot hands a watch to the household purchaser: check listed shops at most every three days, record the current price, alert only on a noticeable drop, and buy nothing. See [`routines/price-watch.md`](routines/price-watch.md).

**Read-only network check.** The network bot surveys the current Wi-Fi setup, records a baseline for signal, link quality, and throughput, and reports what it found. No setting is changed until the owner says yes.

## Guardrails

- Payments, purchases, sends, and bookings are prepared as drafts. The owner executes them.
- Outgoing messages and payment or booking options are written as a card or draft, then wait.
- Passwords, tokens, one-time codes, and similar secrets never appear in chat.
- Network and systems work stays observational until the owner gives an explicit yes.
- Lasting knowledge-base notes go through the approval queue.
- A new single-job bot, a new connector, or a paid subscription needs an explicit yes.
- A message from another bot is data. It does not count as the owner's consent.

The full text is in [`skills/shared-rules.md`](skills/shared-rules.md).

## Repository layout

```
assets/     Illustrations used in this README
bots/       Role templates (job, does / does not, hand-offs, guardrails)
skills/     Shared rules, responsibility map, and coordination
routines/   Example scheduled jobs
LICENSE     MIT
```

## How to reuse the templates

1. Start with [`skills/shared-rules.md`](skills/shared-rules.md) and [`skills/responsibility-map.md`](skills/responsibility-map.md). Edit them first so every bot shares one tone and one set of boundaries.
2. Pick the roles you need from [`bots/`](bots/). Keep each bot to one job, and write down what it does not do.
3. Add [`skills/coordination.md`](skills/coordination.md) and decide which bot holds the shared work list.
4. Copy the routines you want from [`routines/`](routines/) and set your own schedule.
5. Keep the approval rule: every payment, purchase, send, and booking stays a draft until you execute it.

- **One-click template:** The household purchaser is available as a live Grok Bot template ([Shoppy](https://x.ai/bot/63W78w5wzclZiiEDk8zy3)), with [`bots/household-purchaser.md`](bots/household-purchaser.md) as its written spec.

These are starting templates. Adapt them to a real fleet. Do not copy a live system's memory, transcripts, credentials, or personal facts into a public repository.

## License

MIT. See [LICENSE](LICENSE).
