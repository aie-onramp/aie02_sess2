# AIE OnRamp Session 2 - Visual Diagrams

This document provides visual diagrams to help understand the backend development workflow, FastAPI architecture, LLM integration, and deployment concepts covered in Session 2.

---

## 1. Backend Development Architecture Overview

This diagram shows the complete technology stack and how components connect in your FastAPI + LLM application.

```mermaid
graph TB
    subgraph "Development Environment"
        DEV[Developer]
        CURSOR[Cursor IDE<br/>AI-Assisted Editor]
        TERM[Terminal<br/>uvicorn server]
    end

    subgraph "Python Backend Stack"
        FASTAPI[FastAPI<br/>Web Framework]
        PYDANTIC[Pydantic<br/>Data Validation]
        UVICORN[Uvicorn<br/>ASGI Server]
        DOTENV[python-dotenv<br/>Environment Config]
    end

    subgraph "LLM Integration"
        OPENAI_SDK[OpenAI SDK]
        OPENAI_API[OpenAI API<br/>GPT-4o-mini]
    end

    subgraph "Local Development"
        LOCALHOST[localhost:8000]
        SWAGGER[Swagger UI<br/>/docs]
        REDOC[ReDoc<br/>/redoc]
    end

    subgraph "Deployment"
        VERCEL[Vercel<br/>Serverless Functions]
        ENV_VARS[Environment Variables<br/>OPENAI_API_KEY]
        CDN[Global CDN<br/>Production API]
    end

    DEV --> CURSOR
    CURSOR --> TERM
    TERM --> UVICORN
    UVICORN --> FASTAPI
    FASTAPI --> PYDANTIC
    FASTAPI --> DOTENV
    FASTAPI --> OPENAI_SDK
    OPENAI_SDK --> OPENAI_API
    FASTAPI --> LOCALHOST
    LOCALHOST --> SWAGGER
    LOCALHOST --> REDOC

    FASTAPI -->|vercel.json| VERCEL
    ENV_VARS --> VERCEL
    VERCEL --> CDN

    style FASTAPI fill:#009688,color:#fff
    style OPENAI_API fill:#7c3aed,color:#fff
    style VERCEL fill:#000,color:#fff
    style CURSOR fill:#0ea5e9,color:#fff
    style CDN fill:#10b981,color:#fff
```

---

## 2. TreatOrHell Application Architecture

This diagram shows the specific architecture of the TreatOrHell holiday app with its three AI personas.

```mermaid
graph TB
    subgraph "Client Requests"
        USER[User]
        BROWSER[Browser / API Client]
    end

    subgraph "FastAPI Application"
        ROOT[GET /<br/>HTML Landing Page]
        DOCS[GET /docs<br/>Swagger UI]

        subgraph "Chat Endpoints"
            NICHOLAS[POST /chat/nicholas<br/>St. Nicholas]
            ANGEL[POST /chat/angel<br/>Angel]
            DEVIL[POST /chat/devil<br/>Devil]
        end
    end

    subgraph "AI Personas"
        NICK_PERSONA[St. Nicholas<br/>Warm, Wise, Ho ho ho!<br/>Fair but Firm]
        ANGEL_PERSONA[Angel<br/>Sparkly, Emotional<br/>Redemption Always]
        DEVIL_PERSONA[Devil<br/>Sarcastic, Chaotic<br/>Funny Threats]
    end

    subgraph "OpenAI API"
        GPT[GPT-4o-mini<br/>Chat Completions]
    end

    USER --> BROWSER
    BROWSER --> ROOT
    BROWSER --> DOCS
    BROWSER --> NICHOLAS
    BROWSER --> ANGEL
    BROWSER --> DEVIL

    NICHOLAS --> NICK_PERSONA
    ANGEL --> ANGEL_PERSONA
    DEVIL --> DEVIL_PERSONA

    NICK_PERSONA --> GPT
    ANGEL_PERSONA --> GPT
    DEVIL_PERSONA --> GPT

    style ROOT fill:#3b82f6,color:#fff
    style NICHOLAS fill:#22c55e,color:#fff
    style ANGEL fill:#eab308,color:#fff
    style DEVIL fill:#ef4444,color:#fff
    style GPT fill:#7c3aed,color:#fff
```

---

## 3. Complete Assignment Workflow

This flowchart shows the step-by-step process from environment setup through deployment.

```mermaid
flowchart TD
    START([Start Assignment]) --> S1

    subgraph S1_BOX["Step 1: Environment Setup"]
        S1[Set Up Environment]
        S1 --> S1A[Clone GitHub repository]
        S1A --> S1B[Add gitflow_rules.md]
        S1B --> S1C[Add cursor_rules.md]
        S1C --> S1D[Create project structure]
    end

    subgraph S2_BOX["Step 2: Create FastAPI App"]
        S2[Create Backend App]
        S2 --> S2A[Create api/index.py]
        S2A --> S2B[Import FastAPI, OpenAI]
        S2B --> S2C[Define ChatRequest model]
        S2C --> S2D[Create root endpoint /]
        S2D --> S2E[Add chat endpoints<br/>/chat/nicholas, /chat/angel, /chat/devil]
    end

    S1D --> S2

    subgraph S3_BOX["Step 3: Configuration Files"]
        S3[Set Up Config]
        S3 --> S3A[Create pyproject.toml<br/>dependencies]
        S3A --> S3B[Create requirements.txt<br/>Vercel compatibility]
        S3B --> S3C[Create vercel.json<br/>routing config]
        S3C --> S3D[Create .env<br/>OPENAI_API_KEY]
    end

    S2E --> S3

    subgraph S4_BOX["Step 4: Local Testing"]
        S4[Test Locally]
        S4 --> S4A[uv sync<br/>install dependencies]
        S4A --> S4B[uv run uvicorn api.index:app --reload]
        S4B --> S4C[Test at localhost:8000]
        S4C --> S4D[Test /docs Swagger UI]
        S4D --> S4E[Test all chat endpoints]
    end

    S3D --> S4

    subgraph S5_BOX["Step 5: Deploy to Vercel"]
        S5[Deploy Backend]
        S5 --> S5A[git add . && commit && push]
        S5A --> S5B[vercel --prod]
        S5B --> S5C[Add OPENAI_API_KEY<br/>to Vercel env vars]
        S5C --> S5D[Test deployed API]
        S5D --> S5E[App is LIVE!]
    end

    S4E --> S5
    S5E --> DONE([Assignment Complete!])

    style START fill:#3b82f6,color:#fff
    style DONE fill:#22c55e,color:#fff
    style S5E fill:#10b981,color:#fff
    style S1_BOX fill:#f3e8ff
    style S2_BOX fill:#dbeafe
    style S3_BOX fill:#fef3c7
    style S4_BOX fill:#dcfce7
    style S5_BOX fill:#fce7f3
```

---

## 4. FastAPI Request-Response Flow

This sequence diagram shows how a chat request flows through the system.

```mermaid
sequenceDiagram
    participant User as User/Browser
    participant FastAPI as FastAPI Server
    participant Pydantic as Pydantic Validation
    participant OpenAI as OpenAI API

    User->>FastAPI: POST /chat/angel<br/>{"message": "I spent 2 hours..."}

    FastAPI->>Pydantic: Validate ChatRequest
    Pydantic-->>FastAPI: Validated data

    FastAPI->>OpenAI: chat.completions.create()<br/>model: gpt-4o-mini<br/>system: Angel persona<br/>user: message

    Note over OpenAI: LLM processes request<br/>with Angel personality

    OpenAI-->>FastAPI: {"choices": [{"message": {"content": "..."}}]}

    FastAPI-->>User: {"reply": "Oh, dear radiant soul..."}
```

---

## 5. Project File Structure

This diagram shows the recommended project structure for the TreatOrHell backend.

```mermaid
graph TD
    subgraph "Repository Root"
        ROOT[hot-mess-coach/]

        subgraph "Configuration"
            PYPROJECT[pyproject.toml]
            REQUIREMENTS[requirements.txt]
            VERCEL_JSON[vercel.json]
            ENV[.env]
            GITIGNORE[.gitignore]
        end

        subgraph "Rules Files"
            CURSOR_RULES[cursor_rules.md]
            GITFLOW_RULES[gitflow_rules.md]
        end

        subgraph "API Directory"
            API_DIR[api/]
            INDEX[index.py]
            API_REQ[requirements.txt]
        end
    end

    ROOT --> PYPROJECT
    ROOT --> REQUIREMENTS
    ROOT --> VERCEL_JSON
    ROOT --> ENV
    ROOT --> GITIGNORE
    ROOT --> CURSOR_RULES
    ROOT --> GITFLOW_RULES
    ROOT --> API_DIR
    API_DIR --> INDEX
    API_DIR --> API_REQ

    style ROOT fill:#3b82f6,color:#fff
    style INDEX fill:#009688,color:#fff
    style VERCEL_JSON fill:#000,color:#fff
    style ENV fill:#ef4444,color:#fff
```

---

## 6. Vercel Deployment Flow

This diagram shows how your code gets from local development to production on Vercel.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Git as Git/GitHub
    participant Vercel as Vercel Platform
    participant Lambda as Serverless Function
    participant Client as API Client

    Dev->>Dev: Write FastAPI code
    Dev->>Dev: Test locally (uvicorn)
    Dev->>Git: git push origin main

    Note over Git,Vercel: Webhook triggers deployment

    Git->>Vercel: Push notification
    Vercel->>Vercel: Read vercel.json
    Vercel->>Vercel: Install requirements.txt
    Vercel->>Vercel: Build Python function

    alt Build Success
        Vercel->>Lambda: Deploy to serverless
        Lambda-->>Dev: Deployment URL
        Client->>Lambda: POST /chat/angel
        Lambda-->>Client: {"reply": "..."}
    else Build Failure
        Vercel-->>Dev: Error logs
    end
```

---

## 7. LLM Chat Completions API Structure

This diagram explains the structure of OpenAI API requests used in the app.

```mermaid
graph LR
    subgraph "Request Structure"
        REQ[client.chat.completions.create]
        MODEL["model: gpt-4o-mini"]
        MESSAGES[messages array]

        subgraph "Messages"
            SYSTEM["role: system<br/>Persona definition"]
            USER["role: user<br/>User's message"]
        end
    end

    subgraph "Response Structure"
        RESP[Response Object]
        CHOICES[choices array]
        MSG["choices[0].message"]
        CONTENT["content: LLM reply"]
    end

    REQ --> MODEL
    REQ --> MESSAGES
    MESSAGES --> SYSTEM
    MESSAGES --> USER

    REQ -->|API Call| RESP
    RESP --> CHOICES
    CHOICES --> MSG
    MSG --> CONTENT

    style REQ fill:#7c3aed,color:#fff
    style SYSTEM fill:#22c55e,color:#fff
    style USER fill:#3b82f6,color:#fff
    style CONTENT fill:#f59e0b,color:#fff
```

---

## 8. Technology Stack Mind Map

```mermaid
mindmap
    root((Session 2<br/>Tech Stack))
        Backend Framework
            FastAPI
                Automatic docs
                Type hints
                Async support
            Pydantic
                Data validation
                Type checking
            Uvicorn
                ASGI server
                Hot reload
        LLM Integration
            OpenAI SDK
                Chat completions
                gpt-4o-mini model
            System prompts
                Persona definition
                Tone control
            Response parsing
                choices array
                message content
        Configuration
            pyproject.toml
                Dependencies
                Project metadata
            requirements.txt
                Vercel compat
            vercel.json
                Routing
                Build config
            .env
                API keys
                Secrets
        Deployment
            Vercel
                Serverless
                Auto-deploy
                Env vars
            GitHub
                Version control
                CI trigger
```

---

## 9. Three AI Personas Comparison

```mermaid
graph TB
    subgraph "St. Nicholas"
        N_ICON[Santa]
        N_TRAITS["Traits:<br/>- Jolly & warm<br/>- Wise & fair<br/>- Ho ho ho!<br/>- Encouraging"]
        N_TONE["Tone: Supportive<br/>but firm"]
        N_EXAMPLE["'Ho ho ho! I see<br/>you've been working<br/>hard...'"]
    end

    subgraph "Angel"
        A_ICON[Angel]
        A_TRAITS["Traits:<br/>- Emotional<br/>- Sparkly & dramatic<br/>- Believes in redemption<br/>- Complimentary"]
        A_TONE["Tone: Soft, poetic,<br/>hopeful"]
        A_EXAMPLE["'Oh, precious soul!<br/>Your efforts shine<br/>like stars...'"]
    end

    subgraph "Devil"
        D_ICON[Devil]
        D_TRAITS["Traits:<br/>- Sarcastic<br/>- Chaotic & funny<br/>- Mocking playfully<br/>- Dramatic threats"]
        D_TONE["Tone: Humorous,<br/>friendly mockery"]
        D_EXAMPLE["'Ha! Pack your bags,<br/>you're almost ready<br/>for my domain...'"]
    end

    style N_ICON fill:#22c55e,color:#fff
    style A_ICON fill:#eab308,color:#fff
    style D_ICON fill:#ef4444,color:#fff
```

---

## 10. Environment Variables Security Flow

```mermaid
flowchart TD
    subgraph "Local Development"
        ENV_FILE[.env file<br/>OPENAI_API_KEY=sk-...]
        DOTENV[python-dotenv<br/>load_dotenv]
        OS_ENV[os.getenv]
    end

    subgraph "Security"
        GITIGNORE[.gitignore<br/>includes .env]
        NEVER["NEVER commit<br/>.env to Git!"]
    end

    subgraph "Production (Vercel)"
        VERCEL_DASH[Vercel Dashboard]
        VERCEL_ENV[Environment Variables<br/>Settings]
        VERCEL_KEY[OPENAI_API_KEY<br/>Stored securely]
    end

    ENV_FILE --> DOTENV
    DOTENV --> OS_ENV
    GITIGNORE -.->|Excludes| ENV_FILE
    NEVER -.->|Warning| ENV_FILE

    VERCEL_DASH --> VERCEL_ENV
    VERCEL_ENV --> VERCEL_KEY

    style ENV_FILE fill:#ef4444,color:#fff
    style GITIGNORE fill:#22c55e,color:#fff
    style VERCEL_KEY fill:#3b82f6,color:#fff
```

---

## 11. Advanced Assignment: Student Questions Context Flow

```mermaid
sequenceDiagram
    participant Student as Student
    participant Form as /questions Form
    participant Save as Save to File
    participant Angel as /chat/angel
    participant LLM as OpenAI API

    Student->>Form: GET /questions
    Form-->>Student: HTML form with 4 questions

    Student->>Form: POST /submit-questions<br/>Q1: Submitted early<br/>Q2: Asked ChatGPT<br/>Q3: Camera on<br/>Q4: 10+ hours

    Form->>Save: Save answers to<br/>student_responses.txt

    Student->>Angel: POST /chat/angel<br/>{"message": "How am I doing?"}

    Angel->>Save: Read student_responses.txt
    Save-->>Angel: Q1-Q4 answers

    Angel->>LLM: System prompt + student context<br/>+ user message

    Note over LLM: Angel responds with<br/>personalized feedback<br/>based on student's answers

    LLM-->>Angel: Personalized response
    Angel-->>Student: {"reply": "Oh radiant star!<br/>10+ hours of dedication..."}
```

---

## 12. Local Testing Workflow

```mermaid
flowchart LR
    subgraph "Terminal"
        CMD[uv run uvicorn<br/>api.index:app --reload]
        OUTPUT[Server running on<br/>http://127.0.0.1:8000]
    end

    subgraph "Browser Testing"
        ROOT_PAGE[http://localhost:8000<br/>Landing Page]
        SWAGGER[http://localhost:8000/docs<br/>Swagger UI]

        subgraph "Test Endpoints"
            TEST_N[POST /chat/nicholas]
            TEST_A[POST /chat/angel]
            TEST_D[POST /chat/devil]
        end
    end

    subgraph "curl Testing"
        CURL["curl -X POST ..."]
    end

    CMD --> OUTPUT
    OUTPUT --> ROOT_PAGE
    OUTPUT --> SWAGGER
    SWAGGER --> TEST_N
    SWAGGER --> TEST_A
    SWAGGER --> TEST_D
    OUTPUT --> CURL

    style CMD fill:#009688,color:#fff
    style SWAGGER fill:#85ea2d,color:#000
```

---

## 13. Troubleshooting Decision Tree

```mermaid
flowchart TD
    PROBLEM([Problem?]) --> TYPE{What type?}

    TYPE -->|uvicorn fails| UVICORN
    TYPE -->|API key error| APIKEY
    TYPE -->|Vercel deploy fails| VERCEL
    TYPE -->|LLM returns error| LLM

    subgraph UVICORN["Uvicorn Issues"]
        UV1[Check uv sync completed?]
        UV1 --> UV2{Dependencies installed?}
        UV2 -->|No| UV3[Run: uv sync]
        UV2 -->|Yes| UV4[Check port 8000 free?]
        UV3 --> FIXED1([Fixed!])
        UV4 -->|In use| UV5["kill -9 $(lsof -ti tcp:8000)"]
        UV5 --> FIXED1
    end

    subgraph APIKEY["API Key Issues"]
        API1[Check .env file exists?]
        API1 --> API2{OPENAI_API_KEY set?}
        API2 -->|No| API3[Add key to .env]
        API2 -->|Yes| API4[Check load_dotenv called?]
        API3 --> FIXED2([Fixed!])
        API4 --> API5[Verify key format: sk-...]
        API5 --> FIXED2
    end

    subgraph VERCEL["Vercel Issues"]
        V1[Check vercel.json exists?]
        V1 --> V2{Routes configured?}
        V2 -->|No| V3[Add routes config]
        V2 -->|Yes| V4[Check requirements.txt?]
        V3 --> FIXED3([Fixed!])
        V4 --> V5[Add env var in Vercel dashboard]
        V5 --> FIXED3
    end

    subgraph LLM["LLM Response Issues"]
        L1[Check API key valid?]
        L1 --> L2{Rate limited?}
        L2 -->|Yes| L3[Wait and retry]
        L2 -->|No| L4[Check model name correct?]
        L3 --> FIXED4([Fixed!])
        L4 --> L5[Use: gpt-4o-mini]
        L5 --> FIXED4
    end

    style FIXED1 fill:#22c55e,color:#fff
    style FIXED2 fill:#22c55e,color:#fff
    style FIXED3 fill:#22c55e,color:#fff
    style FIXED4 fill:#22c55e,color:#fff
```

---

## 14. Session 1 vs Session 2 Comparison

```mermaid
graph TB
    subgraph "Session 1: Frontend Focus"
        S1_TOOLS[v0.dev + Next.js]
        S1_LANG[JavaScript/TypeScript]
        S1_SERVER[npm run dev<br/>localhost:3000]
        S1_DEPLOY[Vercel<br/>Static/SSR]
        S1_FOCUS["Focus:<br/>UI Generation<br/>React Components<br/>Styling"]
    end

    subgraph "Session 2: Backend Focus"
        S2_TOOLS[FastAPI + OpenAI]
        S2_LANG[Python]
        S2_SERVER[uvicorn<br/>localhost:8000]
        S2_DEPLOY[Vercel<br/>Serverless Functions]
        S2_FOCUS["Focus:<br/>API Endpoints<br/>LLM Integration<br/>Business Logic"]
    end

    S1_TOOLS -.->|"Builds UI for"| S2_TOOLS
    S1_DEPLOY -.->|"Calls APIs on"| S2_DEPLOY

    style S1_TOOLS fill:#0ea5e9,color:#fff
    style S2_TOOLS fill:#009688,color:#fff
    style S1_DEPLOY fill:#000,color:#fff
    style S2_DEPLOY fill:#000,color:#fff
```

---

## 15. Full-Stack Integration (Advanced)

This diagram shows how a v0-generated frontend connects to your FastAPI backend.

```mermaid
graph TB
    subgraph "Frontend (v0 Generated)"
        UI[React/Next.js UI]
        INPUT[Chat Input Component]
        DISPLAY[Response Display]
        PERSONA_SELECT[Persona Selector<br/>Nicholas/Angel/Devil]
    end

    subgraph "Backend (Your FastAPI)"
        FASTAPI_APP[FastAPI Server]
        NICHOLAS_EP[/chat/nicholas]
        ANGEL_EP[/chat/angel]
        DEVIL_EP[/chat/devil]
    end

    subgraph "LLM"
        GPT_API[OpenAI GPT-4o-mini]
    end

    UI --> INPUT
    UI --> PERSONA_SELECT
    UI --> DISPLAY

    PERSONA_SELECT -->|Selects| NICHOLAS_EP
    PERSONA_SELECT -->|Selects| ANGEL_EP
    PERSONA_SELECT -->|Selects| DEVIL_EP

    INPUT -->|"fetch('/chat/angel', {method: 'POST'})"| FASTAPI_APP
    FASTAPI_APP --> NICHOLAS_EP
    FASTAPI_APP --> ANGEL_EP
    FASTAPI_APP --> DEVIL_EP

    NICHOLAS_EP --> GPT_API
    ANGEL_EP --> GPT_API
    DEVIL_EP --> GPT_API

    GPT_API -->|Response| FASTAPI_APP
    FASTAPI_APP -->|JSON| DISPLAY

    style UI fill:#0ea5e9,color:#fff
    style FASTAPI_APP fill:#009688,color:#fff
    style GPT_API fill:#7c3aed,color:#fff
```

---

## Quick Reference Commands

### Python Backend Commands

| Action | Command |
|--------|---------|
| Install uv | `pip install uv` |
| Create venv + install deps | `uv sync` |
| Run backend server | `uv run uvicorn api.index:app --reload --port 8000` |
| Kill port 8000 | `kill -9 $(lsof -ti tcp:8000)` |
| View API docs | Open `http://localhost:8000/docs` |

### Test Endpoints with curl

| Endpoint | Command |
|----------|---------|
| St. Nicholas | `curl -X POST "http://localhost:8000/chat/nicholas" -H "Content-Type: application/json" -d '{"message": "I spent 2 hours on my assignment"}'` |
| Angel | `curl -X POST "http://localhost:8000/chat/angel" -H "Content-Type: application/json" -d '{"message": "I spent 2 hours on my assignment"}'` |
| Devil | `curl -X POST "http://localhost:8000/chat/devil" -H "Content-Type: application/json" -d '{"message": "I spent 2 hours on my assignment"}'` |

### Deployment Commands

| Action | Command |
|--------|---------|
| Commit changes | `git add . && git commit -m "feat: add chat endpoints"` |
| Push to GitHub | `git push origin main` |
| Deploy to Vercel | `vercel --prod` |

### Configuration Files Checklist

| File | Purpose |
|------|---------|
| `pyproject.toml` | Python project metadata and dependencies |
| `requirements.txt` | Dependencies for Vercel build |
| `vercel.json` | Routing configuration for serverless |
| `.env` | Local environment variables (API keys) |
| `.gitignore` | Excludes .env and other secrets |

---

*These diagrams are rendered using [Mermaid.js](https://mermaid.js.org/). View them in any Markdown viewer that supports Mermaid (GitHub, VS Code with extensions, etc.).*