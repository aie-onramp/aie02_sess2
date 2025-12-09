# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

Session 2 of AI Engineer Onramp (AIE02) course - FastAPI backend development with LLM integration. Main deliverable: **TreatOrHell**, a FastAPI app with AI-powered chat endpoints featuring an Angel persona that provides CV/candidate feedback.

**Core Learning:**
- FastAPI backend with Pydantic v2 models
- OpenAI Chat Completions API integration
- Vercel serverless deployment
- GitFlow feature branching workflow

## Critical Architecture Decisions

### Application Entry Point
**CRITICAL for Vercel:** Entry point MUST be `TreatOrHell/api/index.py` - this is non-negotiable for Vercel's serverless deployment.

### Current Implementation (Pydantic-Based)
The application has been **upgraded from HTML forms to Pydantic models**:
- `ChatRequest(message: str)` / `ChatResponse(response: str)` for chat endpoints
- JSON request/response pattern (not HTML forms)
- Auto-generated OpenAPI docs at `/docs`

### Three-Layer Architecture
```
TreatOrHell/
├── api/
│   └── index.py          # FastAPI app (all endpoints)
├── pyproject.toml        # uv dependencies
├── requirements.txt      # Vercel deployment deps
└── vercel.json          # Routing: /(.*) → /api/index.py
```

## Development Commands

### Local Development
```bash
# From TreatOrHell/ directory
uv sync                                  # Install dependencies
uv run uvicorn api.index:app --reload   # Run server on :8000

# Test endpoints
# - Interactive docs: http://localhost:8000/docs
# - Root endpoint: http://localhost:8000/
# - Angel chat: POST http://localhost:8000/chat/angel
```

### Vercel Deployment
```bash
cd TreatOrHell
vercel --prod

# IMPORTANT: Set OPENAI_API_KEY in Vercel dashboard
# Settings → Environment Variables → Add OPENAI_API_KEY
```

### Git Workflow
```bash
git checkout -b feature/feature-name
# Make changes
git commit -m "feat: description"
git push origin feature/feature-name
# Merge with --no-ff to preserve history
git merge --no-ff feature/feature-name
```

## Key Patterns

### FastAPI with Pydantic Models
```python
from fastapi import FastAPI
from pydantic import BaseModel
from openai import OpenAI

class ChatRequest(BaseModel):
    message: str

class ChatResponse(BaseModel):
    response: str

@app.post("/chat/angel", response_model=ChatResponse)
def chatAngel(request: ChatRequest):
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": "Angel persona..."},
            {"role": "user", "content": request.message}
        ]
    )
    return ChatResponse(response=response.choices[0].message.content)
```

### OpenAI Client Initialization
```python
from openai import OpenAI
from dotenv import load_dotenv

load_dotenv()
apiKey = os.getenv("OPENAI_API_KEY")
if not apiKey:
    raise ValueError("OPENAI_API_KEY environment variable is not set")
client = OpenAI(api_key=apiKey)
```

### Few-Shot Prompting Pattern
The Angel endpoint uses a few-shot example in the message history to demonstrate the desired tone and style before processing the user's message.

## Environment Variables

**Local:** Create `.env` with `OPENAI_API_KEY=sk-...` (auto-loaded by python-dotenv)

**Vercel:** Add `OPENAI_API_KEY` in dashboard Settings → Environment Variables

## Reference Materials

- **Sample Scripts** (`sample_backend_scripts/`): Reference implementations showing progression from basic HTML to LLM integration
  - `STEP0_app_html.py` - Basic HTML forms
  - `STEP1_app_llm.py` - JSON API with personas
  - `STEP4_app_llm_doc.py` - PDF upload + analysis

- **Architecture Diagrams:**
  - `application_architecture.md` - Component and sequence diagrams
  - `pydantic_architecture.md` - Pydantic validation flow

- **Cursor Rules:**
  - `cursor-rules-complete-v2.md` - Comprehensive development rules
  - `.cursor/rules/README.md` - Rule organization

## Common Issues & Solutions

### Port Conflicts
```bash
kill -9 $(lsof -ti tcp:8000)  # Kill process on port 8000
```

### Missing Dependencies
```bash
# Ensure in TreatOrHell/ directory
uv sync
```

### Vercel Deployment Failures
1. Verify `api/index.py` exists (not `index.py`)
2. Check `requirements.txt` is at project root
3. Confirm `OPENAI_API_KEY` is set in Vercel dashboard
4. Ensure `vercel.json` routes to `/api/index.py`

## Assignment Context

This is an educational project. Key requirements:
- Minimum: One working endpoint (`/chat/angel`)
- Pydantic models for request/response
- Deployment to Vercel
- Optional advanced: Student questions with context awareness

**Deliverable:** Loom video walkthrough + optional social media post

## Important Notes

- Uses `gpt-4o-mini` for cost-effectiveness
- Vercel serverless = stateless functions (no persistent file storage by default)
- Never commit `.env` files (already in `.gitignore`)
- Python 3.12+ required locally, Vercel uses 3.9+ by default
