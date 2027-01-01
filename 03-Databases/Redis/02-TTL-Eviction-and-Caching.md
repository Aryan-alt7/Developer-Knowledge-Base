# TTL, Eviction, and Caching

## TTL and expiry
TTL (Time To Live) defines how long a key remains available.
```redis
SET cache:user:42 '{"name":"Aryan"}' EX 300
TTL cache:user:42
EXPIRE cache:user:42 600
PERSIST cache:user:42
```
Redis combines passive expiry (when an expired key is accessed) and active sampling to remove expired keys. Treat an expired key as unavailable.

Use TTL for cache entries, OTPs, temporary tokens, and short-lived state. Do not assign short expiry to data that must remain available.

## Expiry vs eviction
- Expiry: a key reaches its configured lifetime.
- Eviction: Redis removes keys under memory pressure according to `maxmemory-policy`.

Inspect:
```redis
CONFIG GET maxmemory
CONFIG GET maxmemory-policy
INFO memory
```

Common policies:
- `noeviction`: reject writes that need more memory.
- `allkeys-lru`: evict approximately least-recently-used keys from all keys.
- `allkeys-lfu`: evict approximately least-frequently-used keys from all keys.
- `volatile-lru`: LRU among keys that have TTL.
- `volatile-ttl`: prefer keys with the shortest remaining TTL.

LRU favors recently used data; LFU favors frequently used data. Choose based on access patterns.

## What is caching?
Caching keeps a copy of data in a faster layer to avoid repeatedly doing expensive work such as database queries.

### Cache-aside (lazy loading)
1. Application checks Redis.
2. If hit, return cached data.
3. If miss, query the database.
4. Store the result in Redis with TTL.
5. Return the result.

```java
public Product getProduct(long id) {
    String key = "product:" + id;
    Product cached = redisTemplate.opsForValue().get(key);

    if (cached != null) return cached;

    Product product = productRepository.findById(id)
        .orElseThrow();

    redisTemplate.opsForValue()
        .set(key, product, Duration.ofMinutes(10));

    return product;
}
```
Configure serialization intentionally; this is illustrative pseudocode for the cache flow.

### Other strategies
- Write-through: update cache and database as part of the write path.
- Write-behind: update cache first and persist asynchronously; faster writes can come with durability risk.
- Read-through: cache layer loads missing data from the source.

## Cache invalidation
When source data changes, old cached data can become stale. Common approach: update DB, then delete the related cache key.

```java
@Transactional
public Product update(Product product) {
    Product saved = productRepository.save(product);
    redisTemplate.delete("product:" + saved.getId());
    return saved;
}
```
Consider transaction and failure boundaries: if DB commit succeeds but invalidation fails, stale data can remain until expiry. For important workflows, an outbox/event approach can improve reliability.

## Cache failure patterns
- Penetration: repeated requests for nonexistent data. Consider validation and short-lived negative caching.
- Breakdown/stampede: many requests rebuild one expired hot key. Consider single-flight/locking, refresh-ahead, or serving stale data where safe.
- Avalanche: many keys expire together. Use TTL jitter and staggered refresh.

Hit ratio = hits / (hits + misses). A high ratio is useful only if the data is correct and cache overhead is justified.
