# Lessons from building an agent-facing CLI

These are recommendations for future clients, not guarantees about the archived code or the official Porkbun tools.

## Separate the API contract from permission to act

Generate request types and validation rules from a pinned specification. Maintain a separate list of operations the client supports, including which can spend money, change state or return secrets. A new endpoint in the specification should not silently give an agent a new capability.

Keep the transport and those rules independent of the interface. A terminal form and a script should reach the same decision about whether a request is valid.

## Make approval specific

Distinguish a local preview from an online quote. Show the verified account, target and actual change before approval. Invalidate approval if any of them change. For example, if a renewal price changes, show the new total and ask again.

Treat a timeout after submission as an unknown outcome. Reconcile remote state before retrying. Reuse an idempotency key only for the same intended action, not for a second purchase with identical arguments.

## Treat output as a public interface

Keep machine-readable data on stdout and diagnostics on stderr. Test exit codes, pagination, partial success and error shapes. Apply secret filtering to previews, URLs, errors and terminal rendering, not only to successful JSON responses.

## Test what users receive

Test scripts against the built executable with a mock service. Exercise interactive confirmation, cancellation, paste and resizing in a real terminal with synthetic data. Verify the packed file list and run the installed command through a symlink.

Before distributing a build, check redistribution rights for bundled documents separately from the code license. Verify the exact archive that will be published, and keep publication credentials out of the build.
