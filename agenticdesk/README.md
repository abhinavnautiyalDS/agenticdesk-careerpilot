# AgenticDesk

**A self-hosted multilingual AI workspace with a LangGraph-powered CareerPilot workflow.**

I built AgenticDesk to bring chat, document-grounded answers, optional web research, external tool integrations and structured career assistance into one workspace. The frontend and backend are separated, and the reasoning and embedding models run behind private HTTP APIs.

## Start here

- [Complete technical deep dive](docs/TECHNICAL_DEEP_DIVE.md) — architecture diagrams, source-level implementation, model details, RAG parameters, context construction, MCP flow, CareerPilot internals, deployment notes and interview explanations.
- [Local development guide](docs/LOCAL_DEVELOPMENT.md)
- [EC2 connect-only runbook](deploy/EC2_CONNECT.md)
- [A-to-Z engineering blueprint](docs/AGENTICDESK_A_TO_Z_MASTER_PLAN.md) — planning document, not a statement that every planned item is implemented.
- [Implementation checklist](docs/IMPLEMENTATION_CHECKLIST.md)

## Features

| Feature | Implementation |
|---|---|
| Assistant | FastAPI chat endpoint, SQLite conversation persistence, optional RAG and Tavily context |
| Knowledge Base | PDF/DOCX/TXT/Markdown extraction, 900-character chunks, 120-character overlap, Granite 384-dimensional embeddings, SQLite JSON vector storage and cosine retrieval |
| MCP integrations | Register HTTPS HTTP JSON-RPC endpoints and discover tools |
| Approval queue | Store proposed tool calls as pending; execute only after explicit approval |
| CareerPilot | LangGraph StateGraph with parallel discovery/profile/company branches, skill-gap analysis, job matching and parallel draft-generation stages |
| Settings | Display backend-reported model, embedding, search, MCP and storage capabilities |

## Architecture at a glance

```mermaid
flowchart TB
  Browser[Browser] --> Pages[Cloudflare Pages<br/>React + TypeScript + Vite]
  Pages --> Worker[Cloudflare Worker<br/>origin / route checks + token injection]
  Worker --> Tunnel[HTTPS backend origin / Cloudflare Tunnel]
  Tunnel --> API[FastAPI AgenticDesk API]
  API <--> DB[(SQLite)]
  API --> LLM[llama.cpp OpenAI-compatible endpoint]
  LLM --> Dhir[Dhīr 2B GGUF in the described deployment]
  API --> Embed[Granite Embedding API]
  Embed --> Granite[IBM Granite Embedding 97M Multilingual R2]
  API --> Tavily[Tavily, optional]
  API --> MCP[User-configured MCP HTTP JSON-RPC server]
```

## Models and retrieval

- **Reasoning:** the owner-described EC2 deployment uses Dhīr 2B GGUF Q4_K_M behind llama.cpp. The Python integration retains legacy `QWEN_*` setting names and a `qwen_chat` function because it talks to an OpenAI-compatible chat-completions endpoint. These names do not prove the weights are Qwen.
- **Embeddings:** IBM Granite Embedding 97M Multilingual R2, 384 dimensions.
- **Vector storage:** SQLite JSON chunk records; Python cosine similarity. This AgenticDesk path does not use FAISS.
- **Chunking:** 900 characters with 120-character overlap and a whitespace-boundary preference.
- **Retrieval:** top 4 candidates, cosine similarity threshold 0.18.

## CareerPilot

CareerPilot is implemented using LangGraph `StateGraph`. The graph parses the user's goal, merges the saved profile, runs job discovery/profile/company research branches, performs skill-gap analysis and job matching, then generates resume guidance, outreach drafts and interview preparation in parallel before final aggregation.

Job discovery is opt-in and uses the existing Tavily helper. Leads are unverified. Company research is currently skipped. Matching is a lexical count of candidate skill mentions in job titles/snippets, not semantic reranking. Resume/outreach/interview outputs are drafts; the workflow does not submit applications or send messages.

## MCP and the original GitHub-repository idea

AgenticDesk currently acts as an MCP client: it registers a user-provided HTTPS endpoint, discovers tools through `tools/list`, queues proposed calls for approval and sends `tools/call` only through the approval path.

The generic MCP client is not yet a complete GitHub repository explainer. GitHub OAuth, repository traversal/indexing, commit-aware code ingestion and a repository-analysis workflow still need to be built or connected through a suitable GitHub MCP server.

## Important implementation boundaries

- Knowledge extraction uses `pypdf.PdfReader` for PDF, `python-docx` for DOCX and UTF-8 decoding for TXT/Markdown. There is no OCR pipeline in this branch.
- Conversation context sent to the model is not the full transcript: it contains a summary (if available), at most 10 previous messages, the current message and optional retrieved/web context.
- Summary refresh is count-based: after at least 12 messages, then every 8 messages; it uses up to 20 recent messages and stores up to 5,000 characters.
- The SSE route emits 80-character chunks after the complete model answer is generated. The current frontend calls the normal `/chat` route.
- MCP transport/session support is intentionally narrow; some servers require initialization/session negotiation.
- Shared gateway-token protection is not per-user authentication or multi-tenant authorization.
- The deployment guide's ports and paths are defaults/documented topology. Verify the live EC2 process and systemd configuration before a release.

## Local development

### Backend

```bash
cd agenticdesk/backend
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# Windows PowerShell: .venv\\Scripts\\Activate.ps1
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --port 8000
```

### Frontend

```bash
cd agenticdesk/frontend
npm install
# Set VITE_API_BASE_URL in .env.local
npm run dev
```

### Tests and build

```bash
cd agenticdesk/backend
pytest -q
cd ../frontend
npm run build
```

Keep `.env`, API keys, gateway tokens, database files, uploaded documents and runtime artifacts out of Git.
