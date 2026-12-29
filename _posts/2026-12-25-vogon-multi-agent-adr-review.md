---
layout: post
title: "Building a Reusable Panel of Critics: Multi-Agent Document Review with Google ADK, SKILL.md, LiteLLM, FastAPI, Pydantic, and Ollama on a 4GB GPU"
date: 2026-12-25 00:00:00-0000
categories: 
---

## 1. The Pattern: A Reusable Panel of Critics

Architecture Decision Records (ADRs) are lightweight Markdown documents describing an architectural choice, its context, decision, and consequences. I used them as a clean, public, structured test fixture for a reusable document evaluation skeleton; the same scaffold can review RFCs, security reviews, or design specs by swapping the parser adapter, `skills/*/SKILL.md` rubrics, and Pydantic schema.

The reusable pattern is a **Panel of Critics**: one evaluator checks the document as a whole, then specialized evaluators independently review the parts they understand. That fan-out avoids asking one giant prompt to “review this document,” which tends to produce broad, shallow feedback. [Vogon](https://github.com/k-candidate/vogon) parses a raw Markdown URL, runs the critics, and gathers their structured results into a scorecard.

The screenshot shows [Vogon](https://github.com/k-candidate/vogon) evaluating the [“Secrets storage” ADR example](https://raw.githubusercontent.com/architecture-decision-record/architecture-decision-record/refs/heads/main/locales/en-us/examples/secrets-storage/index.md) from the official examples repository. Compare the raw Markdown with the generated scorecards.

![Vogon scorecard evaluating the Secrets storage ADR example]({{ site.baseurl }}/assets/images/vogon-scorecard.png){:style="display:block; margin-left:auto; margin-right:auto; width:100.00%"}

## 2. Fan-Out / Gather: ADK, LiteLLM, and Two Containers

Google ADK and Pydantic AI can both enforce strict Pydantic output schemas without requiring a heavy agent abstraction. I chose ADK because it also provides per-request `Session` isolation and runner primitives out of the box. LiteLLM is the model bridge: it translates ADK agent calls into OpenAI-compatible HTTP requests that Ollama can serve.

<pre class="mermaid" markdown="0">
flowchart LR
UI["Browser<br/>(HTML/JS)"]
subgraph AppNode["Service 1: app (CPU — Python + uv)"]
API["FastAPI +<br/>Markdown Splitter"]
Holistic["Phase 1: Holistic<br/>(state.holistic)"]
Gate["Phase 2: Semaphore<br/>(MAX_CONCURRENCY)"]
C1["Context Critic"]
C2["Decision Critic"]
C3["Consequences Critic"]
C4["General Critic(s)"]
Gather["Phase 3: Gather<br/>(Pydantic JSON)"]
Rubrics["skills/*/SKILL.md"]
API --> Holistic --> Gate
Gate --> C1 & C2 & C3 & C4
C1 & C2 & C3 & C4 --> Gather
Rubrics -.-> Holistic & C1 & C2 & C3 & C4
end
subgraph ModelNode["Service 2: llm (GPU)"]
Engine["Ollama Server<br/>qwen2.5:3b | qwen2.5:32b"]
end
UI -- "1. POST /evaluate" --> API
Gather -- "4. Scorecard" --> UI
Holistic <-- "2. LiteLLM" --> Engine
C1 & C2 & C3 & C4 <-- "3. LiteLLM" --> Engine
</pre>


### Container 1: `app` — FastAPI, Google ADK, and `uv`

The `app` container exposes the API and runs the review. Before the model sees anything, `app/markdown.py` deterministically splits the Markdown into a document title, full text, level-two sections, and level-three subsections. That gives the evaluators consistent inputs even when an ADR uses a different template.

The critics are lightweight Python `LlmAgent` objects inside the app process. They do not need their own containers or an Agent-to-Agent (A2A) protocol: a single API process coordinates a review, and agents pass data through an in-memory ADK `Session`. A service per critic would add network calls and serialization without adding a useful boundary here.

Each review gets a new `InMemorySessionService` and session ID. The holistic result and each section result use separate state keys in that session, and a new request gets a different session. That keeps review state isolated per request while allowing section agents to run concurrently in the same process. `include_contents="none"` means ADK does not append the session conversation to each model call; Vogon builds each agent's input explicitly.

### Container 2: `llm` — Ollama

Ollama is the inference engine, not Vogon's conversation store. Every agent call sends its complete prompt to the Ollama HTTP API. The prompt includes the rubric and the document or section text needed for that evaluation, so Ollama does not need to remember earlier calls to understand the next one. Vogon's review state stays in the `app` session.

An inference runtime can still cache computation internally. A KV cache holds attention keys and values for prompt tokens in GPU memory. Some inference engines divide that cache into token blocks, hash each block using the preceding block's hash, and reuse matching prefix blocks on later requests. This can avoid recomputing a shared prompt prefix, even though the client sends the full prompt again. The cache is a performance optimization owned by the inference runtime; it is separate from Vogon's per-review state.

## 3. Deterministic Gather and Short-Circuiting

Each critic reads its rubric from `skills/<name>/SKILL.md`; ADK requests strict Pydantic output with `score`, `status`, `strengths`, `issues`, and `suggestions`. Phase 3 validates and gathers those results in Python instead of calling an aggregator LLM. That means zero extra inference latency, no dilution of critic findings, and a guaranteed UI response shape. A missing section short-circuits directly to a `0/100` failure in Python, so it does not waste a GPU call.

## 4. Hardware Portability Through `.env`

The same code runs sequentially on the laptop or concurrently on a larger GPU: `asyncio.Semaphore(MAX_CONCURRENCY)` gates section critics, and Ollama's `OLLAMA_NUM_PARALLEL` should match it. Since LiteLLM speaks OpenAI-compatible HTTP, swapping Ollama for vLLM on larger GPUs is also a configuration change.

| Setting | 4GB laptop profile | Larger-GPU example |
| --- | --- | --- |
| `MODEL_NAME` | `ollama_chat/qwen2.5:3b` | `ollama_chat/qwen2.5:32b` |
| `MAX_CONCURRENCY` | `1` | `6` |
| `OLLAMA_NUM_PARALLEL` | `1` | `6` |
| `OLLAMA_CONTEXT_LENGTH` | `4096` | `8192` (adjust for GPU memory) |

## 5. The 3B Model as a Prompt-Hygiene Stress Test

Testing with a small 3B model made prompt and parser problems obvious. Initially, unmapped sections fell back to `holistic/SKILL.md`, and the full holistic JSON leaked into their prompts. The model echoed holistic critiques into unrelated section results. A dedicated `skills/general_section/SKILL.md` rubric and passing only the document title plus section text fixed the leakage.

Real documents also mix heading levels and synonyms, such as `### Issue` for Context or `### Implications` for Consequences. `app/markdown.py` separates level-two sections from level-three subsections, while `app/evaluator.py` normalizes aliases and routes them to canonical critics without flooding the scorecard with nested cards. The same prompt isolation and heading normalization matter in any structured document pipeline.

## 6. Quickstart

For Docker, copy the example settings, start both containers, and pull the model into Ollama's persistent volume:

```sh
cp .env.example .env
docker compose up --build -d
docker compose exec llm ollama pull qwen2.5:3b
```

Then open <http://localhost:8000> and click **Test with Sample ADR**, or paste a raw Markdown URL.

For local development with `uv` and a host Ollama service:

```sh
cp .env.example .env
# Set OLLAMA_BASE_URL=http://localhost:11434 in .env
uv sync
ollama serve
ollama pull qwen2.5:3b
uv run uvicorn app.main:app --reload
```

The source and setup notes are in the [Vogon GitHub repository](https://github.com/k-candidate/vogon).

<script type="module">
  import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs';

  mermaid.initialize({ startOnLoad: true });
</script>

## 7. Running in the Cloud

Vogon’s two-container split (`app` on CPU, `llm` on GPU) maps directly onto managed cloud agent platforms without changing the Python codebase:

* **Agent orchestration (`app` container):** Deploy the FastAPI + Google ADK container to **GCP Agent Runtime** (Vertex AI) or **Amazon Bedrock AgentCore Runtime**. Both run your container inside session-isolated microVMs (such as Firecracker on AWS) that scale to zero, handle request-level isolation, and execute the Python fan-out/gather loop on standard CPU compute.
* **Model inference (`llm` container):** Instead of self-hosting Ollama on a local GPU, point `MODEL_NAME` in `.env` to a managed serverless endpoint like **Vertex AI Gemini** or **Amazon Bedrock** via LiteLLM. If you still want to run open-weights models like `qwen2.5:32b` on dedicated GPUs, deploy vLLM on **Vertex AI Prediction** or **Amazon SageMaker** and pass its internal VPC endpoint URL to the runtime.
