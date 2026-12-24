# Review scenarios

These fictional cases describe desired behaviour and unresolved questions. They are not test results.

## A key update expires before a text

- Day 1. Device B is offline. Device A queues a key update.
- Day 30. A sends a text that depends on the update.
- Day 32. B reconnects. The relay has expired the update. The text is still within its delivery window.

What information does B need to read the text safely? If the protocol cannot recover, how should each device explain the outcome without silently weakening protection or reporting false delivery?

## The acknowledgement is lost

B saves a text, then closes before its confirmation reaches the relay. The same encrypted message arrives again after restart. The expected outcome is one readable copy and a repeatable confirmation. How should the protocol distinguish this case from a message from an ended pairing?

## One device ends the pairing offline

A stops sharing without connectivity. B may still collect a queued message until the relay receives A’s request. Once the relay accepts the request it should reject further sends and collections for that pairing. A fresh pairing should have independent keys and history.

Which actions can each device confirm locally, and which depend on the relay? State what changes if the relay is dishonest.

## How to review

Use the same document revision for independent reviews. Name the assumption, describe the smallest fictional sequence that challenges it, explain the consequence and suggest a check. Separate evidence from guesses. Model agreement alone cannot establish security.
