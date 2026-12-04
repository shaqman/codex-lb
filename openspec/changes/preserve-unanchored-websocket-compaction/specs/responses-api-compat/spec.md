## ADDED Requirements

### Requirement: Preserve self-contained WebSocket compaction input

The native Responses WebSocket proxy MUST preserve the full input and MUST NOT
inject a previous response ID into an unanchored request whose terminal
compaction trigger follows nonempty, self-contained history.

#### Scenario: Full compaction history matches the cached prefix

- **WHEN** a client sends unanchored self-contained history followed by a
  terminal compaction trigger, and that history matches the cached prefix
- **THEN** the upstream request retains the full history and trigger without
  an injected previous response ID
