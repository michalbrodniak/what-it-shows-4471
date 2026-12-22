# #4471 · three problems, not one

*Status: proposed · Owner: support desk · Reviewed: 2026-12-22 · Signed: v1.eyJzdWIiOiI4MTY3IiwiYXVkIjoiY2hhbGxlbmdlOndoYXQtaXQtc2hvd3MiLCJpYXQiOjE3OTc5ODA3MTUsImV4cCI6MTc5ODA2NzExNX0.39ZCt-VRpcuj2Co9sjVoqy3iT8PIiLHtFIYP77nMUaU*

Ticket #4471 merged 412 reports into one issue. Read by cause, they are three problems.

| # | Problem | Reports | Tenants |
|---|---------|---------|---------|
| 1 | The shared parser reads day-first dates month-first, so day and month swap | 374 | 11 |
| 2 | The booking form v3 hint tells day-first tenants to type month-first | 33 | 3 |
| 3 | One-day move, cause not confirmed | 5 | 5 |

Problems 1 and 2 look the same from outside: the day and month swap. They have different causes, so they need separate tickets.

Problem 3 is different. The dates are off by one day, not swapped. The desk's notes list these 5 reports separately. Treat it as needing investigation, not as a confirmed bug.

Reports: 374 + 33 + 5 = 412.

Tickets: issues #1, #2 and #3 in this repo.
