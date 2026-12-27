# AWS Day 48 — ElastiCache & Redis

Today’s class covered **Amazon ElastiCache**, **Redis concepts**, and practicals using **ElastiCache for Redis**.

## 1. What is ElastiCache?

**Amazon ElastiCache** is a managed **in-memory data caching service**.

It stores frequently accessed data in memory to improve application performance.

```text
Application
     ↓
ElastiCache
     ↓
Cache Hit → Return data quickly

Cache Miss
     ↓
    RDS
     ↓
Store result in Cache
```

---

## 2. Why Use ElastiCache?

Without caching:

```text
Application → RDS → Response
```

With caching:

```text
Application → ElastiCache → Fast Response
```

It reduces:

- Database load
- Response time
- Repeated database queries

ElastiCache is mainly used for **read performance**.

---

# 3. Cache Hit

When requested data already exists in the cache:

```text
Application
     ↓
Cache
     ↓
Cache HIT
     ↓
Return data
```

No database query is required.

---

# 4. Cache Miss

When data is not available in the cache:

```text
Application
     ↓
Cache MISS
     ↓
RDS
     ↓
Get data
     ↓
Store in Cache
     ↓
Return to Application
```

---

# 5. Caching Strategies

### Lazy Loading

Load data into the cache **only when it is requested**.

```text
Request
  ↓
Cache?
  ↓
MISS
  ↓
RDS
  ↓
Cache
```

### Write Through

Write data to the **database and cache together**.

```text
Application
    ↓
 ┌──┴──┐
 ↓     ↓
RDS   Cache
```

---

# 6. Redis

**Redis** is an in-memory data store that can be used as a cache.

The class discussed Redis features such as:

- High availability
- Failover
- Backup
- Data persistence
- Replication
- Clustering

---

# 7. Redis Cluster Concepts

### Node

A Redis server/instance.

### Primary

Handles the main data operations.

### Replica

Maintains a copy of the primary data.

```text
Primary
  ├── Replica
  ├── Replica
  ├── Replica
  ├── Replica
  └── Replica
```

---

# 8. Shard

A **shard** is a collection of Redis nodes.

```text
Shard
 ├── Primary
 ├── Replica
 ├── Replica
 ├── Replica
 ├── Replica
 └── Replica
```

The class diagram shows **1 Primary + 5 Replica nodes per shard** as an example configuration.

---

# 9. Cluster

A **cluster** is a collection of shards.

```text
Cluster
 ├── Shard 1
 │    ├── Primary
 │    └── Replicas
 │
 └── Shard 2
      ├── Primary
      └── Replicas
```

---

# 10. Cluster Mode Enabled vs Disabled

### Cluster Mode Enabled

Multiple shards can be used.

```text
Cluster
 ├── Shard 1
 └── Shard 2
```

This allows data to be distributed across shards.

### Cluster Mode Disabled

A single shard is used.

```text
Shard
 ├── Primary
 └── Replicas
```

---

# 11. Redis vs Memcached

| Redis | Memcached |
|---|---|
| Supports replication/HA | More limited |
| Supports failover | No built-in failover like Redis |
| Supports persistence | No persistence |
| Supports backups | No native backup mechanism like Redis |
| Richer data structures | Simpler caching |

---

## Day 48 — Key Points

- **ElastiCache** → Managed in-memory caching service.
- Main purpose → **Improve application performance**.
- **Cache Hit** → Data found in cache.
- **Cache Miss** → Fetch data from database.
- **Lazy Loading** → Load into cache when requested.
- **Write Through** → Write to DB and cache together.
- **Redis** → In-memory data store.
- Redis supports **replication, HA, failover and persistence**.
- **Primary** → Main Redis node.
- **Replica** → Copy of primary.
- **Shard** → Collection of Redis nodes.
- **Cluster** → Collection of shards.
- **Cluster Mode Enabled** → Multiple shards.
- **Cluster Mode Disabled** → Single shard.
- Practiced creating/configuring **ElastiCache for Redis**.