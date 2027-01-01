# Production Checklist and Interview Revision

## Production checklist

### Security
- Do not expose Redis publicly without a deliberate security design.
- Require authentication; use TLS when appropriate.
- Restrict network access to trusted application hosts.
- Use least-privilege ACL users where supported.
- Never commit credentials.
- Consider whether cached values contain sensitive information.

### Reliability
- Decide what the application does if Redis is unavailable.
- Set connection and command timeouts.
- Avoid retry storms during outages.
- Configure persistence/backups if data must survive restarts.
- Test restoring backups and failover.

### Performance
- Monitor memory, hit ratio, latency, evictions, rejected writes, and clients.
- Set suitable `maxmemory` and eviction policy.
- Use TTL for temporary/cache data.
- Avoid huge values, unbounded collections, and expensive blocking commands.
- Use pipelining for suitable batches.

Useful commands:
```redis
INFO
INFO memory
INFO stats
INFO clients
INFO replication
SLOWLOG GET 10
LATENCY LATEST
```

## Interview questions

1. **What is Redis?** An in-memory data structure store used for caching, counters, sessions, ranking, and messaging.
2. **Why is it fast?** In-memory access, efficient structures, and low-overhead command execution.
3. **Is Redis single-threaded?** Traditional command execution is largely single-threaded, but modern Redis uses additional threads for some I/O and background work.
4. **Redis vs SQL database?** SQL databases provide relational queries, constraints, and durable storage; Redis provides fast operations on in-memory structures. They often complement each other.
5. **What is cache-aside?** Check cache; on miss load DB, populate cache, and return.
6. **What is cache invalidation?** Updating/removing cached values when source data changes.
7. **What is TTL?** Time remaining before a key expires.
8. **RDB vs AOF?** RDB snapshots; AOF logs write operations.
9. **Sentinel vs Cluster?** Sentinel monitors primary/replica and handles failover; Cluster shards data and provides failover.
10. **Pub/Sub vs Streams?** Pub/Sub is transient; Streams retain entries and support consumer groups and acknowledgements.
11. **What is cache stampede?** Many requests rebuild the same expired hot key simultaneously.
12. **What is eviction?** Removing keys under memory pressure according to policy.
13. **What is pipelining?** Sending multiple commands without waiting for each response.
14. **Is pipelining a transaction?** No.
15. **Why use INCR?** It is an atomic command, unlike client-side GET-modify-SET.

## Practical exercises
- [ ] Set and retrieve a string.
- [ ] Store an OTP with a 2-minute TTL.
- [ ] Create and update a user hash.
- [ ] Use a set for unique roles.
- [ ] Build a sorted-set leaderboard.
- [ ] Implement cache-aside for a Spring Boot product lookup.
- [ ] Invalidate the cache after a database update.
- [ ] Observe cache hit and miss behavior.
- [ ] Create a Stream, consumer group, and acknowledge a message.
- [ ] Inspect `INFO memory` and `INFO stats`.

## Final revision checklist
- [ ] I can choose the right Redis data type.
- [ ] I understand TTL, expiry, and eviction.
- [ ] I can explain cache-aside and invalidation.
- [ ] I understand RDB, AOF, replication, Sentinel, and Cluster.
- [ ] I understand transactions vs pipelining.
- [ ] I can integrate Redis with Spring Boot.
- [ ] I know basic production monitoring and troubleshooting.
