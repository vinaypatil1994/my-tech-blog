---
author: Vinay Prasad Patil
pubDatetime: 2026-11-28T06:00:00Z
title: "Why Vector Search Fails at Scale: Building a Multi-Repo Context Engine with SCIP and SQLite"
featured: true
draft: false
tags:
  - ai-agents
  - architecture
  - scip
  - sqlite
  - spring-boot
description: "How we replaced fuzzy RAG with compiler-resolved SCIP symbol graphs and SQLite to give AI coding agents deterministic context across 50+ Java Spring Boot microservices."
---

If you have tried running AI coding agents across a real enterprise codebase—say, 50+ Java Spring Boot microservices—you have probably hit the same wall I did.

Out of the box, most coding agents rely on two retrieval mechanisms:
1. **Ripgrep / file globbing** (great for exact string matches, terrible for understanding architecture).
2. **Vector-based RAG** (great for semantic similarity, unreliable for exact type hierarchies, interface implementations, and cross-repo contracts).

When an agent is asked to build a new feature that spans three downstream services, semantic similarity is not enough. Knowing that a class name *looks* similar to an event payload does not tell the agent which service actually publishes that Kafka topic, what the exact serialization contract is, or which downstream consumers will break if a field changes.

To solve this, I built a lightweight, deterministic **Context Engine** that pairs **compiler-resolved SCIP code graphs** in **SQLite** with structured **Markdown product facts**. Here is how the architecture works and why it outperforms pure vector search for multi-repo engineering.

---

## The Problem with Probabilistic Retrieval in Distributed Systems

In a single repository, an LLM with a decent language server or grep tool can usually trace a method call from controller to service to repository. 

Across 50+ repositories, that visibility vanishes:
* **Implicit boundaries:** Service A publishes a JSON payload to a message broker; Service B consumes it using a separate DTO class with identical fields.
* **Shared libraries:** Core domain models live in internal Maven artifacts whose source code isn't checked out in the current workspace.
* **Hallucinated contracts:** Without compiler-level symbol resolution, agents frequently invent helper methods or misread overloaded signatures.

Vector embeddings flatten structural code into fuzzy proximity scores. What an agent actually needs is **compiler truth** combined with **domain intent**.

---

## Architecture: Compiler Truth + Product Facts

Instead of spinning up heavy graph databases or hosted vector infrastructure, the Context Engine runs locally as a single embedded **SQLite** database queried by the coding agent (via CLI or MCP tools).

It combines two distinct layers:

### 1. The Structural Layer: SCIP + SQLite
**SCIP (SCIP Code Intelligence Protocol)** is an open, protobuf-based indexing format created by Sourcegraph. Unlike regex-based taggers, SCIP indexers (`scip-java`, `scip-typescript`, etc.) hook directly into the compiler to emit exact symbol definitions, references, type relationships, and documentation strings.

During CI builds across our repositories, each service generates an `index.scip` artifact. An ingestion pipeline normalizes those protobuf indexes into a unified SQLite schema:

```sql
CREATE TABLE symbols (
    symbol_id TEXT PRIMARY KEY,
    repo_name TEXT NOT NULL,
    file_path TEXT NOT NULL,
    kind TEXT NOT NULL,           -- class, interface, method, field
    signature TEXT,
    doc_comment TEXT
);

CREATE TABLE occurrences (
    symbol_id TEXT NOT NULL,
    repo_name TEXT NOT NULL,
    file_path TEXT NOT NULL,
    start_line INTEGER NOT NULL,
    role TEXT NOT NULL,           -- definition, reference, implementation
    FOREIGN KEY (symbol_id) REFERENCES symbols(symbol_id)
);

CREATE INDEX idx_occurrences_symbol ON occurrences(symbol_id, role);
CREATE INDEX idx_symbols_repo ON symbols(repo_name, kind);