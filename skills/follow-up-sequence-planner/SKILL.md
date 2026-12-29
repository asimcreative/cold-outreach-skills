---
name: follow-up-sequence-planner
description: "Plans a short cold email follow-up sequence after a first message: how many touches, the gaps between them, what new value each adds, when to switch channel, stop rules for replies, opt-outs and bounces, and a polite last message. Use when someone asks \"how many follow ups should I send\", \"follow-up email after no reply\", \"cold email sequence template\", \"outreach cadence\", \"breakup email\", \"when to stop following up\", or wants a multi-step campaign planned."
license: MIT
---

# Cold Email Follow-up Sequence Planner

Busy people miss email, so one or two well-spaced follow-ups are normal and not rude. Repeating the same pitch is. This skill plans a short sequence where each touch gives the reader something new, the gaps grow over time, and the sequence stops the moment the person replies, opts out, or bounces.

## Defaults to start from

These are common starting points, not rules. Adjust to the user's market and how busy their buyers are.

- **Total touches:** three to five, including the first email. More than that turns into pressure.
- **Gaps:** short at first, longer later, for example 3, then 5, then 7 or more business days.
- **Length:** each follow-up shorter than the one before.
- **Window:** the whole sequence fits in roughly three to five weeks.

Ask the user whether their buyers work on a weekly or monthly cycle (for example month-end close, school terms, quarterly planning) and avoid landing touches in the busiest days.

## Each touch adds something

Plan the new thing for each step before writing any of them.

```text
Touch 1  First email: fact, reason, proof, ask (cold-email-writer)
Touch 2  Add a different angle: a second problem the role often has, or a short how-to
Touch 3  Add evidence: a relevant example, a short case, a one-line answer to a common doubt
Touch 4  Change channel or person: a connection note, or ask who the right person is
Touch 5  Close the loop: a short last note that makes "no" easy
```

Never write "just bumping this", "circling back" or "did you see my last email" with nothing else. Each message should stand on its own if it is the only one they read.

## Same thread or new thread

- Reply in the same thread for touches 2 and 3 when they build directly on the first email. The reader sees the context.
- Start a new thread with a new subject when the angle changes a lot, or when the earlier email may have been filtered.
- Never fake a thread with "Re:" on a message that is not a reply.

## Switching channel

A second channel can help when the email has had no response. Keep it light and in line with each platform's rules: a connection request with a short note (see `professional-network-messages`), or a phone call to a published business number where the user has checked calling rules for that country. Do not message the same person on three channels the same day.

## Stop rules

The sequence stops for a person the moment any of these happens. Set these in the sending tool and check they work before launch.

- Any reply, positive or negative. A human reads it and decides the next step (see `reply-triage`).
- An opt-out request in any words ("stop", "remove me", "not interested", "unsubscribe").
- A hard bounce.
- An out-of-office reply that says the person has left. Pause on ordinary out-of-office and resume after their return date.
- Someone else at the same account replies. Pause the whole account to avoid two threads that ignore each other.

## The last message

Short, polite and final. It gives an easy out and no guilt.

```text
Hi Priya, I will stop here so I do not clutter your inbox. If stock across the two sites becomes a headache later, my details are below. All the best with the Leeds launch.
```

Hypothetical names. Do not use threats like "I will assume you are not interested and close your file". They read as a tactic.

## Plan output

```text
Sequence: <profile name>  Owner: <sender>  Region cleared: yes/no
Step | Bus. day | Channel | Thread | New value       | Ask           | Words
1    | 0        | email   | new    | trigger + proof | interest q    | ~100
2    | 3        | email   | same   | second angle    | interest q    | ~70
3    | 8        | email   | same   | short example   | right person? | ~60
4    | 15       | network | n/a    | connection note | none          | ~40
5    | 22       | email   | new    | close the loop  | none          | ~40
Stop on: reply, opt-out, bounce, left company, account reply
```

Days count business days from the first send, so the gaps are 3, 5, 7 and 7, and the plan runs a little over four weeks.

## Before launch

Show the full sequence to the user with every message written out. Get their OK before creating it in any tool or scheduling a single step. After launch, review the numbers with `outreach-results-review` before adding more steps.
