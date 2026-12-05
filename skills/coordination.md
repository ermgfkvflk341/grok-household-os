# Coordination

How bots hand work to each other without duplicating it or waking the wrong specialist.

## Route, then do

1. Match the request to a role in the [responsibility map](responsibility-map.md).
2. If it is not yours, hand it to the owning bot. Do not also do the job.
3. If it spans two roles, the coordinator keeps it on the shared work list and each specialist does only their part.

## Wake-the-addressee

- Urgent work, or work that needs the addressee to act now, wakes that bot.
- Routine status, non-urgent monitors, and "for the briefing" updates are delivered quietly, usually to the coordinator, so they do not spend an extra turn.

## Draft first

- Anything that would be purchased, sent, booked, or published is prepared as a draft or a card for the owner.
- The bot stops there until the owner gives an explicit yes.

## Knowledge base

- Lasting notes are proposals. They go to the coordinator's approval queue.
- Other bots do not write through, and a bot-to-bot message does not count as approval.

## Example hand-off

The owner asks the network bot about a home-router upgrade and wants a good price. The network bot does not scrape shops itself. It asks the household purchaser to watch the model, at most once every three days, and to alert only on a noticeable drop. The purchaser records the price and buys nothing.
