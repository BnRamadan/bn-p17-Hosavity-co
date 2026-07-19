<div align="center">

<br/>

<img src="https://res.cloudinary.com/dpvj7mybl/image/upload/v1767799831/logodark_ix0fsr.png" alt="Hosavity" width="110" />

<br/>
<br/>

# Hosavity
### Stability Like Gravity

**A bilingual cloud hosting platform with fully automated server provisioning.**

*Built for the gamers, developers and businesses the big hosting brands never learned to speak to.*

<br/>

`Private and proprietary` · `Live in production` · [hosavity.com](https://hosavity.com)

<br/>

</div>

---

## The Problem

Buying a game server or a VPS today means choosing between two bad options.

The global hosting giants sell you raw capacity and walk away. The panel is in English,
the support is a ticket queue, and if you want a ready Windows game server you are on
your own with an ISO, a rescue console and an evening of your life you will not get back.
The local resellers speak your language but run everything by hand, so "your server is
ready" can mean tomorrow, and the quality of what you receive depends on who happened to
be on shift.

Arabic-speaking customers get the worst of both. Every interface treats their language as
a translation bolted on afterwards, and nobody in the chain owns the outcome from payment
to a working machine.

Hosavity was built to close that gap: the automation discipline of a global provider,
delivered with the language, pricing and directness of a local one.

---

## What It Does

**Delivers a finished server, not a bare machine.**
The heart of the platform is a provisioning engine that takes freshly rented capacity and
turns it into a fully working Windows Server without a human touching a keyboard. It
prepares the disk, installs the operating system, configures networking and remote
access, secures the administrator credentials and reboots into a ready machine. It
detects the firmware and hardware profile of the target on its own and adapts, which is
why it works across servers from every major infrastructure vendor rather than one
blessed configuration. A job that traditionally costs a technician hours of careful
manual work completes in minutes, identically, every time.

**Shows the work while it happens.**
Provisioning is not a black box with a spinner. The operator watches a live streaming
console of the installation as it runs, line by line, and can reconnect mid-job without
losing the history. When something on the target machine is unusual, the log says so
immediately instead of failing silently an hour later.

**Puts real control in the customer's hands.**
Customers see the live status of their server from their dashboard and can restart or
power it down themselves, safely, with confirmation guards, without opening a support
conversation. Every action is verified against the customer's actual ownership before
anything happens.

**Speaks both languages as a native.**
The entire product exists in Arabic and English, with proper right-to-left layout that
was designed in from the first screen rather than mirrored at the end. Every email the
platform sends is written in both languages. The Arabic is not translated marketing copy;
it is how the product was written.

**Keeps the relationship human where it matters.**
Purchasing intentionally routes through a direct conversation with a real person rather
than an anonymous checkout. In this market, trust is built in conversation, and a
customer who can talk to the people running their server before paying is a customer who
stays. The platform verifies the buyer's identity first, so the sales side of that
conversation starts from a known, confirmed account.

**Runs its own operations.**
Subscription lifecycles manage themselves. Customers receive well-designed bilingual
reminders at 15, 7, 3 and 1 days before expiry, lapsed services are flagged
automatically, and activation, renewal and cancellation each trigger their own
professionally written notification. Five distinct transactional email journeys ship
with the platform, all branded, all responsive, all in two languages.

**Gives the business a real control room.**
The administrative panel tracks revenue, active services and expiry risk at a glance,
with visual warnings on anything approaching its end date. The full subscription book
can be searched, filtered and exported to spreadsheet form in one click for accounting
and planning. Creating, renewing or cancelling a service is a guarded workflow with
confirmation steps, not a raw database edit.

---

## Plans

Live gaming VPS tiers, as offered on the public site:

| Plan | vCPU | RAM | Storage | Network | Monthly |
|------|------|-----|---------|---------|---------|
| HO 01 | 4 cores | 8 GB | 75 GB SSD | 1 Gb | $9.69 |
| HO 02 | 6 cores | 12 GB | 100 GB NVMe | 1 Gb | $15 |
| HO 03 | 8 cores | 24 GB | 200 GB NVMe | 2 Gb | $30 |
| HO 04 | 12 cores | 48 GB | 300 GB NVMe | 2 Gb | $55 |
| HO 05 | 16 cores | 64 GB | 350 GB NVMe | 3 Gb | $82 |
| HO 06 | 24 cores | 96 GB | 400 GB NVMe | 3 Gb | $109 |

All gaming tiers include unlimited bandwidth, licensed Windows Server with Linux
available on request, tiered DDoS protection, and hosting locations in Germany, France
and Canada, with a 99.9% uptime commitment on the upper tiers. Domain services are live,
and shared web hosting and dedicated server tiers are announced and in preparation.

---

## How It Is Built

The features above are the visible part. Most of the actual work in this codebase is in
the part nobody sees, and it follows a small set of rules that were applied everywhere
rather than written down and forgotten.

**Authority lives on the server, never in the interface.**
Every privileged action is re-verified on the server against live records at the moment
it happens. What the client claims, what a request asserts, and what the interface chose
to display are treated as suggestions. A hidden button is not a permission, and a
customer can only ever operate a service the records prove is theirs.

**Nothing sensitive is trusted from the outside.**
Input is validated and sanitised at the point of entry, in depth, against entire
categories of hostile payloads rather than a list of known tricks. Bad data is rejected
where it arrives instead of being stored and dealt with later.

**Dangerous operations fail closed and ask twice.**
Anything irreversible, from cancelling a customer's service to writing an operating
system onto a disk, sits behind explicit confirmation and refuses to proceed on
ambiguity. An automation that touches a real machine is written with the assumption that
the machine will be in an unexpected state, because eventually one always is.

**The two languages are one product.**
Bilingual support is not a translation file bolted to an English application. Copy,
layout direction, typography and email templates were built as a pair from the start,
which is why the Arabic experience feels authored rather than converted.

**Polish is treated as an engineering requirement.**
The interface is built from a component system of more than fifty consistent pieces,
themed for light and dark, animated where it helps and still where it should be, and
tuned to stay fast on an ordinary phone on an ordinary connection.

---

## Security Posture

Security here is a design constraint, not a hardening pass at the end.

Accounts are confirmed through one-time verification codes before they can do anything
that matters. Administrative access is a separate, stricter regime with its own
authentication and its own tighter limits. Sensitive operations are aggressively rate
limited, repeated failed access attempts lock the account they target, and
authentication flows are engineered to resist automated abuse and account discovery.
Sessions are hardened, short-lived by design, and terminated the moment they fail
verification. The platform carries browser-level hardening, strict origin control, and
layered defences against injection in every form it arrives in, built on the principle
of allowing what is known good rather than blocking what is known bad.

**On this document specifically.**

This README deliberately contains no system architecture, no directory layout, no
endpoint inventory, no data model, no dependency or version information, no
configuration variable names, and no description of how any individual protection is
implemented. That is not an accident and it is not modesty. Published implementation
detail is reconnaissance: a version number is a lookup in a vulnerability database, an
endpoint list is a target list, and a described mechanism is a mechanism with a known
shape to work around. Nothing omitted here is needed to understand what this product is
or how seriously it was built.

Security concerns are handled privately through the contacts below. Please do not open a
public issue for anything security related.

---

## Status

The platform is live and serving customers at [hosavity.com](https://hosavity.com).

Current focus is commercial: growing the gaming VPS customer base, bringing the announced
web hosting and dedicated tiers to market, and deepening the provisioning engine's
coverage so that every new piece of rented capacity, from any vendor, becomes a finished
server in minutes. The direct, conversation-based sales model is a deliberate choice for
this stage of the business, not a missing feature.

This product was built to operate, not to demonstrate. It has been doing exactly that
since the day it went live.

---

## Confidentiality

This repository is private. Its contents, design, documentation and content are
proprietary and confidential. No part of this codebase may be copied, distributed,
disclosed, reused or derived from without prior written permission from the owner.
Access to this repository does not grant any licence to its contents.

---

## Contact

**Business and sales**
[hosavity.com](https://hosavity.com) · [hosavity@gmail.com](mailto:hosavity@gmail.com) · [WhatsApp](https://wa.me/201040264618)

**Development and security**
[BnRamadan](https://bnramadan.com) · [contact@bnramadan.com](mailto:contact@bnramadan.com)

<div align="center">

<br/>

**Hosavity**

*Stability Like Gravity. Built to run, built to last.*

</div>
