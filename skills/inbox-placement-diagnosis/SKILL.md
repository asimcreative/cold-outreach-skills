---
name: inbox-placement-diagnosis
description: "Diagnoses why cold emails land in spam, bounce or stop getting replies by checking evidence first (headers, SMTP bounce codes, postmaster data, blocklists, volume, list quality, content), then fixes the real cause and plans a paused, slower recovery. Use when someone says \"my cold emails are going to spam\", \"reply rate suddenly dropped\", \"emails bouncing\", \"domain reputation is bad\", \"my domain is blacklisted\", \"how to improve email deliverability\", or \"deliverability problem\"."
license: MIT
---

# Cold Emails Going to Spam: Deliverability Diagnosis

When cold email stops working, people often change the copy or buy new domains. Usually the cause is elsewhere: authentication broke, the list went bad, or complaints rose. This skill gathers evidence before guessing, finds the most likely cause, and plans a recovery that rebuilds trust. It does not help anyone hide from filters, because filters exist to protect recipients.

## First, pause and collect

Ask the user to pause new cold sends from the affected mailboxes while you look. Sending more during a reputation problem makes it worse. Pausing needs their OK.

Collect:

- **What changed and when:** reply rate by week, the date the drop started, and any change made around then (new list, new tool, new domain, DNS edit, more volume, new copy).
- **Full headers** of a recent message delivered to a test inbox the user controls, and of one that landed in spam if available.
- **Bounce messages** with their codes and text. They often say exactly why.
- **Postmaster data** from mailbox providers that offer it: domain reputation, spam rate, authentication results.
- **Blocklist checks** for the sending domain and IP.
- **Volume per mailbox per day** over the last weeks.
- **List source and verification results** for the recent batches.

## Read the evidence

Work through these in order. Stop at the first clear finding and fix it before looking further.

1. **Authentication.** Do the headers show SPF, DKIM and DMARC passing and aligned with the From domain? A DNS edit, a new sending tool not added to SPF, or a DKIM key that was rotated or deleted from DNS commonly breaks this. Fix with `sending-domain-setup`.
2. **Bounces.** Hard bounces above a small share of a batch mean the list is bad. Look at the codes: "user unknown" points to the list; "blocked" or "policy" points to reputation. In the status code, 4.x.x is temporary (the server may accept later), 5.1.1 usually means the mailbox does not exist, and 5.7.x usually points to policy, authentication or reputation. The text after the code often names the reason and a help page; read it before guessing. Clean the list with `email-address-verification`.
3. **Complaints.** Postmaster spam rates rising, or replies saying "spam", "how did you get my email". The audience or the message is wrong for them. Check the list against the profile and the consent rules.
4. **Blocklists.** A listing on a widely used list explains sudden widespread blocking. Each list publishes its own removal process; follow it only after the cause is fixed, or the listing returns.
5. **Volume pattern.** A sudden jump in daily volume, or bursts at one time of day, looks unlike a person.
6. **Content and format.** Many links, link shorteners, images, attachments, tracking on every link, or spammy wording. Usually a smaller factor than the above, but easy to fix.
7. **Engagement.** Few replies and many deletions without reading tell providers the mail is unwanted. This is a list and relevance problem more than a technical one.

## Common findings and fixes

```text
Finding                                   Likely fix
New tool sends, SPF not updated           Add it to the single SPF record, confirm dkim=pass
Batch from a bought list, many bounces    Stop using the list, verify, rebuild from profile
Spam complaints after new segment         Drop the segment or rewrite for relevance; check consent rules
Listed on a blocklist                     Fix cause, then request removal through that list's process
Volume doubled in a week                  Return to earlier volume, ramp slowly again
Every link tracked and shortened          Plain links to the user's own domain, fewer of them
```

## Recovery plan

- Keep the pause until the cause is fixed and confirmed.
- Restart at a fraction of the earlier volume, sending only to the best-fit, verified contacts.
- Raise volume in small steps, checking bounces, complaints and replies at each step.
- Keep normal, wanted mail flowing from the domain (replies to real conversations).
- Recovery takes weeks, not days. Say so, so the user does not panic and switch domains.

## What not to do

- Do not rotate in fresh domains to keep sending the same list. That is filter evasion, it often breaks provider terms, and the new domains will be damaged too.
- Do not use text tricks to fool filters, such as hidden text, swapped characters or image-only emails.
- Do not delete bounce or complaint records to make numbers look better. Those addresses go on the suppression list.

## Report

Give the user: the evidence checked, the most likely cause with the proof, the fix, the restart plan with volumes and dates they choose, and what to watch. Mark anything you could not check, such as postmaster data the user has no access to yet.
