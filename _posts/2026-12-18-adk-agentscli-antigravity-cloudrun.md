---
layout: post
title: "Playing with Google ADK, Agents CLI, Antigravity, and Cloud Run"
date: 2026-12-18 00:00:00-0000
categories: 
---

I have been playing with AI Agents and deployment tools: [Google's Agent Development Kit (ADK)](https://adk.dev/), [Agents CLI](https://google.github.io/agents-cli/), [Antigravity](https://antigravity.google/), gcloud and Terraform.

I built an autonomous promotional discount agent powered by Gemini that checks mock inventory levels, enforces strict brand guardrails, exposes an [Agent-to-Agent (A2A)](https://a2a-protocol.org/dev/) interface over FastAPI, and ships to Google Cloud Run with OpenTelemetry tracing.

Rather than repeating the setup steps, architecture diagrams, and evaluation workflows here, I've documented the entire experiment directly in the repository.

Check out the [code and documentation in the README](https://github.com/k-candidate/ADK-Antigravity-AgentsCLI-gcloud-terraform).

## Some notes on ADK:

![ADK Comprison]({{ site.baseurl }}/assets/images/adk-comparison.png){:style="display:block; margin-left:auto; margin-right:auto; width:100.00%"}

What ADK includes:
- multi-agent systems
- prebuilt, custom, and community tools
- support for evaluation
- a convenient local dev ui with debugging tools
- callbacks to invoke functions throughout the flow
- session memory for stateful conversations
- collaboration on documents with shared artifacts
- can deploy to GCP Agent Runtime for fully-managed agent infrastructure

![ADK components]({{ site.baseurl }}/assets/images/adk-components.png){:style="display:block; margin-left:auto; margin-right:auto; width:100.00%"}
