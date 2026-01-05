# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a 5-day educational course on building AI agents using **Google's Agent Development Kit (ADK)**. The course consists of Jupyter notebooks that teach progressive concepts from basic agent creation to advanced multi-agent systems, deployment, and observability.

**Language:** Chinese/English bilingual content (老夏AI自习室 - AI技术学习)

**Target Audience:** Software engineers learning AI agent development

## Development Environment

### Project Setup

This project uses **UV** as the package manager:

```bash
# Create virtual environment
uv venv --python 3.12

# Initialize project
uv init

# Install dependencies
uv add google-adk[a2a] jupyterlab
```

### Environment Configuration

Create a `.env` file in the project root:

```
GOOGLE_GENAI_USE_VERTEXAI=0
GOOGLE_API_KEY=your_api_key_here
```

The course primarily uses Google's Gemini models (`gemini-2.5-flash-lite`).

## Running the Code

### Jupyter Notebooks

The course content is delivered through Jupyter notebooks. Start JupyterLab:

```bash
jupyter lab
```

### Running Individual Notebooks

Each notebook can be executed sequentially cell-by-cell. The notebooks follow a progressive structure:

- **Day 1a:** First AI Agent (from prompt to action)
- **Day 1b:** Multi-agent systems & workflow patterns
- **Day 2a:** Agent tools (custom functions, agents as tools)
- **Day 2b:** Agent tools best practices
- **Day 3a:** Memory management - Sessions
- **Day 3b:** Memory management - Long-term memory
- **Day 4a:** Agent observability (logs, traces, metrics)
- **Day 4b:** Agent evaluation
- **Day 5a:** Agent-to-Agent (A2A) communication
- **Day 5b:** Agent deployment

## Architecture Overview

### ADK Core Components

The codebase demonstrates these key ADK patterns:

1. **Agents** (`google.adk.agents`):
   - `Agent` / `LlmAgent` - Basic LLM-powered agents
   - `SequentialAgent` - Pipeline workflow (steps run in order)
   - `ParallelAgent` - Concurrent workflow (steps run simultaneously)
   - `LoopAgent` - Iterative refinement (runs until condition met)

2. **Tools** (`google.adk.tools`):
   - Built-in: `google_search`, `BuiltInCodeExecutor`
   - Function tools: Python functions wrapped as tools
   - Agent tools: Other agents used as tools via `AgentTool(agent=...)`

3. **Session Management** (`google.adk.sessions`):
   - `InMemorySessionService` - Temporary in-memory storage
   - `DatabaseSessionService` - Persistent database storage (SQLite, etc.)
   - Session state: Key-value storage accessible across agents/tools

4. **Runners** (`google.adk.runners`):
   - `InMemoryRunner` - Programmatic execution
   - `Runner` - Production runner with session management

5. **Observability**:
   - `adk web` - Web UI for debugging with `--log_level DEBUG`
   - `LoggingPlugin` - Production logging via plugins
   - Custom plugins with callbacks

6. **A2A Protocol** (`google.adk.a2a`):
   - `to_a2a()` - Expose agent as HTTP service
   - `RemoteA2aAgent` - Consume remote A2A agents

### Key Design Patterns

**Multi-Agent Orchestration:**

```
Root Agent (Coordinator)
    ├── Sub-Agent 1 (Specialist)
    ├── Sub-Agent 2 (Specialist)
    └── Sub-Agent 3 (Specialist)
```

**State Passing Between Agents:**

Agents use `output_key` parameter to store results in session state:
```python
agent1 = Agent(..., output_key="research_findings")
agent2 = Agent(..., instruction="Use: {research_findings}")
```

**Session State Management:**

Tools can access/modify session state via `ToolContext`:
```python
def my_tool(tool_context: ToolContext, value: str):
    tool_context.state["user:key"] = value
```

## Common Operations

### Debugging Agents

```bash
# Start web UI with DEBUG logging
adk web --log_level DEBUG

# Or programmatically
response = await runner.run_debug("Your query here")
```

### Creating New Agents

```python
from google.adk.agents import LlmAgent
from google.adk.models.google_llm import Gemini

agent = LlmAgent(
    name="my_agent",
    model=Gemini(model="gemini-2.5-flash-lite"),
    instruction="You are a helpful assistant.",
    tools=[my_custom_tool]
)
```

### Persistent Sessions

```python
from google.adk.sessions import DatabaseSessionService

session_service = DatabaseSessionService(
    db_url="sqlite+aiosqlite:///my_agent_data.db"
)
runner = Runner(agent=agent, session_service=session_service, app_name="my_app")
```

## File Structure Notes

- **Root directory:** Contains `.env`, `pyproject.toml`, and all notebook files
- **`01 翻译笔记_英文/` and `02 翻译笔记_中文/`**: Translated course materials
- **`03 ppt_noteboolLM/`**: Presentation materials
- **`.ipynb_checkpoints/`**: Jupyter checkpoint files (can be ignored)
- **`my_agent_data.db`**: SQLite database for persistent sessions (auto-created)

## Important Implementation Details

### Retry Configuration

Most agents use this retry pattern for reliability:

```python
from google.genai import types

retry_config = types.HttpRetryOptions(
    attempts=5,
    exp_base=7,
    initial_delay=1,
    http_status_codes=[429, 500, 503, 504]
)
```

### Async/Await Pattern

Most runner operations are asynchronous:
```python
response = await runner.run_debug("query")
async for event in runner.run_async(...):
    # handle events
```

### A2A Deployment

When using A2A protocol:
- Expose agents with `to_a2a(agent, port=8001)`
- Consume with `RemoteA2aAgent(agent_card="http://...")`
- Agent cards auto-generated at `/.well-known/agent-card.json`
