---
name: anti-spam-law-check
description: "Checks which anti-spam and privacy rules apply to a cold email campaign (CAN-SPAM in the US, GDPR and national ePrivacy rules in the EU, UK GDPR and PECR, CASL in Canada) from where recipients are, whether they are companies or sole traders, and where the data came from, then gives a pre-send checklist and says when to get a lawyer. Use when someone asks \"is cold email legal\", \"CAN-SPAM requirements\", \"GDPR cold email B2B\", \"can I email people without consent\", \"CASL implied consent\", \"do I need an unsubscribe link\", or is about to send to a new country."
license: MIT
---

# Cold Email Law Check: CAN-SPAM, GDPR, PECR and CASL

Cold email is legal in some places with conditions, and restricted or close to banned in others. The rules depend mostly on where the recipient is, not where the sender is. This skill finds out which rules apply, explains them in plain words, and produces a checklist the campaign must pass. It is general information, not legal advice. Rules change, and the agent tells the user to confirm with the official regulator and, for anything uncertain or high-volume, a qualified lawyer.

## Questions to ask first

1. Where is the sending business based?
2. Where are the recipients? List each country, and for the EU, each member state.
3. Are recipients at companies, or are some sole traders, freelancers or private individuals?
4. Are addresses personal to a named person (priya@company) or generic (info@company)?
5. Where did each address come from, and is the source recorded?
6. Has any recipient given consent, and can the user prove it?
7. Roughly how many messages, and is a third party sending on the user's behalf?

Do not guess the country from the email address. A .com domain says nothing about where the person sits, and a company in one country often has staff in several. Ask the user to confirm the country list, or mark unknown rows and treat them under the strictest rule on the list.

## The main regimes, in plain words

Treat these as a map for asking the right questions. Check every point against the current official guidance before relying on it.

**United States, CAN-SPAM Act.** An opt-out system: consent is not required for commercial email, including business to business, but each message must meet conditions. The Federal Trade Commission's compliance guide lists them, including: no false or misleading header information; no deceptive subject lines; identify the message as an advertisement where the rules require it; include a valid physical postal address; give a clear way to opt out; honor opt-outs within 10 business days; keep the opt-out working for at least 30 days after sending; and do not sell or pass on the addresses of people who opted out. The sender stays responsible when an agency sends for them. CAN-SPAM overrides most state commercial email laws, but state rules against false or deceptive email still apply. It also separates commercial messages from transactional or relationship messages; a cold pitch is commercial. Texts and phone calls fall under separate rules.

**European Union, GDPR plus national ePrivacy rules.** Two layers. GDPR applies to any personal data, which includes a named business email address. The sender needs a lawful basis (legitimate interests is often argued for business outreach and needs a written balancing test), must tell people where their data came from and how to object, at the latest in the first message, and must stop at once when someone objects to direct marketing. On top of that, each member state's ePrivacy rules decide whether unsolicited marketing email needs prior consent. They differ: some countries, Germany for example, generally require prior consent even for business email; others, France for example, generally allow professional email to professionals about their work with an opt-out. Check the national regulator for each country on the list.

**United Kingdom, UK GDPR plus PECR.** PECR's consent rule for marketing email covers individual subscribers, which includes sole traders and some partnerships. Email to corporate subscribers (such as limited companies) does not need prior consent under PECR, but the message must identify the sender and give a valid address to opt out, and UK GDPR still applies to named contacts. The UK has amended its data and marketing rules in recent years, so read the Information Commissioner's Office guidance as it stands now.

**Canada, CASL.** A consent system. Commercial electronic messages need express or implied consent. One form of implied consent covers addresses a person has published conspicuously without a statement refusing messages, where the message is relevant to their business role. Messages must identify the sender with contact details and include an unsubscribe mechanism that takes effect within 10 business days. The sender has to be able to prove consent, so record where and when each published address was seen and what it said. Check the regulator's current guidance for the records it expects.

**Other countries.** Australia, Singapore, India, Pakistan, the Gulf states, Brazil, South Africa and many more have their own spam, telecom or data protection laws with different consent tests, deadlines and penalties. Do not assume one country's rules carry over. Find the official regulator and read its guidance, or tell the user to take local advice.

## What every message should have anyway

Even where the law asks for less, these protect the sender's reputation and are expected by major mailbox providers:

- A real sender name and a reply-to address someone reads.
- A truthful subject line and no faked headers or fake replies.
- The sender's company name and contact details, including a postal address where required.
- A plain way to opt out that works the first time, with no login or form needed.
- A one-line note on where the contact came from, where the region expects it.
- Every opt-out added to the suppression list across all tools (see `suppression-list-manager`).

## Pre-send checklist

```text
[ ] Recipient countries listed; rules for each checked against the official source on <date>
[ ] Contacts needing consent removed, or consent recorded with proof
[ ] Sole traders and personal addresses handled under the stricter rule
[ ] Lawful basis recorded; balancing test written where legitimate interests is used
[ ] Data source recorded per contact
[ ] Sender identity, postal address and opt-out in every message
[ ] Opt-out honored within the shortest deadline among recipient countries
[ ] Suppression list loaded and checked against this batch
[ ] Privacy notice explains outreach data, source and right to object
[ ] Agency or tool contracts cover who is responsible for compliance
```

## When to stop and get advice

Tell the user to talk to a lawyer before sending when: the list spans several strict-consent countries; recipients include consumers or sole traders; the data came from a vendor with unclear origins; the volume is large; the sector is regulated (health, finance, children); or a regulator or recipient has already complained. The agent does not decide that a campaign is legal. It lists what it checked and what is still open, and the user makes the call.
