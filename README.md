# Cold Outreach Skills: 15 agent skills for cold email and B2B outreach that is relevant, short, honest, lands in the inbox and stays within anti-spam law

**Cold Outreach Skills is a free, open-source collection of 15 agent skills for cold email and B2B outreach: defining an ideal customer profile, building a lawful prospect list, researching accounts, writing personalized first lines, subject lines and follow-up sequences, setting up SPF, DKIM and DMARC, fixing emails that go to spam, and checking CAN-SPAM, GDPR and CASL rules. Each skill is a SKILL.md file that teaches an agent the order of work, the traps and the checks for one outreach task, for founders, freelancers and sales teams. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/cold-outreach-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/cold-outreach-skills/actions/workflows/ci.yml) [![Skills: 15](https://img.shields.io/badge/skills-15-0c6b4e.svg)](#all-15-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/cold-outreach-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

> **Note:** These skills explain anti-spam and privacy rules in general terms for planning. They are not legal advice. The rules differ by country and change over time, so check the official regulator for each recipient country and talk to a qualified lawyer before sending at volume or into strict-consent regions.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/cold-outreach-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/cold-outreach-skills --skill cold-email-writer
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/cold-outreach-skills
/plugin install cold-outreach-skills@cold-outreach-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 15 skills

| Skill | What it does |
| --- | --- |
| [account-research-brief](skills/account-research-brief/SKILL.md) | Researches one prospect company and one contact in a set time box and writes a one-minute brief: what they do, a recent trigger, the likely problem, one fact worth mentioning, signal strength and sources, with personal and private details left out. |
| [anti-spam-law-check](skills/anti-spam-law-check/SKILL.md) | Checks which anti-spam and privacy rules apply to a cold email campaign (CAN-SPAM in the US, GDPR and national ePrivacy rules in the EU, UK GDPR and PECR, CASL in Canada) from where recipients are, whether they are companies or sole traders, and where the data came from, then gives a pre-send checklist and says when to get a lawyer. |
| [cold-email-writer](skills/cold-email-writer/SKILL.md) | Writes a short, plain-text first cold email: a personal first line, the reason for writing, one piece of real proof, one easy question as the ask, and the sender details and opt-out the law and good practice need. |
| [email-address-verification](skills/email-address-verification/SKILL.md) | Checks a batch of prospect email addresses before sending, in order: syntax, typos, MX records, role and disposable addresses, catch-all domains and verification service results, then sorts each into send, hold or drop so bounces stay low. |
| [follow-up-sequence-planner](skills/follow-up-sequence-planner/SKILL.md) | Plans a short cold email follow-up sequence after a first message: how many touches, the gaps between them, what new value each adds, when to switch channel, stop rules for replies, opt-outs and bounces, and a polite last message. |
| [ideal-customer-profile](skills/ideal-customer-profile/SKILL.md) | Defines who to contact before any list is built, from the user's real best and worst customers: account traits, the roles that feel the problem, public triggers that make now a good time, and disqualifiers, written so a list can be filtered on it. |
| [inbox-placement-diagnosis](skills/inbox-placement-diagnosis/SKILL.md) | Diagnoses why cold emails land in spam, bounce or stop getting replies by checking evidence first (headers, SMTP bounce codes, postmaster data, blocklists, volume, list quality, content), then fixes the real cause and plans a paused, slower recovery. |
| [outreach-results-review](skills/outreach-results-review/SKILL.md) | Reviews cold email campaign results with honest metrics (bounce, reply, positive reply, opt-out and meeting rates, counted per person) by segment, step and sender, explains why open rates mislead, shows how wide small-sample results are, and picks one or two changes to test next. |
| [personal-first-line-writer](skills/personal-first-line-writer/SKILL.md) | Writes the opening line of a cold email or message from one true, recent, work-related fact about the prospect, then bridges it to the reason for writing, with the source next to each line. |
| [professional-network-messages](skills/professional-network-messages/SKILL.md) | Writes connection requests and first messages for professional networking sites that read as one person writing to another and stay within the site's rules: an honest reason to connect, no pitch in the request, a useful message after acceptance, and a clear stop when there is no interest. |
| [prospect-list-builder](skills/prospect-list-builder/SKILL.md) | Builds a B2B prospect list from a written customer profile using lawful sources, with fixed columns, a recorded source for every contact, a cleaning pass, a suppression check and small batches. |
| [reply-triage](skills/reply-triage/SKILL.md) | Sorts replies to cold outreach into clear types (interested, not now, wrong person, objection, opt-out, angry or legal, auto-reply, bounce), drafts a fitting answer for the user to send, lists the record changes, and makes sure every opt-out stops all further contact. |
| [sending-domain-setup](skills/sending-domain-setup/SKILL.md) | Sets up a domain and mailboxes for cold email so messages authenticate and build reputation slowly: main or secondary domain, SPF, DKIM and DMARC records, alignment, a gradual warm-up, modest daily volume, and a header test that proves each check passes. |
| [subject-line-writer](skills/subject-line-writer/SKILL.md) | Writes honest cold email subject lines that look like a note between colleagues, pairs each with its preview text, avoids misleading and filter-prone patterns, and sets up a fair A/B test judged on replies rather than opens. |
| [suppression-list-manager](skills/suppression-list-manager/SKILL.md) | Keeps one master do-not-contact list across every sending tool, mailbox and team member: what goes on it, how to match people and whole companies, how fast opt-outs must apply, how to check each new batch against it, and how to keep only the data needed. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| Nobody replies to my cold emails. Can you fix this draft? | [cold-email-writer](skills/cold-email-writer/SKILL.md) |
| I don't know who I should be emailing in the first place. | [ideal-customer-profile](skills/ideal-customer-profile/SKILL.md) |
| My first lines sound generic. Make them personal without being creepy. | [personal-first-line-writer](skills/personal-first-line-writer/SKILL.md) |
| Is it legal to cold email people in the UK, the EU or Canada? | [anti-spam-law-check](skills/anti-spam-law-check/SKILL.md) |
| My outreach emails started going to spam and I do not know why. | [inbox-placement-diagnosis](skills/inbox-placement-diagnosis/SKILL.md) |
| How many follow-ups should I send, and what do I say in them? | [follow-up-sequence-planner](skills/follow-up-sequence-planner/SKILL.md) |

## Who it is for

For founders, freelancers, agency owners and small sales teams who send their own cold email or networking messages and want replies without burning their domain or their name. You get skills that turn real customers into a target profile, build and verify a list with a recorded source for every contact, write openers from facts rather than flattery, keep sequences short and useful, set up sending domains that authenticate, handle replies and opt-outs properly, and read results without fooling yourself. The agent drafts and checks; it never sends a message, buys data or changes a live campaign without your OK.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the cold-email-writer skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### Is cold emailing legal?

It depends mainly on where the recipient is. The US allows commercial email without prior consent if each message meets CAN-SPAM conditions such as a postal address and a working opt-out, while Canada and several EU countries require consent, and the UK treats companies and sole traders differently. Check the official regulator for each recipient country and ask a lawyer before sending at volume.

### How many cold emails can I send per day without going to spam?

There is no safe number that fits every sender. It depends on the domain's age and authentication, the list quality and the mailbox provider, so start low on a warmed-up mailbox, raise volume in small steps, and stop raising it as soon as bounces, complaints or spam placement go up.

### How many follow-up emails should I send after no reply?

Many teams use three to five touches in total over a few weeks, with growing gaps and each message adding something new. Stop at once for any reply, opt-out or bounce, and treat "not interested" as an opt-out.

### What is a good reply rate for cold email?

There is no universal benchmark: it varies with market, offer, list quality and region, and published figures are rarely measured the same way. Compare your own segments and past campaigns on replies, positive replies and meetings, and treat small samples as hints, not proof.

### Do I need SPF, DKIM and DMARC for cold email?

Yes. Large mailbox providers publish sender requirements that include SPF and DKIM authentication and a DMARC record aligned with the From domain, and they have tightened them in recent years. Check each provider's current sender guidelines before launch.

### Should I send cold email from my main domain?

Many teams use a second domain so that a reputation problem does not affect invoices and customer mail, but it must clearly belong to the same company. Either way, set up SPF, DKIM and DMARC, warm up slowly and keep daily volume modest.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/cold-outreach-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
