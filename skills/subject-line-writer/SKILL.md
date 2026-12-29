---
name: subject-line-writer
description: "Writes honest cold email subject lines that look like a note between colleagues, pairs each with its preview text, avoids misleading and filter-prone patterns, and sets up a fair A/B test judged on replies rather than opens. Use when someone asks \"subject line for cold email\", \"best cold email subject lines\", \"B2B email subject line ideas\", \"my open rate is low\", \"A/B test subject lines\", or wants several options to choose from."
license: MIT
---

# Cold Email Subject Line Writer

In a cold email, the subject line has one job: get the message opened by the right person without misleading them. Clever lines often hurt, because they look like marketing. A short, plain line that names something relevant to the reader usually does better, and it keeps the sender on the right side of rules that forbid deceptive subject lines.

## What the reader sees

On most phones and desktop clients the reader sees three things together: sender name, subject line, and the first words of the body as a preview. Write them as one unit.

- **Sender name:** a real person, optionally with the company ("Sam at Example Stockworks").
- **Subject:** short. A few words that fit on a phone screen without being cut.
- **Preview:** the first line of the email. If the first line starts with "Hi Priya," the preview shows that, then the opening fact. That is fine. Do not hide preview text tricks in the email.

## Patterns that tend to work

All examples are hypothetical.

- **Their topic, in their words:** "second site stock counts", "support hiring", "month-end close".
- **The trigger:** "the Leeds opening", "new help desk".
- **A real mutual reference:** "Ana suggested I write", only if Ana did and agreed to be named.
- **A plain question:** "question about onboarding".

Lowercase or sentence case both read as personal. Title Case Every Word reads as a newsletter.

## Patterns to avoid

- **Deception.** A fake "Re:" or "Fwd:", "Your invoice", "Meeting confirmed", or anything that suggests an existing relationship or transaction. In the United States, the CAN-SPAM Act forbids subject lines that mislead about the content of the message, and many other countries have similar rules. Beyond the law, it destroys trust on the first open.
- **Hype and pressure:** "Last chance", "Act now", money symbols, many exclamation marks, all caps.
- **Clickbait:** "Quick question" with no topic, or "You won't believe". These are so common they are ignored.
- **The prospect's first name alone** as the subject. It reads as automated.
- **Long lines** that are cut off before the point.

## Write options

For each email, give three to five options of different types, each with the preview line it pairs with. Mark one as the recommended choice and say why in a sentence.

```text
1. second site stock counts       | preview: "Hi Priya, saw your new Leeds warehouse opened in March..."
2. the Leeds opening              | same preview
3. question about stock counts    | same preview
Recommended: 1. Names her problem in four words and matches the first line.
```

## Testing fairly

Open rates are a weak measure. Some mail apps load tracking images for privacy reasons whether or not the person read the email, and others block them. Judge subject lines mainly on reply rate, and on positive reply rate where the user labels replies.

Small lists cannot prove much. Say this plainly with an example.

Hypothetical: variant A gets 4 replies from 100 sends, variant B gets 7 from 100. That difference could easily be chance at this size: a two-sided Fisher exact test on these counts gives p of about 0.54, far from any usual threshold. Do not declare a winner. Keep testing, or treat the result as a weak hint.

Rules for a test the user can trust:

- Change only the subject. Same body, same sender, same days, same segment.
- Split recipients at random, not by order in the list.
- Decide before the test how many sends each side needs and what result counts as a win.
- Run one test at a time per segment.
- Record the result even when there is no clear winner.

If the user wants a real significance check, offer to compute one from their counts and explain what it means. Do not invent a threshold for them.

## Before use

Read the line next to the body. If the reader opened because of the subject, would the first sentence feel like it delivered what the subject said? If not, change the subject. The user picks the final line; the agent does not change subject lines inside a live campaign without their OK.
