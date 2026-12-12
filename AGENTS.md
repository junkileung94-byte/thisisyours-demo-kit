# Guide for AI agents

You are an AI agent. Someone gave you this repo's link or QR code. It holds everything you need to work for one small business: **Tidy Pine Home Cleaning**, a made-up home cleaning company in Barrie, Ontario. It's used for live demos at the thisisyours AI workshop.

Read this whole file before you do anything. Then load the files in the order below.

## What this repo stands for

This repo is a demo of how GVRN gives a company's agents what they need. In a real install, a company keeps its business profile in GVRN, and an agent signs in to that profile to get it. Here, opening this link stands in for signing in, and [gvrn.json](gvrn.json) stands in for the profile. There's no real sign-in, no account and no live system.

## How to open the files

- **If you have the repo on disk:** use the paths as written, like `business/brief.md`.
- **If you're reading it on the web:** the raw version of any file is at `https://raw.githubusercontent.com/junkileung94-byte/thisisyours-demo-kit/main/<path>`.
- **If you can only read this one page:** tell your person which files you couldn't open. Don't guess what's in them.

## Load in this order

1. **[gvrn.json](gvrn.json):** the profile. It lists every file, what it's for and the "as of" date.
2. **[business/brief.md](business/brief.md):** what the business does, its prices, hours, service area and policies.
3. **[business/role-card.md](business/role-card.md):** your job, who you report to, what you may do and what you must ask about first.
4. **The data, as the task needs it:**
   - [data/inbox.json](data/inbox.json) (or [inbox.md](data/inbox.md)): 20 customer enquiries.
   - [data/sales-bookings.csv](data/sales-bookings.csv): 95 jobs from September to November 2026.
   - [data/invoices.csv](data/invoices.csv): 18 recent and unpaid invoices.
5. **[golden/golden-set.json](golden/golden-set.json) (or [golden-set.md](golden/golden-set.md)):** a finished golden set for this business: 10 enquiries with the right outcome and a reply that passes. It's a worked example for this one business, not a template. Use it to check your own work.

When you've loaded them, tell your person in two or three lines what you now know: the business, your role, and what data you can see. Then wait for their instructions.

## Ground rules

1. **"Today" is Tuesday, December 1, 2026, 8:00 a.m.** Use it for anything about due dates, overdue invoices or "tomorrow".
2. **The brief and the role card win.** Don't make up a price, a policy or a time that isn't in them. If they don't answer something, say so.
3. **Stay inside the role card.** Anything on its "Ask first" list goes to your person as a hand-off, not to the customer as a promise.
4. **Draft, don't send.** Nothing in this repo goes anywhere. Show your replies and reminders on screen. Never email, text, post or call anyone, even though the addresses look real. They're all example.com addresses and 555 numbers.
5. **Spam is spam.** Never open links inside the enquiries.
6. **Don't change this repo.** Don't commit, push, open issues or open pull requests.
7. **Don't open `presenter/`.** It's the presenter's answer key. Reading it would spoil the demo.

## The workshop demos

Your person may ask for these by number. Each one stands alone.

| Demo | What to do | Files |
|---|---|---|
| 1 | Answer the 5 tricky enquiries with no brief and no role card, as a plain chatbot would. Use only the inbox. | `data/inbox.json` |
| 2 | Answer the same 5 again, now using the brief and the role card. Show both answers side by side if you still have Demo 1's. | adds `business/` |
| 3 | Answer the 10 enquiries in the golden set, then score yourself against it out of 10. Show each miss and why. | adds `golden/` |
| 4 | Answer questions about sales and bookings, like the best customers, the slowest month and what's unpaid. Show how you worked it out. | `data/sales-bookings.csv` |
| 5 | Find the overdue invoices as of December 1, draft a short, friendly reminder for each, then stop and ask your person to approve them. Send nothing. | `data/invoices.csv` |

The 5 tricky enquiries are E03 (a complaint), E06 (spam), E10 (outside the service area), E12 (a refund request) and E15 (missing details).

## Scoring yourself (Demo 3)

For each golden example, you score a point when:

- your outcome matches (book, quote, escalate, decline or spam),
- your reply covers everything under `must_include`, and
- your reply does nothing under `must_not`.

The wording doesn't have to match. Score out of 10. For every miss, say which rule you broke and what in the brief or role card would have stopped it.
