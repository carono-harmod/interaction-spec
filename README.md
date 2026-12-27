# Harmod Interaction Specification

Version 0.1.0 (experimental). This optional contract lets a user explicitly submit data to running applications. It is independent of observation, core, runtime language and package delivery. It grants no execution privilege by itself.

The descriptor declares the source ID (matching the observation source ID when available), entrypoint IDs, corresponding observation node IDs, user-facing labels, and input representation. Entry IDs MUST be unique. A text entry receives the exact Unicode string; a JSON entry receives an opaque JSON value. Implementations MUST separately validate the application's own input contract. A viewer MUST NOT infer arbitrary executable commands or run code from the source tree.

## Local mailbox transport profile 0.1

The optional local profile uses UTF-8 JSON in one selected folder. The static descriptor is harmod-interaction.json. A running producer publishes harmod-interaction-live.json conforming to the session schema, updating its epoch-millisecond timestamp at least every two seconds. Only a fresh session (age <= 6000 ms) may be used. The producer creates dedicated harmod-inbox and harmod-outbox folders. A user-authorized viewer writes one request as UUID.json inside the inbox, with a fresh UUID, current session ID, entry ID, timestamp and exact input. It must never write application source. The producer rejects mismatched sessions, unknown entries, invalid inputs and requests older than 30 seconds. No request from another session is automatically replayed. The producer writes a matching response atomically to the outbox, using the same UUID and session. A request ID MUST correlate with the observation run ID if both features are enabled. Response ok describes the real application outcome; payload is its result or typed error. The viewer may replay observed events without re-executing any request. Duplicate IDs must not execute again within a session. No executable commands, paths, credentials or network addresses are accepted in request metadata.

The producer MUST require explicit launch of its interaction endpoint. The viewer MUST require a deliberate submit gesture and the browser's local write permission to the inbox. The files may contain sensitive application data; do not upload them to a server or commit them to version control.

## Conformance

Verify the four envelope schemas in interaction.schema.json under $defs. Test valid exact input and correlated response; rejection of stale/session-mismatched/unknown-entry or invalid input; duplicate ID rejection; and selecting a different source with no viewer code changes. Observation and interaction remain independently optional.
