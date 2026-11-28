---
author: Vinay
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
description: "How running Claude Code, OpenCode, and Codex CLI inside tmux on macOS unlocks parallel agent execution, zero UI lag, and deterministic tool orchestration."
---

Over the past year, most AI developer tooling has converged on the same interface: a forked IDE overloaded with sidebars, inline diff popups, and background indexers eating gigabytes of RAM.

When you are editing a single file, an AI IDE feels convenient. When you are building features across multiple backend and frontend repositories-running builds, inspecting logs, and orchestrating multiple coding agents simultaneously-a GUI becomes a bottleneck.

On macOS, I moved to a **terminal-first AI coding workflow** built around **`tmux`**, CLI coding agents (**Claude Code**, **OpenCode**, **Codex CLI**), and local **Model Context Protocol (MCP)** servers. Here is how the setup works and why it is noticeably faster than living inside an AI editor.

---

## Why GUIs Slow Down Agentic Engineering

Modern coding agents spend most of their time executing shell commands-running Maven or Gradle builds, querying SQLite indexes, inspecting Git diffs, and running test suites-rather than typing characters into an editor buffer.

When an AI IDE runs a terminal command in a embedded GUI panel:
* Output streams are throttled by rendering trees.
* Multi-agent execution requires juggling complex tabbed UI windows.
* Keyboard-driven workflow breaks every time focus moves to custom webviews.

By keeping execution native to the macOS terminal (`Ghostty` or `WezTerm` + `tmux`), agent tool calls run directly against standard Unix pipes at native speed.

---

## The Architecture: `tmux` + Multi-Agent Orchestration

In `tmux`, each project session is structured into dedicated panes:

```
┌──────────────────────────────────────────────────────────┐
│ Pane 1: Primary Editor (Neovim / Helix)                 │
├────────────────────────────┬─────────────────────────────┤
│ Pane 2: CLI Coding Agent   │ Pane 3: Build & Test Logs   │
│ (Claude Code / OpenCode)   │ (cargo watch / gradle -t)   │
└────────────────────────────┴─────────────────────────────┘
```

### Key Workflow Advantages

1. **Parallel Execution:** You can fire off an autonomous refactoring task in Pane 2 with `claude` while continuing active development or reviewing PRs in Pane 1.
2. **Instant Output Inspection:** Pipe agent logs or git diffs directly into standard CLI utilities (`delta`, `less`, `jq`).
3. **Low Memory Overhead:** Terminal sessions consume megabytes of RAM compared to electron-based IDE instances, keeping all hardware resources available for build compilers and local LLM runners.

---

## MCP (Model Context Protocol) Integration

Using CLI agents doesn't mean giving up context awareness. By configuring local **MCP servers** in `~/.claude.json` (or OpenCode configuration), CLI agents connect directly to:
* **Local Git history & diff engines**
* **AST parsers & symbol indexes**
* **Project issue trackers & API documentation**

```json
{
  "mcpServers": {
    "git": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "mcp/git"]
    },
    "sqlite-context": {
      "command": "node",
      "args": ["/Users/vinay/mcp-servers/sqlite-context.js"]
    }
  }
}
```

---

## Conclusion

If your day-to-day work involves multi-repository development, complex build pipelines, and concurrent agent execution, moving to a terminal-first workflow on macOS provides unmatched speed, flexibility, and control.
