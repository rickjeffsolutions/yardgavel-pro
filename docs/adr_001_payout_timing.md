# ADR-001: Synchronous ACH Initiation at Hammer-Drop

**Date:** 2024-11-07
**Status:** Accepted (reluctantly)
**Author:** me (Rowan), 1:47am, third coffee, don't ask
**Deciders:** Rowan Callahan, Petra Vasić, that guy from compliance whose name I keep forgetting — Karl? Kurt?
**Ticket:** YARD-441, CR-2291

---

## Context

When a lot closes at auction (what we call "hammer-drop"), YardGavel Pro needs to move money. Specifically, the winning bidder's payment needs to initiate immediately so the seller can see something real in their account before the livestock leaves the premises. This is not a metaphor. The cattle physically leave. Sometimes within 20 minutes. We are not Etsy.

The original design had ACH initiating asynchronously via a background job queue (Redis-backed, see `services/payout_worker.go`). Petra built this. It was fine. Then we got into a room with actual livestock sellers and they explained, loudly, that they would not use software that didn't show payment confirmation before the animal walked onto a trailer.

Quote from the Broken Bow, Nebraska pilot: *"Son, I don't know what a webhook is and I don't care. I want to see numbers before that heifer hits the ramp."*

So here we are.

---

## The Problem With Doing It Right

Every bank integration doc says the same thing. Nacha says it. Dwolla says it. Our contact at Plaid (shoutout to Amara, she's been patient with us) says it every single time we get on a call. **Do not block your transaction flow on ACH initiation.** ACH is not synchronous by nature. The rails don't work that way. The "synchronous" response you get from the API is just an acknowledgement, not a settlement confirmation. You are not actually moving money in real time. You are filing paperwork electronically and hoping.

This is all true. We know. We've read the docs. Multiple times. Marcus printed them out and put them on the wall of the office which I thought was passive-aggressive but apparently he just likes printing things.

Bank of the West told us not to do this.
Chase told us not to do this.
Our own legal counsel (see email thread from 2024-09-22, subject: "Re: Re: Re: the ACH thing please stop") told us not to do this.

We are doing this.

---

## Decision

**ACH initiation fires synchronously, inline, during the hammer-drop transaction handler, before the auction close event is broadcast to sellers.**

```
hammer_drop() -> initiate_ach() -> [wait for API ack] -> broadcast_close_event()
```

The seller sees a "Payment Initiated" status on their screen within ~1.2 seconds of hammer-drop. This is not settlement. This is not guaranteed funds. The UI copy is extremely careful about this — see YARD-388 for the three weeks Petra and I spent arguing about the word "initiated" vs "submitted" vs "processing." We landed on "Processing — funds typically arrive in 1-3 business days" which Karl/Kurt from compliance approved.

We cache the ACH initiation response and show it immediately. If the ACH API call fails, we fall back to a pending state with an internal alert. We do not surface failure to the seller in real time because that caused the Kearney pilot to go extremely badly (see post-mortem in Confluence, page "The Kearney Incident," not my fault, the network was down).

---

## Consequences

**Good:**
- Sellers see confirmation before the animal leaves. This is the whole product.
- Churn in the pilot dropped from ~60% to ~11% after we made this change. The async version felt like "the internet lost my money" to people who primarily use cash and handshakes.
- We actually close sales now. Revenue exists.

**Bad:**
- Hammer-drop endpoint has a P99 latency of ~1.8s now. Was ~80ms before. This is painful and I hate it.
- If Dwolla is having a bad day, our entire auction close flow is blocked. We have a 3-second timeout and a circuit breaker (`pkg/circuit/dwolla_breaker.go`) but it's not elegant.
- Nacha compliance audit in Q2 is going to be a conversation. Marcus is handling it. Good luck Marcus.
- The ACH ack we're treating as confirmation is not actually confirmation. We have a reconciliation job that runs every 4 hours to catch anything that fell over. It's in `cron/ach_reconcile.go`. Dmitri built it, ask him if it breaks, I don't fully understand the retry logic at line 847 and I wrote most of it.

**Neutral / weird:**
- We are essentially using the ACH initiation API as a synchronous "intent to pay" signal rather than for its actual purpose. This feels wrong but it works. 对，这很奇怪，但它有效。
- Some sellers have started calling the 1-3 day wait "the float" and are fine with it. Livestock people understand float, apparently. They've been doing it with paper checks for decades.

---

## Alternatives Considered

**1. Instant payment rails (RTP, FedNow)**

We looked at this seriously around August. The math doesn't work for our average transaction size and the bank coverage is still spotty in rural Nebraska, Kansas, Iowa — which is, uh, our entire market. Revisit in 2026 maybe. See YARD-502 for the research Petra did.

**2. Escrow model with delayed release**

Auction house holds funds, releases after X days. Every single seller we talked to in the pilot hated this. "That's what the old platform does and I don't trust it." We are not the old platform. The old platform smells like the livestock. (This is in our brand guidelines, I'm not making it up.)

**3. Keep async, improve the UI/UX to explain the delay**

We tried this. We are good at UI. It did not matter. This is a people problem, not a design problem. Rowan's Law: no amount of skeleton loaders will make a cattle rancher feel better about not seeing a number.

---

## Revisit Conditions

- If we expand to markets where average lot size exceeds $50k (enterprise tier), we should revisit. The risk profile changes.
- If Dwolla SLA drops below 99.5% in any rolling 30-day window, we revisit whether we need a hot-standby ACH provider. Backup candidate is Synapse but they have problems of their own. — TODO: Petra was looking into this as of March 14, not sure where that landed
- If Nacha actually comes after us: revisit immediately and panic

---

## Notes / Misc

// this whole situation is fine, it is fine, everyone is fine

The timeout value of 3000ms in `config/payments.go` is not arbitrary. It's calibrated against the observed P95 latency on Dwolla's `/transfers` endpoint across 847 test transactions we ran in staging during September. Do not change it without re-running the benchmark. Do not ask me why it's 847. It just is.

If you're reading this and you work at a bank: hi. We know. We're sorry. Please don't call us.

---

*last updated: Rowan, approx. 2am, why am I still at my desk*