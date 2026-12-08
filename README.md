# MyGenius AI — AgenticDesk & CareerPilot

<img width="1902" height="866" alt="image" src="https://github.com/user-attachments/assets/38247d12-82ef-4caf-905b-97187d9f6110" />

### **Live App** : https://45aa39a8.agenticdesk.pages.dev/


I built MyGenius AI to move beyond separate AI demos and bring useful AI workflows into one workspace. The repository contains the original specialised-agent experiments as well as **AgenticDesk**, a self-hosted AI workspace, and **CareerPilot**, a LangGraph-based career workflow that runs inside AgenticDesk.

The current focus of this branch is the AgenticDesk workspace and its CareerPilot workflow: a single interface for conversational assistance, document-grounded answers, web research, MCP tool integrations with human approval, and structured career assistance.

---

## Why I built it

Most AI applications solve one narrow problem: chat with a model, ask questions about a PDF, search the web, or generate a piece of content. I wanted to bring these capabilities together behind one interface while keeping the backend components separate and understandable.

The main engineering goals were:

- Build a self-hosted workspace rather than a notebook-only prototype.
- Keep the frontend, API, model-serving layer, embedding service, and storage independent.
- Support multilingual conversations and document retrieval.
- Make external tool execution explicit and approval-gated.
- Add a structured career workflow that can run multiple specialised stages in parallel.
- Keep generated job leads and career documents reviewable instead of pretending that external actions have been completed.

---

## What is in this repository?

| Area | What it does |
|---|---|
| Original MyGenius AI modules | Earlier specialised agents for general chat, finance, RAG, SQL, and document summarisation, coordinated through a FastAPI router. |
| AgenticDesk | The current React + FastAPI AI workspace. |
| CareerPilot | A LangGraph workflow inside AgenticDesk for job discovery, profile analysis, matching, resume guidance, outreach drafts, and interview preparation. |
| Cloudflare Worker | API gateway that validates browser origins and routes, injects the backend gateway token, and proxies requests to the private API. |
| Deployment and docs | Local development notes, EC2 deployment templates, implementation notes, and architecture documentation. |

The active workspace code is under [`agenticdesk/`](agenticdesk/). Start with [`agenticdesk/README.md`](agenticdesk/README.md), then read the [complete technical deep dive](agenticdesk/docs/TECHNICAL_DEEP_DIVE.md) and [interview question bank](agenticdesk/docs/INTERVIEW_QUESTION_BANK.md) for source-level implementation details.

---

## AgenticDesk at a glance

AgenticDesk is a self-hosted, multilingual AI workspace. The frontend talks to a FastAPI backend; the backend calls a separately hosted reasoning endpoint and a separately hosted embedding endpoint. SQLite stores conversations, messages, document chunks, MCP registrations, approval records, candidate profile settings, and workflow runs.

### Main features

- **Assistant:** multilingual chat, persistent conversations, optional web research, and optional knowledge-base context.
- **Knowledge base:** upload PDF, DOCX, TXT, and Markdown files; extract text; split it into overlapping chunks; embed chunks; retrieve relevant content for questions.
- **Conversation history:** store messages and conversation metadata in SQLite.
- **Web research:** optional Tavily search for current web context.
- **MCP integrations:** register HTTPS MCP endpoints, discover tools, and prepare tool calls.
- **Approval queue:** inspect tool arguments and approve or reject a proposed external action before execution.
- **Workflows:** submit a bounded task and retain its execution result.
- **Career Intelligence / CareerPilot:** save a candidate profile and run a multi-stage career workflow with progress events and generated drafts.

### High-level architecture

```text
                         Browser
                            |
                            v
                 React 18 + TypeScript
                       Vite UI
                            |
                            v
                Cloudflare Pages frontend
                            |
                            v
                 Cloudflare Worker gateway
              origin + route checks / token injection
                            |
                            v
                    Cloudflare Tunnel
                            |
                            v
                    FastAPI backend
                  /       |        \
                 /        |         \
                v         v          v
          SQLite DB   Reasoning API  Granite API
                         |              |
                         v              v
                   llama.cpp       IBM Granite
                 Dhir 2B GGUF      Embeddings
                         |
                         v
                    AI responses

        Optional external integrations: Tavily web search
        and user-configured MCP HTTP JSON-RPC servers.
```

The Worker is the public API gateway. The model and embedding services are intended to remain private and are called by the backend over their configured internal endpoints.

---

## Technology stack

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | React 18, TypeScript, Vite | Workspace interface and client-side state |
| UI icons | lucide-react | Interface icons |
| API | FastAPI, Pydantic Settings, HTTPX | Request validation, API routes, and service-to-service HTTP |
| Workflow orchestration | LangGraph | CareerPilot graph, parallel branches, state merging, and stage events |
| Reasoning inference | llama.cpp server with an OpenAI-compatible chat-completions API | Local/self-hosted text generation |
| Deployed reasoning model | Dhir 2B, GGUF Q4_K_M | Reasoning and generation in the current EC2 deployment |
| Embeddings | IBM Granite Embedding 97M Multilingual R2 | Multilingual document embeddings |
| Vector representation | 384-dimensional embeddings | Document and query representation |
| Retrieval | SQLite-stored chunks + Python cosine similarity | Small-corpus knowledge retrieval |
| Persistence | SQLite | Conversations, messages, documents, approvals, settings, and workflow runs |
| Web research | Tavily API (optional) | Search results for chat and CareerPilot |
| MCP | HTTP JSON-RPC adapter | Tool discovery and approval-gated tool execution |
| Edge gateway | Cloudflare Worker | Origin/path allowlisting, gateway-token injection, and proxying |
| Backend runtime | Uvicorn | ASGI application server |

**Model configuration note:** the backend currently retains legacy `QWEN_*` setting names and a `qwen_chat` wrapper for its OpenAI-compatible chat endpoint. In the EC2 deployment described for this project, that endpoint is served by the Dhir 2B GGUF model through llama.cpp. The setting and function names are compatibility-era names; they should not be read as proof that the deployed weights are Qwen.

**Embedding note:** the AgenticDesk backend calls the configured Granite service through its OpenAI-style embeddings endpoint and validates that returned vectors have 384 dimensions.

---

## Request lifecycle

### Normal assistant request

1. The user sends a message from the React workspace.
2. The request goes to the Cloudflare Worker API hostname.
3. The Worker checks the request origin, HTTP method, and allowed API path.
4. The Worker injects the server-side `x-agenticdesk-token` and forwards the request to the configured HTTPS backend origin.
5. FastAPI validates the request and loads conversation context from SQLite.
6. If enabled, the backend retrieves relevant knowledge-base chunks and/or calls Tavily.
7. The backend calls the configured OpenAI-compatible reasoning endpoint.
8. The answer and sources are returned; conversation messages are persisted.

### Knowledge-base ingestion and retrieval

```text
PDF / DOCX / TXT / Markdown
             |
             v
        Text extraction
             |
             v
       Chunking (900 chars,
       120 chars overlap)
             |
             v
      Granite embedding API
             |
             v
 SQLite document + JSON chunk records
             |
             |  User asks a question
             v
       Embed the query
             |
             v
    Cosine similarity in Python
             |
             v
   Top relevant chunks (score >= 0.18)
             |
             v
       Context + user query
             |
             v
        Reasoning model
```

The current AgenticDesk retrieval path is a lightweight SQLite-backed implementation with Python cosine scoring. It is **not FAISS**. The earlier MyGenius AI RAG module at the repository root is a separate implementation and uses LangChain with FAISS.

Document uploads support PDF, DOCX, TXT, and Markdown. The configured default upload limit is 15 MB. In the inspected source for this branch, document records do not have a 24-hour expiry scheduler.

### Chat response delivery

The `/api/v1/chat/stream` endpoint uses Server-Sent Events (SSE), but the current implementation first obtains the completed model answer and then sends it in 80-character chunks. This is chunked delivery, not live token streaming from llama.cpp.

---

## CareerPilot: LangGraph workflow

CareerPilot is the career-assistance workflow available through AgenticDesk Workflows. It uses a LangGraph `StateGraph` with a shared state, parallel branches, dependency edges, and a final aggregation stage.

### Workflow stages

1. **Orchestrator** — interprets the user's goal into a structured plan and merges saved candidate preferences.
2. **Job discovery** — optionally searches the web for job leads. Search results are treated as unverified leads.
3. **Resume intelligence** — loads the saved candidate profile and checks whether more profile information is needed.
4. **Company research** — currently reports a skipped stage because a dedicated company-research provider is not connected.
5. **Skill-gap analysis** — compares requested skills with skills in the candidate profile.
6. **Job matching** — ranks discovered leads using matched skill mentions in the job title/snippet; this is a lightweight lexical comparison, not an embedding-based ranking model.
7. **Resume optimization** — generates role-focused resume guidance for the user to review.
8. **Outreach drafting** — generates recruiter-message and cover-letter drafts; it does not send them.
9. **Interview preparation** — generates role-relevant practice topics and questions; these are not confirmed company interview questions.
10. **Finalize** — combines the plan, leads, skill gaps, generated artifacts, warnings, and agent events.

### Graph shape

```text
                         START
                           |
                           v
                     Orchestrator
                    /      |      \
                   v       v       v
            Job Discovery  Resume  Company Research
                           |
                           v
                    Skill Gap Analysis
                   (after Resume)
                     \      |      /
                      \     v     /
                       Job Matching
                       /    |     \
                      v     v      v
                 Resume   Outreach  Interview
               Optimization Drafting Preparation
                      \     |      /
                       \    v     /
                         Finalize
                            |
                           END
```

The graph has separate nodes and parallel fan-out/fan-in stages. It reuses the existing reasoning endpoint; it does not spin up a separate model server for every agent.

### CareerPilot boundaries

- Web search is opt-in and depends on the configured Tavily provider.
- Search results are leads, not verified vacancies.
- Company-specific research is currently skipped until a provider is connected.
- Job matching currently counts skill mentions in the title/snippet; it is not semantic job reranking.
- Resume and recruiter outreach outputs are drafts for review.
- No job application is submitted and no recruiter message is sent.
- The workflow does not claim that inferred interview questions are confirmed company questions.

---

## MCP integrations and approval-first execution

The MCP area lets a user register an HTTPS endpoint and discover its available tools. A requested tool call is validated against the discovered input schema and stored as a pending approval.

The execution path is:

```text
Register MCP endpoint
        |
        v
Validate HTTPS host / resolve address
        |
        v
       tools/list
        |
        v
Prepare tool arguments
        |
        v
Create pending approval
        |
        +----------------------+
        |                      |
        v                      v
      Reject                Approve
        |                      |
        v                      v
 Mark rejected          Re-discover tool
                               |
                               v
                           tools/call
                               |
                               v
                         Save result/status
```

The current adapter is a narrow HTTP JSON-RPC implementation. It supports the request flow used by the workspace but is not a claim of complete compatibility with every MCP transport or session-negotiation pattern. Network egress controls and DNS pinning should be added before relying on arbitrary third-party MCP endpoints in a production environment.

---

## Persistence model

AgenticDesk uses SQLite. The main tables created by the backend include:

| Table | Purpose |
|---|---|
| `conversations` | Conversation title, timestamps, and summary |
| `messages` | User and assistant messages linked to a conversation |
| `documents` | Uploaded knowledge content and serialized chunks/embeddings |
| `mcp_servers` | Registered MCP server endpoints |
| `approvals` | Proposed tool calls, arguments, review state, and result |
| `app_settings` | Persisted workspace settings, including the career profile |
| `workflow_runs` | Workflow task, status, result, and timestamps |

SQLite keeps the initial deployment simple. The current cosine-retrieval implementation is intended for a small document corpus rather than a large-scale vector-search workload.

---

## API surface

The current FastAPI workspace exposes these main routes:

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/v1/health` | Health check |
| GET | `/api/v1/capabilities` | Report configured backend capabilities |
| GET / POST | `/api/v1/conversations` | List or create conversations |
| GET / DELETE | `/api/v1/conversations/{id}` | Read or delete a conversation |
| POST | `/api/v1/chat` | Send a chat message |
| POST | `/api/v1/chat/stream` | Return an SSE response |
| GET / POST / DELETE | `/api/v1/knowledge/documents` | List, upload, or delete knowledge documents |
| GET / POST | `/api/v1/mcp/servers` | List or register MCP servers |
| GET | `/api/v1/mcp/servers/{id}/tools` | Discover tools |
| POST | `/api/v1/mcp/servers/{id}/tools/{tool}/request` | Queue a tool call for approval |
| GET | `/api/v1/approvals` | List approval records |
| POST | `/api/v1/approvals/{id}/approve` | Approve and execute a tool call |
| POST | `/api/v1/approvals/{id}/reject` | Reject a tool call |
| GET / PUT | `/api/v1/career/profile` | Read or save the candidate profile |
| GET / POST | `/api/v1/workflows` | List workflow runs or start a CareerPilot run |

The API is versioned under `/api/v1`. The Cloudflare Worker also maintains its own route allowlist, so a backend route must be allowed at the Worker layer to be reachable through the public frontend.

---

## Repository layout

```text
mygenius-ai/
├── agents/                  # Original specialised MyGenius AI agents
├── api/                     # Original FastAPI application
├── config/                  # Original application settings/prompts
├── data/                    # Local data used by the original modules
├── langgraph/               # Earlier graph/workflow experiments
├── memory/                  # Original memory components
├── router/                  # Original intent classifier and router
├── tools/                   # Original agent tools
├── ui/                      # Original Streamlit UI
└── agenticdesk/
    ├── backend/
    │   ├── app/
    │   │   ├── main.py       # FastAPI routes, chat, RAG, MCP, approvals
    │   │   └── careerpilot.py# LangGraph CareerPilot workflow
    │   ├── tests/
    │   └── requirements.txt
    ├── frontend/
    │   └── src/              # React + TypeScript workspace
    ├── worker/
    │   ├── src/index.js      # Cloudflare Worker gateway
    │   └── wrangler.toml
    ├── deploy/               # Deployment templates and connection notes
    └── docs/                 # Architecture and implementation documentation
```

---

## Local development

### Backend

```bash
cd agenticdesk/backend
python -m venv .venv

# Linux / macOS
source .venv/bin/activate

# Windows PowerShell
# .venv\\Scripts\\Activate.ps1

pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --port 8000
```

### Frontend

```bash
cd agenticdesk/frontend
npm install

# Set VITE_API_BASE_URL in frontend/.env.local,
# for example: http://localhost:8000/api/v1
npm run dev
```

### Backend configuration

The backend reads settings from environment variables / `.env`. The relevant names in the current source include:

| Variable | Purpose |
|---|---|
| `QWEN_BASE_URL` | OpenAI-compatible reasoning API base URL |
| `QWEN_MODEL` | Model identifier sent to the reasoning endpoint |
| `QWEN_API_KEY` | Optional reasoning API credential |
| `GRANITE_EMBEDDING_URL` | Granite embedding service base URL |
| `GRANITE_API_KEY` | Optional embedding API credential |
| `AGENTICDESK_GATEWAY_TOKEN` | Shared token expected from the Worker |
| `TAVILY_API_KEY` | Optional web-search integration |
| `DATABASE_PATH` | SQLite database file path |
| `UPLOAD_DIR` | Upload directory |
| `CORS_ORIGINS` | Comma-separated browser origins accepted by FastAPI |

The frontend also uses `VITE_API_BASE_URL` to select its API base URL.

Do not commit `.env` files, API keys, gateway tokens, private model credentials, or uploaded user documents. The gateway token must remain server-side and must never be embedded in frontend code.

---

## Deployment notes

The deployment separates the public frontend/API gateway from private backend and model services:

- React frontend is built with Vite and can be hosted on Cloudflare Pages.
- Cloudflare Worker exposes the API hostname, validates origins and routes, injects the gateway token, and proxies to the configured HTTPS backend origin.
- FastAPI runs behind the tunnel / reverse-proxy path.
- llama.cpp serves the reasoning model through an OpenAI-compatible chat-completions endpoint.
- The Granite service provides embeddings through its HTTP API.
- SQLite data and uploaded documents need persistent storage across deployments.

The actual port numbers, tunnel URL, allowed frontend origins, and model file path are deployment configuration and can change between environments. Keep them in deployment configuration rather than hardcoding assumptions in this README.

---

## Security and current limitations

I have tried to keep external actions explicit, but this is still a self-hosted project that needs further hardening before multi-user production use.

- The shared gateway token is service-to-service protection, not per-user authentication or authorization.
- Keep the model and embedding ports private; do not expose them directly to the public internet.
- The Worker origin allowlist must include the exact deployed Pages origin. Preview deployment hostnames change, so update the allowlist intentionally when promoting a new frontend deployment.
- MCP currently uses a constrained HTTP JSON-RPC flow; some MCP servers require initialization or session handling that this adapter does not yet implement.
- MCP URL validation is useful defense-in-depth, but production use should also enforce network egress restrictions and DNS pinning.
- SQLite cosine search is suitable for a small corpus, not a large-scale vector database workload.
- SSE currently chunks the completed answer; it is not live token streaming.
- CareerPilot job leads are unverified search results. The user must open the original source and confirm that a vacancy is current.
- Company research is currently a skipped stage until a dedicated provider is integrated.
- Job matching is based on skill mentions in the available title/snippet, not a semantic ranking model.
- Generated resume, cover-letter, recruiter-message, and interview-preparation content requires human review.
- CareerPilot does not submit applications or send messages.

---

## Tests

The backend includes API tests for core workspace behavior and safety checks. From the backend directory:

```bash
pytest -q
```

Run the frontend production build from the frontend directory:

```bash
npm run build
```

---

## What I want to improve next

- Add per-user authentication, authorization, and isolated workspace data.
- Add more complete MCP initialization/session support and stronger outbound network controls.
- Improve job-source adapters and verify vacancy status against original employer pages.
- Add company-specific research through a dedicated provider.
- Replace lexical skill-mention matching with a measured semantic matching pipeline.
- Stream model tokens directly from the inference server.
- Evaluate retrieval quality and move to a dedicated vector index if corpus size requires it.
- Add observability for latency, provider failures, and workflow-stage performance.

---

## Author

**Abhinav Nautiyal**

I work across machine learning, LLM applications, retrieval systems, backend engineering, and self-hosted AI infrastructure. This repository is where I bring those pieces together into systems that can be inspected, tested, and improved—not just a collection of isolated model demos.

- GitHub: [abhinavnautiyalDS](https://github.com/abhinavnautiyalDS)
- Portfolio: [Portfolio Website](https://abhinavnautiyalds.github.io/PortfolioWebsite/)

---

*Built iteratively, with a focus on practical AI engineering, clear system boundaries, and honest implementation details.*
