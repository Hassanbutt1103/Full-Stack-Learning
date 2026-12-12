# Redis Complete Learning Guide

Welcome to **Redis Learning!**

Ye repository Redis ko Basic se Advanced aur Production level tak seekhne ke liye banayi gayi hai.

Is mein Redis fundamentals, architecture, installation, data structures, strings, lists, sets, sorted sets, hashes, caching, expiration, Pub/Sub, Streams, transactions, persistence, replication, clustering, performance optimization, security aur Node.js integration jaise important topics cover kiye jayenge.

Har topic ki separate Markdown (`.md`) file hogi, jisme detailed explanations, Redis commands, code examples, practical use cases aur industry-level best practices explain ki jayengi.

---

# 1. What is Redis?

**Redis** ek open-source, in-memory data structure store hai jo database, cache, message broker aur streaming engine ke taur par use hota hai.

Redis ka full form traditionally **Remote Dictionary Server** bataya jata hai.

Redis data ko primarily memory (RAM) mein store karta hai, jiski wajah se data access bohat fast hota hai.

Redis different data structures provide karta hai, jaise:

- Strings
- Lists
- Sets
- Sorted Sets
- Hashes
- Streams
- Bitmaps
- HyperLogLogs
- Geospatial Indexes

Redis traditional relational databases ki tarah tables aur rows par depend nahi karta. Is mein data keys aur unki corresponding values ke form mein organize hota hai.

### Why Use Redis?

- Extremely fast data access.
- In-memory data storage.
- Multiple data structures support.
- Caching implementation.
- Session management.
- Real-time leaderboards.
- Pub/Sub messaging.
- Message queues.
- Rate limiting.
- Distributed locking.
- Data expiration using TTL.
- Persistence support.
- Replication and high availability.
- Redis Cluster for horizontal scaling.
- Node.js, Python, Java aur Go integration.

### Redis Use Cases

- Application caching.
- API response caching.
- User session management.
- Authentication systems.
- OTP storage.
- Rate limiting.
- Real-time notifications.
- Chat applications.
- Message queues.
- Background job processing.
- Gaming leaderboards.
- E-commerce shopping carts.
- Real-time analytics.
- Distributed systems.

---

# 2. Redis Learning Structure

Is repository mein Redis ke tamam topics separate files mein organize kiye gaye hain.

```text
Redis-Learning/
│
├── README.md
│
├── Redis-Fundamentals.md
├── Redis-Installation.md
├── Redis-Architecture.md
├── Redis-How-It-Works.md
├── Redis-Data-Storage.md
├── Redis-Configuration.md
│
├── Redis-CLI-Commands.md
├── Redis-Keys.md
├── Redis-Key-Expiration.md
├── Redis-TTL.md
│
├── Redis-Strings.md
├── Redis-Lists.md
├── Redis-Sets.md
├── Redis-Sorted-Sets.md
├── Redis-Hashes.md
├── Redis-Streams.md
├── Redis-Bitmaps.md
├── Redis-HyperLogLogs.md
├── Redis-Geospatial.md
│
├── Redis-CRUD-Operations.md
├── Redis-Data-Types.md
├── Redis-Transactions.md
├── Redis-Pipelining.md
├── Redis-Lua-Scripting.md
│
├── Redis-Caching.md
├── Redis-Cache-Strategies.md
├── Redis-Cache-Invalidation.md
├── Redis-Cache-Eviction-Policies.md
├── Redis-Rate-Limiting.md
├── Redis-Session-Management.md
├── Redis-Distributed-Locking.md
│
├── Redis-PubSub.md
├── Redis-Message-Queues.md
├── Redis-Streams-Consumer-Groups.md
├── Redis-Background-Jobs.md
│
├── Redis-Persistence.md
├── Redis-RDB-Snapshots.md
├── Redis-AOF.md
├── Redis-Replication.md
├── Redis-Sentinel.md
├── Redis-Clustering.md
│
├── Redis-Performance.md
├── Redis-Memory-Management.md
├── Redis-Monitoring.md
├── Redis-Security.md
├── Redis-Backup-Restore.md
├── Redis-High-Availability.md
│
├── Redis-NodeJS-Integration.md
├── Redis-ioredis.md
├── Redis-Redis-Client.md
├── Redis-Express-Integration.md
├── Redis-Rate-Limiter-NodeJS.md
├── Redis-BullMQ.md
├── Redis-Docker.md
├── Redis-Cloud-Hosting.md
│
└── Redis-Projects.md
```

---

# 3. Redis Fundamentals

Is section mein Redis ki basic understanding develop ki jayegi.

| File | Description |
|---|---|
| [Redis-Fundamentals.md](./Redis-Fundamentals.md) | Redis kya hai, kaise work karta hai aur Redis vs SQL vs MongoDB |
| [Redis-Installation.md](./Redis-Installation.md) | Linux, Windows aur macOS par Redis installation |
| [Redis-Architecture.md](./Redis-Architecture.md) | Redis architecture, event loop aur internal working |
| [Redis-How-It-Works.md](./Redis-How-It-Works.md) | Redis requests ko kaise process karta hai |
| [Redis-Data-Storage.md](./Redis-Data-Storage.md) | Memory-based data storage aur key-value model |
| [Redis-Configuration.md](./Redis-Configuration.md) | redis.conf aur Redis server configuration |

### How Redis Works?

Redis client-server architecture follow karta hai.

Client Redis server ko commands send karta hai aur Redis un commands ko execute karke response return karta hai.

```text
       Application
            |
            |
       Redis Client
            |
            |
       Redis Server
            |
      In-Memory Storage
            |
    -------------------
    |        |        |
   Key 1    Key 2    Key 3
    |        |        |
  Value    Value    Value
```

### Example

```bash
SET username "Hassan"
GET username
```

Output:

```text
"Hassan"
```

Yahan:

- SET key-value pair store karta hai.
- GET stored value retrieve karta hai.
- username key hai.
- Hassan value hai.

### Redis vs PostgreSQL vs MongoDB

| Feature | Redis | PostgreSQL | MongoDB |
|---|---|---|---|
| Database Type | In-memory data store | Relational DB | Document DB |
| Data Model | Key-Value / Data Structures | Tables | Documents |
| Primary Storage | RAM | Disk | Disk |
| Query Language | Redis Commands | SQL | MongoDB Query Language |
| Relationships | Application-managed | Foreign Keys / Joins | References / Embedding |
| Transactions | Supported | Supported | Supported |
| Caching | Excellent | Not primary purpose | Not primary purpose |
| Use Case | Cache, sessions, messaging | Relational data | Flexible documents |

**Important:** Redis ko PostgreSQL ya MongoDB ka complete replacement samajhna sahi nahi hai. Ye aksar unke sath complementary technology ke taur par use hota hai.

---

# 4. Redis Installation and Setup

Redis ko local machine, Docker aur cloud environments mein run kiya ja sakta hai.

### Installation on Ubuntu

```bash
sudo apt update

sudo apt install redis-server
```

Check Redis version:

```bash
redis-server --version
```

Start Redis:

```bash
sudo systemctl start redis-server
```

Enable Redis on startup:

```bash
sudo systemctl enable redis-server
```

Check status:

```bash
sudo systemctl status redis-server
```

### Connect to Redis CLI

```bash
redis-cli
```

Test connection:

```bash
PING
```

Output:

```text
PONG
```

### Run Redis Using Docker

```bash
docker run -d \
  --name redis-server \
  -p 6379:6379 \
  redis:latest
```

Connect:

```bash
docker exec -it redis-server redis-cli
```

### Important Redis Ports

| Port | Purpose |
|---|---|
| 6379 | Default Redis server port |
| 16379 | Default Redis Cluster bus port |

---

# 5. Redis CLI Commands and Key Management

Redis CLI ke through hum Redis server ke sath directly interact kar sakte hain.

| File | Description |
|---|---|
| [Redis-CLI-Commands.md](./Redis-CLI-Commands.md) | Redis CLI aur commonly used commands |
| [Redis-Keys.md](./Redis-Keys.md) | Keys create, retrieve, rename aur delete karna |
| [Redis-Key-Expiration.md](./Redis-Key-Expiration.md) | Keys ki expiration configure karna |
| [Redis-TTL.md](./Redis-TTL.md) | Time To Live aur expiration tracking |

### Important Redis Commands

| Command | Purpose |
|---|---|
| PING | Server connection test |
| SET | Value store karna |
| GET | Value retrieve karna |
| DEL | Key delete karna |
| EXISTS | Key existence check |
| KEYS | Matching keys retrieve karna |
| SCAN | Keys incrementally iterate karna |
| EXPIRE | Key expiration set karna |
| TTL | Remaining expiration time |
| PERSIST | Expiration remove karna |
| TYPE | Key ka data type check |
| RENAME | Key rename karna |
| FLUSHDB | Current database clear karna |
| FLUSHALL | All Redis databases clear karna |
| INFO | Server information |
| DBSIZE | Current database mein keys count |

### Example

```bash
SET user:1 "Hassan"

GET user:1

EXISTS user:1

TYPE user:1

DEL user:1
```

### Example: Key Expiration

```bash
SET otp:123456 "8291"

EXPIRE otp:123456 60

TTL otp:123456
```

Ye key 60 seconds ke baad automatically expire ho jayegi.

### Important

Production environments mein `KEYS *` avoid karna chahiye, kyunke large datasets par ye Redis server ko block kar sakta hai. Iski jagah `SCAN` use karein.

---

# 6. Redis Data Structures

Redis ki sab se important features mein se ek different data structures ka support hai.

Har data structure different requirements ke liye useful hota hai.

| File | Description |
|---|---|
| [Redis-Data-Types.md](./Redis-Data-Types.md) | Redis data types ka complete overview |
| [Redis-Strings.md](./Redis-Strings.md) | String operations aur key-value storage |
| [Redis-Lists.md](./Redis-Lists.md) | Ordered lists aur queue operations |
| [Redis-Sets.md](./Redis-Sets.md) | Unique elements aur set operations |
| [Redis-Sorted-Sets.md](./Redis-Sorted-Sets.md) | Scores ke basis par sorted collections |
| [Redis-Hashes.md](./Redis-Hashes.md) | Field-value data structures |
| [Redis-Streams.md](./Redis-Streams.md) | Event streaming aur message processing |
| [Redis-Bitmaps.md](./Redis-Bitmaps.md) | Bit-level operations |
| [Redis-HyperLogLogs.md](./Redis-HyperLogLogs.md) | Approximate unique counting |
| [Redis-Geospatial.md](./Redis-Geospatial.md) | Location-based data operations |

### 6.1 Strings

Strings Redis ka simplest aur commonly used data type hai.

Example:

```bash
SET user:name "Hassan"

GET user:name
```

Numeric operations:

```bash
SET page:views 100

INCR page:views

INCRBY page:views 10

DECR page:views
```

Use Cases:

- Caching.
- Counters.
- OTP storage.
- API response storage.
- Configuration values.

### 6.2 Lists

Lists ordered collections hoti hain jo elements ko sequence mein store karti hain.

Example:

```bash
LPUSH notifications "New Message"

LPUSH notifications "New Order"

LRANGE notifications 0 -1
```

Important Commands:

- LPUSH
- RPUSH
- LPOP
- RPOP
- LRANGE
- LLEN
- LINDEX
- LTRIM
- BLPOP
- BRPOP

Use Cases:

- Queues.
- Notifications.
- Activity feeds.
- Background task processing.

### 6.3 Sets

Sets unique elements store karte hain.

Ek set mein duplicate elements allow nahi hote.

Example:

```bash
SADD developers "Hassan" "Ali" "Ahmed"

SMEMBERS developers
```

Important Commands:

- SADD
- SREM
- SMEMBERS
- SISMEMBER
- SCARD
- SINTER
- SUNION
- SDIFF

Use Cases:

- Unique users.
- Tags.
- User interests.
- Online users.
- Common elements find karna.

### 6.4 Sorted Sets

Sorted Sets unique members ko scores ke sath store karte hain.

Members score ke basis par ordered rehte hain.

Example:

```bash
ZADD leaderboard 100 "Hassan"

ZADD leaderboard 200 "Ali"

ZADD leaderboard 150 "Ahmed"
```

Retrieve:

```bash
ZRANGE leaderboard 0 -1 WITHSCORES
```

Highest score first:

```bash
ZREVRANGE leaderboard 0 -1 WITHSCORES
```

Important Commands:

- ZADD
- ZREM
- ZRANGE
- ZREVRANGE
- ZSCORE
- ZRANK
- ZREVRANK
- ZINCRBY
- ZCARD

Use Cases:

- Gaming leaderboards.
- Ranking systems.
- Priority systems.
- Scoring applications.

### 6.5 Hashes

Hashes fields aur values ke form mein data store karte hain.

Example:

```bash
HSET user:1 name "Hassan" age 24 role "developer"
```

Retrieve:

```bash
HGET user:1 name

HGETALL user:1
```

Important Commands:

- HSET
- HGET
- HGETALL
- HMGET
- HDEL
- HEXISTS
- HLEN
- HINCRBY
- HKEYS
- HVALS

Use Cases:

- User profiles.
- Product information.
- Session metadata.
- Configuration objects.

### 6.6 Streams

Redis Streams append-only log-style data structure provide karta hai.

Ye event-driven applications aur message processing ke liye useful hai.

Example:

```bash
XADD orders * \
  customer Hassan \
  product Laptop \
  amount 150000
```

Read events:

```bash
XRANGE orders - +
```

Use Cases:

- Event-driven systems.
- Message processing.
- Activity tracking.
- Event logs.
- Distributed consumers.

### 6.7 Bitmaps

Bitmaps bit-level operations perform karne ke liye use hote hain.

Example:

```bash
SETBIT attendance:2026 1 1

GETBIT attendance:2026 1
```

Use Cases:

- Daily attendance.
- User activity tracking.
- Feature flags.
- Binary status tracking.

### 6.8 HyperLogLogs

HyperLogLogs approximate unique elements count karne ke liye use hote hain.

Example:

```bash
PFADD visitors user1 user2 user3

PFCOUNT visitors
```

Use Cases:

- Website unique visitors.
- Analytics.
- Large-scale unique counting.

### 6.9 Geospatial

Redis Geospatial commands location-based data manage karne mein help karti hain.

Example:

```bash
GEOADD locations 74.3587 31.5204 Lahore

GEOADD locations 67.0011 24.8607 Karachi
```

Retrieve:

```bash
GEOPOS locations Lahore
```

Use Cases:

- Nearby stores.
- Location tracking.
- Delivery applications.
- Nearby users.

---

# 7. Redis CRUD Operations

CRUD ka matlab hai:

- Create
- Read
- Update
- Delete

Redis mein CRUD operations different data structures ke according perform ki jati hain.

| File | Description |
|---|---|
| [Redis-CRUD-Operations.md](./Redis-CRUD-Operations.md) | CRUD operations ka complete overview |

### Create

```bash
SET user:1 "Hassan"
```

### Read

```bash
GET user:1
```

### Update

```bash
SET user:1 "Hassan Butt"
```

### Delete

```bash
DEL user:1
```

### Hash CRUD Example

```bash
HSET user:1 name "Hassan" email "hassan@example.com"

HGETALL user:1

HSET user:1 role "developer"

HDEL user:1 email
```

---

# 8. Redis Transactions and Pipelining

Redis transactions multiple commands ko group karne aur execute karne ki functionality provide karti hain.

Pipelining network round trips reduce karke multiple commands efficiently send karne mein help karti hai.

| File | Description |
|---|---|
| [Redis-Transactions.md](./Redis-Transactions.md) | MULTI, EXEC, DISCARD aur WATCH |
| [Redis-Pipelining.md](./Redis-Pipelining.md) | Multiple commands ek sath send karna |
| [Redis-Lua-Scripting.md](./Redis-Lua-Scripting.md) | Lua scripts aur atomic execution |

### Example: Transactions

```bash
MULTI

SET user:1 "Hassan"

SET user:2 "Ali"

INCR total:users

EXEC
```

### DISCARD Example

```bash
MULTI

SET user:1 "Hassan"

DISCARD
```

DISCARD pending transaction commands cancel kar deta hai.

### WATCH Example

```bash
WATCH balance

MULTI

DECRBY balance 100

EXEC
```

WATCH optimistic locking mechanism provide karta hai. Agar watched key transaction execute hone se pehle modify ho jaye to transaction abort ho sakti hai.

### Example: Pipelining

Pipelining multiple commands ko network par ek sath send karne mein help karti hai.

```text
Client
  |
  |---- SET user:1 Hassan
  |---- SET user:2 Ali
  |---- SET user:3 Ahmed
  |
  v
Redis Server
  |
  v
Multiple Responses
```

**Important:** Redis transactions relational databases ki ACID transactions jaisi nahi hoti. Redis MULTI/EXEC commands ko transaction-style execution provide karta hai, lekin commands ke runtime errors par automatic rollback nahi hota.

---

# 9. Redis Caching

Caching Redis ka sab se popular use case hai.

Caching ka matlab frequently accessed data ko fast-access storage mein temporarily store karna hai.

Is se database queries reduce hoti hain aur application performance improve hoti hai.

| File | Description |
|---|---|
| [Redis-Caching.md](./Redis-Caching.md) | Caching fundamentals aur implementation |
| [Redis-Cache-Strategies.md](./Redis-Cache-Strategies.md) | Cache-Aside, Write-Through aur Write-Behind |
| [Redis-Cache-Invalidation.md](./Redis-Cache-Invalidation.md) | Cache update aur invalidation strategies |
| [Redis-Cache-Eviction-Policies.md](./Redis-Cache-Eviction-Policies.md) | Memory management aur eviction policies |

### Cache Architecture

```text
       Client Request
             |
             v
        Application
             |
             v
        Redis Cache
             |
       --------------
       |            |
     HIT           MISS
       |            |
       v            v
   Return Data   PostgreSQL
                    |
                    v
                Store Data
                    |
                    v
                Redis Cache
                    |
                    v
                Return Data
```

### Example: Cache-Aside Pattern

Node.js example:

```javascript
async function getUser(userId) {
    const cacheKey = `user:${userId}`;

    // Check Redis cache
    const cachedUser = await redis.get(cacheKey);

    if (cachedUser) {
        return JSON.parse(cachedUser);
    }

    // Fetch from database
    const result = await db.query(
        "SELECT * FROM users WHERE id = $1",
        [userId]
    );

    const user = result.rows[0];

    if (!user) {
        return null;
    }

    // Store in Redis for 5 minutes
    await redis.set(
        cacheKey,
        JSON.stringify(user),
        "EX",
        300
    );

    return user;
}
```

### Important Caching Strategies

**1. Cache-Aside**

Application pehle Redis check karti hai. Cache miss hone par database se data fetch karke Redis mein store karti hai.

**2. Write-Through**

Application data write karte waqt cache ko bhi update karti hai.

**3. Write-Behind**

Application cache mein write karti hai aur database update asynchronously perform hota hai.

**4. Read-Through**

Cache layer data miss hone par underlying data source se data load karti hai.

---

# 10. Redis Rate Limiting

Rate limiting kisi user ya IP address ki requests ko specific time period mein limit karne ke liye use hoti hai.

Example:

Ek user maximum 100 API requests per minute kar sakta hai.

| File | Description |
|---|---|
| [Redis-Rate-Limiting.md](./Redis-Rate-Limiting.md) | Rate limiting algorithms aur implementation |
| [Redis-Rate-Limiter-NodeJS.md](./Redis-Rate-Limiter-NodeJS.md) | Node.js APIs mein rate limiting |

### Important Algorithms

1. Fixed Window Counter
2. Sliding Window Log
3. Sliding Window Counter
4. Token Bucket
5. Leaky Bucket

### Example: Fixed Window Counter

```bash
INCR rate:user:1

EXPIRE rate:user:1 60

GET rate:user:1
```

Production implementation mein INCR aur expiry setup ko race conditions se protect karne ke liye Lua script ya suitable atomic operation use karna chahiye.

### Use Cases

- API protection.
- Login attempt limits.
- OTP request limits.
- Spam prevention.
- Brute-force protection.

---

# 11. Redis Session Management

Redis web applications mein user sessions store karne ke liye commonly use hota hai.

Session management authentication systems ka important part hai.

| File | Description |
|---|---|
| [Redis-Session-Management.md](./Redis-Session-Management.md) | Sessions, authentication aur expiration |

### Session Architecture

```text
        User Login
             |
             v
        Backend API
             |
             v
       Create Session
             |
             v
        Redis Store
             |
       Session ID
             |
             v
        User Browser
             |
             v
       Authenticated
        Requests
             |
             v
        Redis Lookup
```

### Example

```bash
SET session:abc123 '{"userId":1,"role":"admin"}' EX 3600
```

Retrieve:

```bash
GET session:abc123
```

Delete:

```bash
DEL session:abc123
```

### Use Cases

- Login sessions.
- User authentication.
- Shopping cart sessions.
- Temporary user data.
- OTP verification state.

---

# 12. Redis Distributed Locking

Distributed locking ka use multiple application instances ke darmiyan shared resource access coordinate karne ke liye hota hai.

| File | Description |
|---|---|
| [Redis-Distributed-Locking.md](./Redis-Distributed-Locking.md) | Distributed locks, SET NX aur safe lock release |

### Example

```bash
SET lock:order:123 unique-token NX PX 10000
```

Explanation:

- SET: Lock key create karta hai.
- NX: Sirf tab set karta hai jab key exist na karti ho.
- PX: Lock ki expiration milliseconds mein set karta hai.
- unique-token: Lock owner ka unique identifier hai.

Lock release karte waqt ownership verify karna zaroori hai. Kisi doosre process ka lock delete nahi karna chahiye.

### Use Cases

- Prevent duplicate order processing.
- Background job coordination.
- Scheduled tasks.
- Distributed resource management.

**Important:** Distributed locks implement karte waqt expiration, ownership verification aur failure scenarios ko properly handle karna zaroori hai.

---

# 13. Redis Pub/Sub and Messaging

Redis Pub/Sub messaging pattern provide karta hai jisme publishers messages publish karte hain aur subscribers un messages ko receive karte hain.

| File | Description |
|---|---|
| [Redis-PubSub.md](./Redis-PubSub.md) | Publish, Subscribe aur channels |
| [Redis-Message-Queues.md](./Redis-Message-Queues.md) | Queue-based messaging |
| [Redis-Streams-Consumer-Groups.md](./Redis-Streams-Consumer-Groups.md) | Consumer groups aur message acknowledgment |
| [Redis-Background-Jobs.md](./Redis-Background-Jobs.md) | Background job processing |

### Pub/Sub Architecture

```text
        Publisher
            |
            |
       PUBLISH event
            |
            v
       Redis Server
            |
        Channel
            |
      -------------
      |     |     |
      v     v     v
   Client1 Client2 Client3
```

### Example: Publisher

```bash
PUBLISH notifications "New order received"
```

### Example: Subscriber

```bash
SUBSCRIBE notifications
```

### Pattern Subscription

```bash
PSUBSCRIBE notification:*
```

### Important Difference

**Pub/Sub:**

- Real-time message delivery.
- Messages persist nahi hote.
- Offline subscribers missed messages recover nahi kar sakte.

**Redis Streams:**

- Messages stream mein persist ho sakte hain.
- Consumer groups support.
- Message acknowledgment.
- Pending message tracking.
- Event processing.

Use Cases:

- Real-time notifications.
- Chat applications.
- Event broadcasting.
- Background workers.
- Distributed messaging.

---

# 14. Redis Persistence

Redis primarily memory mein data store karta hai, lekin persistence mechanisms ki madad se data disk par save bhi kar sakta hai.

| File | Description |
|---|---|
| [Redis-Persistence.md](./Redis-Persistence.md) | Redis persistence ka overview |
| [Redis-RDB-Snapshots.md](./Redis-RDB-Snapshots.md) | RDB snapshot mechanism |
| [Redis-AOF.md](./Redis-AOF.md) | Append Only File persistence |

### Persistence Types

**1. RDB (Redis Database Backup)**

RDB specific intervals par Redis dataset ka snapshot create karta hai.

**2. AOF (Append Only File)**

AOF write operations ko log karta hai taake Redis restart hone par data reconstruct kiya ja sake.

### RDB Example

```bash
SAVE
```

`SAVE` synchronous snapshot create karta hai aur server ko block kar sakta hai.

Production mein background snapshot ke liye:

```bash
BGSAVE
```

### AOF Configuration

```conf
appendonly yes

appendfsync everysec
```

### RDB vs AOF

| Feature | RDB | AOF |
|---|---|---|
| Storage | Snapshots | Write operation log |
| Backup Size | Usually compact | Usually larger |
| Recovery | Snapshot based | Operation replay |
| Data Loss Risk | Since last snapshot | Depends on fsync policy |
| Performance | Background snapshots | Write logging overhead |

---

# 15. Redis Replication and High Availability

Replication ka use Redis data ko multiple servers par maintain karne ke liye hota hai.

| File | Description |
|---|---|
| [Redis-Replication.md](./Redis-Replication.md) | Primary-replica replication |
| [Redis-Sentinel.md](./Redis-Sentinel.md) | Monitoring aur automatic failover |
| [Redis-Clustering.md](./Redis-Clustering.md) | Redis Cluster aur horizontal scaling |
| [Redis-High-Availability.md](./Redis-High-Availability.md) | High availability architecture |

### Replication Architecture

```text
          Primary
             |
       -------------
       |           |
       v           v
    Replica 1   Replica 2
       |           |
       v           v
     Read        Read
   Operations  Operations
```

### Important Concepts

- Primary Node.
- Replica Node.
- Replication.
- Replication Offset.
- Partial Resynchronization.
- Full Resynchronization.
- Failover.
- Sentinel Monitoring.

### Redis Sentinel

Sentinel Redis deployments ko monitor karta hai aur primary failure ki situation mein failover coordinate kar sakta hai.

### Redis Cluster

Redis Cluster dataset ko multiple nodes mein distribute karta hai.

Important Concepts:

- Hash Slots.
- Cluster Nodes.
- Primary Nodes.
- Replica Nodes.
- Automatic Sharding.
- Failover.
- Cluster Resharding.

**Important:** Redis Sentinel aur Redis Cluster different deployment approaches hain. Sentinel sharding provide nahi karta, jabke Redis Cluster sharding aur availability features provide karta hai.

---

# 16. Redis Performance and Memory Management

Redis ki performance optimize karne ke liye memory usage, commands aur application architecture ko understand karna zaroori hai.

| File | Description |
|---|---|
| [Redis-Performance.md](./Redis-Performance.md) | Redis performance optimization |
| [Redis-Memory-Management.md](./Redis-Memory-Management.md) | Memory usage aur memory policies |
| [Redis-Monitoring.md](./Redis-Monitoring.md) | Redis monitoring aur diagnostics |

### Important Performance Concepts

- Memory optimization.
- Key naming strategies.
- Connection pooling.
- Pipelining.
- Command complexity.
- Big O notation.
- Slow queries.
- Network latency.
- Cache hit ratio.
- Cache miss ratio.
- Memory fragmentation.
- Eviction policies.
- Monitoring.

### Important Commands

```bash
INFO

INFO memory

INFO stats

INFO clients

MEMORY USAGE user:1

SLOWLOG GET 10

DBSIZE
```

### Eviction Policies

Jab Redis ki configured memory limit reach hoti hai to eviction policy determine karti hai ke kaunsi keys remove ki jayengi.

Important policies:

- noeviction
- allkeys-lru
- allkeys-lfu
- volatile-lru
- volatile-lfu
- allkeys-random
- volatile-random
- volatile-ttl

Example:

```conf
maxmemory 512mb

maxmemory-policy allkeys-lru
```

---

# 17. Redis Security

Redis server ko secure karna production environments mein bohat important hai.

| File | Description |
|---|---|
| [Redis-Security.md](./Redis-Security.md) | Authentication, ACL aur secure deployment |

### Important Security Concepts

1. Password Authentication.
2. ACL (Access Control Lists).
3. User Permissions.
4. Network Binding.
5. Protected Mode.
6. TLS Encryption.
7. Command Restrictions.
8. Firewall Configuration.
9. Private Network Deployment.
10. Secure Connection Management.

### Example: ACL User

```bash
ACL SETUSER appuser on >strong-password ~app:* +get +set +del
```

Ye example ek user create karta hai jo `app:*` keys access kar sakta hai aur GET, SET aur DEL commands execute kar sakta hai.

### Important Best Practices

- Redis ko publicly expose na karein.
- Strong authentication configure karein.
- ACL permissions use karein.
- TLS enable karein jab network security require kare.
- Firewall configure karein.
- Production secrets environment variables mein rakhein.
- Least privilege principle follow karein.
- Regular backups maintain karein.

---

# 18. Redis Node.js Integration

Redis ko Node.js applications mein integrate karke caching, sessions, queues, rate limiting aur real-time systems implement kiye ja sakte hain.

| File | Description |
|---|---|
| [Redis-NodeJS-Integration.md](./Redis-NodeJS-Integration.md) | Node.js Redis integration |
| [Redis-ioredis.md](./Redis-ioredis.md) | ioredis client library |
| [Redis-Redis-Client.md](./Redis-Redis-Client.md) | Official node-redis client |
| [Redis-Express-Integration.md](./Redis-Express-Integration.md) | Express.js integration |
| [Redis-Rate-Limiter-NodeJS.md](./Redis-Rate-Limiter-NodeJS.md) | API rate limiting |
| [Redis-BullMQ.md](./Redis-BullMQ.md) | Background jobs aur queues |
| [Redis-Docker.md](./Redis-Docker.md) | Docker mein Redis deployment |
| [Redis-Cloud-Hosting.md](./Redis-Cloud-Hosting.md) | Managed Redis services |

### Redis Node.js Integration

Node.js mein Redis integrate karne ke liye commonly do clients use hote hain:

**1. node-redis**

- Official Redis Node.js client.
- Promise-based API.
- Redis commands support.
- Connection management.
- TypeScript support.

**2. ioredis**

- Popular Redis client.
- Redis Cluster support.
- Sentinel support.
- Pipelining.
- Transactions.
- Advanced connection options.

### Install Redis Client

```bash
npm install redis
```

### Create Redis Connection

```javascript
const { createClient } = require("redis");

const redis = createClient({
    url: process.env.REDIS_URL || "redis://localhost:6379"
});

redis.on("error", (error) => {
    console.error("Redis Error:", error);
});

async function connectRedis() {
    await redis.connect();

    console.log("Redis Connected Successfully");
}

module.exports = {
    redis,
    connectRedis
};
```

### Store Data

```javascript
await redis.set("username", "Hassan");
```

### Retrieve Data

```javascript
const username = await redis.get("username");

console.log(username);
```

### Store Data with Expiration

```javascript
await redis.set(
    "otp:123456",
    "8291",
    {
        EX: 60
    }
);
```

### Delete Data

```javascript
await redis.del("username");
```

### Redis Hash Example

```javascript
await redis.hSet("user:1", {
    name: "Hassan",
    email: "hassan@example.com",
    role: "developer"
});

const user = await redis.hGetAll("user:1");

console.log(user);
```

---

# 19. Redis with BullMQ

BullMQ Node.js ke liye Redis-based queue library hai.

Iska use background jobs aur asynchronous task processing ke liye hota hai.

| File | Description |
|---|---|
| [Redis-BullMQ.md](./Redis-BullMQ.md) | BullMQ queues, workers aur job processing |

### BullMQ Architecture

```text
       Node.js Application
               |
               v
          Queue Producer
               |
               v
          Redis Server
               |
               v
           Job Queue
               |
        ---------------
        |             |
        v             v
      Worker 1     Worker 2
        |             |
        v             v
     Process Job   Process Job
```

### Install BullMQ

```bash
npm install bullmq
```

### Create Queue

```javascript
const { Queue } = require("bullmq");

const emailQueue = new Queue("email-queue", {
    connection: {
        host: "localhost",
        port: 6379
    }
});
```

### Add Job

```javascript
await emailQueue.add("send-email", {
    email: "hassan@example.com",
    subject: "Welcome"
});
```

### Create Worker

```javascript
const { Worker } = require("bullmq");

const worker = new Worker(
    "email-queue",
    async (job) => {
        console.log("Processing:", job.data);

        // Send email here
    },
    {
        connection: {
            host: "localhost",
            port: 6379
        }
    }
);
```

### Use Cases

- Email sending.
- Image processing.
- PDF generation.
- Notifications.
- Scheduled jobs.
- Background data processing.

---

# 20. Redis Tools and Technologies

| Technology | Purpose |
|---|---|
| Redis Server | In-memory data store |
| Redis CLI | Command-line interface |
| Redis Insight | GUI management and monitoring |
| node-redis | Official Node.js client |
| ioredis | Advanced Redis client |
| BullMQ | Background job processing |
| Docker | Containerization |
| Redis Sentinel | Monitoring and failover |
| Redis Cluster | Distributed Redis architecture |
| Redis Stack | Additional Redis capabilities |
| Redis Cloud | Managed Redis service |
| Prometheus | Metrics monitoring |
| Grafana | Monitoring dashboards |

---

# 21. Practical Redis Projects

Redis ki understanding improve karne ke liye practical projects develop karein.

[Redis-Projects.md](./Redis-Projects.md) mein projects ko difficulty levels ke hisaab se organize kiya jayega.

### Beginner Projects

1. Redis Key-Value Store.
2. User Session Management.
3. OTP Verification System.
4. Website Visit Counter.
5. Simple API Cache.
6. User Activity Tracker.

### Intermediate Projects

1. REST API Caching System.
2. API Rate Limiter.
3. Real-Time Notification System.
4. Shopping Cart.
5. Chat Application.
6. Leaderboard System.
7. Background Job Queue.
8. URL Shortener with Redis.

### Advanced Projects

1. Distributed Rate Limiting System.
2. Real-Time Messaging Platform.
3. Redis-Based Event Processing System.
4. Distributed Locking Service.
5. High-Performance API Gateway.
6. Real-Time Analytics Dashboard.
7. Multi-Worker Job Processing System.

### Production-Level Projects

1. Redis Caching Layer for E-commerce.
2. Redis Cluster Architecture.
3. Redis Sentinel Deployment.
4. Distributed Session Management.
5. High-Availability Redis Infrastructure.
6. PostgreSQL + Redis Integration.
7. Large-Scale Background Processing System.

---

# 22. Recommended Learning Roadmap

Redis ko following sequence mein learn karna recommended hai.

### Phase 1: Fundamentals

- Redis Fundamentals.
- Installation.
- Architecture.
- How Redis Works.
- Data Storage.
- Configuration.

### Phase 2: Redis CLI and Keys

- CLI Commands.
- Keys.
- Key Expiration.
- TTL.

### Phase 3: Data Structures

- Strings.
- Lists.
- Sets.
- Sorted Sets.
- Hashes.
- Streams.
- Bitmaps.
- HyperLogLogs.
- Geospatial.

### Phase 4: Core Operations

- CRUD Operations.
- Transactions.
- Pipelining.
- Lua Scripting.

### Phase 5: Caching

- Caching Fundamentals.
- Cache-Aside.
- Write-Through.
- Write-Behind.
- Cache Invalidation.
- Eviction Policies.

### Phase 6: Application Use Cases

- Rate Limiting.
- Session Management.
- Distributed Locking.
- Pub/Sub.
- Message Queues.
- Background Jobs.

### Phase 7: Advanced Redis

- Persistence.
- RDB.
- AOF.
- Replication.
- Sentinel.
- Clustering.
- High Availability.

### Phase 8: Production Concepts

- Performance Optimization.
- Memory Management.
- Monitoring.
- Security.
- Backup and Restore.

### Phase 9: Backend Integration

- Node.js Redis Client.
- ioredis.
- Express Integration.
- BullMQ.
- Docker.
- Cloud Hosting.

### Phase 10: Practical Projects

- Caching System.
- Authentication Sessions.
- Rate Limiter.
- Notification System.
- Chat Application.
- Distributed Queue.
- Production-Level Redis Architecture.

---

# 23. Prerequisites

Redis start karne se pehle following concepts ki basic understanding helpful hogi:

- Programming Fundamentals.
- Key-Value Data Structures.
- Arrays and Objects.
- JSON.
- Basic Database Concepts.
- HTTP Fundamentals.
- REST APIs.
- Node.js Fundamentals.
- Asynchronous Programming.
- Basic Networking.

Redis seekhne ke liye PostgreSQL ya MongoDB ka experience mandatory nahi hai.

Lekin backend applications mein Redis ko effectively use karne ke liye database aur caching concepts samajhna useful hai.

---

# 24. Learning Guidelines

1. Redis apne local system par install karein.
2. Redis CLI commands ki practice karein.
3. Har data structure ko practically implement karein.
4. Keys aur expiration mechanisms understand karein.
5. Redis caching ko PostgreSQL ke sath integrate karein.
6. Cache hit aur cache miss scenarios test karein.
7. Rate limiting implement karein.
8. Session management develop karein.
9. Pub/Sub aur Streams mein difference understand karein.
10. Transactions aur pipelining practice karein.
11. RDB aur AOF persistence configure karein.
12. Redis replication aur clustering explore karein.
13. Memory usage aur eviction policies analyze karein.
14. Node.js ke sath Redis integrate karein.
15. BullMQ ke through background jobs implement karein.
16. Docker mein Redis deploy karein.
17. Har learning phase ke baad practical project develop karein.

---

# 25. Learning Goals

Is complete roadmap ko finish karne ke baad aap:

- Redis architecture samajh sakenge.
- Redis server install aur configure kar sakenge.
- Redis CLI commands execute kar sakenge.
- Different Redis data structures use kar sakenge.
- Keys aur expiration manage kar sakenge.
- High-performance caching systems develop kar sakenge.
- Cache invalidation strategies implement kar sakenge.
- API rate limiting implement kar sakenge.
- User sessions Redis mein store kar sakenge.
- Pub/Sub messaging implement kar sakenge.
- Redis Streams aur consumer groups understand kar sakenge.
- Background job queues develop kar sakenge.
- Transactions aur pipelining use kar sakenge.
- Distributed locking implement kar sakenge.
- RDB aur AOF persistence configure kar sakenge.
- Replication aur Sentinel understand kar sakenge.
- Redis Cluster architecture samajh sakenge.
- Redis performance optimize kar sakenge.
- Memory management aur eviction policies configure kar sakenge.
- Redis security implement kar sakenge.
- Node.js applications mein Redis integrate kar sakenge.
- Production-level caching aur messaging architecture design kar sakenge.

---

# 26. Official Documentation and Learning Resources

Redis seekhne ke liye official documentation aur learning resources use karein.

- Redis Official Documentation.
- Redis University.
- Redis Commands Reference.
- Redis Data Types.
- Redis Node.js Client.
- BullMQ Documentation.
- Redis Insight.

---

# 27. Final Learning Strategy

Redis ko sirf key-value storage samajh kar nahi seekhna chahiye.

Iski real power caching, data structures, messaging, distributed systems aur performance optimization mein hai.

Recommended approach:

**Learn → Practice → Cache → Optimize → Integrate → Scale → Deploy**

Pehle Redis fundamentals aur data structures strong karein. Uske baad caching, rate limiting, sessions, Pub/Sub aur background jobs implement karein.

Finally Redis ko PostgreSQL aur Node.js ke sath integrate karke production-level applications develop karein.

**Happy Learning!**

Understand Redis → Master Data Structures → Build Caching Systems → Implement Messaging → Optimize Performance → Scale Applications → Deploy Production Systems