# GitNexus In hub-v2

## Purpose

GitNexus gives this repo graph-backed code intelligence. It does not replace Speckit. Use it when dependency chains, caller relationships, or change impact matter more than plain text search.

## Use GitNexus When

- you are exploring unfamiliar code
- you need to understand a symbol's callers and callees
- you are about to edit shared services, auth paths, routes, or other high-risk entrypoints
- you want to confirm a larger diff only affects intended symbols
- you need coordinated rename support

## Tool Preference

- `query` for concept or process-aware search
- `context` for a 360-degree view of a symbol
- `impact` for blast radius before high-risk edits
- `detect_changes` before large or risky commits
- `rename` for coordinated rename work

## Refresh Rules

- If the graph is stale, run `npx -y gitnexus@latest analyze`.
- If you want to preserve custom `AGENTS.md` and `CLAUDE.md`, prefer `npx -y gitnexus@latest analyze --skip-agents-md`.
- Reindex after meaningful structural changes before trusting old graph results.

## Repo Policy

- Speckit remains the canonical lifecycle.
- GitNexus is the deep code-understanding layer.
- Local `hub-v2` rules win when generated guidance becomes too generic.
