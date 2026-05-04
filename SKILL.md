---
name: omni
description: A smart terminal context filter that intelligently filters and prioritizes command output before it reaches AI agents, reducing token consumption by up to 90%. Acts as a transparent layer between terminal and AI, delivering pure signal instead of noisy logs.
version: 0.5.7
tags:
  - context-filter
  - ai-tooling
  - mcp
  - terminal
  - token-optimization
  - rust
  - claude-code
  - openclaw
related_skills:
  - name: heimsense
    description: AI agent toolbelt that unlocks restricted environments to run with any OpenAI-compatible model
    url: https://github.com/fajarhide/heimsense
  - name: claude-code
    description: Anthropic's CLI agent for autonomous coding tasks
    url: https://github.com/anthropics/claude-code
  - name: openclaw
    description: Agentic AI coding framework with native OMNI distillation support
    url: https://clawhub.ai
---

# OMNI — Semantic Signal Engine

OMNI is a smart terminal layer that intelligently filters and prioritizes command output before it reaches your AI agent. By preventing your AI from getting confused by noisy output, you get accurate answers faster while saving massive amounts of token costs.

## Features

- **Context Filtering**: Acts as a smart sieve between terminal and AI, filtering noisy output
- **Up to 90% Token Reduction**: Eliminates useless terminal noise to drastically cut API bills
- **Zero Information Loss**: Raw output archived in RewindStore; AI can retrieve full logs via `omni_retrieve`
- **Session Intelligence**: Remembers active files and context across sessions
- **Multi-Agent Collaboration**: Works with Claude Code, VS Code/Continue.dev, OpenCode, Codex CLI, Antigravity
- **MCP Compatible**: Full Model Context Protocol support for integrations

## Architecture

OMNI sits as a transparent filter layer between AI agents and terminal commands:

```
Agent → Pre-Hook (Rewriter) → Command → Post-Hook (Distiller) → Agent
         ↓
    OMNI Engine (Registry → Scorer → Distiller)
         ↓
    SQLite Persistence (SessionState, RewindStore)
```

## Installation

```bash
# macOS / Linux via Homebrew
brew install fajarhide/tap/omni

# Universal installer
curl -fsSL omni.weekndlabs.com/install | bash

# Windows (PowerShell)
irm omni.weekndlabs.com/install.ps1 | iex
```

## Usage from Hermes

OMNI integrates with Hermes as a context filter tool. After installation:

```bash
# Initialize for Claude Code
omni init

# Verify installation
omni doctor

# Check token savings
omni stats

# Compare filtered vs raw output
omni diff
```

## CLI Commands

- `omni exec <cmd>` — Execute command with OMNI filtering
- `omni stats` — Show token savings and cost metrics
- `omni diff` — Compare raw vs filtered output
- `omni doctor` — Verify OMNI setup and fix issues
- `omni init` — Interactive setup for AI agents
- `omni_retrieve` — Retrieve archived raw output from RewindStore
- `omni_knowledge` — Save cross-session fixes permanently
- `omni_agents` — Multi-agent environment awareness
- `omni_budget` / `omni_history` — Budget and history tracking

## Configuration

Customize filtering via `~/.omni/config.toml`:

```toml
[global]
aggressiveness = "balanced"

[agents.vscode_continue]
aggressiveness = "aggressive"
enable_readfile_distillation = true
```

## Links

- **Homepage**: https://omni.weekndlabs.com
- **Repository**: https://github.com/ether-btc/omni
- **Documentation**: [docs/HOW_TO_USE.md](docs/HOW_TO_USE.md)
- **Development Guide**: [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)
