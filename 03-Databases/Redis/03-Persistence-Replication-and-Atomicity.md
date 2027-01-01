# Persistence, Replication, and Atomicity

## Is Redis data permanent?
Not automatically. Redis is in-memory but supports persistence. Durability depends on configuration and deployment.

## RDB snapshots
RDB saves point-in-time snapshots.
- Often compact and convenient for backups.
- Changes since the latest snapshot can be lost after a crash.

## AOF (Append Only File)
AOF records write operations.
- `appendfsync always`: stronger durability, more write overhead.
- `appendfsync everysec`: common compromise; a short recent window may be lost.
- `appendfsync no`: OS decides when to flush.

| RDB | AOF |
|---|---|
| Point-in-time snapshots | Write-operation log |
| Often smaller | Often larger |
| Recovery loads snapshot | Recovery replays operations |

Both can be enabled. Replication is not a backup; keep and test backups.

## Replication, Sentinel, Cluster
- Replication copies data from a primary to replicas. It is generally asynchronous, so replicas may lag.
- Sentinel monitors primary/replica deployments and coordinates failover.
- Redis Cluster partitions data across nodes (sharding) and provides failover capabilities.

Sentinel is not Cluster. Use Cluster when horizontal data partitioning is required and its operational complexity is justified.

## Atomic commands
A Redis command is generally atomic relative to other commands. Prefer:
```redis
INCR counter
```
instead of client-side GET, increment, SET, which can lose concurrent updates.

## MULTI / EXEC
```redis
MULTI
INCR account:1:version
SET account:1:status "active"
EXEC
```
`DISCARD` cancels queued commands before execution. Redis transactions do not provide SQL-style rollback: a runtime error in one command does not roll back every other command.

## WATCH
`WATCH key` enables optimistic concurrency. If the watched key changes before `EXEC`, the transaction aborts and the client can retry.

## Pipelining
Pipelining sends multiple commands without waiting for each response, reducing network round trips. It is not a transaction and does not make the command group atomic.

## Lua scripts
Lua scripts can combine logic and Redis operations atomically on the server. Keep scripts short because they block other command execution while running.

## Distributed lock caution
Acquire a simple lease with:
```redis
SET lock:resource unique-owner-token NX PX 30000
```
Release only if the stored token still matches your owner token, atomically (typically with Lua). A plain `DEL` can delete a lock acquired by another client after the original lease expired. Understand lease expiry and failure modes before relying on locks.
