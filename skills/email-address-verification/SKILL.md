---
name: email-address-verification
description: "Checks a batch of prospect email addresses before sending, in order: syntax, typos, MX records, role and disposable addresses, catch-all domains and verification service results, then sorts each into send, hold or drop so bounces stay low. Use when someone asks \"verify my email list\", \"will these emails bounce\", \"how to check if an email address is valid\", \"what is a catch-all email\", \"my bounce rate is high\", \"email list cleaning\", or has guessed addresses from a name pattern."
license: MIT
---

# Email List Verification Before Cold Outreach

Every bounce tells the receiving mail provider that the sender does not know who they are writing to. A few bounces are normal. A batch with many of them can push a new sending domain toward the spam folder for everyone else on the list. This skill cleans the batch first and sorts each address into a clear bucket, so the user sends only to addresses that are likely to exist.

## Order of checks

Run the checks in this order. Each one is cheaper than the next, so stop early on an address that fails.

1. **Syntax.** One @, a valid domain part, no spaces, no trailing dots, no copied punctuation such as a closing bracket or a comma. Lowercase the domain part for matching; leave the part before the @ as the source wrote it.
2. **Typos in common domains.** Look for near misses of well-known mail domains and of the account's own domain. Fix only when the right spelling is certain; otherwise hold.
3. **Domain exists and accepts mail.** Look up the domain's MX records. If there is no MX record, senders fall back to the domain's A or AAAA record; no MX and no address record means mail cannot be delivered. A null MX record (one MX of `.` with priority 0) means the domain states it accepts no mail at all. A domain that redirects to another company after an acquisition may still accept mail but often for a short time only.
4. **Role addresses.** info@, sales@, admin@, support@, hello@ and similar reach a shared inbox. They are not personal contacts. Keep them only if the user decides a shared inbox is right for this message, and never mix them into a personalized sequence as if they were a person.
5. **Disposable or free personal mail.** Addresses at throwaway domains are dropped. Addresses at free consumer mail providers deserve a question: is this really the person's business address, and was it published for business contact? If not, drop it.
6. **Verification service.** A service connects to the receiving server and asks whether the mailbox exists, without sending a message. Results come back as valid, invalid, catch-all (accept-all) or unknown. Ask the user which service they use; do not sign them up. Uploading the list sends personal data to a third party, so get the user's OK first and check the service's data protection terms, especially for contacts in strict privacy regions.
7. **Freshness.** An address found a year ago may belong to someone who has left. If the source is old, check that the person still lists the role publicly.

## Buckets

```text
SEND   valid by the service, business domain, named person, recent source
HOLD   catch-all or unknown result, guessed from a pattern, or source older than the user's window
DROP   invalid, no mail server, disposable, syntax broken, person has left, on suppression list
```

## Catch-all domains

A catch-all server accepts every address at the domain, so verification cannot tell whether the mailbox is real. These addresses are a gamble. Options to offer the user:

- Send to a small share of held catch-all addresses in a later batch, once the domain has a track record, and watch the bounce results.
- Find the address published somewhere (a talk, a press release, an author page) to raise confidence.
- Reach the person on another channel instead.

## Guessed addresses

Building an address from a pattern (first.last@, first initial plus last@) is common. A guessed address is a hypothesis, not a contact. Treat it as HOLD until a service marks it valid. Never send to several pattern guesses for one person hoping one lands: each wrong one is a bounce.

## Things not to do

- Do not send test emails to check whether an address exists. That is the bounce the check is meant to avoid.
- Do not hammer a mail server with many probe connections; it can get the checking IP blocked and is unfriendly to the receiver.
- Do not remove the bounce history once sending starts. Hard bounces go straight to the suppression list so they are never tried again.

## Report

Give the user a short summary and the file with an `email_status` column filled in.

```text
Batch: 80 addresses
SEND 61 | HOLD 11 (7 catch-all, 4 guessed) | DROP 8 (5 invalid, 2 no MX, 1 left company)
Recommended: send the 61, keep the 11 for a later decision.
```

Mention that verification lowers bounce risk but does not remove it; mailboxes close every day. After the first send, compare the real bounce count with what verification predicted.
