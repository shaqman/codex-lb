## Why

The native Responses WebSocket can inject the last response ID into a
client-supplied full resend. A compaction request with self-contained history
can then fail when that upstream response ID is unavailable.

## What Changes

- Preserve the unanchored request for native WebSocket compaction when the
  client supplies self-contained history and a terminal compaction trigger.
- Preserve the existing continuity handling for anchor-dependent requests.
