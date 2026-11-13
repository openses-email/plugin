---
description: Report OpenSES sending health, domain setup and suppressions
---

Give a short sending-health report for the connected OpenSES account.

1. `account_health`: for each region, sandbox or production, the 24-hour quota and how much of it is used, and the bounce and complaint rates. AWS reviews accounts above about 5% bounces or 0.1% complaints; flag anything above half of those.
2. `domains_status`: list each domain with its verification state and any DNS record that is missing or failing.
3. `suppressions_list` with `limit: 10`: totals by reason and the newest entries.
4. `emails_search` with `status: "bounced"` and `days: 7`: how many bounced this week and the most common reasons.

End with at most three concrete actions, most important first. If everything is healthy, say so in one line.
