# Two Protocol

Two Protocol explores secure messaging between exactly two devices. Their users verify the devices in person. After pairing, the devices can exchange encrypted texts without being online at the same time.

**Early design research.** The design below has not been independently reviewed or audited. This project contains no working messenger. Use fictional examples only.

## One message, two devices

1. Both devices are online and together. One displays a temporary QR code. The other scans it. Each person compares verification details and confirms on their own device.
2. The sender writes a text while offline. The device keeps it in an encrypted outbox until it can reach the relay.
3. The relay accepts an end-to-end encrypted message. The sender can now go offline. The relay should never receive the keys needed to read the text.
4. The receiving device validates and saves the message securely before confirming delivery. The relay removes its queued copy on confirmation, when the relay accepts a request to end the pairing, or at 30 days from first acceptance, whichever comes first.

A delivery confirmation says nothing about whether a person has read a text. Ending the pairing cannot recall messages already released to a device.

## How texts are protected

This is proposed behaviour, not a verified property.

1. The QR code carries a one-time secret and a fingerprint of the first device's public key. The relay never sees the QR code.
2. The second device checks the fingerprint, then both devices derive one pairing secret. It combines the one-time secret with a hybrid post-quantum key exchange ([HPKE](https://www.rfc-editor.org/rfc/rfc9180.html) with X-Wing).
3. Both screens show the same short code, and each person confirms it.
4. Each text is encrypted under its own key, derived from the pairing secret and the text's random identity. The pairing, sender, identity, deadline and version are authenticated with it.

There are no key updates, so none can be missed. **The known cost:** the pairing secret does not change until the devices pair again. Someone who takes it from a device, and holds copies of encrypted texts, can read them however old they are.

## Questions for reviewers

- How can both people detect a substituted device or a weaker security mode during pairing?
- Is a fixed pairing secret acceptable when both devices also keep their message history? What would limit the harm if it is stolen, without adding key updates that can be missed?
- Does the derivation bind everything it should?
- What evidence should a sender require before trusting a delivery confirmation?

See the [review scenarios](REVIEW.md) for concrete examples and [security reporting guidance](SECURITY.md) before sharing a finding.

## Scope

The first design covers two devices and text messages. It uses standard building blocks from an established cryptographic library, with hybrid post-quantum protection at pairing. It does not refresh keys during the conversation. The wire format remains open.

This repository publishes the protocol design for scrutiny. A reuse licence has yet to be selected.
