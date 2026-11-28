---
author: Vinay Prasad Patil
pubDatetime: 2026-11-28T07:00:00Z
title: "Why I Ditched Heavy AI IDEs for a Terminal-First Coding Workflow on macOS"
featured: true
draft: false
tags:
  - ai-agents
  - cli
  - macos
  - developer-tools
  - mcp
  - workflow
description: "How running Claude Code, OpenCode, and Codex CLI inside cmux on macOS unlocks parallel agent execution, zero UI lag, and deterministic tool orchestration."
---

Over the past year, most AI developer tooling has converged on the same interface: a forked IDE overloaded with sidebars, inline diff popups, and background indexers eating gigabytes of RAM.

When you are editing a single file, an AI IDE feels convenient. When you are building features across multiple backend and frontend repositories—running builds, inspecting logs, and orchestrating multiple coding agents simultaneously—a GUI becomes a bottleneck.

On macOS, I moved to a **terminal-first AI coding workflow** built around **`cmux`**, CLI coding agents (**Claude Code**, **OpenCode**, **Codex CLI**), and local **Model Context Protocol (MCP)** servers. Here is how the setup works and why it is noticeably faster than living inside an AI editor.

---

## Why GUIs Slow Down Agentic Engineering

Modern coding agents spend most of their time executing shell commands—running Maven or Gradle builds, querying SQLite indexes, inspecting Git diffs, and running test suites—rather than typing characters into an editor buffer.

Wrapping those agents inside a heavy Electron shell introduces three problems:
1. **Serial execution bias:** Most IDE chat panels encourage babysitting one agent thread at a time.
2. **Context fragmentation:** Your database CLI, test runner, Docker logs, and agent session live in separate windows or cramped bottom panels.
3. **Resource contention:** Running an IDE alongside JVM builds, browser binaries, and local tooling quickly saturates memory and thermal headroom.

In a terminal multiplexer, the agent *lives* in the exact same environment where your build tools, Git worktrees, and shell pipelines already run.

---

## The Core Stack

My daily setup on macOS comes down to four layers:

### 1. Multiplexing & Workspace Isolation with `cmux`
Instead of juggling dozens of IDE windows, I organize every active feature or microservice inside dedicated **`cmux`** sessions and splits:
* **Pane 1 (Primary Agent):** Claude Code or OpenCode planning and implementing changes.
* **Pane 2 (Verification Loop):** Continuous test runner (`mvn test`, `vitest`, or Selenide smoke checks) or live server logs.
* **Pane 3 (Secondary Agent / Review):** Codex CLI running independent code review, writing unit tests, or inspecting Git diffs in parallel.

Because terminal panes are lightweight and keyboard-driven, switching between three concurrent agent tasks takes milliseconds.

### 2. Multi-Agent Specialization (Not One Model for Everything)
Different CLI agents excel at different parts of the development lifecycle, and running them in the terminal makes it trivial to pipe output from one to another:
* **Architectural planning & multi-file edits:** Claude Code or OpenCode paired with project-level `CLAUDE.md` / `AGENTS.md` instructions.
* **Targeted refactors & second-opinion reviews:** Codex CLI reviewing staged diffs (`git diff --staged`) before commits.
* **Deterministic UNIX composability:** Piping compiler errors, stack traces, or `git log` output directly into an agent session without copy-pasting through a chat box.

```bash
# Pipe failing test output directly into a CLI agent for diagnosis
./mvnw test -Dtest=OrderEventPublisherTest 2>&1 | tail -n 60 | claude -p "Identify the root cause and propose a minimal fix"
