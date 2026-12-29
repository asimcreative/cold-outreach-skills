---
name: sending-domain-setup
description: "Sets up a domain and mailboxes for cold email so messages authenticate and build reputation slowly: main or secondary domain, SPF, DKIM and DMARC records, alignment, a gradual warm-up, modest daily volume, and a header test that proves each check passes. DNS changes need the user's OK. Use when someone asks \"set up a domain for cold email\", \"SPF DKIM DMARC for outreach\", \"how many emails per day per inbox\", \"how to warm up a new domain\", \"should I cold email from my main domain\", or is starting outreach from scratch."
license: MIT
---

# Cold Email Domain Setup: SPF, DKIM, DMARC and Warm-up

Mailbox providers decide where a message lands partly from who sent it and how that sender has behaved before. A new domain has no history, and a domain with broken authentication looks like a forgery. This skill sets up the sending side so that messages prove who sent them and the reputation grows slowly and honestly. DNS changes and mailbox purchases cost money and can break existing email, so every change needs the user's OK first.

## Main domain or a second one

Many teams send cold email from a second domain so that a bad week does not hurt the main domain that carries invoices and customer mail. Explain the trade-off and let the user choose.

- **Main domain:** most trusted by readers, but any reputation damage hits all company email.
- **Second domain** (for example a short variant of the brand name on another ending): protects the main domain, but readers may trust it less.

If a second domain is used, it must clearly belong to the same company: same company name in the signature, a simple site or a redirect to the main site, and nothing that imitates another business. A domain chosen to look like someone else's brand is impersonation; refuse to help with that.

## Before touching DNS

- Find out who runs DNS for the domain and get access through the user, never by guessing passwords.
- List the existing TXT records. A domain may already have an SPF record or DMARC policy, and two SPF records break both.
- Find out which mail service hosts the mailboxes and which tool will send. Each may need to be included in SPF and to sign with DKIM.

## The three records

Examples use placeholder names. The real values come from the mail provider's setup page.

**SPF** lists the servers allowed to send for the domain. One TXT record at the domain root.

```text
example-mail.com.  TXT  "v=spf1 include:_spf.mailhost.example ~all"
```

Only one SPF record per domain. If two services send, merge them into one record. SPF allows at most 10 DNS lookups in total; long chains of includes can exceed it and make SPF fail. SPF checks the envelope sender (the Return-Path), not the visible From address, so an SPF pass only counts for DMARC when that domain matches the From domain.

**DKIM** signs each message with a key. The provider generates the key and gives a selector name; publish its public key where they say.

```text
selector1._domainkey.example-mail.com.  TXT  "v=DKIM1; k=rsa; p=<public key from provider>"
```

Use a 2048-bit key where the provider offers one. Some DNS panels need a long key split into several quoted strings inside one TXT record. A key pasted with a line break or a missing character fails, so test after publishing.

**DMARC** tells receivers what to do when SPF and DKIM do not line up with the visible From domain, and where to send reports.

```text
_dmarc.example-mail.com.  TXT  "v=DMARC1; p=none; rua=mailto:dmarc-reports@example-mail.com"
```

Start with `p=none` to collect reports, read them for a few weeks, then move toward `quarantine` or `reject` once all real senders pass. Changing the policy on the main domain affects all company mail, so go slowly there.

Two traps. A sending subdomain (for example `outreach.example.com`) follows the parent domain's DMARC policy unless it has its own record or the parent sets a subdomain policy with `sp=`. And if the `rua` address is on a different domain, that domain must publish a record allowing it to receive the reports, or the reports are not sent.

Also check that the sending service uses TLS and that the sending IP has valid reverse DNS. Hosted mail providers usually handle both.

## Provider sender rules

Large mailbox providers have published requirements for senders, especially high-volume ones: authentication with SPF and DKIM, a DMARC record, alignment with the From domain, low spam complaint rates, and easy unsubscribe for bulk mail. Google, for example, describes thresholds in its email sender guidelines. These rules have tightened in recent years. Read each provider's current sender page before launch rather than relying on remembered numbers.

## Warm-up and volume

- Start each new mailbox with real, low-volume mail: messages to colleagues, partners and existing contacts who will reply.
- Increase cold volume in small steps over several weeks, and only while bounces and complaints stay low.
- Spread sending across the working day, not in bursts.
- Keep daily volume per mailbox modest. There is no safe number that fits everyone; it depends on the domain's age, the list quality and the provider. Start low, watch the results, and raise slowly.
- Automated warm-up services that trade fake opens and replies between accounts may break a mail provider's terms and can stop working without notice. Tell the user the risk and let them decide.

Adding many new domains and mailboxes to send more volume from a weak list does not fix the list. It spreads the damage.

## Prove it works

Send a test message from each mailbox to accounts at two or three major providers that the user controls. Open the full headers and look for:

```text
spf=pass   dkim=pass   dmarc=pass   (and the From domain matching the signing domain)
```

Then:

- Sign up for the postmaster tools that major providers offer, to see reputation and complaint data over time.
- Check the domain and sending IP against public blocklists.
- Confirm the reply-to inbox receives replies and that someone reads it.

Record the final DNS values, the date, and who approved each change, so the next person can fix problems without guessing.
