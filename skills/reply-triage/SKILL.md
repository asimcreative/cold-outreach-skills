---
name: reply-triage
description: "Sorts replies to cold outreach into clear types (interested, not now, wrong person, objection, opt-out, angry or legal, auto-reply, bounce), drafts a fitting answer for the user to send, lists the record changes, and makes sure every opt-out stops all further contact. Use when someone asks \"how do I reply to this prospect\", \"they said not interested\", \"someone asked how I got their email\", \"how to respond to cold email replies\", \"they referred me to a colleague\", \"handle objections by email\", or pastes replies from a campaign."
license: MIT
---

# Cold Email Reply Handling and Triage

A reply is the point of outreach, and how it is handled matters more than the first email. A fast, human answer to an interested reply wins meetings. A clean, immediate stop for a "no" protects the sender's name and keeps them within the law. This skill classifies each reply, drafts the response, and lists the record changes. The user reads and sends every answer.

## Classify each reply

```text
Type            What it looks like                               Action
Interested      asks a question, wants info, suggests a time     answer fast, move to a call or next step
Not now         "maybe next quarter", "busy until..."            thank, ask permission to follow up on a date
Wrong person    "talk to X", "not my area"                       thank, ask if they mind you mentioning them
Objection       "we already use Y", "too expensive"              one short, honest answer, no pressure
Opt-out         "stop", "remove me", "not interested", "unsubscribe"  suppress at once, short confirmation or none
Angry or legal  "how did you get my email", "this is spam", threats    suppress, answer the source question honestly, flag to user
Auto-reply      out of office, left the company                  pause or remove, note return date or new contact
Bounce          delivery failure                                 suppress the address, log the code
```

When unsure whether a reply is an opt-out, treat it as one. "Not interested" means stop, even if they did not use the word unsubscribe.

## Draft answers

All examples are hypothetical.

**Interested.** Answer the question they asked, first and briefly. Then offer two concrete times or a booking link, not both. Reply within hours where possible.

```text
Thanks Priya. Short answer: yes, it works with your current stock system, no migration. Would Tuesday 10:00 or Thursday 15:00 work for 20 minutes? Happy to fit your time instead.
```

**Not now.** Ask before scheduling a follow-up, and record the date they gave. Do not keep them in the sequence.

**Wrong person.** Ask whether you may say they pointed you over. Writing to the colleague with "Priya said you handle this" without her OK is a false claim.

**Objection.** One honest sentence that addresses it, plus a way out. If the honest answer is that the user's offer is not better for them, say thanks and close.

**Opt-out.** Stop now, in every tool. A brief confirmation is polite where the law allows it ("Understood, you will not hear from me again"). Do not argue, do not ask why, do not send "one last thing".

**"How did you get my email?"** Answer truthfully with the source recorded in the list (a company page, a directory, a vendor), offer removal, and remove them unless they say otherwise. In places with data access rights, such a question may be the start of a formal request; flag it to the user, who may need to answer within a legal deadline (under the GDPR and UK GDPR, usually one month for a request to see their data).

**Angry or legal threat.** Suppress, apologise for the unwanted message without admitting anything legal, and pass to the user. Do not reply on your own to anything that mentions a regulator, a lawyer or a complaint.

## Update the record

For each reply, list the changes for the user to make or approve:

- Status in the prospect list (replied, meeting, not now with date, do_not_contact).
- Sequence stopped for this person, and paused for the rest of the account if needed.
- Suppression list updated for every opt-out, bounce and angry reply, across every tool and mailbox.
- The reply type counted for `outreach-results-review`.
- For "wrong person", a new row for the referred contact with the source "referred by <name>, with permission" or "named in reply, permission not given".

## Speed and ownership

Interested replies cool quickly. Ask the user who answers replies and how often they check. If nobody can answer within a working day, the campaign is sending faster than the team can talk, and volume should drop.

## Ask first

Show each draft to the user. Do not send replies, book meetings, or forward a reply to a colleague on the user's behalf unless they have approved that specific message. Suppression updates can be prepared in advance, but confirm before changing shared lists.
