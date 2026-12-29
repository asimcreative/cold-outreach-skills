---
name: suppression-list-manager
description: "Keeps one master do-not-contact list across every sending tool, mailbox and team member: what goes on it, how to match people and whole companies, how fast opt-outs must apply, how to check each new batch against it, and how to keep only the data needed. Use when someone asks \"how do I manage unsubscribes\", \"do not contact list\", \"suppression list\", \"someone got emailed after unsubscribing\", \"sync opt-outs between tools\", \"GDPR erasure vs unsubscribe\", or is moving to a new outreach tool."
license: MIT
---

# Unsubscribe and Do-Not-Contact Suppression List

The worst outreach mistake is writing again to someone who asked you to stop. It breaks the law in many places, it produces the angriest complaints, and it usually happens because opt-outs sat in one tool while another tool kept sending. This skill sets up a single list that every send is checked against, and keeps it accurate over time.

## What goes on the list

Add an entry for each of these, the same day they happen:

- Any opt-out, in any words, through any channel: a reply, a link, a phone call, a message on a network site, a word to a colleague.
- Hard bounces.
- Spam complaints reported back by a provider or tool.
- Anyone who asked how their data was obtained and did not ask to stay in touch.
- People the user decides never to contact (competitors, former staff, a sensitive relationship).
- Whole companies that asked not to be contacted, or that the user should not approach (existing customers handled by another team, legal disputes).

## Entry layout

Keep the fields to what suppression needs. Storing more personal data than necessary creates its own privacy duty.

```text
value            | type    | reason      | channel     | date       | added_by
priya@example.co | email   | opt-out     | email reply | 2026-03-04 | sam
example.co       | domain  | company ask | phone       | 2026-03-10 | ana
+44 20 0000 0000 | phone   | opt-out     | call        | 2026-03-11 | sam
```

Values above are placeholders. Store emails lowercased and trimmed. If the user prefers, store a hash of the email instead of the address; a hash still matches future imports but shows less if the file leaks. Explain that a hashed list can only be matched with the same method, and that a plain hash of an email address can be reversed by hashing guessed addresses, so the hashed file is still personal data and needs the same protection.

## Matching rules

- **Email:** exact match after lowercasing and trimming.
- **Domain:** a company-level entry blocks every address at that domain and its known other domains. Ask the user to list sister domains for the companies on the list.
- **Person across addresses:** if someone opts out and later appears with a new address at a new company, the user decides whether the old request should carry over. When in doubt, ask the person before writing again, or do not write.
- **Phone and profile entries** block those channels for that person too.

## How fast it must apply

Opt-out deadlines are set by law and differ by country. Some laws give a short window counted in business days; the safest practice is to apply every opt-out the same day it arrives. Check the deadlines for the user's recipient countries with the `anti-spam-law-check` skill, and use the shortest one as the rule for everyone.

## Every batch, every tool

Make this a fixed step before any send:

1. Export the current master list.
2. Match it against the new batch on every rule above.
3. Remove matches from the batch. Do not just tag them; tagged rows get sent by mistake.
4. Count the removals and record them.
5. Push the master list into every tool that sends, if the tools support import.

When a new tool, mailbox or team member starts sending, load the master list into it before the first message goes out.

## Never remove an entry without a clear reason

Entries stay. The only reasons to remove one are that the person has since asked, in writing, to hear from the user again, or the entry was a clear mistake (a colleague's typo). Record who removed it and why. A new campaign, a new tool, or a new year is not a reason.

An erasure request is the hard case. Deleting the person from the suppression list as well lets the next import bring them back. Regulators such as the UK ICO describe keeping the minimum detail needed to suppress them instead. Check the guidance for the user's region, tell the person what is kept and why, and let the user decide with that in view.

## Audit

Once a month, or after any complaint, check:

- Every tool's own opt-out list is present in the master list.
- The master list is present in every tool.
- No address on the list received a message after its entry date. If one did, find out how, fix the gap, and tell the user plainly.

## Ask first

The agent can build the file and the matching step. Changing lists inside live sending tools, importing or deleting entries, needs the user's OK each time.
