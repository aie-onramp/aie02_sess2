# Session 2 Cheatsheet: Backend Development with FastAPI + LLM

## Important Clarification: This is a STANDALONE Assignment

**Session 2 is NOT building on Session 1.** You are starting fresh with a new repository and new project. Here's the key difference:

| Session 1 | Session 2 |
|-----------|-----------|
| Frontend focus (Next.js/React) | Backend focus (Python/FastAPI) |
| v0.dev generates the app | YOU write the backend code |
| Deploy React to Vercel | Deploy Python serverless to Vercel |
| Used existing frontend template | Start from scratch OR use sample scripts |

---

## What You're Building

A **Python FastAPI backend** called "Hot Mess Coach" (or TreatOrHell) with:
- An Angel chat endpoint that uses OpenAI's API
- (Advanced) A student questionnaire that personalizes responses

**Final deliverable**: A deployed Vercel URL where anyone can POST to your `/chat/angel` endpoint and get AI-generated responses.

---

## Prerequisites Checklist

Before starting, verify you have:

```bash
# Python 3.12+ (REQUIRED)
python --version  # Must be 3.12+

# uv package manager
uv --version  # If missing: curl -LsSf https://astral.sh/uv/install.sh | sh

# Node.js (for Vercel CLI)
node --version

# Vercel CLI
npm install -g vercel

# OpenAI API key
echo $OPENAI_API_KEY  # Should show sk-...
```

---

## Two Paths: Quick Start vs From Scratch

### Path A: Use the Provided TreatOrHell Template (Recommended for beginners)

The course provides a working example in `TreatOrHell/` folder:

```bash
# Navigate to the TreatOrHell folder
cd Session_02.../TreatOrHell

# Install dependencies
uv sync

# Create .env file with your API key
echo "OPENAI_API_KEY=sk-your-key-here" > .env

# Run locally
uv run uvicorn api.index:app --reload --port 8000

# Test at http://localhost:8000
```

**This already has all 3 personas (Nicholas, Angel, Devil) working!**

### Path B: Build Your Own from Scratch

Create a new repo and build it yourself, using `sample_backend_scripts/` as reference:

```bash
# Create new GitHub repo (empty, no README)
# Clone it locally
git clone git@github.com:yourusername/hot-mess-coach.git
cd hot-mess-coach

# Create project structure
mkdir api
touch api/index.py
touch pyproject.toml
touch requirements.txt
touch vercel.json
touch .env
touch .gitignore
```

---

## File-by-File Setup Guide

### 1. `api/index.py` - Your FastAPI Application

```python
from fastapi import FastAPI, Form
from fastapi.responses import HTMLResponse
from openai import OpenAI
from dotenv import load_dotenv
import os

load_dotenv()

api_key = os.getenv("OPENAI_API_KEY")
if not api_key:
    raise ValueError("OPENAI_API_KEY environment variable is not set")
client = OpenAI(api_key=api_key)

app = FastAPI()

@app.get("/", response_class=HTMLResponse)
def index():
    return """
    <h2>Hot Mess Coach - Angel Chat</h2>
    <form action="/chat/angel" method="post">
        <textarea name="user_message" rows="3" cols="50">I spent 2 hours on my assignment...</textarea><br><br>
        <button type="submit">Ask the Angel</button>
    </form>
    """

@app.post("/chat/angel", response_class=HTMLResponse)
def chat_angel(user_message: str = Form(...)):
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": """You are an overly emotional, sparkly Angel.
                Everything is dramatic, positive, full of tears and glitter.
                You compliment the user even when they clearly messed up.
                You believe in redemption no matter what.
                Your tone: soft, poetic, hopeful, enthusiastic."""},
            {"role": "user", "content": user_message},
        ]
    )
    reply = response.choices[0].message.content
    return f"""
    <h2>The Angel Says</h2>
    <div style="white-space: pre-wrap; padding: 12px; border: 1px solid #ccc;">
        {reply}
    </div>
    <br><a href="/">Back</a>
    """
```

### 2. `pyproject.toml` - Project Configuration

```toml
[project]
name = "hot-mess-coach"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "fastapi>=0.115.0",
    "uvicorn>=0.30.0",
    "openai>=1.0.0",
    "python-dotenv>=1.0.0",
    "python-multipart>=0.0.9",
    "pydantic>=2.0.0",
]
```

### 3. `requirements.txt` - For Vercel

```
fastapi>=0.115.0
uvicorn>=0.30.0
openai>=1.0.0
python-dotenv>=1.0.0
python-multipart>=0.0.9
pydantic>=2.0.0
```

### 4. `vercel.json` - Deployment Configuration

```json
{
  "version": 2,
  "routes": [
    { "src": "/(.*)", "dest": "/api/index.py" }
  ]
}
```

### 5. `.env` - Local Environment (NEVER COMMIT!)

```
OPENAI_API_KEY=sk-your-actual-key-here
```

### 6. `.gitignore` - Protect Your Secrets

```
.env
.venv/
__pycache__/
*.pyc
.vercel/
```

---

## Command Reference

### Local Development

```bash
# Install dependencies
uv sync

# Run backend server
uv run uvicorn api.index:app --reload --port 8000

# Test endpoints
curl -X POST "http://localhost:8000/chat/angel" \
     -H "Content-Type: application/x-www-form-urlencoded" \
     -d "user_message=I spent 2 hours on my assignment"

# Kill port if stuck
kill -9 $(lsof -ti tcp:8000)
```

### Deployment

```bash
# Commit and push
git add .
git commit -m "feat: add Angel chat endpoint"
git push origin main

# Deploy to Vercel
vercel --prod

# CRITICAL: Add API key in Vercel Dashboard!
# Project Settings → Environment Variables → Add OPENAI_API_KEY
```

---

## Testing Your Deployment

### 1. Local Testing (Before Deploy)

- Visit: http://localhost:8000 (HTML form)
- Visit: http://localhost:8000/docs (Swagger UI - easier!)
- Use the Swagger "Try it out" button to test endpoints

### 2. Production Testing (After Deploy)

```bash
# Replace with your Vercel URL
curl -X POST "https://your-app.vercel.app/chat/angel" \
     -H "Content-Type: application/x-www-form-urlencoded" \
     -d "user_message=Hello Angel!"
```

---

## Common Issues & Solutions

| Problem | Cause | Solution |
|---------|-------|----------|
| `ModuleNotFoundError` | Dependencies not installed | Run `uv sync` |
| `OPENAI_API_KEY not set` | Missing .env file | Create `.env` with your key |
| Port 8000 in use | Previous server running | `kill -9 $(lsof -ti tcp:8000)` |
| Vercel returns 500 error | Missing env var in Vercel | Add `OPENAI_API_KEY` in Vercel dashboard |
| `vercel.json` not found | Wrong directory | Must be in repo root, not api/ |
| Python version error | Wrong Python version | Use Python 3.12+ |

---

## Assignment Checklist

### Part 1: Required (Minimum to Pass)

- [ ] Create new GitHub repository
- [ ] Set up project structure (`api/index.py`, config files)
- [ ] Implement Angel chat endpoint (`POST /chat/angel`)
- [ ] Test locally with `uvicorn` at localhost:8000
- [ ] Test at `/docs` Swagger UI
- [ ] Deploy to Vercel with `vercel --prod`
- [ ] Add `OPENAI_API_KEY` to Vercel environment variables
- [ ] Verify deployed URL works

### Part 2: Advanced (Optional Extra Credit)

- [ ] Add `/questions` GET endpoint (shows 4-question form)
- [ ] Add `/submit-questions` POST endpoint (saves answers)
- [ ] Save student responses to `student_responses.txt`
- [ ] Modify `/chat/angel` to read saved responses
- [ ] Include student context in LLM system prompt
- [ ] Redeploy and test personalized responses

---

## Understanding the Sample Scripts

The `sample_backend_scripts/` folder has progression examples:

| File | What It Shows |
|------|---------------|
| `STEP0_app_html.py` | Basic HTML form, no LLM |
| `STEP1_app_llm.py` | LLM endpoints (JSON API only, no HTML) |
| `STEP2_app_llm_html.py` | LLM + HTML UI (3 personas) |
| `STEP4_app_llm_doc.py` | PDF upload + LLM analysis |

**For your assignment**: `STEP2_app_llm_html.py` is the closest reference. You only need the Angel, but you can add all three personas if you want.

---

## Quick Decision Guide

```
Q: Should I start from scratch or use TreatOrHell?
A: Use TreatOrHell if you want to focus on understanding.
   Build from scratch if you want maximum learning.

Q: Do I need all three personas (Nicholas, Angel, Devil)?
A: No! The assignment only requires Angel. Others are optional.

Q: Does this connect to my Session 1 frontend?
A: No! This is a completely separate backend project.

Q: Can I use the sample scripts directly?
A: Yes, but rename/reorganize for Vercel structure (api/index.py).

Q: What if I don't have Python 3.12?
A: Install it! uv can help: `uv python install 3.12`
```

---

## Pro Tips for Peer Supporters

1. **Check their Python version first** - 90% of issues are wrong Python version
2. **Check their .env file exists** - Second most common issue
3. **Have them use `/docs` Swagger UI** - Much easier than curl for testing
4. **Verify vercel.json location** - Must be in repo root, not inside api/
5. **Remind them about Vercel env vars** - Easy to forget after deployment
6. **Don't let them skip local testing** - Always test before deploying

---

## Links & Resources

- [FastAPI Docs](https://fastapi.tiangolo.com)
- [OpenAI API Reference](https://platform.openai.com/docs/api-reference/chat)
- [Vercel Python Runtime](https://vercel.com/docs/functions/serverless-functions/runtimes/python)
- [uv Package Manager](https://docs.astral.sh/uv/)
- Sample deployed app: https://aim-hot-mess-coach.vercel.app/

---

## TL;DR - The 5-Minute Version

```bash
# 1. Clone TreatOrHell or create new repo
cd Session_02.../TreatOrHell  # OR create your own

# 2. Set up environment
uv sync
echo "OPENAI_API_KEY=sk-..." > .env

# 3. Test locally
uv run uvicorn api.index:app --reload --port 8000
# Visit http://localhost:8000/docs

# 4. Deploy
git add . && git commit -m "feat: angel chat" && git push
vercel --prod

# 5. Add OPENAI_API_KEY in Vercel Dashboard!

# 6. Test your deployed URL
```

**You're done!**
