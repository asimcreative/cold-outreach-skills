---
name: prospect-list-builder
description: "Builds a B2B prospect list from a written customer profile using lawful sources, with fixed columns, a recorded source for every contact, a cleaning pass, a suppression check and small batches. Use when someone asks \"build me a lead list\", \"find prospects for cold email\", \"make a list of companies to contact\", \"where do I get B2B contacts\", \"should I buy an email list\", \"lead list template\", or wants a spreadsheet of accounts and people to reach out to."
license: MIT
---

# B2B Prospect List Builder

A prospect list is a working file, not a trophy. A short list where every row fits the profile and every contact has a known source beats a large list nobody can explain. This skill builds the list in batches, records where each fact came from, and leaves out anyone who should not be contacted.

## Before collecting rows

Confirm three things with the user:

1. **A written profile exists.** If not, build one first with the `ideal-customer-profile` skill. Filtering without one produces noise.
2. **Which regions the recipients are in,** and whether the user has checked the rules for cold contact there. Some places require prior consent even for business email. The `anti-spam-law-check` skill covers this.
3. **How many messages the user can really handle.** Every reply needs a human answer. A list larger than the user can follow up on in a few weeks goes stale.

## Where rows may come from

Use sources the user is allowed to use, and say which is which.

- **Company websites:** team pages, contact pages, press pages. Read the site's terms and its robots rules before any automated collection. Manual reading is the safe default.
- **Public business registers and directories:** trade associations, chamber of commerce lists, event exhibitor lists, public tender records. Check each directory's terms on reuse.
- **Job boards and news:** for triggers, not for contact details.
- **Data vendors:** licensed databases. Ask the user to confirm the vendor's licence allows cold outreach in the target regions and that the vendor states how the data was collected.
- **The user's own network and past contacts:** often the best rows, but people who asked to stop hearing from the user must stay off.

Do not suggest scraping a site that forbids it, getting around a login, rate limit or captcha, or collecting personal email addresses (home, family, private accounts). If a source is unclear, ask the user before using it. Bought lists of unknown origin carry high bounce and complaint rates and often break consent rules; explain the risk and let the user decide with that in view.

## Columns

Keep one row per person. Use the same columns every time so later tools can read the file.

```text
account_name | account_domain | country | staff_range | profile_name
trigger | trigger_source_url | trigger_date
first_name | last_name | title | role_type (pain / signer / blocker)
email | email_status | email_source | profile_url
phone_if_public_business_line | notes | added_on | added_by
status (new / contacted / replied / do_not_contact)
```

`email_source` matters. Several privacy laws give people the right to know where their details came from, and a complaint is far easier to answer with a recorded source. Write the page or vendor, not just "web".

## Order of work

1. List accounts first, without people. Check each against the profile and the disqualifiers. Drop any that fail one disqualifier.
2. Note the trigger and its date. A trigger older than the user's chosen window (often a few months) is no longer a reason to write now.
3. For each kept account, find one or two people in the roles from the profile. Two people at one small company is usually the upper limit; more feels like a campaign against them.
4. Find or verify the business email. Run the `email-address-verification` skill on the batch before anything is sent.
5. Check every row against the user's suppression list. Anyone on it is removed, not marked.
6. Hand over the batch for research and writing.

## Batch size

Build in batches the user can research and answer well, for example 25 to 100 rows at a time. Smaller batches let the user see which segment replies before spending effort on the rest. Do not pick a sending volume here; that depends on the sending setup (see `sending-domain-setup`).

## Cleaning pass

Before handing over, check:

- Duplicate people (same email, or same name at same domain).
- Duplicate accounts under different spellings or domains.
- Titles that do not match the profile roles.
- Generic inboxes such as info@ or sales@ marked as such, not mixed with named people.
- Rows with no source recorded.
- Rows for people at existing customers, open deals or partners. Those need a different conversation, not a cold email.
- Rows in regions the user has not cleared.

Report how many rows were dropped and why, so the user can see the list is honest.

## Ask first

Get the user's go-ahead before paying for any data, signing up to a vendor, or running any automated collection. Never upload the list to a sending tool on your own.
