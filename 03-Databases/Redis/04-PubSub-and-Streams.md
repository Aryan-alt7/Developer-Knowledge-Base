# Pub/Sub and Streams

## Pub/Sub
Publishers send messages to channels; active subscribers receive them.
```redis
PUBLISH notifications "Task created"
SUBSCRIBE notifications
PSUBSCRIBE notifications:*
```
Pub/Sub does not persist messages for disconnected subscribers and has no acknowledgement mechanism. Use it for transient notifications where missing a message is acceptable or handled elsewhere.

## Streams
Streams store entries with IDs and support consumer groups.
```redis
XADD task-events * taskId 42 action created
XRANGE task-events - +
XREAD COUNT 10 STREAMS task-events 0
```

Create a consumer group:
```redis
XGROUP CREATE task-events task-workers 0 MKSTREAM
```

Read as a consumer:
```redis
XREADGROUP GROUP task-workers worker-1 COUNT 5 BLOCK 5000 STREAMS task-events >
```

Acknowledge a processed message using its actual returned ID:
```redis
XACK task-events task-workers MESSAGE_ID
```

Inspect group state:
```redis
XPENDING task-events task-workers
XINFO GROUPS task-events
XINFO CONSUMERS task-events task-workers
```

Learn `XCLAIM` and `XAUTOCLAIM` for recovering messages left pending by failed consumers. Make processing idempotent because retries can lead to duplicate work.

| Pub/Sub | Streams |
|---|---|
| No message retention | Entries are stored |
| No replay for offline subscriber | Can read retained entries |
| No consumer groups/acks | Consumer groups and acknowledgements |
| Transient notifications | Event/work processing |

Streams still require decisions about retention, retries, idempotency, monitoring, and failure handling.
