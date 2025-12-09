# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is Session 2 of the AI Engineer Onramp (AIE02) course, focused on building and deploying FastAPI backend applications with LLM integration. The main deliverable is **TreatOrHell**, a holiday-themed FastAPI app featuring AI-powered chat with three distinct personas: St. Nicholas, an Angel, and a Devil.

**Learning Objectives:**
- FastAPI backend development
- OpenAI Chat Completions API integration
- Serverless deployment to Vercel
- GitFlow workflow and feature branching
- AI-assisted development with Cursor

## Project Structure

```
aie02_sess2/
├── TreatOrHell/              # Main deliverable project
│   ├── api/
│   │   └── index.py          # FastAPI app with three chat endpoints
│   ├── pyproject.toml        # uv project configuration
│   ├── requirements.txt      # Vercel deployment dependencies
│   ├── vercel.json          # Vercel deployment config
│   └── README.md
├── sample_backend_scripts/   # Example implementations (reference only)
│   ├── STEP0_app_html.py    # Basic HTML form example
│   ├── STEP1_app_llm.py     # JSON API with three personas
│   ├── STEP2_app_llm_html.py # HTML form with LLM chat
│   └── STEP4_app_llm_doc.py  # Advanced: PDF upload + analysis
├── Assignment.md             # Detailed assignment instructions
├── cursor_rules.md          # Code style rules
├── gitflow_rules.md         # Git workflow reference
└── README.md
```

## Development Commands

### Local Development (Recommended: uv)

```bash
# Setup project (first time only)
uv init --python 3.12
uv sync

# Run the TreatOrHell backend
cd TreatOrHell
uv run uvicorn api.index:app --reload --host 0.0.0.0 --port 8000

# Run sample scripts (for reference)
cd sample_backend_scripts
uv run uvicorn STEP1_app_llm:app --reload --host 0.0.0.0 --port 8000
uv run uvicorn STEP2_app_llm_html:app --reload --host 0.0.0.0 --port 8000
```

### Local Development (Alternative: venv + pip)

```bash
# Create and activate virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run backend
cd TreatOrHell
uvicorn api.index:app --reload --host 0.0.0.0 --port 8000
```

### Testing Endpoints

Access points once the server is running:
- **Home page:** http://localhost:8000
- **Swagger UI (interactive API docs):** http://localhost:8000/docs
- **ReDoc (alternative API docs):** http://localhost:8000/redoc

### Deployment to Vercel

```bash
# First time setup
npm install -g vercel

# Deploy to production
cd TreatOrHell
vercel --prod

# Set environment variables in Vercel dashboard:
# Settings → Environment Variables → Add OPENAI_API_KEY
```

### Git Workflow

```bash
# Feature development
git checkout -b feature/feature-name
git add .
git commit -m "feat: add feature description"
git push origin feature/feature-name

# Merge back to main
git checkout main
git merge --no-ff feature/feature-name
git push origin main

# Clean up
git branch -d feature/feature-name
git push origin --delete feature/feature-name
```

## Technology Stack

### Backend
- **Framework:** FastAPI (latest)
- **Python:** 3.12+
- **Package Manager:** uv (primary), pip (fallback)
- **LLM API:** OpenAI Chat Completions (gpt-4o-mini model)
- **Environment Management:** python-dotenv

### Deployment
- **Platform:** Vercel (serverless)
- **Entry Point:** `api/index.py`
- **Configuration:** `vercel.json`

### Dependencies

Core packages (defined in `pyproject.toml` and `requirements.txt`):
- `fastapi>=0.115.0` - Web framework
- `uvicorn>=0.30.0` - ASGI server
- `openai>=1.0.0` - OpenAI API client
- `python-dotenv>=1.0.0` - Environment variable management
- `python-multipart>=0.0.9` - Form data parsing
- `pydantic>=2.0.0` - Data validation

## Architecture Patterns

### FastAPI Application Structure

The main application (`TreatOrHell/api/index.py`) follows this pattern:

1. **Imports and initialization:**
   ```python
   from fastapi import FastAPI, Form
   from fastapi.responses import HTMLResponse
   from openai import OpenAI
   from dotenv import load_dotenv

   load_dotenv()
   client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
   app = FastAPI()
   ```

2. **HTML form interface:**
   - `GET /` - Returns HTML page with three forms (Nicholas, Angel, Devil)
   - Uses inline HTML with forms pointing to chat endpoints

3. **Three LLM chat endpoints:**
   - `POST /chat/nicholas` - St. Nicholas persona
   - `POST /chat/angel` - Angel persona
   - `POST /chat/devil` - Devil persona

4. **Each endpoint:**
   - Accepts form data (`user_message: str = Form(...)`)
   - Calls OpenAI API with character-specific system prompt
   - Returns HTML response with LLM reply

### Character Personas (System Prompts)

**St. Nicholas (Mikuláš):**
- Jolly, warm, wise
- Uses "Ho ho ho!" occasionally
- Fair but firm, encourages good behavior
- Warm, supportive, ends on encouragement

**Angel (Anděl):**
- Overly emotional, sparkly, dramatic
- Everything is positive, full of tears and glitter
- Compliments even when user messed up
- Believes in redemption no matter what
- Soft, poetic, hopeful, enthusiastic tone

**Devil (Čert):**
- Czech-style devil - sarcastic, chaotic, dramatic
- Slightly annoyed but FUNNY
- Mocks user in light, comedic way
- Playful threats ("pack your bags")
- Always humorous, friendly tone
- Never implies real harm

### Vercel Deployment Pattern

The `vercel.json` configuration routes all requests to the FastAPI app:

```json
{
  "version": 2,
  "builds": [
    {
      "src": "api/index.py",
      "use": "@vercel/python"
    }
  ],
  "routes": [
    { "src": "/(.*)", "dest": "/api/index.py" }
  ]
}
```

**Critical:** The entry point MUST be in `api/index.py` for Vercel serverless deployment.

## Environment Variables

### Local Development

Create `.env` file in project root (never commit this!):

```bash
OPENAI_API_KEY=sk-your-api-key-here
```

The application uses `python-dotenv` to automatically load from `.env`.

### Vercel Production

Set environment variables in Vercel dashboard:
1. Go to project Settings
2. Navigate to Environment Variables
3. Add `OPENAI_API_KEY` with your OpenAI API key
4. Redeploy if already deployed

## Sample Scripts (Reference Only)

The `sample_backend_scripts/` folder contains learning examples:

- **STEP0_app_html.py** - Simple HTML form without LLM (Treat→Hell meter)
- **STEP1_app_llm.py** - JSON API with three personas (no HTML interface)
- **STEP2_app_llm_html.py** - HTML interface with three personas (similar to final app)
- **STEP4_app_llm_doc.py** - Advanced: PDF upload + LLM analysis

These are NOT part of the deliverable but useful for understanding patterns.

## Coding Standards (from cursor_rules.md)

### Naming Conventions
- **Variables:** camelCase (e.g., `userMessage`)
- **Components & Classes:** PascalCase (e.g., `FastAPI`, `ChatRequest`)
- **Constants:** UPPER_SNAKE_CASE (e.g., `OPENAI_API_KEY`)

### Code Organization
- One clear entry point (`api/index.py`)
- Descriptive folder names (`/api`)
- Keep files focused and reasonably sized (<300 lines warning)
- Consistent imports order:
  1. Standard library
  2. Third-party libraries
  3. Local imports

## Common Development Patterns

### OpenAI Chat Completion Call

Standard pattern used in all three endpoints:

```python
response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[
        {"role": "system", "content": "Character persona description..."},
        {"role": "user", "content": user_message},
    ]
)
reply = response.choices[0].message.content
```

### HTML Response with Form

```python
@app.get("/", response_class=HTMLResponse)
def index():
    return """
    <h2>Title</h2>
    <form action="/endpoint" method="post">
        <textarea name="user_message"></textarea>
        <button type="submit">Submit</button>
    </form>
    """
```

### Form Data Handling

```python
@app.post("/endpoint", response_class=HTMLResponse)
def endpoint(user_message: str = Form(...)):
    # Process form data
    return f"<div>{result}</div><br><a href='/'>Back</a>"
```

## Advanced Assignment Features (Optional)

The advanced module adds student question collection and context-aware responses:

1. **Four-question form** about student behavior:
   - Q1: Assignment submission timing
   - Q2: Help-seeking behavior
   - Q3: Class engagement style
   - Q4: Time spent on assignments

2. **Response persistence:**
   - Save answers to `student_responses.txt`
   - Create in a location that works locally and on Vercel

3. **Context injection:**
   - Read saved responses in `/chat/angel` endpoint
   - Include in system prompt for personalized responses
   - Angel references student's behavior in replies

**Implementation pattern:**
```python
# Read saved context if available
context = ""
if os.path.exists("student_responses.txt"):
    with open("student_responses.txt", "r") as f:
        context = f.read()

# Include in system prompt
system_prompt = f"""You are the Angel...
The student has shared: {context}
Use this to personalize responses."""
```

## Troubleshooting

### "ModuleNotFoundError: No module named 'openai'"

```bash
# Ensure virtual environment is active
source .venv/bin/activate  # or activate on Windows

# Reinstall dependencies
uv sync  # or pip install -r requirements.txt
```

### "ValueError: OPENAI_API_KEY environment variable is not set"

```bash
# Check .env file exists in project root
ls -la .env

# Or export directly
export OPENAI_API_KEY="sk-your-key"

# Verify it's loaded
python -c "import os; from dotenv import load_dotenv; load_dotenv(); print(os.getenv('OPENAI_API_KEY'))"
```

### Port Already in Use

```bash
# Kill process on port 8000
kill -9 $(lsof -ti tcp:8000)

# Or use a different port
uvicorn api.index:app --reload --port 8001
```

### Vercel Deployment Fails

Common issues:
1. **Missing environment variables:** Add `OPENAI_API_KEY` in Vercel dashboard
2. **Wrong entry point:** Ensure `api/index.py` exists
3. **Dependencies mismatch:** Verify `requirements.txt` is at project root
4. **Python version:** Vercel uses Python 3.9 by default, ensure compatibility

### OpenAI API Errors

```python
# Add error handling to API calls
try:
    response = client.chat.completions.create(...)
except Exception as e:
    return {"error": f"OpenAI API error: {str(e)}"}
```

## Important Notes

1. **Educational Context:** This is a learning project, not production code
2. **API Key Security:** Never commit `.env` files to git (already in `.gitignore`)
3. **Model Selection:** Uses `gpt-4o-mini` for cost-effectiveness during learning
4. **Sample Scripts:** Reference only, main work happens in `TreatOrHell/`
5. **Vercel Serverless:** Functions are stateless, no persistent file storage by default
6. **GitFlow:** Feature branch workflow expected per `gitflow_rules.md`
7. **Assignment Deliverables:** Loom video walkthrough + optional social media post

## Assignment Resources

- **Detailed instructions:** See `Assignment.md`
- **Course README:** See `README.md`
- **Git workflow:** See `gitflow_rules.md`
- **Code style:** See `cursor_rules.md`
- **Deployed example:** https://backend-treat-or-hell.vercel.app/
