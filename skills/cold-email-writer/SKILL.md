---
name: cold-email-writer
description: "Writes a short, plain-text first cold email: a personal first line, the reason for writing, one piece of real proof, one easy question as the ask, and the sender details and opt-out the law and good practice need. Use when someone asks \"write a cold email\", \"cold email template\", \"B2B cold email example\", \"email to a prospect\", \"rewrite my cold email\", \"cold email to get a meeting\", or \"why is nobody replying to my cold emails\" and shares a draft."
license: MIT
---

# Cold Email Writer for B2B Outreach

A cold email is a short note from one person to another who did not ask for it. It earns a reply by being relevant, brief and easy to answer. This skill writes the first message of a sequence: about 50 to 125 words, plain text, one idea, one ask. Follow-ups are handled by `follow-up-sequence-planner`.

## Collect first

- The prospect's research brief or at least role, company and one fact.
- The offer in one sentence: what changes for the buyer, not what the product is.
- Proof the user can really stand behind: a named customer who agreed to be named, a result with numbers the user can show, a relevant thing they built. If there is none, the email will rely on relevance and a question. Do not invent proof.
- The ask the user wants.
- The sender's full name, role, company, and a physical business address if the target region requires one.
- How the recipient opts out. If the sending tool adds an unsubscribe link or header, test it. A reply-based opt-out works only if someone reads every reply and acts on it the same day.

## Shape

```text
[First line]   one true fact about them, bridged to the reason
[Reason]       why you are writing to them, in their terms
[Proof]        one short, real piece of evidence
[Ask]          one question that is easy to answer
[Sign-off]     name, role, company, address if needed
[Opt-out]      a plain way to say no more emails
```

Four short paragraphs at most. Each paragraph one to two sentences. White space matters on a phone screen.

## Choosing the ask

The bigger the ask, the fewer the replies. Match it to how warm the person is, which for a first cold email is not warm.

- **Interest question:** "Worth a short note on how they did it?" Lowest effort; a yes is a real signal.
- **Right person question:** "Are you the right person for this, or is it someone on the ops team?" Good when the role is unclear.
- **Specific short call:** "Open to 15 minutes next week?" Use when the trigger is strong and the offer is clear.
- **A resource:** a short checklist or teardown the user really made for this segment. Offer to send it; do not attach it.

Never ask two things at once.

## Proof without invention

Proof must be true, checkable and allowed. Ask the user:

- "Can we name this customer, or should we describe them ('a 40-person dental group')?"
- "Where does this number come from, and over what period?"

Results vary by customer, so phrase results as what happened for one customer, not what the reader will get. Remove any promise of a result.

## Format rules for deliverability and trust

- Plain text or very light formatting. No images, no tracking pixels if the user can turn them off, no attachments in a first message.
- At most one link, and only if it helps. Many links, link shorteners and mismatched link text look like phishing.
- No fake "Re:" or "Fwd:", no fake urgency, no misleading subject line.
- Sender name is a real person. Reply-to goes to an inbox someone reads.
- Spell the prospect's name and company exactly as they do.

## Worked example

Hypothetical prospect and numbers, to show the shape only.

```text
Subject: second site stock counts

Hi Priya,

Saw your new Leeds warehouse opened in March. Running stock across two sites is usually where counts start to drift.

We help small distributors keep one live count across locations. A 30-person food wholesaler we work with cut their monthly recount from two days to an afternoon.

Worth a short note on how they set it up?

Sam Patel
Operations Lead, Example Stockworks
<business postal address, if required in your region>

If this is not relevant, reply "no thanks" and I will not email again.
```

## Review before it goes anywhere

- Under about 125 words, not counting the signature.
- The first line would be false for a different prospect.
- No sentence starts with "We are a leading" or describes features the reader did not ask about.
- Every claim is something the user confirmed is true.
- One ask, phrased as a question.
- Sender identity and a working opt-out are present, and any extra items the region needs are in. For example, US rules expect a commercial message to be identifiable as one and to carry a postal address; `anti-spam-law-check` covers each region.
- Read aloud: it sounds like a person, not a brochure.

Show the draft to the user. Do not send it, schedule it or load it into a sequence tool until they say so.
