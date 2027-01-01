# Redis Fundamentals and Data Types

## What is Redis?
Redis is an in-memory data structure store. It is commonly used as a cache, but also supports counters, sessions, leaderboards, queues, and messaging.

It is often used alongside a relational database rather than replacing it. Redis is fast because much of its working dataset is in memory and its data structures and command execution are optimized for low overhead.

## Connect
```bash
redis-cli
```
```redis
PING
SET user:1:name "Aryan"
GET user:1:name
EXISTS user:1:name
TYPE user:1:name
DEL user:1:name
```

Use descriptive key names such as `user:42`, `product:100`, `project:7:tasks`. The colon is a naming convention.

Avoid `KEYS *` on a large production instance because it can block Redis. Prefer incremental `SCAN`.

## Strings
Used for simple values, serialized JSON, counters, and flags.
```redis
SET username "Aryan"
GET username
SET otp:123 "verified" EX 120
INCR page:views
INCRBY wallet:balance 50
MSET user:1:name "Aryan" user:1:city "Lucknow"
MGET user:1:name user:1:city
```
`NX` sets only if the key does not exist; `XX` sets only if it exists.

## Hashes
Object-like field/value data:
```redis
HSET user:42 name "Aryan" city "Lucknow" age 21
HGET user:42 name
HGETALL user:42
HSET user:42 age 22
HDEL user:42 city
HEXISTS user:42 name
```

## Lists
Ordered sequences; useful for simple queues and recent-item lists.
```redis
LPUSH jobs "job-1"
RPUSH jobs "job-2"
LRANGE jobs 0 -1
LPOP jobs
RPOP jobs
LLEN jobs
BLPOP jobs 0
```
For durable processing, acknowledgements, and consumer groups, consider Streams rather than plain lists.

## Sets
Unique, unordered members:
```redis
SADD roles:user:42 ADMIN USER
SMEMBERS roles:user:42
SISMEMBER roles:user:42 ADMIN
SREM roles:user:42 USER
SCARD roles:user:42
SINTER team:a team:b
SUNION team:a team:b
```

## Sorted Sets
Unique members ordered by score; useful for leaderboards and priority ranking.
```redis
ZADD leaderboard 120 "player-a" 95 "player-b"
ZRANGE leaderboard 0 -1 WITHSCORES
ZREVRANGE leaderboard 0 2 WITHSCORES
ZINCRBY leaderboard 10 "player-b"
ZSCORE leaderboard "player-b"
ZREM leaderboard "player-a"
```

## Choosing a type
| Need | Type |
|---|---|
| Single value, counter, JSON | String |
| Object fields | Hash |
| Ordered sequence | List |
| Unique membership | Set |
| Ranking by score | Sorted Set |
| Event log and consumer groups | Stream |

## Key commands
```redis
EXPIRE key 300
TTL key
PTTL key
PERSIST key
RENAME old:key new:key
UNLINK large:key
```
`TTL` returns `-1` if the key exists without expiry and `-2` if it does not exist. `UNLINK` removes a key from the keyspace and reclaims memory asynchronously.
