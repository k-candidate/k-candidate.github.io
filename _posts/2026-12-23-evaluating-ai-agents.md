---
layout: post
title: "Evaluating AI Agents"
date: 2026-12-23 00:00:00-0000
categories: 
---

I have been playing with Gemini Platform Workbench. Its AWS equivalent would be Amazon SageMaker Studio (specifically its JupyterLab spaces).  
What I did there is look into how to evaluate ADK agent performance using the Agent Platform Generative AI Evaluation Service.  
I did this using [this notebook](https://github.com/GoogleCloudPlatform/generative-ai/blob/c59d1f3e816697cc441fa8b233a009dc27ece729/gemini/evaluation/evaluating_adk_agent.ipynb) from the [GoogleCloudPlatform/generative-ai](https://github.com/GoogleCloudPlatform/generative-ai) repo.

This is [my repo](https://github.com/k-candidate/evaluating-ai-agents) where you can see [the notebook with the results](https://github.com/k-candidate/evaluating-ai-agents/blob/c132ba6f90d1a6999970bb2ba85f2a4e27fced14/evaluating_adk_agents.ipynb).

## Core Concepts

* **Monitoring vs. Observability:** Agent evaluation splits into two distinct concerns:
  * **Monitoring** measures *task effectiveness*, including whether the agent picked the right tools, sequenced them logically, and produced a valid answer.
  * **Observability** measures *system health* (latency and failure rates), tracked independently of task quality.
* **Trajectories:** An agent's reasoning and execution path is modeled as a trajectory: an ordered sequence of discrete actions (tool names and input arguments) bridging the user prompt and the final response.
* **Reference vs. Predicted Trajectory:** Ground-truth evaluation compares a **reference trajectory** (the expected action sequence) against a **predicted trajectory** (what the agent actually executed).
* **Online Evaluation vs. BYOD (Bring-Your-Own-Dataset):** Evaluation decouples *agent execution* from *scoring*. You can evaluate an agent live during inference or score pre-recorded trajectories and responses offline, such as when comparing agent versions or environments, making the evaluation framework agnostic to the underlying agent runtime.
* **Metric Taxonomy (Deterministic vs. Model-Based):**
  * **Deterministic (computation-based) metrics** compare predicted actions against ground-truth trajectories using exact structural matching, order-relaxed matching, or action-level `precision` and `recall`.
  * **Model-based metrics (LLM-as-a-judge)** evaluate qualitative properties using a structured prompt made of **Criteria** and a **Rating Rubric** for pointwise scoring; evaluate judge reliability with repeated runs or agreement against human judgments.
* **Trajectory-Conditioned Response Evaluation:** Standard text metrics (like coherence) only judge surface-level prose, not whether the answer reflects the agent's actions. Conditioning the judge on *both* the trajectory and the response verifies causal consistency between what the agent *did* and what it *said*.

## Key Takeaways

* **Evaluate in layers (Single Tool -> Full Trajectory -> Final Response):** Do not jump straight to judging final text outputs. Verify single tool selection first, then multi-step sequencing, and only then evaluate the final response.
* **Use Precision and Recall to diagnose *how* an agent fails:** Binary exact-match metrics only tell you *that* a trajectory failed. `Precision` shows whether the agent took unnecessary or wrong actions, while `Recall` shows whether it stopped short and missed required actions.
* **Separate reasoning failures from generation failures:** An agent can produce a fluent, coherent final answer while completely failing its task (such as answering only half of a two-part question). Evaluating the trajectory independently prevents fluent text from masking broken tool logic.
* **Avoid mutually exclusive routing rules in prompts:** Writing tool-selection instructions as rigid `if / otherwise` branches can lead an agent to treat multi-intent requests as single-tool tasks, lowering trajectory recall even when individual tool calls are valid. Test multi-intent requests explicitly and prefer instructions that allow multiple tool calls when each one is relevant.
* 2 evaluation methods:
  - Using a test file: this approach involves creating individual test files, each representing a single, simple agent-model interaction (session). This is useful when developing.
  - Using an evalset file: the evalset approach utilizes a dedicated dataset called an "evalset" for evaluating agent-model interactions.
* How to run evaluations with the ADK:
  - Web UI (`adk web`): evaluate agents interactively through a web-based interface.
  - Programmatically (`pytest`): integrate evaluation into your testing pipeline using pytest and test files.
  - Command Line Interface (`adk eval`): run evaluations on an existing evaluation set file directly from the command line.
