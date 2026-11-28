---
author: Vinay Prasad Patil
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

Instead of blindly throwing larger instances at the cluster, apply **key salting** or custom partitioners before wide transformations:

```java
// Salt hot keys across N buckets before a heavy groupBy or join
Dataset<Row> salted = rawEvents.withColumn(
    "salted_tenant_key",
    functions.concat(
        functions.col("tenant_id"),
        functions.lit("_"),
        functions.pmod(functions.hash(functions.col("event_id")), functions.lit(16))
    )
);
