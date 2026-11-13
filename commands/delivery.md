---
description: Check whether an email reached someone and explain any problem
argument-hint: "<recipient address or email id>"
---

Find out what happened to the email(s) for: $ARGUMENTS

1. If it is an email id (`em_…`), call `emails_get`. Otherwise call `emails_search` with `q` set to the address and `days: 30`, and `emails_get` on the latest few results.
2. Report each email's subject, when it was sent, and its status, using the event timeline:
   - `delivered` means the recipient's server accepted it; it can still be filtered to spam.
   - `delayed` means a temporary deferral; Amazon SES retries for up to about 14 hours.
   - `bounced`, `complained`, `rejected` and `failed` mean it did not arrive; quote the event `detail` and explain it in plain words (for example `550 5.1.1` = the mailbox does not exist).
3. If the address bounced or complained, check `suppressions_list` with `q` set to the address and say whether future sends to it are blocked.
4. Suggest a next step only when there is a real one (fix the address, wait for retries, ask them to check spam). Do not resend anything without asking.
