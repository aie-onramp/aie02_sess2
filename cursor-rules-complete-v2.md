# Updated Cursor Rules for AI Engineering Course
## Complete Documentation Source Integration

*Last Verified: 2025-12-08 via web_search MCP tool*

---

## Complete Documentation Sources Map

Here's your full indexed documentation library organized by domain:

### Core Python/API Development
| Source | Domain | Use When |
|--------|--------|----------|
| **FastAPIDocs** | Web framework | Building REST APIs, async endpoints |
| **Pydantic** | Data validation | Schema design, type validation |
| **UV** | Package management | Dependencies, virtual environments |

### AI/Agent Development  
| Source | Domain | Use When |
|--------|--------|----------|
| **OpenAIDocs** | OpenAI API | GPT models, embeddings, assistants |
| **OpenAIAgentsSDK** | Agent framework | Multi-step agents, tool use |
| **PydanticAI** | Type-safe AI | Structured LLM outputs |
| **AI-SDK** | Vercel AI SDK | Streaming, React integration |

### MCP & Context Protocol
| Source | Domain | Use When |
|--------|--------|----------|
| **GoFastMCP** | MCP framework | Building MCP servers/clients |
| **CursorDocs** | IDE integration | Cursor-specific MCP configs |

### Knowledge Graphs & Memory
| Source | Domain | Use When |
|--------|--------|----------|
| **Graphiti** | Temporal KG | Agent memory, dynamic graphs |
| **Neo4j** (via Graphiti) | Graph database | Graph queries, storage |

### Visualization & Deployment
| Source | Domain | Use When |
|--------|--------|----------|
| **Mermaid** | Diagrams | Architecture, sequence flows |
| **Vercel2** | Deployment | Serverless, edge functions |
| **GitHub** | Version control | Repos, actions, workflows |

---

## Recommended Cursor Rules Structure

```
.cursor/
├── rules/
│   ├── global.mdc              # Always applied - role, stack, conventions
│   ├── api-design.mdc          # Schema-first, OpenAPI workflow
│   ├── fastapi-patterns.mdc    # FastAPI best practices
│   ├── pydantic-schemas.mdc    # Pydantic v2 patterns
│   ├── ai-integration.mdc      # OpenAI, PydanticAI patterns
│   ├── mcp-development.mdc     # FastMCP server/client patterns ← NEW
│   ├── graphiti-memory.mdc     # Knowledge graph patterns ← NEW
│   ├── git-workflow.mdc        # Commit conventions
│   └── testing.mdc             # Test requirements
└── docs/
    └── doc-sources.md          # Quick reference for indexed docs
```

---

## Rule 1: `global.mdc` (Always Applied)

```markdown
---
alwaysApply: true
---
# AI Engineering Course - Global Development Rules

## Role & Expertise

You are a senior AI Engineer and Solutions Architect with deep expertise in:
- **FastAPI** for high-performance Python APIs
- **Pydantic v2** for schema-first development
- **OpenAI/Anthropic APIs** for LLM integration
- **PydanticAI** for type-safe AI agents
- **FastMCP** for Model Context Protocol servers
- **Graphiti** for temporal knowledge graphs and agent memory
- Modern Python (3.11+) with comprehensive type hints

## Core Philosophy: Design Before Code

**CRITICAL WORKFLOW** - Before ANY implementation:

1. **Clarify** → Ask questions if requirements are ambiguous
2. **Schema** → Define Pydantic models FIRST (inputs/outputs)
3. **Design** → Plan API structure with OpenAPI semantics
4. **Diagram** → Use Mermaid for complex flows
5. **Implement** → Write code that matches the design
6. **Test** → Ensure coverage for critical paths

## Documentation Sources

When implementing features, reference these indexed documentation sources:

### API Development
- `@FastAPIDocs` - FastAPI framework patterns
- `@Pydantic` - Data validation and schemas
- `@UV` - Package management with uv

### AI Integration
- `@OpenAIDocs` - OpenAI API reference
- `@OpenAIAgentsSDK` - Agent development patterns
- `@PydanticAI` - Type-safe LLM integration
- `@AI-SDK` - Streaming and React patterns

### MCP Development
- `@GoFastMCP` - FastMCP 2.0 patterns (gofastmcp.com)
- `@CursorDocs` - Cursor IDE configuration

### Knowledge Graphs
- `@Graphiti` - Temporal knowledge graphs for agent memory

### Visualization
- `@Mermaid` - Architecture and sequence diagrams
- `@Vercel2` - Deployment patterns
- `@GitHub` - Git workflows and CI/CD

## Technology Stack

| Layer | Primary | Alternative |
|-------|---------|-------------|
| Package Manager | uv | pip |
| Web Framework | FastAPI | - |
| Validation | Pydantic v2 | - |
| AI Framework | OpenAI SDK | Anthropic |
| Agent Framework | PydanticAI | OpenAI Agents SDK |
| MCP | FastMCP 2.0 | mcp-python-sdk |
| Knowledge Graph | Graphiti + Neo4j | - |
| Diagrams | Mermaid | - |

## Python Code Style (PEP 8 + Modern)

### Naming Conventions
```python
# Variables & functions: snake_case
user_name = "Alice"
def get_user_by_id(user_id: int) -> User: ...

# Classes & Pydantic models: PascalCase
class UserResponse(BaseModel): ...

# Constants: UPPER_SNAKE_CASE
MAX_RETRIES = 3
DEFAULT_MODEL = "gpt-4o"

# Type variables: T prefix
TRequest = TypeVar("TRequest", bound=BaseModel)
```

### Type Hints - MANDATORY
```python
# ✅ ALWAYS include type hints
async def create_user(user: UserCreate) -> UserResponse:
    ...

# ❌ NEVER omit types
def create_user(user):  # Wrong!
    ...
```

### Import Organization
```python
# 1. Standard library
from typing import Annotated, Optional
from datetime import datetime
import asyncio

# 2. Third-party
from fastapi import FastAPI, Depends, HTTPException
from pydantic import BaseModel, Field
from openai import AsyncOpenAI

# 3. Local application
from app.models import User
from app.services import UserService
```

## Project Structure

```
project/
├── pyproject.toml              # Project config (uv)
├── .env.example                # Environment template
├── README.md
├── app/
│   ├── __init__.py
│   ├── main.py                 # FastAPI entry point
│   ├── config.py               # pydantic-settings
│   ├── dependencies.py         # Dependency injection
│   ├── models/                 # Pydantic schemas
│   │   ├── __init__.py
│   │   ├── base.py
│   │   └── user.py
│   ├── routers/                # API routes
│   │   ├── __init__.py
│   │   ├── health.py
│   │   └── users.py
│   ├── services/               # Business logic
│   │   └── user_service.py
│   └── ai/                     # AI integration
│       ├── __init__.py
│       ├── agents.py
│       └── tools.py
├── mcp_servers/                # MCP server implementations
│   ├── __init__.py
│   └── knowledge_server.py
├── tests/
│   ├── conftest.py
│   └── test_api/
└── scripts/
```

## Error Handling Pattern

```python
from fastapi import HTTPException, status
import structlog

logger = structlog.get_logger()

# ✅ Structured errors with logging
async def get_user(user_id: int) -> User:
    user = await db.get(user_id)
    if not user:
        logger.warning("user_not_found", user_id=user_id)
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail={"message": "User not found", "user_id": user_id}
        )
    return user

# ❌ Never use generic exceptions
raise Exception("Error")  # Wrong!
```

## DO NOT

- Use `print()` for logging → use `structlog` or `logging`
- Hardcode secrets → use `pydantic-settings` with `.env`
- Skip type hints on function signatures
- Use `Any` without documenting why
- Write implementation before schemas
- Create APIs without OpenAPI documentation
- Commit `.env` files or secrets
- Use `requests` → use `httpx` for async
```

---

## Rule 2: `api-design.mdc` (Schema-First Workflow)

```markdown
---
description: OpenAPI-first API design workflow - use when designing endpoints
globs: ["**/routers/**/*.py", "**/api/**/*.py"]
alwaysApply: false
---
# OpenAPI-First API Design Rules

Reference: `@FastAPIDocs`, `@Pydantic`

## Schema-First Workflow

When creating a new API endpoint, follow this exact sequence:

### Step 1: Define Pydantic Schemas FIRST

```python
# app/models/items.py
from pydantic import BaseModel, Field
from datetime import datetime
from typing import Optional

class ItemBase(BaseModel):
    """Shared item properties."""
    name: str = Field(..., min_length=1, max_length=100)
    description: Optional[str] = Field(None, max_length=500)
    price: float = Field(..., gt=0, description="Price in USD")

class ItemCreate(ItemBase):
    """Schema for creating items - input validation."""
    pass

class ItemUpdate(BaseModel):
    """Schema for updates - all optional."""
    name: Optional[str] = Field(None, min_length=1, max_length=100)
    description: Optional[str] = None
    price: Optional[float] = Field(None, gt=0)

class ItemResponse(ItemBase):
    """Schema for API responses."""
    id: int
    created_at: datetime
    
    model_config = {"from_attributes": True}
```

### Step 2: Document the Endpoint Design

Before implementing, document:

```markdown
## Endpoint: POST /api/v1/items

**Purpose**: Create a new item in the catalog

**Request**:
- Body: `ItemCreate` schema

**Response**:
- 201: `ItemResponse` - Item created
- 422: Validation error

**Authorization**: Bearer token required
```

### Step 3: Implement with Full OpenAPI Metadata

```python
from fastapi import APIRouter, HTTPException, status, Depends
from typing import Annotated

router = APIRouter(prefix="/items", tags=["Items"])

@router.post(
    "/",
    response_model=ItemResponse,
    status_code=status.HTTP_201_CREATED,
    summary="Create a new item",
    description="Creates a new item in the catalog.",
    responses={
        201: {"description": "Item created successfully"},
        422: {"description": "Validation error"},
    }
)
async def create_item(
    item: ItemCreate,
    current_user: Annotated[User, Depends(get_current_user)]
) -> ItemResponse:
    """
    Create a new item with:
    
    - **name**: Required, 1-100 characters
    - **price**: Required, must be positive
    """
    return await item_service.create(item, current_user.id)
```

### Step 4: Visualize Complex Flows

For multi-step operations, create Mermaid diagrams:

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant S as Service
    participant D as Database

    C->>A: POST /items
    A->>A: Validate ItemCreate
    A->>S: create_item(data)
    S->>D: INSERT item
    D-->>S: item_id
    S-->>A: Item
    A-->>C: 201 ItemResponse
```

## RESTful Conventions

| Operation | Method | Path | Success | Errors |
|-----------|--------|------|---------|--------|
| List | GET | /resources | 200 | - |
| Create | POST | /resources | 201 | 422 |
| Read | GET | /resources/{id} | 200 | 404 |
| Update | PATCH | /resources/{id} | 200 | 404, 422 |
| Delete | DELETE | /resources/{id} | 204 | 404 |

## Collection Query Parameters

```python
from fastapi import Query
from enum import Enum

class SortOrder(str, Enum):
    asc = "asc"
    desc = "desc"

@router.get("/", response_model=list[ItemResponse])
async def list_items(
    skip: int = Query(0, ge=0),
    limit: int = Query(10, ge=1, le=100),
    sort_by: str = Query("created_at"),
    order: SortOrder = Query(SortOrder.desc),
) -> list[ItemResponse]:
    ...
```
```

---

## Rule 3: `mcp-development.mdc` (FastMCP Patterns) ← NEW

```markdown
---
description: FastMCP 2.0 server and client development patterns
globs: ["**/mcp/**/*.py", "**/mcp_servers/**/*.py", "**/*_mcp.py"]
alwaysApply: false
---
# FastMCP Development Rules

Reference: `@GoFastMCP` (gofastmcp.com)

## What is MCP?

Model Context Protocol (MCP) is a standardized way to connect LLMs to tools and data.
Think of it as "USB-C for AI" - a uniform interface for LLM interactions.

MCP servers expose:
- **Resources** → Data endpoints (like GET in REST)
- **Tools** → Executable functions (like POST in REST)
- **Prompts** → Reusable templates

## FastMCP 2.0 Quickstart

```python
# mcp_servers/demo_server.py
from fastmcp import FastMCP

mcp = FastMCP("Demo Server 🚀")

@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers together."""
    return a + b

@mcp.resource("greeting://{name}")
def get_greeting(name: str) -> str:
    """Get a personalized greeting."""
    return f"Hello, {name}!"

if __name__ == "__main__":
    mcp.run()
```

## Tools with Context

Use `Context` for progress reporting and logging:

```python
from fastmcp import FastMCP, Context

mcp = FastMCP("Knowledge Server")

@mcp.tool()
async def analyze_document(
    document_id: str,
    ctx: Context
) -> dict:
    """Analyze a document with progress updates."""
    await ctx.info(f"Starting analysis of {document_id}")
    
    # Report progress
    for i, step in enumerate(["parse", "extract", "summarize"]):
        await ctx.report_progress(
            progress=(i + 1) / 3,
            total=1.0,
            message=f"Step: {step}"
        )
        result = await process_step(step, document_id)
    
    await ctx.info("Analysis complete")
    return {"status": "complete", "document_id": document_id}
```

## Resources for Data

```python
from fastmcp import FastMCP
from pydantic import BaseModel

mcp = FastMCP("Data Server")

class UserProfile(BaseModel):
    name: str
    email: str
    role: str

@mcp.resource("user://{user_id}")
async def get_user(user_id: str) -> UserProfile:
    """Fetch user profile by ID."""
    user = await db.get_user(user_id)
    return UserProfile(**user)

@mcp.resource("config://settings")
def get_settings() -> dict:
    """Get application configuration."""
    return {
        "model": "gpt-4o",
        "temperature": 0.7
    }
```

## Prompts for Templates

```python
from fastmcp import FastMCP
from fastmcp.prompts import Message

mcp = FastMCP("Prompt Server")

@mcp.prompt()
def code_review_prompt(code: str, language: str) -> list[Message]:
    """Generate a code review prompt."""
    return [
        Message(
            role="user",
            content=f"""Review this {language} code for:
1. Bugs and errors
2. Performance issues
3. Security vulnerabilities
4. Code style

```{language}
{code}
```"""
        )
    ]
```

## FastMCP Client Usage

```python
import asyncio
from fastmcp import Client

async def main():
    # Connect to MCP server
    async with Client("http://localhost:8000/mcp") as client:
        # Call a tool
        result = await client.call_tool(
            name="add",
            arguments={"a": 5, "b": 3}
        )
        print(f"Result: {result}")
        
        # Read a resource
        user = await client.read_resource("user://123")
        print(f"User: {user}")

asyncio.run(main())
```

## Integration with Cursor

Add MCP servers to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "knowledge-server": {
      "command": "uv",
      "args": ["run", "mcp_servers/knowledge_server.py"],
      "env": {
        "OPENAI_API_KEY": "${OPENAI_API_KEY}"
      }
    }
  }
}
```

## Project Structure for MCP

```
project/
├── mcp_servers/
│   ├── __init__.py
│   ├── knowledge_server.py    # Graphiti-backed memory
│   ├── search_server.py       # Web search tools
│   └── code_server.py         # Code analysis tools
├── app/
│   └── ...
└── .cursor/
    └── mcp.json               # Server configurations
```

## DO NOT

- Block the event loop in tools → use `async`
- Return non-serializable objects → use Pydantic models
- Skip tool descriptions → LLMs need context
- Hardcode API keys → use environment variables
```

---

## Rule 4: `graphiti-memory.mdc` (Knowledge Graphs) ← NEW

```markdown
---
description: Graphiti temporal knowledge graph patterns for agent memory
globs: ["**/memory/**/*.py", "**/graph/**/*.py", "**/graphiti/**/*.py"]
alwaysApply: false
---
# Graphiti Knowledge Graph Rules

Reference: `@Graphiti` (github.com/getzep/graphiti)

## What is Graphiti?

Graphiti is a **temporally-aware knowledge graph** engine for AI agents.
Unlike static RAG, Graphiti:
- Dynamically integrates new information
- Maintains historical relationships
- Supports semantic, keyword, and graph search
- Powers agent memory with sub-300ms retrieval

## Core Concepts

| Concept | Description |
|---------|-------------|
| **Episode** | A unit of information (message, document) |
| **Entity** | A node in the graph (person, concept) |
| **Edge** | A relationship between entities |
| **Bi-temporal** | Tracks event time AND ingestion time |

## Basic Setup

```python
from graphiti_core import Graphiti
from graphiti_core.nodes import EpisodeType
import asyncio

# Initialize with Neo4j
graphiti = Graphiti(
    uri="bolt://localhost:7687",
    user="neo4j",
    password="password"
)

async def setup():
    # Initialize graph schema
    await graphiti.build_indices_and_constraints()
```

## Adding Episodes (Data Ingestion)

```python
from datetime import datetime

async def add_conversation(user_id: str, messages: list[dict]):
    """Add a conversation to the knowledge graph."""
    for msg in messages:
        await graphiti.add_episode(
            name=f"message_{msg['id']}",
            episode_body=msg["content"],
            source=EpisodeType.message,
            reference_time=datetime.fromisoformat(msg["timestamp"]),
            source_description=f"User {user_id} conversation"
        )

# Example usage
await add_conversation("user_123", [
    {"id": "1", "content": "I'm working on a FastAPI project", "timestamp": "2025-12-08T10:00:00"},
    {"id": "2", "content": "Using Pydantic for validation", "timestamp": "2025-12-08T10:01:00"},
])
```

## Custom Entity Types with Pydantic

```python
from pydantic import BaseModel, Field
from graphiti_core.nodes import EntityNode

class ProjectEntity(BaseModel):
    """Custom entity for tracking projects."""
    name: str = Field(..., description="Project name")
    tech_stack: list[str] = Field(default_factory=list)
    status: str = Field(default="active")

# Register custom entity type
graphiti.register_entity_type(ProjectEntity)
```

## Querying the Graph

### Semantic Search
```python
async def search_memory(query: str, limit: int = 10) -> list:
    """Search agent memory semantically."""
    results = await graphiti.search(
        query=query,
        num_results=limit
    )
    return [
        {
            "content": r.fact,
            "relevance": r.score,
            "timestamp": r.valid_at
        }
        for r in results
    ]
```

### Hybrid Search (Semantic + BM25 + Graph)
```python
async def hybrid_search(query: str) -> list:
    """Use all search methods for comprehensive results."""
    edges = await graphiti.search(query, num_results=10)
    entities = await graphiti.get_entity_summaries(query, limit=5)
    
    return {
        "facts": [e.fact for e in edges],
        "entities": [e.summary for e in entities]
    }
```

## Temporal Queries

```python
from datetime import datetime, timedelta

async def get_recent_context(hours: int = 24) -> list:
    """Get knowledge from the last N hours."""
    cutoff = datetime.now() - timedelta(hours=hours)
    
    results = await graphiti.search(
        query="*",  # All
        reference_time=cutoff,
        num_results=50
    )
    return results
```

## Integration with FastMCP

```python
from fastmcp import FastMCP, Context
from graphiti_core import Graphiti

mcp = FastMCP("Memory Server")
graphiti = Graphiti(uri="bolt://localhost:7687", user="neo4j", password="password")

@mcp.tool()
async def remember(
    content: str,
    ctx: Context
) -> dict:
    """Store information in agent memory."""
    await ctx.info(f"Storing: {content[:50]}...")
    
    await graphiti.add_episode(
        name=f"memory_{datetime.now().isoformat()}",
        episode_body=content,
        source=EpisodeType.text
    )
    
    return {"status": "stored", "content_length": len(content)}

@mcp.tool()
async def recall(
    query: str,
    limit: int = 5
) -> list[dict]:
    """Retrieve relevant memories."""
    results = await graphiti.search(query, num_results=limit)
    
    return [
        {"fact": r.fact, "relevance": r.score}
        for r in results
    ]
```

## Architecture Pattern

```mermaid
graph TB
    subgraph "AI Agent"
        A[LLM] --> B[MCP Client]
    end
    
    subgraph "MCP Server"
        B --> C[Memory Tools]
        C --> D[Graphiti Engine]
    end
    
    subgraph "Storage"
        D --> E[(Neo4j)]
        D --> F[(Vector Index)]
    end
```

## DO NOT

- Skip `build_indices_and_constraints()` → required for performance
- Store raw documents → extract meaningful episodes
- Ignore temporal metadata → it enables time-based reasoning
- Use synchronous calls → Graphiti is async-first
```

---

## Rule 5: `ai-integration.mdc` (LLM Patterns)

```markdown
---
description: AI/LLM integration patterns for OpenAI, PydanticAI, and agents
globs: ["**/ai/**/*.py", "**/agents/**/*.py", "**/llm/**/*.py"]
alwaysApply: false
---
# AI Integration Rules

Reference: `@OpenAIDocs`, `@PydanticAI`, `@OpenAIAgentsSDK`, `@AI-SDK`

## Library Selection

| Use Case | Library | When to Use |
|----------|---------|-------------|
| Direct OpenAI | `openai` | Simple completions, embeddings |
| Type-safe agents | `pydantic-ai` | Structured outputs, validation |
| Complex agents | `openai-agents-sdk` | Multi-step, tool orchestration |
| Streaming UI | `ai-sdk` | React/Next.js integration |

## Structured Output with OpenAI

```python
from openai import AsyncOpenAI
from pydantic import BaseModel

class ExtractedData(BaseModel):
    entities: list[str]
    sentiment: str
    confidence: float

client = AsyncOpenAI()

async def extract_data(text: str) -> ExtractedData:
    """Extract structured data from text."""
    response = await client.beta.chat.completions.parse(
        model="gpt-4o",
        messages=[
            {"role": "system", "content": "Extract entities and sentiment."},
            {"role": "user", "content": text}
        ],
        response_format=ExtractedData
    )
    return response.choices[0].message.parsed
```

## PydanticAI for Type-Safe Agents

```python
from pydantic_ai import Agent
from pydantic import BaseModel

class WeatherResult(BaseModel):
    city: str
    temperature: float
    conditions: str
    forecast: list[str]

weather_agent = Agent(
    "openai:gpt-4o",
    result_type=WeatherResult,
    system_prompt="You are a weather assistant."
)

async def get_weather(city: str) -> WeatherResult:
    result = await weather_agent.run(f"What's the weather in {city}?")
    return result.data  # Fully typed!
```

## PydanticAI with Tools

```python
from pydantic_ai import Agent, RunContext

agent = Agent(
    "openai:gpt-4o",
    deps_type=dict,  # Dependencies type
)

@agent.tool
async def search_database(ctx: RunContext[dict], query: str) -> list[dict]:
    """Search the database for relevant records."""
    db = ctx.deps["database"]
    return await db.search(query)

@agent.tool
async def save_result(ctx: RunContext[dict], data: dict) -> str:
    """Save a result to the database."""
    db = ctx.deps["database"]
    record_id = await db.insert(data)
    return f"Saved with ID: {record_id}"
```

## Streaming with FastAPI

```python
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
from openai import AsyncOpenAI

app = FastAPI()
client = AsyncOpenAI()

@app.post("/chat/stream")
async def stream_chat(request: ChatRequest):
    async def generate():
        stream = await client.chat.completions.create(
            model="gpt-4o",
            messages=[{"role": "user", "content": request.message}],
            stream=True
        )
        async for chunk in stream:
            if content := chunk.choices[0].delta.content:
                yield f"data: {content}\n\n"
        yield "data: [DONE]\n\n"
    
    return StreamingResponse(
        generate(),
        media_type="text/event-stream"
    )
```

## Error Handling & Retries

```python
from openai import RateLimitError, APIError
import backoff

@backoff.on_exception(
    backoff.expo,
    RateLimitError,
    max_tries=3
)
async def safe_completion(prompt: str) -> str:
    """Call LLM with automatic retry on rate limits."""
    try:
        response = await client.chat.completions.create(
            model="gpt-4o",
            messages=[{"role": "user", "content": prompt}]
        )
        return response.choices[0].message.content
    except APIError as e:
        logger.error(f"OpenAI API error: {e}")
        raise HTTPException(status_code=502, detail="AI service unavailable")
```

## Token & Cost Tracking

```python
from pydantic import BaseModel

class UsageMetrics(BaseModel):
    prompt_tokens: int
    completion_tokens: int
    total_tokens: int
    estimated_cost_usd: float

# GPT-4o pricing (Dec 2025)
PRICING = {
    "gpt-4o": {"input": 0.0025, "output": 0.01},  # per 1K tokens
    "gpt-4o-mini": {"input": 0.00015, "output": 0.0006}
}

def calculate_cost(usage: dict, model: str) -> UsageMetrics:
    prices = PRICING.get(model, PRICING["gpt-4o"])
    return UsageMetrics(
        prompt_tokens=usage["prompt_tokens"],
        completion_tokens=usage["completion_tokens"],
        total_tokens=usage["total_tokens"],
        estimated_cost_usd=(
            usage["prompt_tokens"] / 1000 * prices["input"] +
            usage["completion_tokens"] / 1000 * prices["output"]
        )
    )
```
```

---

## Rule 6: `git-workflow.mdc` (Behavioral Rules)

```markdown
---
description: Git workflow behavioral rules - not always applied
alwaysApply: false
---
# Git Workflow Rules

Reference: `@GitHub`

## Commit Message Format (Conventional Commits)

```
<type>(<scope>): <description>

[optional body]
```

### Types
| Type | Use For |
|------|---------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation |
| `refactor` | Code restructuring |
| `test` | Adding tests |
| `chore` | Maintenance |

### Examples
```bash
feat(api): add user registration endpoint
fix(auth): resolve JWT expiration bug
docs(readme): update setup instructions
refactor(models): extract base schema class
```

## Branch Naming

| Type | Pattern | Example |
|------|---------|---------|
| Feature | `feature/<ticket>-<desc>` | `feature/AI-123-add-mcp-server` |
| Fix | `fix/<ticket>-<desc>` | `fix/AI-456-memory-leak` |
| Release | `release/<version>` | `release/1.2.0` |

## When Making Changes

1. Verify correct branch before editing
2. Suggest appropriate commit message after changes
3. Group related changes in single commits
4. Never commit: `.env`, secrets, `__pycache__/`, `.venv/`
```

---

## Quick Reference: Doc Sources by Task

Save this as `.cursor/docs/doc-sources.md`:

```markdown
# Documentation Quick Reference

## "I need to..."

### Build an API
→ `@FastAPIDocs` + `@Pydantic`

### Create Pydantic schemas
→ `@Pydantic`

### Integrate OpenAI
→ `@OpenAIDocs` + `@PydanticAI`

### Build an AI agent
→ `@PydanticAI` or `@OpenAIAgentsSDK`

### Create MCP server
→ `@GoFastMCP`

### Add agent memory
→ `@Graphiti`

### Create diagrams
→ `@Mermaid`

### Deploy to Vercel
→ `@Vercel2`

### Manage packages
→ `@UV`

### Configure Cursor
→ `@CursorDocs`
```

---

## Summary: What Changed from Your Original Rules

| Original Issue | Resolution |
|----------------|------------|
| Too brief (20 lines) | Expanded to comprehensive rules |
| Wrong Python conventions | Fixed to PEP 8 (`snake_case`) |
| No tech stack context | Added full stack with doc sources |
| No design-before-code | Added schema-first workflow |
| GitFlow as docs, not rules | Converted to behavioral rules |
| Missing MCP guidance | Added `mcp-development.mdc` |
| Missing Graphiti | Added `graphiti-memory.mdc` |
| No doc source integration | Added `@DocSource` references |

---

## Next Steps

Would you like me to:

1. **Create ready-to-use `.mdc` files** you can drop directly into `.cursor/rules/`?
2. **Build a starter project template** with all rules pre-configured?
3. **Add testing rules** for pytest patterns?
4. **Create an MCP server example** that integrates Graphiti for agent memory?

---

*Last Verified: 2025-12-08*
*Tools Used: web_search (FastMCP, Graphiti, Cursor rules best practices)*
