# Review Checklist

What to look for when reading a diff. When a problem gets past review, add a line here so the next review catches it.

## Blocking

Any of these means `changes requested`.

- An acceptance criterion is not met, or its test would still pass with the change removed.
- A file outside the ticket's scope changed, other than the ticket's own files.
- A test was deleted, skipped, or loosened, and the ticket did not ask for it.
- An error is swallowed: caught with no handling and no message.
- Input from a user, a file, or the network is used before it is checked.
- A secret, token, or personal detail is in the code, the logs, or a test fixture.
- A new dependency was added that the ticket does not name.
- An accepted ADR is contradicted.
- A changed screen is missing a state or breaks an accessibility rule in `design-system.md`.

## Not Blocking

Record these in the review. Turn the ones worth fixing into a new ticket.

- Names that do not match the glossary.
- Logic that copies something the project already has.
- Values that belong with the shared values named in `conventions.md`.
- Old problems the diff happened to reveal.
