---
author: Vinay
pubDatetime: 2026-11-28T08:00:00Z
title: "Scaling High-Throughput Data Pipelines: Lessons from Apache Spark, MongoDB 8, and NDJSON Streaming"
featured: true
draft: false
tags:
  - apache-spark
  - mongodb
  - elasticsearch
  - distributed-systems
  - data-engineering
  - java
description: "Production lessons on preventing shuffle skew in Apache Spark, tuning MongoDB 8 bulk writes and multi-document transactions, and streaming NDJSON to Elasticsearch without OOM crashes."
---

Distributed data pipelines rarely fail on happy-path integration tests. They fail at 2:00 AM when a tenant sends 10x their normal payload volume, a single Spark executor stalls on a skewed partition, or an Elasticsearch bulk request triggers a heap pressure cascade.

Over the past few years building ingestion and indexing pipelines across **Apache Spark**, **MongoDB 8**, and **Elasticsearch**, I have run into most of those failure modes firsthand. Here are the architectural patterns and hard-won tuning lessons that actually keep high-throughput pipelines stable in production.

---

## 1. Apache Spark: Fixing Skew and Executor OOMs at the Source

Most Spark performance bottlenecks come down to two issues: uneven data distribution across partitions and uncontrolled driver/executor memory pressure.

### Eliminate Partition Skew Before Joins and Aggregations
Default hash partitioning works well until a single tenant ID or account key holds 40% of your records. One executor grinds for 45 minutes while 19 others sit idle.

* **Salting Key Strategy:** Append a pseudo-random integer (e.g., `0..N-1`) to high-cardinality join keys before the shuffle stage to distribute the skewed key across multiple tasks:

```scala
import org.apache.spark.sql.functions._

val saltFactor = 8
val saltedDf = df.withColumn("salted_key", 
  concat(col("tenant_id"), lit("_"), floor(rand() * saltFactor))
)
```

### Manage Off-Heap & Garbage Collection Overhead
When streaming millions of records into MongoDB or Elasticsearch sinks:
* Prefer **DataFrames/Datasets** over `rdd.mapPartitions` to allow Catalyst optimizer and Tungsten off-heap memory management to manage memory layout.
* If using custom Java/Scala connectors inside `mapPartitions`, explicit batching (e.g., 5,000 documents per batch) is critical to avoid accumulating millions of live objects on the JVM heap.

---

## 2. MongoDB 8: Optimizing Bulk Writes & High-Velocity Transactions

MongoDB 8 introduced significant improvements to execution engine efficiency and time-series collections, but high-throughput ingestion still requires disciplined driver configuration.

### Use `unordered` Bulk Writes for Ingestion Sinks
By default, MongoDB driver bulk operations are `ordered`, meaning the driver processes writes sequentially and halts on the first error. For analytics pipelines where idempotency is handled via unique `_id` indexes (upserts):

```java
List<WriteModel<Document>> bulkOperations = new ArrayList<>();
// Add ReplaceOneModel or UpdateOneModel with upsert(true)

MongoCollection<Document> collection = database.getCollection("events");
collection.bulkWrite(bulkOperations, new BulkWriteOptions().ordered(false));
```

Unordered bulk writes allow MongoDB to parallelize write commands across shard clusters and internal engine threads, boosting throughput by **3x to 5x**.

---

## 3. Elasticsearch: NDJSON Bulk Streaming Without Heap Crashes

Direct indexing into Elasticsearch via single `POST /index/_doc` calls is an antipattern that quickly overwhelms node HTTP threads. The standard solution is bulk NDJSON (`_bulk`) streaming.

### Optimal Bulk Payload Sizing
* Aim for **5 MB to 15 MB per bulk request** rather than counting raw document counts (10,000 small 1 KB documents vs 500 large 100 KB logs).
* Use the official `ElasticsearchClient` helper or a backpressure-aware reactive stream:

```java
BulkIngester<Void> ingester = BulkIngester.of(b -> b
    .client(esClient)
    .maxConcurrentRequests(4)
    .maxOperations(5000)
    .flushInterval(5, TimeUnit.SECONDS)
);
```

### Disable Refresh Interval During Historical Backfills
If backfilling historical data:
1. Set `"index.refresh_interval": "-1"` and `"index.number_of_replicas": 0`.
2. Run your Spark or NDJSON pipeline.
3. Reset `"refresh_interval": "1s"` and restore replicas afterward.

This avoids frequent segment creation and merging during the heavy write phase.

---

## Summary Checklist for Production Pipelines

1. **Spark:** Salt skewed join keys and keep executor memory headroom at ~20% above peak heap usage.
2. **MongoDB:** Enforce `ordered(false)` on bulk upserts and size document batches to stay well under the 16 MB BSON limit.
3. **Elasticsearch:** Index via NDJSON bulk streams sized by byte volume (5–15 MB) and disable index refresh during massive data loads.
