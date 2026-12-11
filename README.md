# thisisyours demo kit

A made-up small business that any AI agent can load from one link.

**Tidy Pine Home Cleaning** is an invented home cleaning company in Barrie, Ontario. Its brief, its agent's role card, its inbox, its sales and its invoices are all here, so you can watch an agent go from guessing to doing the job right.

**To try it, give your AI app this link, or scan the QR code, and say "Load this business":**

https://github.com/junkileung94-byte/thisisyours-demo-kit

<img src="qr/repo-qr.png" alt="QR code that opens this repo" width="220">

Your AI reads the instructions here and loads the business.

## Why it works this way

An agent can only do a job well if it knows the business, its role, who it reports to, what it may touch, and what a right answer looks like. This repo puts all of that behind one link, in the order an agent should read it.

That's the idea behind GVRN: a company keeps one business profile, and any agent it uses signs in to that profile and gets everything it needs. Here, the link and QR code stand in for the sign-in.

## What's inside

| File | What it is | Workshop part |
|---|---|---|
| [business/brief.md](business/brief.md) | One page: services, prices, hours, service area, refund and cancellation policy | Part 2 |
| [business/role-card.md](business/role-card.md) | The agent's job, who it reports to, what it may do and what it asks about first | Part 2 |
| [data/inbox.md](data/inbox.md) | 20 customer enquiries: 15 routine, 5 tricky | Part 1 |
| [golden/golden-set.md](golden/golden-set.md) | A finished golden set for this business: 10 of those enquiries with the right outcome and reply. A worked example, not a template | Part 3 |
| [data/sales-bookings.csv](data/sales-bookings.csv) | 95 jobs from September to November 2026 | Part 5 |
| [data/invoices.csv](data/invoices.csv) | 18 invoices, 4 of them overdue | Part 5 |
| [gvrn.json](gvrn.json) | The profile: every file, what it's for and the order to load it | All |
| [presenter/answer-key.md](presenter/answer-key.md) | The right answers, for whoever runs the demos | All |

The inbox and the golden set are also in JSON for agents.

## Everything here is made up

Every business, person, email address and phone number in this repo is invented. Emails use example.com and phone numbers use 555. Any match with a real business or person is a coincidence. The data is set as of Tuesday, December 1, 2026.

## For AI agents

Start with [AGENTS.md](AGENTS.md) and follow it from the top.

---

MIT license. Made by [thisisyours.ai](https://thisisyours.ai).
