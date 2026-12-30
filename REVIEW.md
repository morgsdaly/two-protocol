# Review scenarios

These fictional cases describe desired behaviour and unresolved questions. They are not test results.

## Someone takes a pairing secret

- Day 1. The relay's host copies an encrypted text before the relay deletes it.
- Day 90. Someone takes the pairing secret from device B.

They can read the day 1 text, and read or forge new ones until the devices pair again. Which realistic attackers gain more from this than from the history already saved on B? What is the simplest change that would limit it?

## Someone photographs the QR code

C photographs A's QR code and replies before B does. A accepts C's reply, but B's screen shows a different code. The expected outcome is that both people decline. What happens if only one of them compares the codes carefully?

## The acknowledgement is lost

B saves a text, then closes before its confirmation reaches the relay. The same encrypted message arrives again after restart. The expected outcome is one readable copy and a repeatable confirmation. How should the protocol distinguish this case from a message from an ended pairing?

## One device ends the pairing offline

A stops sharing without connectivity. B may still collect a queued message until the relay receives A’s request. Once the relay accepts the request it should reject further sends and collections for that pairing. A fresh pairing should have independent keys and history.

Which actions can each device confirm locally, and which depend on the relay? State what changes if the relay is dishonest.

## How to review

Use the same document revision for independent reviews. Name the assumption, describe the smallest fictional sequence that challenges it, explain the consequence and suggest a check. Separate evidence from guesses. Model agreement alone cannot establish security.
