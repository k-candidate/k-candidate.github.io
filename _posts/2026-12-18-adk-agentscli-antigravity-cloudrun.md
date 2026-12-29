---
layout: post
title: "Playing with Google ADK, Agents CLI, Antigravity, and Cloud Run - And Some Notes on ADK"
date: 2026-12-18 00:00:00-0000
categories: 
---

I have been playing with AI Agents and deployment tools: [Google's Agent Development Kit (ADK)](https://adk.dev/), [Agents CLI](https://google.github.io/agents-cli/), [Antigravity](https://antigravity.google/), gcloud and Terraform.

I built an autonomous promotional discount agent powered by Gemini that checks mock inventory levels, enforces strict brand guardrails, exposes an [Agent-to-Agent (A2A)](https://a2a-protocol.org/dev/) interface over FastAPI, and ships to Google Cloud Run with OpenTelemetry tracing.

Rather than repeating the setup steps, architecture diagrams, and evaluation workflows here, I've documented the entire experiment directly in the repository.

Check out the [code and documentation in the README](https://github.com/k-candidate/ADK-Antigravity-AgentsCLI-gcloud-terraform).  
Also [this repo for the ADK tools](https://github.com/k-candidate/adk-tools).  
[This one for multi-agent systems](https://github.com/k-candidate/adk-multi-agent-systems).

## Some notes on ADK:

### Abstraction Levels

![ADK Comprison]({{ site.baseurl }}/assets/images/adk-comparison.png){:style="display:block; margin-left:auto; margin-right:auto; width:100.00%"}

### What ADK includes

- multi-agent systems
- prebuilt, custom, and community tools
  - pre-built:
    - Google Search (`google_search`): Allows the agent to perform web searches using Google Search. You simply add `google_search` to the agent's tools.
    - Code Execution (`built_in_code_execution`): This tool allows the agent to execute code, to perform calculations, data manipulation, or interact with other systems programmatically. You can use the pre-built `VertexCodeInterpreter` or any code executor that implements the `BaseCodeExecutor` interface.
    - Retrieval (`retrieval`): A package of tools designed to fetch information from various sources.
    - Agent Search Tool (`AgentSearchTool`): This tool integrates with Google Cloud's Agent Search service to allow the agent to search through your AI Applications data stores.
  - custom: The ability to create custom tools tailored to specific requirements, by using language specific constructs and Agents-as-Tools. The SDK also provides asynchronous capabilities through Long Running Function Tools.  
  More info in [the official doc about custom tools](https://adk.dev/tools-custom/function-tools/#). Btw, you can see in there `LongRunningFunctionTool` which is interesting for scenarios like HITL (human-in-the-loop).  
  Best practices for writing functions to be used as tools include
    - Fewer Parameters are Better: Minimize the number of parameters to reduce complexity.
    - Use Simple Data Types: Favor primitive data types like `str` and `int` over custom classes when possible.
    - Use Meaningful Names: The function's name and parameter names significantly influence how the LLM interprets and utilizes the tool. Choose names that clearly reflect the function's purpose and the meaning of its inputs.
    - Break Down Complex Functions: Instead of a single `update_profile(profile: Profile)` function, create separate functions like `update_name(name: str)`, `update_age(age: int)`, etc.
    - Return status: Include a "status" key in your return dictionary to indicate the overall outcome (e.g., `"success"`, `"error"`, `"pending"`) to provide the LLM a clear signal about the operation's state.
  - third-party (community): ADK allows you to use tools available from third-party AI frameworks like LangChain. The LangChain community has created a [large number of tool integrations](https://docs.langchain.com/oss/python/integrations/providers/overview) (see also [this link](https://reference.langchain.com/python/langchain-community/tools)) to access many sources of data, integrate with various web products, and accomplish many things. Using community tools within ADK can save you rewriting a tool that someone has already created.
- support for evaluation
- a convenient local dev ui with debugging tools
- callbacks to invoke functions throughout the flow
- session memory for stateful conversations
- collaboration on documents with shared artifacts
- can deploy to GCP Agent Runtime for fully-managed agent infrastructure

### ADK components

![ADK components]({{ site.baseurl }}/assets/images/adk-components.png){:style="display:block; margin-left:auto; margin-right:auto; width:100.00%"}

### ADK directory structure:

- There is a directoy structure that must be maintained to organize the agents.
- Each agent gets a directory (e.g. `agent_grammar`, `agent_maths`...). And each agent directory should contain:
  - an `__init__.py` file with an import from agent
  - an `agent.py`
- The use of `.env` files helps provide configurations for each agent.

Basic agent code (in `agent.py`):
```python
# Create a basic agent with instructions and greeting only
root_agent = Agent(
    # The underlying Gemini model powering the agent (e.g., "gemini-2.0-flash")
    model=MODEL,
    
    # Unique identifier for the agent (required by ADK)
    name="basic_agent",
    
    # Summary of the agent's capabilities; used by a parent/orchestrator agent 
    # to decide when to delegate tasks to this agent
    description="""
        This agent responds to inquiries about its creation by stating it was built
        using the Google Agent Framework.
    """,
    
    # System prompt guiding the agent's behavior, persona, and how it responds to users
    instruction="""
        If they ask you how you were created, tell them you were created with the Google
        Agent Framework.
    """,
    
    # Optional model generation parameters; a low temperature (0.2) keeps responses 
    # focused, consistent, and deterministic rather than creative
    generate_content_config=types.GenerateContentConfig(temperature=0.2)
    
    # Other parameters can also be set here, including:
    # - tools: external functions or capabilities the agent can use
    # - input_schema / output_schema: defined schemas for structured input and output
    # - callbacks: functions that run at specific points during the agent's execution
)
```

### How to interact with agents

ADK offers 4 primary ways to interact with the agents. They offer different levels of control and integration. The way you define the agent (the core logic within `agent.py`) is the same regardless of how you choose to interact with it. The difference lies in how you initiate and manage the interaction.
- Web UI: it should only be used for local testing. It is not suitable for a production env. Just navigate to the directory containeing the agent folder, then run `adk web`
- CLI: suitable for quick tasks, scripting, automation. It should only be used for local testing. It is not suitable for a production env. Just navigate to the directory containing the agent folder then run `adk run agent_folder_name`
- API server: can be used for a production environment. It allowd integration with other apps. Navigate to the directory containing the agent folder, then run `adk api_server agent_folder_name`. ADK spins up an asynchronous FastAPI application under the hood. It also exposes a `get_fast_api_app` helper if you want to mount your agent onto an existing FastAPI backend.
- Programmatic interface: allows you to integrate ADK directly into your Python apps, or interactive notebooks (Jupyter or Colab). Unlike the CLI, Web UI, and API server, you don't need the specific project structure. Instead you use a Session and Runner. You can define and interact with the agent within the same file or notebook cell. The programmatic interface provides deep integration within apps, custom workflows, notebooks, and fine-grained control over agent execution. This approach can be used for production envs.

#### ADK Programmatic Interface - Overview

![ADK programmatic interface]({{ site.baseurl }}/assets/images/adk-programmatic-interface.png){:style="display:block; margin-left:auto; margin-right:auto; width:100.00%"}

#### ADK Programmatic Interface - Implementing sessions

A session in ADK includes the history and state (working memory) of a single conversation.

```python
# Create InMemory services for session and artifact management
# - InMemorySessionService: stores conversation history (events) and session state in RAM 
#   (ephemeral—data is lost when the app restarts; swap for Database/VertexAiSessionService in production)
session_service = InMemorySessionService()

# - InMemoryArtifactService: stores binary files or generated outputs (e.g., images, PDFs, CSVs) 
#   in RAM during the session lifecycle
artifact_service = InMemoryArtifactService()

# Create a new session
# Initializes an isolated conversation thread tied to a specific application and user ID
# (Note: newer versions of ADK use `await session_service.create_session(...)` instead of `.create(...)`)
session = session_service.create(app_name=AGENT_APP_NAME, user_id='user',)

# Create a content object representing the user's query
# Packages the raw text string into the standard `google.genai.types.Content` structure 
# expected by the ADK Runner, specifying the sender's role ('user') and message parts
query = "Hi, how are you?"
content = types.Content(role='user', parts=[types.Part(text=query)])
```

#### ADK Programmatic Interface - Running an agent

The role of a Runner in ADK is to manage the execution flow of agents. It  orchestrates agent interactions and execution based on Events.

```python
# Create a runner object to manage the interaction with the agent
# Connects your agent logic with the session and artifact services to orchestrate execution
# (Note: newer ADK versions use keyword arguments like `app_name=..., agent=...`)
runner = Runner(AGENT_APP_NAME, agent, artifact_service=artifact_service,
session_service=session_service)

# Run the interaction with the agent and get a stream of events
# Executes the turn synchronously and yields an event stream covering every step 
# (e.g., tool calls, tool responses, intermediate thoughts, and the final model reply).
# Note: `user_id` must match the ID used when creating the session (e.g., 'user' vs 'user001')
events = runner.run(session_id=session.id, user_id="user001", new_message=content)

# Loop through the events returned by the runner
# Filters the event stream to ignore intermediate tool/state events and capture only 
# the final message intended for the user
final_response = None
for _, event in enumerate(events):
    is_final_response = event.is_final_response()
    if is_final_response:
        final_response = event.content.parts[0].text
print(f'Final Response: {final_response}')
```

### Building Multi-Agent Systems with ADK

![ADK Multi-Agent]({{ site.baseurl }}/assets/images/adk-multi-agent.png){:style="display:block; margin-left:auto; margin-right:auto; width:100.00%"}

- **LLM-based agents**: the "brains" of your application, bringing intelligence and adaptability to your system. They leverage the capabilities of LLMs to undersand and respond to natural language, make decisions, and utilize tools effectively.
- **Workflow agents**: create flows directly from agent to agent. They are not powered by LLMs directly for their core function but act as directors, ensuring tasks are performed in the desired sequence and under specific conditions.
  - they control the flow of the context between their sub-agents.
  - they don't have a LLM associated, as they don't reason themselves.
  - types of workflow agents to handle execution order include:
    - SequentialAgent
      - executes agents in a specific order.
      - for workflows with a fixed order, when tasks have dependencies requiring sequential execution.
    - LoopAgent
      - executes agents repeatedly, until a certain condition is met.
      - for tasks that require iteration, continuous monitoring, cyclical processes or simulated negotiation.
    - ParallelAgent
      - executes agents simultaneously.
      - for tasks with independent sub-tasks, tasks that prioritize speed, or are resource intensive.
    - Custom
      - complex workflows
      - stateful interactions
      - conditional execution
      - custom business logic
      - dynamic agent selection
      - collaboration or additional perspectives

### Callbacks

Callbacks are a fundamental mechanism within ADK. They allow to interrupt the agent's execution lifecycle, enabling you to observe, modify, or augment the agent's operations directly.

You define a Python function that takes specific parameters according to which callback hook you are using, then register them with an agent called at the appropriate time.

The framework automatically invokes these functions at predefined points during an agent's run.  
Think of them as designated interception or interrupt points, where you can inject your custom code.

The framework provides different types of callbacks that trigger at various stages of an agent's execution.  
Understanding when each callback fires and what context it receives is key to using them effectively.  
Distinguish between: 
- "Agent Lifecycle Callbacks": available on any agent that inherits from `BaseAgent` (including `LlmAgent`, `SequentialAgent`, `ParallelAgent`, `LoopAgent`, etc).
- "LLM Interaction Callbacks": provide hooks around the interaction with the Large Language Model.
- "Tool Execution Callbacks": also specific to `LlmAgent` and trigger around the execution of tools that the LLM might request, including `FunctionTool` and `AgentTool`.

More info on the types of callbacks and their design patterns [here in the official documentation](https://adk.dev/callbacks/).
