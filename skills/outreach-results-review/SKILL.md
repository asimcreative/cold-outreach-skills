---
name: outreach-results-review
description: "Reviews cold email campaign results with honest metrics (bounce, reply, positive reply, opt-out and meeting rates, counted per person) by segment, step and sender, explains why open rates mislead, shows how wide small-sample results are, and picks one or two changes to test next. Use when someone asks \"is my cold email campaign working\", \"what is a good cold email reply rate\", \"analyze my outreach stats\", \"why am I getting replies but no meetings\", \"which sequence step works\", or shares campaign numbers."
license: MIT
---

# Cold Email Campaign Metrics Review

Outreach tools show many numbers. Most of them answer the wrong question. This skill reads the results the way a careful sales lead would: by segment and by step, with replies counted by type, with warnings where the sample is too small to mean anything, and with a short list of changes to test next.

## Metrics, defined

Agree on these definitions with the user, and compute from the raw counts, not from the tool's summary.

```text
sent                  messages attempted
delivered             sent minus bounces
bounce rate           bounces / sent
reply rate            people who replied / people delivered to
positive reply rate   interested replies / people delivered to
opt-out rate          opt-outs (any form) / people delivered to
meeting rate          meetings held / people delivered to
```

Count people, not messages, for reply and meeting rates. A sequence of five emails to 100 people is 100 people, not 500 chances. Take auto-replies and bounce notices out of the reply count; many tools count an out-of-office as a reply.

## Why opens mislead

Open tracking counts when an invisible image in the email is loaded. Some mail apps load images through privacy features whether or not the person read the message, which inflates opens. Others block images by default, which hides real reads. Tracking images and rewritten links are also extra signals that filters may weigh against a message. Use opens, if at all, only to spot a sudden collapse that may mean messages are landing in spam. Do not choose subjects or copy based on open rate.

## Questions to ask about the numbers

Ask the user for the counts above broken down by segment (profile), by sequence step, and by sender. Then look for:

1. **Bounce rate.** If it is more than a small share, the list is the problem. Fix that before anything else (`email-address-verification`).
2. **Opt-outs and complaints high, replies low.** The message reaches the wrong people, or reads as spam. Revisit the profile and the first line.
3. **Replies fine, positive replies low.** The audience reacts, but not to the offer. Check the reason and ask in the first email.
4. **Positive replies fine, meetings low.** The hand-off is slow or the ask after the reply is too big. Look at reply speed (`reply-triage`).
5. **One segment far ahead of others.** Shift effort toward it, then check the profile against why.
6. **Replies by step.** If later steps bring almost nothing, shorten the sequence. If step 2 or 3 brings many, keep them.
7. **Sudden drop across everything.** Look for a deliverability problem (`inbox-placement-diagnosis`) before blaming copy.

There is no universal "good" reply rate. It depends on market, offer, list quality and region. Compare the user's segments and their own past results, not numbers from blog posts.

## Small samples

Most cold campaigns are small, and small numbers swing a lot by chance. Say so every time.

Hypothetical: segment A, 3 positive replies from 60 people; segment B, 5 from 60. That is not enough to say B is better. As rough 95% ranges (Wilson intervals), 3 of 60 is about 1.7% to 13.7% and 5 of 60 is about 3.6% to 18.1%. The ranges overlap almost entirely. Treat it as a hint, keep sending to both, and look again when each has a larger count. If the user wants, compute a confidence interval from their counts and show how wide it is.

## Weekly review template

```text
Week of <date>   Sender(s): <names>
Segment      | People | Bounce % | Reply % | Positive % | Opt-out % | Meetings
<profile A>  |        |          |         |            |           |
<profile B>  |        |          |         |            |           |
Replies by step: 1: _  2: _  3: _  4: _  5: _
Median time to answer interested replies: _
What changed this week: 
Biggest finding (with sample size caveat):
One change to test next week:
```

## Turn findings into action

Recommend one or two changes at a time, each tied to a finding, and say how the user will know if it worked. Changing the list, the copy and the volume all at once makes the next review impossible to read. The user decides what to change; the agent does not edit live campaigns, pause senders or change sending volume without approval.
