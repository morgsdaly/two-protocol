# Two Protocol

Two Protocol documents how two people could verify their phones in person and exchange private messages when they are online at different times.

**Early design research.** No cryptographic implementation has been selected or audited for Two. This project contains no working messenger. Use fictional examples only.

## One message, two phones

1. Both phones are online and together. One displays a temporary QR code. The other scans it. Each person compares verification details and confirms on their own phone.
2. The sender writes a text while offline. The phone keeps it in an encrypted outbox until it can reach the relay.
3. The relay accepts an end-to-end encrypted message. The sender can now go offline. The relay should never receive the keys needed to read the text.
4. The receiving phone validates and saves the message securely before confirming delivery. The relay removes its queued copy on confirmation, when the space ends at the relay, or at 30 days from first acceptance, whichever comes first.

A delivery confirmation says nothing about whether a person has read a text. Ending the space cannot recall messages already released to a phone.

## Questions for reviewers

- How can both people detect a substituted device or a weaker security mode during pairing?
- How can phones recover from a missed key update without keeping a permanent relay archive?
- What evidence should a sender require before trusting a delivery confirmation?

See the [review scenarios](REVIEW.md) for concrete examples and [security reporting guidance](SECURITY.md) before sharing a finding.

## Scope

The first design covers two phones and text messages. We are evaluating established, independently reviewed cryptographic implementations with hybrid post-quantum protection at pairing and during the conversation. The choice of implementation, wire format and verification details remains open.

This repository publishes the protocol design for scrutiny. The Two application source remains private. A reuse licence has yet to be selected.
