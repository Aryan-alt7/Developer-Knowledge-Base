# Redis with Spring Boot

## Dependency
Maven:
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```
Let Spring Boot manage compatible dependency versions. Lettuce is commonly used as the Redis client.

## Connection configuration
`application.properties`:
```properties
spring.data.redis.host=localhost
spring.data.redis.port=6379
# Only if authentication is enabled:
# spring.data.redis.password=${REDIS_PASSWORD}
```
Keep credentials in environment variables or a secret manager, never in Git.

## StringRedisTemplate
Use it when keys and values are strings:
```java
@Service
public class TokenService {
    private final StringRedisTemplate redisTemplate;

    public TokenService(StringRedisTemplate redisTemplate) {
        this.redisTemplate = redisTemplate;
    }

    public void saveToken(String token, String userId) {
        redisTemplate.opsForValue()
            .set("token:" + token, userId, Duration.ofHours(1));
    }

    public String getUserId(String token) {
        return redisTemplate.opsForValue().get("token:" + token);
    }

    public void deleteToken(String token) {
        redisTemplate.delete("token:" + token);
    }
}
```
Import `java.time.Duration` and `org.springframework.data.redis.core.StringRedisTemplate`.

## RedisTemplate
Use `RedisTemplate<String, Object>` for other value types, with an intentional serializer configuration.
```java
@Service
public class CacheService {
    private final RedisTemplate<String, Object> redisTemplate;

    public CacheService(RedisTemplate<String, Object> redisTemplate) {
        this.redisTemplate = redisTemplate;
    }

    public void save(String key, Object value) {
        redisTemplate.opsForValue()
            .set(key, value, Duration.ofMinutes(10));
    }

    public Object get(String key) {
        return redisTemplate.opsForValue().get(key);
    }

    public void delete(String key) {
        redisTemplate.delete(key);
    }
}
```

Other structures:
```java
redisTemplate.opsForHash().put("user:42", "name", "Aryan");
redisTemplate.opsForList().rightPush("jobs", "job-1");
redisTemplate.opsForSet().add("roles:user:42", "ADMIN");
redisTemplate.opsForZSet().add("leaderboard", "player-1", 100);
```

## Spring Cache abstraction
Enable caching:
```java
@SpringBootApplication
@EnableCaching
public class Application {}
```

Example:
```java
@Cacheable(value = "products", key = "#id")
public Product getProduct(Long id) {
    return productRepository.findById(id).orElseThrow();
}

@CacheEvict(value = "products", key = "#product.id")
public Product updateProduct(Product product) {
    return productRepository.save(product);
}
```
Configure a Redis-backed cache manager and suitable TTLs. `@Cacheable` does not automatically solve all consistency and invalidation problems.

## Debugging
```redis
PING
SCAN 0 MATCH product:* COUNT 100
TYPE product:42
TTL product:42
GET product:42
```
Common causes of problems:
- Redis is not running or host/port is incorrect.
- Authentication or TLS settings mismatch.
- Wrong key name or wrong Redis database/environment.
- Serializer mismatch.
- Key expired or was evicted.

## Practical use cases
- Cache frequently read project/product details.
- Store temporary verification state with TTL.
- Store short-lived session/token state when appropriate to the auth design.
- Use atomic operations for counters and rate limiting.
- Use Streams for background event processing when their delivery semantics fit.
