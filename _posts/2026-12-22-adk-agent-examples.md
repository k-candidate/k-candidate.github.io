---
layout: post
title: "Some ADK Agent Examples"
date: 2026-12-22 00:00:00-0000
categories: 
---

All the setup instructions and code are in the [k-candidate/adk-agent-examples](https://github.com/k-candidate/adk-agent-examples) repository.

## What's in the repo

- **Search grounding (`my_google_search_agent`):** A single agent equipped with the built-in Google Search tool.
- **Sequential workflow (`llm_auditor`):** A two-step pipeline where a `critic_agent` extracts and verifies factual claims and a `reviser_agent` minimally edits the response.
- **Programmatic execution & structured output (`app_agent`):** Running an agent via `InMemoryRunner` and `Session` while enforcing a Pydantic `output_schema`.
- **Observability & resilience:** Reusable model/tool logging callbacks and an `App`-level plugin that falls back to cached responses on HTTP 429 rate limits.

## Core ADK Primitives

- **Agent:** Core building blocks powered by LLMs to reason, plan, and use tools to accomplish tasks.
- **Workflow Agents:** Orchestrators like `SequentialAgent` that run specialized sub-agents in a defined order.
- **Tools:** Capabilities beyond conversation, letting agents search the web, call APIs, or run code.
- **Session Services:** Storage for a conversation's history (`Events`) and working memory (`State`).
- **Runner:** The execution engine that orchestrates agent turns, events, and backend services.
- **Callbacks:** Custom code snippets you provide to run at specific points in the agent's process, allowing for checks, logging, or behavior modifications.
- **Artifact Management:** Utilities for agents to save, load, and manage binary files (such as images or PDFs) tied to a session or user.
