# CLAUDE.md - AI Assistant Guide for awesome-llm-apps

> **Last Updated**: 2025-11-23
> **Repository**: awesome-llm-apps
> **Purpose**: Comprehensive guide for AI assistants to understand and contribute to this codebase

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflows](#development-workflows)
4. [Code Conventions](#code-conventions)
5. [Project Categories](#project-categories)
6. [Technology Stacks](#technology-stacks)
7. [Adding New Projects](#adding-new-projects)
8. [Testing and Quality](#testing-and-quality)
9. [Documentation Standards](#documentation-standards)
10. [Common Patterns](#common-patterns)

---

## Repository Overview

**Awesome LLM Apps** is a curated collection of LLM applications built with RAG, AI Agents, Multi-agent Teams, MCP, Voice Agents, and more. The repository showcases practical implementations using various LLM providers:

- OpenAI (GPT-4, GPT-4o)
- Anthropic (Claude)
- Google (Gemini)
- xAI (Grok)
- Open-source models (Llama, Qwen, Deepseek)

**License**: Apache License 2.0
**Primary Language**: Python
**Main Framework**: Streamlit (95%+ of projects)
**Project Count**: 80+ active examples

---

## Codebase Structure

### Directory Organization

```
awesome-llm-apps/
├── starter_ai_agents/                   # 19 beginner-friendly agents
│   ├── ai_travel_agent/
│   ├── ai_music_generator_agent/
│   └── ...
│
├── advanced_ai_agents/                  # 33+ complex agents
│   ├── single_agent_apps/               # 15+ single-agent implementations
│   ├── multi_agent_apps/                # 15+ multi-agent systems
│   │   ├── agent_teams/                 # 13 collaborative agent teams
│   │   └── standalone/
│   └── autonomous_game_playing_agent_apps/  # 3 game-playing agents
│
├── rag_tutorials/                       # 21 RAG implementations
│   ├── agentic_rag_with_reasoning/
│   ├── corrective_rag/
│   └── ...
│
├── mcp_ai_agents/                       # 6 Model Context Protocol agents
│   ├── browser_mcp_agent/
│   ├── github_mcp_agent/
│   └── ...
│
├── voice_ai_agents/                     # 4 voice-enabled agents
│   ├── ai_audio_tour_agent/
│   └── ...
│
├── advanced_llm_apps/                   # Advanced tutorials
│   ├── chat_with_X_tutorials/           # 7 chat applications
│   ├── llm_apps_with_memory_tutorials/  # 6 memory-enabled apps
│   ├── llm_finetuning_tutorials/        # Fine-tuning guides
│   └── cursor_ai_experiments/
│
├── ai_agent_framework_crash_course/     # Framework tutorials
│   ├── google_adk_crash_course/         # 10 progressive lessons
│   └── openai_sdk_crash_course/         # 11 progressive lessons
│
├── docs/                                # Documentation assets
│   ├── banner/
│   └── sponsors/
│
├── .github/workflows/                   # CI/CD automation
│   └── claude.yml                       # Claude PR Assistant
│
├── README.md                            # Main documentation
├── LICENSE                              # Apache 2.0
└── .gitignore                           # Git ignore rules
```

### Project Complexity Levels

| Level | Lines of Code | File Count | Characteristics |
|-------|---------------|------------|-----------------|
| **Starter** | 100-200 | 2-4 | Single file, basic UI, simple agent |
| **Advanced Single** | 200-500 | 3-6 | Multiple tools, complex logic |
| **Multi-Agent** | 500-2000 | 5-15 | Agent collaboration, shared tools |
| **Enterprise** | 2000-10000+ | 15-30+ | Full-stack, backend API, database |

---

## Development Workflows

### Standard Project Setup

1. **Clone Repository**
   ```bash
   git clone https://github.com/Shubhamsaboo/awesome-llm-apps.git
   cd awesome-llm-apps/<category>/<project_name>
   ```

2. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure API Keys**
   - Create `.env` file from `.env.example` (if provided)
   - Or enter keys via Streamlit sidebar at runtime

4. **Run Application**
   ```bash
   streamlit run <main_file>.py
   ```

### Git Workflow

- **Main Branch**: Primary development branch
- **Feature Branches**: Use descriptive names (e.g., `claude/feature-name`)
- **PR Process**: Automated via Claude PR Assistant (`.github/workflows/claude.yml`)
- **Tagging**: Mention `@claude` in PR comments to trigger AI assistance

### CI/CD Pipeline

**GitHub Actions** (`.github/workflows/claude.yml`):
- Triggers on: Issue comments, PR reviews, new issues
- Activates when: `@claude` mentioned in comments
- Permissions: Read contents, PRs, issues; write ID tokens
- Timeout: 60 minutes
- Uses: `anthropics/claude-code-action@beta`

---

## Code Conventions

### File Naming

- **Projects**: `lowercase_with_underscores/`
- **Main Files**: Match project name (`travel_agent.py`)
- **Variants**: Add descriptive suffix (`local_travel_agent.py`, `cloud_version.py`)
- **Configs**: `config.yaml`, `.env.example`, `requirements.txt`

### Python Code Style

**Imports**
```python
# Standard library
from textwrap import dedent
from datetime import datetime

# Third-party frameworks
import streamlit as st
from agno.agent import Agent
from agno.models.openai import OpenAIChat

# Tools
from agno.tools.serpapi import SerpApiTools
```

**Agent Definition Pattern**
```python
agent = Agent(
    name="Agent Name",
    role="Brief role description",
    model=OpenAIChat(id="gpt-4o", api_key=api_key),
    description=dedent("""\
        Multi-line description
        using dedent for clean formatting
    """),
    instructions=[
        "Step 1: Clear instruction",
        "Step 2: Next step",
        "Step 3: Final step with quality reminder"
    ],
    tools=[Tool1(), Tool2()],
    add_datetime_to_instructions=True,
)
```

**Streamlit UI Pattern**
```python
# Title and description
st.title("Application Title")
st.caption("Brief description of what the app does")

# Session state initialization
if 'key' not in st.session_state:
    st.session_state.key = default_value

# API key input
api_key = st.text_input("Enter API Key", type="password")

# Main functionality
if api_key:
    # Agent definition
    agent = Agent(...)

    # User inputs
    user_input = st.text_input("Input label")

    # Action button with spinner
    if st.button("Execute"):
        with st.spinner("Processing..."):
            result = agent.run(user_input)
            st.write(result.content)
```

### Environment Variables

**Standard Pattern** (`.env.example`):
```bash
# LLM Provider Keys
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
GOOGLE_API_KEY=...

# Tool/Service Keys
SERPAPI_API_KEY=...
FIRECRAWL_API_KEY=...
COMPOSIO_API_KEY=...

# Optional Configuration
MODEL_NAME=gpt-4o
TEMPERATURE=0.7
```

### Requirements.txt Format

**Minimal Starter**:
```txt
streamlit
agno
openai
```

**Standard Agent**:
```txt
streamlit==1.41.1
agno
openai==1.58.1
python-dotenv
pydantic>=2.7.0
```

**Advanced Multi-Agent**:
```txt
# UI Framework
streamlit==1.41.1

# Agent Framework
agno
openai==1.58.1

# Tools
duckduckgo-search==6.4.1
firecrawl-py
google-search-results==2.4.2

# Backend (if applicable)
fastapi[standard]>=0.115.11
sqlalchemy>=2.0.41

# Utilities
pydantic>=2.7.0
python-dotenv
```

---

## Project Categories

### 1. Starter AI Agents (19 projects)

**Characteristics**:
- Single Python file (100-200 lines)
- Streamlit UI
- One or two agents
- Basic tool integration
- Beginner-friendly

**Examples**:
- `ai_travel_agent/` - Research + Planning agents
- `ai_music_generator_agent/` - Music generation
- `ai_meme_generator_agent_browseruse/` - Browser automation

**Template Structure**:
```
project_name/
├── README.md
├── requirements.txt
├── main_file.py
└── .env.example (optional)
```

### 2. Advanced Single Agents (15+ projects)

**Characteristics**:
- 200-500 lines of code
- Complex reasoning workflows
- Multiple specialized tools
- Advanced prompting techniques

**Examples**:
- `ai_deep_research_agent/` - Multi-step research
- `ai_consultant_agent/` - Business consulting
- `ai_system_architect_r1/` - System design

### 3. Multi-Agent Teams (13+ projects)

**Characteristics**:
- Agent collaboration/coordination
- Shared tools and databases
- Sequential or parallel execution
- Team orchestration logic

**Examples**:
- `ai_finance_agent_team/` - Financial analysis team
- `ai_legal_agent_team/` - Legal research team
- `ai_teaching_agent_team/` - Educational team

**Common Patterns**:
- **Sequential**: Research → Analysis → Report
- **Parallel**: Multiple specialists → Synthesizer
- **Hierarchical**: Coordinator → Specialist agents

### 4. RAG Tutorials (21 projects)

**Characteristics**:
- Vector database integration
- Embedding generation
- Retrieval strategies
- Context-aware responses

**Technologies**:
- Vector DBs: Qdrant, LanceDB, FAISS
- Embeddings: OpenAI, Cohere, local models
- Frameworks: Agno, LangChain, custom

### 5. MCP AI Agents (6 projects)

**Characteristics**:
- Model Context Protocol integration
- YAML configuration files
- `mcp_agent.config.yaml` and `mcp_agent.secrets.yaml`
- Enhanced context management

**Configuration Pattern**:
```yaml
# mcp_agent.config.yaml
agent:
  name: "Agent Name"
  model: "gpt-4o"
  mcp_servers:
    - name: "server_name"
      command: "npx"
      args: ["-y", "@package/name"]
```

### 6. Voice AI Agents (4 projects)

**Characteristics**:
- Audio input/output
- Speech recognition/synthesis
- Real-time processing
- OpenAI Realtime API

### 7. Framework Crash Courses

**Google ADK** (10 lessons):
- Starter agents
- Model-agnostic design
- Structured outputs (Pydantic)
- Tools: built-in, function, third-party, MCP
- Memory and callbacks
- Multi-agent patterns

**OpenAI SDK** (11 lessons):
- Function calling
- Structured outputs
- Agent handoffs
- Swarm orchestration

---

## Technology Stacks

### AI Agent Frameworks (By Usage)

| Framework | Usage | Best For |
|-----------|-------|----------|
| **Agno (PhiData)** | 80+ projects | Most versatile; single & multi-agent |
| **OpenAI Agents SDK** | 44+ projects | Conversational agents |
| **Google ADK** | 19+ projects | Model-agnostic implementations |
| **Agency Swarm** | 3-5 projects | Multi-agent orchestration |
| **CrewAI** | Few projects | Hierarchical teams |

### LLM Providers

| Provider | Common Models | Package |
|----------|---------------|---------|
| **OpenAI** | GPT-4, GPT-4o, GPT-4o-mini | `openai` |
| **Anthropic** | Claude 3.5 Sonnet, Opus | `anthropic` |
| **Google** | Gemini 1.5/2.0, Gemma | `google-generativeai` |
| **Local** | Llama 3.1/3.2, Deepseek, Qwen | `ollama` |
| **Other** | Command R+, Mixtral | `cohere`, `together` |

### UI Frameworks

- **Streamlit** (95%+): Primary UI framework
- **FastAPI**: Backend APIs for complex projects
- **Gradio**: Alternative UI (rare)
- **React/Next.js**: Frontend for enterprise projects

### Common Tools & Services

**Search & Web**:
- `serpapi` / `google-search-results` - Web search
- `duckduckgo-search` - Alternative search
- `exa-py` - Advanced search API
- `firecrawl-py` - Web scraping

**Vector Databases**:
- `qdrant-client` - Qdrant vector DB
- `lancedb` - Lance vector DB
- `faiss-cpu` - Facebook AI Similarity Search

**Utilities**:
- `pydantic>=2.7.0` - Data validation
- `python-dotenv` - Environment management
- `streamlit` - UI framework
- `sqlalchemy>=2.0` - Database ORM

---

## Adding New Projects

### Step 1: Choose Category

Determine the appropriate category:
- Beginner-friendly? → `starter_ai_agents/`
- Complex single agent? → `advanced_ai_agents/single_agent_apps/`
- Multi-agent system? → `advanced_ai_agents/multi_agent_apps/`
- RAG implementation? → `rag_tutorials/`
- MCP integration? → `mcp_ai_agents/`
- Voice-enabled? → `voice_ai_agents/`

### Step 2: Create Project Structure

**For Starter Agents**:
```
starter_ai_agents/your_agent_name/
├── README.md
├── requirements.txt
├── your_agent.py
└── .env.example (if needed)
```

**For Advanced Agents**:
```
advanced_ai_agents/single_agent_apps/your_agent/
├── README.md
├── requirements.txt
├── main.py
├── tools/
│   └── custom_tools.py
└── .env.example
```

**For Multi-Agent Teams**:
```
advanced_ai_agents/multi_agent_apps/agent_teams/your_team/
├── README.md
├── requirements.txt
├── team.py
├── agents/
│   ├── agent1.py
│   ├── agent2.py
│   └── coordinator.py
└── tools/
    └── shared_tools.py
```

### Step 3: Write Core Files

**README.md Template**:
```markdown
## Project Name
Brief description of what the agent does.

### Features
- Feature 1
- Feature 2
- Feature 3

### How to Get Started?

1. Clone the repository
   ```bash
   git clone https://github.com/Shubhamsaboo/awesome-llm-apps.git
   cd awesome-llm-apps/<category>/<project_name>
   ```

2. Install dependencies
   ```bash
   pip install -r requirements.txt
   ```

3. Get your API keys
   - [OpenAI](https://platform.openai.com/)
   - [Other services...]

4. Run the application
   ```bash
   streamlit run main_file.py
   ```

### How it Works?
Explain the agent architecture, workflow, and key components.
```

**requirements.txt**:
- Pin versions for stability: `streamlit==1.41.1`
- Use flexible versioning for compatibility: `pydantic>=2.7.0`
- Group by category (UI, Agent Framework, Tools, Utilities)
- Include comments for clarity

**Main Code File**:
- Follow patterns from similar projects
- Use `dedent()` for multi-line strings
- Include clear comments
- Add type hints where beneficial
- Use session state for Streamlit apps

### Step 4: Update Main README.md

Add your project to the appropriate section in `/README.md`:

```markdown
### Category Name
*   [Project Name](path/to/project/)
```

### Step 5: Test Thoroughly

- Verify all dependencies install correctly
- Test with fresh API keys
- Ensure error messages are helpful
- Check that README instructions are accurate

---

## Testing and Quality

### Current State

Most projects have **minimal automated testing**. Focus is on:
- Functional correctness
- User experience
- Documentation quality

### Quality Standards for New Projects

**Code Quality**:
- Clear variable/function names
- Reasonable code organization
- Helpful error messages
- No hardcoded secrets

**User Experience**:
- Clear UI with Streamlit
- Informative loading states (`st.spinner`)
- Helpful input validation
- Good error handling

**Documentation**:
- Complete README with setup instructions
- Example `.env.example` if using environment variables
- Clear feature descriptions
- Usage examples

### Advanced Projects (Optional)

For complex projects, consider:
- `pytest` for unit tests
- `ruff` for linting
- Type hints with `mypy`
- Integration tests

Example from `ai_self-evolving_agent`:
```txt
# Testing
pytest>=7.4.0
pytest-cov>=4.1.0
pytest-mock>=3.11.1
pytest-asyncio>=0.21.1
ruff>=0.1.0
```

---

## Documentation Standards

### README Requirements

Every project must have a `README.md` with:

1. **Title and Description**
   - Clear project name
   - One-sentence description
   - What problem it solves

2. **Features**
   - Bullet list of capabilities
   - Key highlights

3. **Setup Instructions**
   - Clone command
   - Dependency installation
   - API key acquisition (with links)
   - Run command

4. **How it Works**
   - Architecture explanation
   - Agent roles (if multi-agent)
   - Workflow diagram (optional but helpful)

5. **Optional Sections**
   - Screenshots/demos
   - Advanced usage
   - Troubleshooting
   - Local vs cloud variants

### Code Comments

**When to Comment**:
- Complex algorithms or logic
- Non-obvious design decisions
- API-specific quirks
- Important warnings

**When NOT to Comment**:
- Self-explanatory code
- Standard patterns
- Obvious functionality

### Inline Documentation

Use docstrings for functions:
```python
def generate_ics_content(plan_text: str, start_date: datetime = None) -> bytes:
    """
    Generate an ICS calendar file from a travel itinerary text.

    Args:
        plan_text: The travel itinerary text
        start_date: Optional start date for the itinerary (defaults to today)

    Returns:
        bytes: The ICS file content as bytes
    """
```

---

## Common Patterns

### Pattern 1: Streamlit Session State

```python
# Initialize
if 'messages' not in st.session_state:
    st.session_state.messages = []

# Use
st.session_state.messages.append({"role": "user", "content": input_text})

# Display
for msg in st.session_state.messages:
    st.write(f"{msg['role']}: {msg['content']}")
```

### Pattern 2: API Key Management

**Runtime Input** (Recommended for demos):
```python
api_key = st.text_input("Enter OpenAI API Key", type="password")

if api_key:
    agent = Agent(
        model=OpenAIChat(id="gpt-4o", api_key=api_key),
        # ...
    )
```

**Environment Variables** (Production):
```python
from dotenv import load_dotenv
import os

load_dotenv()
api_key = os.getenv("OPENAI_API_KEY")
```

### Pattern 3: Agent Tool Definition

**Agno/PhiData**:
```python
from agno.tools.serpapi import SerpApiTools
from agno.tools.duckduckgo import DuckDuckGoTools

agent = Agent(
    tools=[
        SerpApiTools(api_key=serp_key),
        DuckDuckGoTools()
    ]
)
```

**Custom Function Tools**:
```python
from agno.tool import FunctionTool

def custom_tool(query: str) -> str:
    """Tool description for the LLM"""
    # Implementation
    return result

agent = Agent(
    tools=[FunctionTool(function=custom_tool)]
)
```

### Pattern 4: Multi-Agent Coordination

**Sequential**:
```python
# Agent 1 researches
research_result = researcher.run(query)

# Agent 2 uses research results
report = analyst.run(f"Analyze: {research_result.content}")
```

**Parallel** (with agent teams):
```python
from agno.agent import Agent

team = Agent(
    team=[researcher, analyst, writer],
    # Team coordination logic
)

result = team.run(query)
```

### Pattern 5: Error Handling

```python
try:
    if not api_key:
        st.error("Please enter your API key")
        st.stop()

    result = agent.run(user_input)
    st.success("Completed!")
    st.write(result.content)

except Exception as e:
    st.error(f"An error occurred: {str(e)}")
    st.info("Please check your API key and try again")
```

### Pattern 6: Structured Output

```python
from pydantic import BaseModel, Field

class TravelItinerary(BaseModel):
    destination: str = Field(..., description="Travel destination")
    days: int = Field(..., description="Number of days")
    activities: list[str] = Field(..., description="Daily activities")

agent = Agent(
    response_model=TravelItinerary,
    # ...
)

result = agent.run(query)
# result is now a TravelItinerary object
```

---

## Framework-Specific Guides

### Agno (PhiData)

**Basic Agent**:
```python
from agno.agent import Agent
from agno.models.openai import OpenAIChat

agent = Agent(
    name="Agent Name",
    model=OpenAIChat(id="gpt-4o"),
    description="Agent purpose",
    instructions=["Instruction 1", "Instruction 2"],
    tools=[...],
    storage=SqliteAgentStorage(),  # For memory
)
```

**Agent Teams**:
```python
team_agent = Agent(
    team=[agent1, agent2, agent3],
    name="Team Coordinator",
    # ...
)
```

**Playground** (Development UI):
```python
from agno.playground import Playground, serve_playground_app

app = Playground(agents=[agent]).get_app()
serve_playground_app("module:app", reload=True)
```

### OpenAI Agents SDK

**Basic Agent**:
```python
from agents import Agent, Runner

agent = Agent(
    instructions="You are a helpful assistant",
    tools=[tool1, tool2]
)

runner = Runner(agent=agent)
result = runner.run(user_input)
```

**Function Tools**:
```python
from agents.tool import function_tool

@function_tool
async def my_tool(param: str) -> str:
    """Tool description for LLM"""
    return result
```

**Agent Handoffs**:
```python
agent1 = Agent(
    instructions="Researcher",
    handoffs=[agent2]
)

agent2 = Agent(
    instructions="Writer"
)
```

### Google ADK

**YAML Configuration**:
```yaml
# agent.yaml
name: research_agent
model: gemini-2.0-flash-exp
instruction: |
  You are a research agent...
tools:
  - google_search
  - web_scraper
sub_agents:
  - config_path: analysis_agent.yaml
```

**Python Usage**:
```python
from google_adk import Agent

agent = Agent.from_yaml("agent.yaml")
result = agent.run(query)
```

---

## Best Practices for AI Assistants

### When Contributing Code

1. **Read Before Writing**
   - Always examine similar existing projects first
   - Follow established patterns
   - Match the complexity level of the category

2. **Preserve Structure**
   - Keep projects self-contained
   - Don't add root-level dependencies
   - Each project should be independently runnable

3. **Documentation First**
   - Write README before or alongside code
   - Include clear setup instructions
   - Provide example API key sources

4. **Test Locally**
   - Verify installation steps work
   - Test with fresh environment
   - Ensure error messages are helpful

### When Modifying Existing Projects

1. **Understand First**
   - Read the entire file before modifying
   - Identify the pattern being used
   - Check dependencies in requirements.txt

2. **Maintain Compatibility**
   - Don't break existing functionality
   - Keep API key input methods consistent
   - Preserve original UI/UX patterns

3. **Update Documentation**
   - Modify README if behavior changes
   - Update requirements.txt if adding dependencies
   - Add comments for complex changes

### When Answering Questions

1. **Point to Examples**
   - Reference specific projects that demonstrate the concept
   - Include file paths: `starter_ai_agents/ai_travel_agent/travel_agent.py:75`
   - Link to similar implementations

2. **Explain Patterns**
   - Show why something is done a certain way
   - Reference this CLAUDE.md for conventions
   - Mention alternatives when appropriate

3. **Provide Context**
   - Explain which category fits their needs
   - Suggest appropriate frameworks
   - Recommend complexity level

---

## Quick Reference

### Directory Quick Links

- **Starter Examples**: `starter_ai_agents/`
- **Advanced Single**: `advanced_ai_agents/single_agent_apps/`
- **Multi-Agent**: `advanced_ai_agents/multi_agent_apps/agent_teams/`
- **RAG Examples**: `rag_tutorials/`
- **MCP Examples**: `mcp_ai_agents/`
- **Voice Examples**: `voice_ai_agents/`
- **Learning Paths**: `ai_agent_framework_crash_course/`

### Common Commands

```bash
# Clone
git clone https://github.com/Shubhamsaboo/awesome-llm-apps.git

# Navigate
cd awesome-llm-apps/<category>/<project>

# Install
pip install -r requirements.txt

# Run Streamlit
streamlit run <file>.py

# Run Agno Playground
agno serve <module>:app
```

### Key Files

- **Main README**: `/README.md`
- **License**: `/LICENSE` (Apache 2.0)
- **CI/CD**: `/.github/workflows/claude.yml`
- **This Guide**: `/CLAUDE.md`

---

## Appendix: Example Project Templates

### Minimal Starter Agent Template

```python
import streamlit as st
from agno.agent import Agent
from agno.models.openai import OpenAIChat
from agno.tools.duckduckgo import DuckDuckGoTools

st.title("Your Agent Name")
st.caption("Brief description")

# API Key Input
api_key = st.text_input("Enter OpenAI API Key", type="password")

if api_key:
    # Agent Definition
    agent = Agent(
        name="Agent Name",
        model=OpenAIChat(id="gpt-4o", api_key=api_key),
        tools=[DuckDuckGoTools()],
        instructions=["Clear instruction 1", "Clear instruction 2"],
    )

    # User Input
    user_query = st.text_input("Your question:")

    # Execute
    if st.button("Run"):
        with st.spinner("Processing..."):
            result = agent.run(user_query)
            st.write(result.content)
```

### requirements.txt Template

```txt
streamlit
agno
openai
duckduckgo-search
```

### README.md Template

```markdown
## Project Name

Brief description of what this agent does and why it's useful.

### Features

- Key feature 1
- Key feature 2
- Key feature 3

### How to Get Started?

1. Clone the GitHub repository

```bash
git clone https://github.com/Shubhamsaboo/awesome-llm-apps.git
cd awesome-llm-apps/<category>/<project_name>
```

2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

3. Get your API keys

- Sign up for an [OpenAI account](https://platform.openai.com/) and obtain your API key

4. Run the Streamlit App

```bash
streamlit run main_file.py
```

### How it Works?

Explanation of the agent architecture and workflow.
```

---

## Changelog

### 2025-11-23
- Initial creation of CLAUDE.md
- Comprehensive repository analysis
- Documented all major patterns and conventions
- Added framework-specific guides
- Created project templates

---

**For Questions or Updates**: This guide should be updated as new patterns emerge or significant changes are made to the repository structure.
