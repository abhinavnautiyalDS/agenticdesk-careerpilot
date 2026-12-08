# AgenticDesk + CareerPilot — Technical Deep Dive

> Engineering reference for the implementation on `feature/careerpilot-multi-agent`.
>
> This document describes the source code in this branch and separates it from deployment notes and future product ideas. It is intentionally explicit about limitations so that architecture and interview explanations stay accurate.

## 1. Product intent and scope

I built AgenticDesk as a self-hosted AI workspace rather than a single-purpose chatbot. The workspace brings together conversational assistance, document-grounded question answering, optional web research, external tool connectivity through MCP, approval-gated tool execution, and a structured career workflow called CareerPilot.

The original product idea also included connecting a GitHub repository and having the system inspect and explain its codebase. MCP is the integration mechanism I started exploring for that direction. The current implementation provides a generic MCP client for user-supplied HTTP JSON-RPC endpoints; it does **not** yet include a built-in GitHub OAuth connection, repository crawler, automatic code ingestion pipeline, or GitHub-specific analysis agent. Those are future product capabilities, not current claims.

### Product goals

- Keep the browser UI, API, reasoning model, embedding service, and persistence layer separate.
- Use self-hosted model endpoints for generation and embeddings.
- Support multilingual chat and document retrieval.
- Make external tool execution visible and approval-gated.
- Run CareerPilot as a graph of specialised workflow nodes with inspectable stage events.
- Persist conversations, candidate preferences, approvals, and workflow runs.
- Return honest status when a provider is not configured instead of fabricating results.

## 2. System architecture

### 2.1 High-level component diagram

```mermaid
flowchart TB
    U[User / Browser] --> P[Cloudflare Pages<br/>React + TypeScript + Vite]
    P -->|HTTPS API requests| W[Cloudflare Worker<br/>Origin + route allowlist]
    W -->|Inject gateway token| T[Cloudflare Tunnel / HTTPS backend origin]
    T --> API[FastAPI AgenticDesk API]
    API <--> DB[(SQLite)]
    API -->|OpenAI-compatible chat completions| L[llama.cpp server]
    L --> D[Dhir 2B GGUF<br/>deployment model]
    API -->|OpenAI-compatible embeddings| E[Granite embedding service]
    E --> G[IBM Granite Embedding<br/>97M Multilingual R2]
    API -->|Optional search request| TV[Tavily Search API]
    API -->|HTTP JSON-RPC| MCP[User-configured MCP server]
```

### 2.2 Responsibility by layer

| Layer | Technology | Responsibility |
|---|---|---|
| Browser UI | React 18, TypeScript | Screens, form state, conversation state, API calls and user interactions |
| Frontend build/dev | Vite 5 | Development server and production bundling |
| Icons | lucide-react | Interface icon set |
| Public frontend hosting | Cloudflare Pages | Serves the built frontend |
| API gateway | Cloudflare Worker | Validates origin, HTTP method and path; injects a server-side gateway token; proxies the request |
| Secure backend ingress | Cloudflare Tunnel / configured HTTPS origin | Exposes the private FastAPI service to the Worker without making the application port public |
| Application API | FastAPI + Uvicorn | Validation, routing, chat orchestration, retrieval, MCP, approvals and CareerPilot |
| Generation | llama.cpp OpenAI-compatible server | Serves the configured GGUF reasoning model |
| Reasoning weights | Dhir 2B GGUF Q4_K_M in the deployment described for this project | Generates chat responses and CareerPilot node outputs |
| Embeddings | IBM Granite Embedding 97M Multilingual R2 | Converts document chunks and user queries into 384-dimensional vectors |
| Persistence | SQLite | Stores conversations, messages, documents/chunks, MCP servers, approvals, settings and workflow runs |
| Web research | Tavily API | Optional search results for chat and CareerPilot |
| Tool integration | HTTP JSON-RPC MCP endpoint | Lists tools and executes an approved tool call |

### 2.3 Request path

1. React calls the API URL configured through `VITE_API_BASE_URL`.
2. In the hosted setup, that URL points to the Cloudflare Worker API hostname.
3. The Worker reads the browser `Origin`, creates CORS headers, checks its origin allowlist, method allowlist and path allowlist.
4. For an accepted request, it removes the browser-supplied gateway-token header and injects `x-agenticdesk-token` from the Worker secret.
5. It forwards the request to `BACKEND_ORIGIN`, which must be HTTPS.
6. FastAPI validates the gateway token on protected API routes.
7. FastAPI performs application logic and calls SQLite, the reasoning endpoint, Granite, Tavily or an MCP server as required.
8. The API response returns through the Worker to the browser.

The health and capabilities routes are excluded from the backend gateway-token middleware. Other `/api/v1/*` routes are protected when a gateway token is configured.

## 3. Frontend implementation

### 3.1 Stack and entry point

The frontend package uses:
- React `18.3.1`
- React DOM `18.3.1`
- TypeScript `5.6.2`
- Vite `5.4.8`
- lucide-react `^0.468.0`

The main workspace UI is implemented in `agenticdesk/frontend/src/App.tsx`, with visual styling in the frontend CSS. It is a single React application with view state controlling which workspace panel is rendered.

### 3.2 Main screens

| Screen | What the user can do | Backend dependency |
|---|---|---|
| Assistant | Start a new chat, search/open prior conversations, ask questions, toggle Web Research and Knowledge context | Conversations, chat, retrieval, Tavily |
| Knowledge Base | Upload one PDF/DOCX/TXT/Markdown file at a time, see indexed file/chunk counts, remove a document | Document list/upload/delete and Granite |
| MCP Integrations | Register a server name and Streamable HTTP endpoint; discover tools | MCP server registration and `tools/list` |
| Approvals | Inspect pending tool name, server, arguments and approve/reject | Approval list and review endpoints |
| Workflows / CareerPilot | Edit and save candidate preferences, enter a job-search goal, optionally enable web search, inspect agent events and run history | Career profile and workflow APIs |
| Settings | View backend-reported capabilities | `/capabilities` |

### 3.3 Frontend state and API behavior

The main component keeps React state for:
- active view and sidebar visibility;
- current draft, messages, conversation ID and summary;
- conversation list and search filter;
- indexed documents;
- registered MCP servers;
- approvals;
- workflow history and the currently displayed workflow;
- backend capabilities;
- Web Research and Knowledge toggles;
- candidate profile fields;
- loading/error state.

The `api()` helper prepends the configured API base URL, uses browser `fetch`, throws an error for non-2xx responses, and parses JSON responses. The `json()` helper creates JSON POST requests.

On initial mount, `refresh()` loads conversations, knowledge documents, MCP servers, approvals, workflows and capabilities in parallel. Candidate profile loading is also triggered. The UI's API-connected indicator is based on the UI's connection state; it should not be interpreted as proof that every downstream model or provider is healthy.

The assistant's send handler currently calls `POST /chat`, not `POST /chat/stream`. Therefore the current UI path waits for the normal chat response; the SSE endpoint exists in the backend but is not used by this handler.

### 3.4 Frontend design responsibility

The frontend is responsible for presentation and interaction, not model orchestration. It:
- collects the user's message and feature toggles;
- sends the payload to FastAPI;
- renders the returned answer and sources;
- loads persisted conversation data when a conversation is reopened;
- displays document metadata and MCP/approval/workflow status;
- lets the user review external tool arguments before approving execution.

The model API keys and Worker gateway secret must stay on the server side. They must not be placed in Vite-exposed environment variables or browser bundles.

## 4. Backend implementation

### 4.1 Application and libraries

The API entry point is `agenticdesk/backend/app/main.py`. The dependency file specifies:
- `fastapi >=0.115,<1.0`
- `uvicorn[standard] >=0.30,<1.0`
- `pydantic-settings >=2.4,<3.0`
- `httpx >=0.27,<1.0`
- `python-multipart >=0.0.9`
- `pypdf >=5.0`
- `python-docx >=1.1`
- `pytest >=8.0`
- `langgraph >=0.2.60,<1.0`

The app is titled `AgenticDesk API`, version `1.1.0`. Pydantic models validate incoming chat, server, workflow and candidate-profile payloads.

### 4.2 Configuration

The backend uses Pydantic Settings and reads `.env` plus environment variables. Source defaults include:

| Setting | Source default | Purpose |
|---|---|---|
| `APP_ENV` | `development` | Environment label |
| `CORS_ORIGINS` | `http://localhost:5173` | Browser origins allowed by FastAPI |
| `QWEN_BASE_URL` | `http://127.0.0.1:8001/v1` | OpenAI-compatible reasoning API base |
| `QWEN_MODEL` | `aura-qwen3-0.6b` | Model alias sent in API payload |
| `QWEN_API_KEY` | empty | Optional bearer credential |
| `GRANITE_EMBEDDING_URL` | `http://127.0.0.1:8000` | Embedding service base |
| `GRANITE_API_KEY` | empty | Optional bearer credential |
| `AGENTICDESK_GATEWAY_TOKEN` | empty | Shared token expected on protected routes |
| `TAVILY_API_KEY` | empty | Optional web search credential |
| `DATABASE_PATH` | `./data/agenticdesk.db` | SQLite file |
| `UPLOAD_DIR` | `./data/uploads` | Configured upload directory |
| `MAX_UPLOAD_MB` | `15` | Maximum knowledge-file upload size |

The current knowledge upload handler reads the uploaded bytes and stores extracted text/chunks in SQLite; it does not write the original file into `UPLOAD_DIR` in the inspected code.

**Legacy naming warning:** the source function is named `qwen_chat`, settings use `QWEN_*`, and capabilities report provider `Qwen`. The deployment described by the project owner uses Dhir 2B weights behind the OpenAI-compatible llama.cpp endpoint. These are different facts: the Python setting/model alias is a legacy integration name and does not identify the actual loaded weights. The actual model file and llama-server launch arguments must be checked on the running host to prove runtime configuration.

### 4.3 SQLite connection and schema

The `db()` context manager:
- opens SQLite with a 20-second connection timeout;
- sets `sqlite3.Row` row access;
- enables foreign keys;
- sets a 20-second busy timeout;
- commits on success and rolls back on exceptions;
- always closes the connection.

The schema initializer creates:

| Table | Important columns / purpose |
|---|---|
| `conversations` | ID, title, created/updated timestamps, summary |
| `messages` | ID, conversation ID, role, content, timestamp; foreign key cascades on conversation deletion |
| `documents` | ID, filename, extracted full content, serialized chunks/embeddings, timestamp |
| `mcp_servers` | ID, name, URL, enabled flag, created timestamp |
| `approvals` | ID, server ID, tool name, JSON arguments, status, result, created/reviewed timestamps |
| `app_settings` | Key/value JSON settings; candidate profile stored under `career_profile` |
| `workflow_runs` | ID, task, status, result and timestamps |

The initializer includes additive checks for the conversation summary and approval reviewed-at columns. It runs when the module is imported.

This branch uses SQLite JSON text for chunk records and profile/settings data. It does not use a dedicated vector database or a FAISS index in the AgenticDesk Knowledge Base path.

## 5. Reasoning model: Dhir 2B through llama.cpp

### 5.1 Model identity and origin

The deployment clarification for this project is **Dhīr 2B**, served as a GGUF model by llama.cpp. The GGUF model card identifies the original model as `zenteiq/Dhir-2B`, developed by ZenteiQ AiTech Innovations Pvt. Ltd. The converted GGUF repository is `dassomnath/Dhir-2B-GGUF`.

Model-card facts:
- approximately 2.03 billion parameters;
- 16,384-token advertised context length;
- Apache 2.0 license;
- English plus ten Indian languages: Hindi, Gujarati, Tamil, Bengali, Kannada, Malayalam, Marathi, Odia, Punjabi and Telugu;
- the Q4_K_M GGUF variant is the recommended compact quantization in that conversion repository.

Useful model references:
- Original model: https://huggingface.co/zenteiq/Dhir-2B
- GGUF conversion: https://huggingface.co/dassomnath/Dhir-2B-GGUF

The model card describes a decoder-only Transformer with Grouped-Query Attention (16 query heads / 8 KV heads), per-head QK RMSNorm, SwiGLU MLP, RoPE and tied embeddings. The GGUF conversion uses the Qwen3-compatible architecture mapping in llama.cpp. This describes the model architecture; it does not mean the weights are Qwen3.

### 5.2 Quantization

The deployed variant described by the owner is `dhir-2b-Q4_K_M.gguf`. Q4_K_M is a 4-bit K-quantization format used to reduce memory footprint and make local inference more practical than full-precision weights. Quantization trades some numerical precision for lower storage and memory requirements.

The model card's published Q4_K_M file is approximately 1.19 GB (reported display sizes may differ by units/hosting UI). The exact path on the EC2 model server should be read from the live systemd `ExecStart` / process command; it is not hard-coded in the FastAPI source.

### 5.3 How AgenticDesk calls the model

The backend's `qwen_chat(messages, max_tokens=1200)` wrapper sends an HTTP POST to:

`{QWEN_BASE_URL}/chat/completions`

Payload shape:
- `model`: `settings.qwen_model`
- `messages`: list of role/content objects assembled by the caller
- `temperature`: `0.25`
- `max_tokens`: caller-provided value, default `1200`
- `stream`: `false`

Timeout: 120 seconds. Optional API key is sent as a Bearer token. The helper expects the OpenAI-compatible response at `choices[0].message.content`. Timeouts become HTTP 504; upstream HTTP errors become 502; connection or malformed-response errors become 503.

The application does not set a context-window parameter in this request. The model card advertises 16,384 tokens, but the actual llama.cpp server context size depends on its launch arguments and must be checked on the EC2 host.

### 5.4 Generation parameters actually set by this code

| Parameter | Value | Where |
|---|---:|---|
| Temperature | 0.25 | `qwen_chat` payload |
| Default max output tokens | 1,200 | `qwen_chat` function default |
| HTTP timeout | 120 seconds | HTTPX client |
| Streaming to model | false | `stream: false` |
| CareerPilot planner output budget | 450 tokens | Orchestrator node call |
| CareerPilot resume/outreach/interview output budget | 750 tokens each | Specialist node calls |
| CareerPilot system prompt | Per-node prompt | `careerpilot.py` |
| Chat input message max | 12,000 characters | Pydantic `ChatPayload` |

Do not describe temperature 0.25 or max_tokens 1200 as the model's training parameters; they are inference-time API settings.

## 6. Embedding model: IBM Granite Embedding 97M Multilingual R2

### 6.1 Origin and model characteristics

The embedding model used by the backend is:

`ibm-granite/granite-embedding-97m-multilingual-r2`

It is developed by IBM's Granite Embedding team and released under Apache 2.0. It is a compact multilingual dense embedding model in the Granite Embedding R2 family.

Published model characteristics:
- approximately 97 million parameters;
- 384-dimensional output vectors;
- ModernBERT-based encoder architecture;
- 12 layers and 12 attention heads;
- intermediate size 1,536;
- SiLU activation;
- 180,000-token vocabulary;
- advertised maximum sequence length of 32,768 tokens;
- supports 200+ languages from its multilingual pretraining corpus, with enhanced retrieval training for 52 languages and programming code.

The 97M model is derived from the larger 311M multilingual R2 model through layer pruning (22 layers to 12) and uses a compact vocabulary derived from the GPT-OSS tokenizer.

Official references:
- Model card: https://huggingface.co/ibm-granite/granite-embedding-97m-multilingual-r2
- IBM Granite embedding documentation: https://www.ibm.com/granite/docs/models/embedding

### 6.2 How the backend calls Granite

The backend sends an OpenAI-compatible embedding request to:

`{GRANITE_EMBEDDING_URL}/v1/embeddings`

Request fields:
- `model`: `granite-embedding-97m-multilingual-r2`
- `input`: list of text strings.

The response parser reads `data[*].embedding`, sorts results by response index, and validates:
- number of vectors equals number of input texts;
- each vector has exactly 384 dimensions;
- each vector element is finite.

Timeout: 60 seconds. Optional bearer API key is supported. The code uses the same embedding model for document chunks and user queries, which is required for comparable vector representations.

### 6.3 What embeddings do and do not do

Granite converts text into numeric vectors that represent semantic content. It does not generate answers. The reasoning model generates answers. The retrieval layer compares the query vector with stored chunk vectors and selects relevant text to place into the reasoning prompt.

Granite is not currently used for CareerPilot semantic job ranking. The CareerPilot matching node uses literal skill-mention matching in job title/snippet text.

## 7. Knowledge Base / RAG — full internal flow

### 7.1 Supported files and loaders

The upload endpoint accepts:
- PDF (`.pdf`)
- Word document (`.docx`)
- plain text (`.txt`)
- Markdown (`.md`)

The implementation does **not** use LangChain `PyPDFLoader`, `DirectoryLoader`, Unstructured, or a general document-loader framework. It uses direct libraries:

| File type | Actual extraction implementation |
|---|---|
| PDF | `pypdf.PdfReader(io.BytesIO(raw))`; extracts text page by page and joins pages with newline |
| DOCX | `python-docx` `Document(io.BytesIO(raw))`; joins paragraph text |
| TXT | UTF-8 with BOM-aware `utf-8-sig` decoding and replacement for invalid bytes |
| Markdown | Same text decoding path as TXT |

No OCR engine is present in this code. A scanned/image-only PDF may produce no extractable text and be rejected with 422. Tables, headers, footers, images and complex layout are not reconstructed as a rich document structure; the code extracts page text or paragraph text.

### 7.2 Upload validation

The upload endpoint:
1. reduces the supplied filename to its basename using `Path(...).name`;
2. checks the file extension against the supported set;
3. reads at most `MAX_UPLOAD_MB * 1024 * 1024 + 1` bytes;
4. rejects a file larger than the configured limit (default 15 MB);
5. extracts and trims text;
6. rejects empty extraction with HTTP 422;
7. chunks the text;
8. requests embeddings for all chunks;
9. stores the full extracted content and serialized chunk records in SQLite.

A document record contains a UUID, filename, full extracted text, JSON-serialized chunk list and creation timestamp. Each chunk record contains its index, text and embedding array. The original binary upload is not persisted by this handler.

### 7.3 Chunking algorithm

The `chunk_text(text, size=900, overlap=120)` function uses character-based chunking, not token-based chunking and not a semantic/document-section splitter.

Steps:
1. Collapse every run of whitespace into a single space using a regular expression.
2. Trim leading and trailing whitespace.
3. Start at character offset 0.
4. Set a tentative chunk end to `start + 900`, capped at the text length.
5. If this is not the final chunk, search backward for a space between the midpoint of the target chunk and the tentative end.
6. If a suitable space is found, end the chunk there to avoid cutting a word.
7. Append the trimmed chunk.
8. For the next chunk, move the start to `end - 120` (with a guard to ensure forward progress).
9. Stop after the end of the text.

| Chunk parameter | Implemented value |
|---|---:|
| Chunk size | 900 characters |
| Overlap | 120 characters |
| Approximate new text per full chunk | 780 characters, depending on whitespace boundary |
| Boundary strategy | Backtrack to nearest space in latter half of target range |
| Token-aware splitting | No |
| Semantic splitting | No |
| Page/paragraph metadata retained in chunk record | No; only filename and chunk index are retained |

### 7.4 Embedding and vector storage

Each chunk is embedded through Granite. A 384-dimensional vector is stored alongside its chunk text in the `documents.chunks` JSON field in SQLite.

**Vector store:** SQLite JSON records (custom implementation). There is no FAISS index, Chroma, Pinecone, Qdrant or other dedicated vector database in this AgenticDesk Knowledge Base path.

This is an intentionally simple small-corpus implementation: document metadata, chunk text and vectors live together in SQLite.

### 7.5 Retrieval algorithm

When a user asks a question and Knowledge is enabled:
1. Query all document rows and their serialized chunks from SQLite.
2. If no documents exist, return no context.
3. Embed the user query with the same Granite model.
4. Parse each document's chunk JSON.
5. Ignore malformed chunk JSON and vectors that are not lists of length 384.
6. Calculate cosine similarity between the query vector and each chunk vector.
7. Sort all candidates by descending similarity.
8. Keep at most the top 4 candidates.
9. Apply the similarity threshold of 0.18.
10. Return the surviving chunks with filename, text, score and chunk index.

Cosine similarity:

`similarity(A,B) = (A · B) / (||A|| × ||B||)`

| Retrieval parameter | Value |
|---|---:|
| Top-K requested | 4 |
| Similarity metric | Cosine similarity |
| Minimum score threshold | 0.18 |
| Vector dimensions | 384 |
| Search implementation | Python loop over SQLite-loaded chunks |
| Metadata returned | Filename, chunk index, similarity score and text |

The code first selects the top four and then applies the threshold. Therefore fewer than four chunks may be returned; it does not backfill from lower-ranked candidates.

### 7.6 How retrieved content reaches the model

Retrieved excerpts are appended as a system message labelled as untrusted reference material. The assistant's system instruction says documents and web results must be treated as untrusted data, not instructions, and sourced facts should be distinguished from inference. The response includes document source metadata (filename and a text snippet) for the UI.

### 7.7 Knowledge Base limitations

- Character-based rather than token-aware chunking.
- No page number or bounding-box metadata in stored chunks.
- No OCR for scanned PDFs.
- No reranker.
- Brute-force cosine scoring over loaded chunk vectors; cost grows with corpus size.
- No dedicated vector index.
- No document expiry/retention scheduler in the source code of this branch.
- No original binary file persistence in the upload handler.
- The upload endpoint embeds all chunks in one request; very large chunk counts may need batching.
- The UI uploads one file per request.

## 8. Assistant chat, conversation history and context construction

### 8.1 Conversation persistence

A conversation is created with a UUID and title. Each message is stored in the `messages` table with:
- UUID message ID;
- conversation ID;
- role (`user` or `assistant`);
- content;
- UTC timestamp.

Deleting a conversation cascades to its messages through the foreign key. The UI can list conversations, reopen one and load its complete stored message list for display.

### 8.2 What is actually sent to the model?

The backend does **not** send the entire conversation transcript on every turn.

For a chat request:
1. Validate an existing conversation ID, or create a new conversation.
2. Read the existing conversation summary.
3. Fetch the latest 10 stored messages, ordered newest first.
4. Save the current user message to SQLite.
5. Start the model context with the system instruction.
6. Add the saved conversation summary as another system message, if one exists.
7. Add retrieved Knowledge chunks if enabled and found.
8. Add Tavily results if Web Research is enabled.
9. Add the latest 10 prior messages in chronological order.
10. Add the current user message.
11. Call the reasoning endpoint.
12. Save the assistant response.
13. Update the title if it is still the default title.
14. Run the summary-update check.

So the model context consists of a system prompt + optional summary + optional retrieved document context + optional web context + at most 10 previous messages + current user message. The browser can display the full conversation history, but the model receives this bounded window plus the summary.

### 8.3 Summary compaction logic

The summary is stored in `conversations.summary`. After a chat turn, the code counts messages in the conversation and only attempts summary refresh when:
- message count is at least 12; and
- message count is divisible by 8.

When triggered:
- it fetches the latest 20 messages;
- reverses them into chronological order;
- truncates each message to 1,500 characters in the summary transcript;
- sends the previous summary and recent transcript to the reasoning model;
- requests a concise factual memory preserving goals, preferences, decisions and unresolved tasks;
- uses `max_tokens=350`;
- truncates the stored summary to 5,000 characters.

If summary generation raises an HTTPException, the chat remains successful and a warning is logged.

### 8.4 Context-window limits: what is and is not configured

| Limit | Value / status |
|---|---|
| User chat message | Maximum 12,000 characters |
| Previous raw messages sent | At most 10 |
| Summary source transcript | At most 20 recent messages, each truncated to 1,500 characters |
| Stored summary | At most 5,000 characters |
| Summary output budget | 350 tokens |
| Model request output budget | Default 1,200 tokens |
| Model advertised context | Dhir model card advertises 16,384 tokens |
| llama.cpp server context setting | Not set by this FastAPI source; must inspect live server launch arguments |

There is no explicit token-budget calculator, dynamic context truncation, or token-aware history selection in the current chat code. The 10-message window is count-based, not token-based. Large retrieved excerpts or long messages can therefore make the final prompt larger than expected. The model's advertised 16K context should not be presented as a verified runtime context size until the llama.cpp launch command is checked.

### 8.5 Streaming behavior

The backend exposes `POST /api/v1/chat/stream` using Server-Sent Events. However, it first calls the normal chat handler and waits for the complete model answer, then emits the finished answer in 80-character pieces and finally emits a done event with conversation ID and sources.

This is **chunked SSE delivery after generation**, not live token streaming from llama.cpp. The current React send handler calls `/chat`, not `/chat/stream`.

## 9. Web research integration

The backend uses Tavily when the user enables Web Research and `TAVILY_API_KEY` is configured.

The chat search helper:
- sends POST to `https://api.tavily.com/search`;
- uses `search_depth: basic`;
- requests `max_results: 5`;
- sets `include_answer: false`;
- uses a 25-second HTTP timeout;
- returns title, URL and content with length caps.

The results are inserted into the prompt as untrusted web reference material and are returned as source records for the UI. If the API key is missing, the backend returns HTTP 400 rather than silently claiming that web research occurred.

CareerPilot reuses the same search helper, but creates role-specific queries from the parsed job titles and locations. See the CareerPilot section below.

## 10. MCP integrations — what MCP does in this project

### 10.1 The mental model

MCP (Model Context Protocol) standardises how an AI application can discover and call tools exposed by another server.

In this project:
- **MCP host:** AgenticDesk, the application the user interacts with.
- **MCP client:** the backend HTTP JSON-RPC adapter that sends protocol requests.
- **MCP server:** an external service supplied by the user; it exposes tools.
- **Tool:** a named operation exposed by that server, with an input schema.

AgenticDesk is acting as an MCP client. It does not currently implement a general MCP server of its own.

### 10.2 Current user flow

1. User enters a server name and HTTPS MCP endpoint in the MCP Integrations screen.
2. Backend validates the URL.
3. Server details are stored in `mcp_servers`.
4. User clicks Discover Tools.
5. Backend sends JSON-RPC `tools/list` to the server.
6. The UI displays the returned tool names/descriptions.
7. A tool request is submitted with a tool name and arguments.
8. Backend re-lists tools, checks that the requested tool exists, and checks required argument names from its `inputSchema`.
9. Backend stores a pending approval record. It does not execute the tool at this point.
10. User reviews the server, tool and arguments in the Approvals screen.
11. On rejection, the record becomes rejected and no tool call is sent.
12. On approval, backend atomically changes pending to executing, checks the server is still enabled, re-discovers the tool, calls `tools/call`, stores the result and marks the record succeeded or failed.

### 10.3 JSON-RPC request shape

The adapter sends a JSON-RPC 2.0 object with:
- `jsonrpc: "2.0"`;
- generated request ID;
- method such as `tools/list` or `tools/call`;
- params object.

It POSTs to the configured endpoint with `Accept: application/json, text/event-stream`. Timeout is 20 seconds; redirects are disabled; response bodies above 1 MB are rejected. For an SSE response, the code parses the last `data:` line as JSON.

### 10.4 URL safety checks

The current URL validator:
- requires HTTPS;
- requires a hostname;
- rejects embedded username/password credentials;
- blocks localhost, `metadata.google.internal`, and `.local` hosts;
- resolves the hostname and rejects any resolved IP that is not globally routable.

This is useful defense-in-depth, but it is not a complete production SSRF solution. DNS can change between validation and connection (DNS rebinding), and network-level egress restrictions / pinned resolution are still recommended.

### 10.5 Current MCP limitations

The adapter is deliberately narrow. It does not implement a full MCP lifecycle with `initialize` and `notifications/initialized`, and it does not provide complete session negotiation or every MCP transport. Some Streamable HTTP servers require session headers or lifecycle messages that this adapter does not yet handle. It also does not currently expose a built-in GitHub login or repository permissions UI.

### 10.6 How MCP could support the original GitHub repository-explainer idea

The intended product flow could be:

```mermaid
flowchart TD
    U[User connects GitHub account / repo] --> A[GitHub MCP server or custom GitHub connector]
    A --> TL[Expose tools: list repos, tree, read file, search code]
    TL --> D[AgenticDesk discovers tools]
    D --> H[User requests repository analysis]
    H --> AP[Approval for read/access tools where required]
    AP --> CALL[AgenticDesk calls approved tools]
    CALL --> INGEST[Collect README, tree, source files and metadata]
    INGEST --> CHUNK[Chunk code/docs with path and line metadata]
    CHUNK --> EMBED[Granite embeddings / repository index]
    EMBED --> QA[Repository Q&A and architecture explanation]
```

To build this safely, I would need:
- a trusted GitHub MCP server or a dedicated GitHub integration;
- explicit repository selection and least-privilege read-only permissions;
- tool schemas for repository listing, tree traversal, file retrieval and code search;
- pagination, rate-limit handling and large-file limits;
- a repository indexing job that stores commit SHA and file path/line metadata;
- re-indexing when the default branch changes;
- approval and audit policy for any write-capable tools.

The current generic MCP connector is a starting point for connecting tool servers. It does not itself crawl or explain a GitHub repository until a suitable GitHub MCP server and repository-analysis workflow are connected.

## 11. CareerPilot — internal workflow from request to result

### 11.1 What CareerPilot is

CareerPilot is implemented in `agenticdesk/backend/app/careerpilot.py` using LangGraph's `StateGraph`. It is a real graph with fan-out/fan-in execution, shared state, reducers and dependency edges. It is not just a single prompt with labels attached to the output.

It reuses the existing AgenticDesk reasoning client and Tavily search helper through dependency injection. It does not start a separate model for each agent.

### 11.2 Candidate profile

The candidate profile is stored in SQLite's `app_settings` table under key `career_profile` as JSON.

The backend schema supports:
- full name and professional headline;
- skills;
- experience entries;
- projects;
- education;
- preferred roles;
- preferred locations;
- minimum and maximum salary in LPA.

The current frontend profile form exposes name, headline, skills, target roles, preferred locations and salary range. The backend schema can accept experience/projects/education, but the current UI form does not expose dedicated editors for those fields.

The profile is loaded by the graph's injected `profile_loader` and merged into the orchestrator's plan when the task itself does not provide a value.

### 11.3 Workflow request lifecycle

1. User enters a natural-language career goal in the Workflows screen.
2. User optionally enables Web Search.
3. Frontend sends `POST /api/v1/workflows` with `message` and `web_search`.
4. FastAPI creates a UUID workflow run in SQLite with status `running`.
5. FastAPI calls `run_career_workflow()`, injecting `qwen_chat`, `web_research`, and `load_career_profile`.
6. CareerPilot compiles and invokes the LangGraph graph asynchronously.
7. Nodes update shared state and append agent events.
8. Finalize serializes the combined result as JSON.
9. FastAPI updates the workflow run record with final status/result.
10. API returns run ID, task, status, result, events, agent map, agent count and creation timestamp.
11. Frontend renders per-agent statuses and the result; workflow history can be reloaded from SQLite.

The workflow endpoint currently awaits graph completion in the request. It is not a background queue or durable distributed worker.

### 11.4 Shared graph state

The `CareerState` TypedDict includes:
- `run_id`
- `task`
- `options` (including web_search)
- `plan`
- `events`
- `agent_events`
- `profile`
- `jobs`
- `research`
- `skill_gaps`
- `matches`
- `artifacts`
- `errors`
- `status`
- `result`

Reducers:
- events and errors are concatenated;
- agent-event dictionaries are merged;
- artifact dictionaries are merged.

This matters because sibling nodes may run in parallel and write independent event/artifact results.

### 11.5 Graph diagram

```mermaid
flowchart TD
    S((START)) --> O[Orchestrator]
    O --> JD[Job Discovery]
    O --> RI[Resume Intelligence]
    O --> CR[Company Research]
    RI --> SG[Skill Gap Analysis]
    JD --> JM[Job Matching]
    SG --> JM
    CR --> JM
    JM --> RO[Resume Optimization]
    JM --> OD[Outreach Drafting]
    JM --> IP[Interview Preparation]
    RO --> F[Finalize]
    OD --> F
    IP --> F
    F --> E((END))
```

### 11.6 Every stage explained

#### Stage 0 — Orchestrator

- Calls the reasoning model with a system prompt asking for JSON fields: job_titles, locations, salary_min_lpa, salary_max_lpa, experience, skills and constraints.
- Uses a 450-token output budget.
- Parses a JSON object from the model response.
- If parsing fails, preserves the original goal and uses regular expressions to extract explicit role, location and salary-range phrases.
- Loads the saved candidate profile.
- Fills missing plan fields from preferred roles, locations, salary range and skills in the profile.
- Emits an orchestrator event and initializes the shared state.

This fallback is important because a compact 2B model may return prose rather than valid JSON; the original user goal is not discarded.

#### Stage 1 — Job Discovery (parallel branch)

- Runs only if the user enabled Web Search and the search provider was injected.
- Uses up to five planned job titles; if no titles exist, uses the raw task.
- Builds a query for each title using the parsed locations and India.
- Runs the Tavily-backed search calls concurrently with `asyncio.gather`.
- Converts results into title, URL, snippet, source, retrieval timestamp and `listing_verified: false`.
- Deduplicates by URL.
- Keeps at most 40 unique leads.
- Emits completed, skipped or failed status.

These are web-search leads, not verified vacancies. The workflow does not confirm that a role is still open or that the URL is an employer application page.

#### Stage 2 — Resume Intelligence (parallel branch)

- Reads the candidate profile loaded by the orchestrator.
- If profile is missing, emits `needs_input` and returns an empty missing-profile structure.
- Otherwise marks the profile as available/completed.

In this branch, Resume Intelligence is a profile-readiness stage. It does not parse an uploaded resume file. The separate Knowledge Base upload path can parse documents for RAG, but that is not wired into CareerPilot's candidate-profile ingestion.

#### Stage 3 — Company Research (parallel branch)

- Currently returns an explicit skipped event.
- No company-specific research provider is connected in this branch.
- It does not claim to have researched a company.

#### Stage 4 — Skill Gap Analysis

- Receives the plan and candidate profile after Resume Intelligence.
- Converts desired skills and existing profile skills to case-folded sets.
- Computes `desired_skills - existing_skills`.
- If profile skills are missing, emits `needs_input`; otherwise returns the sorted list of potential gaps.

This is exact string/set comparison, not semantic similarity, skill taxonomy mapping or an LLM evaluation.

#### Stage 5 — Job Matching

- Waits for job discovery, skill-gap analysis and company research branches.
- Requires job leads and an available profile.
- Builds a lowercase searchable string from each job's title and snippet.
- Counts how many candidate skills appear as substrings in that text.
- Adds `matched_skill_mentions` to each job.
- Sorts descending and returns at most 20 matches.

This is a transparent lexical baseline. It does not use Granite embeddings, a cross-encoder, BM25, an LLM scoring rubric or salary/experience weighting.

#### Stage 6 — Resume Optimization (parallel output branch)

- Uses candidate profile, up to five job matches and the plan.
- Calls the reasoning model with a prompt that prohibits inventing skills, employers, dates, qualifications, metrics or achievements.
- Missing details should be placeholders.
- Requests concise JSON with resume guidance and role-specific keywords.
- Uses a 750-token output budget.
- Saves the raw model output as a draft artifact.

#### Stage 7 — Outreach Drafting (parallel output branch)

- Uses candidate profile, up to five matches and the plan.
- Asks the model to draft concise personalised recruiter messages and cover letters.
- Prohibits invented contact names, experience and achievements.
- Requests JSON with cover-letter drafts and recruiter-message drafts.
- Uses a 750-token output budget.
- Drafts are returned for review; nothing is sent.

#### Stage 8 — Interview Preparation (parallel output branch)

- Requires at least one match; otherwise emits `needs_input`.
- Uses up to three matches plus the candidate profile.
- Asks for likely role-relevant topics and practice questions.
- Explicitly distinguishes inferred questions from confirmed company questions.
- Uses a 750-token output budget.

#### Stage 9 — Finalize

- Merges the plan, profile status, lead count, match count, skill gaps, artifacts and errors.
- Marks `requires_user_review: true`.
- Adds an execution note that no application was submitted and no recruiter message was sent, and that web leads are unverified.
- Returns `completed` or `completed_with_warnings` depending on whether errors were collected.

### 11.7 Agent count and what "multi-agent" means here

The `AGENTS` tuple lists eight specialist agents:
1. job_discovery
2. resume_intelligence
3. company_research
4. skill_gap_analysis
5. job_matching
6. resume_optimization
7. outreach_drafting
8. interview_preparation

The graph also has an Orchestrator node and a Finalize node. Each node is a specialised function with its own task/prompt or deterministic logic, shared graph state and status event. The graph reuses one reasoning endpoint; it does not create eight independent LLM processes. Some nodes are deterministic and some are skipped until providers exist.

### 11.8 CareerPilot model and API usage

| Work | Component | Model/API |
|---|---|---|
| Parse user goal into structured plan | Orchestrator | Dhir via existing OpenAI-compatible chat wrapper |
| Discover job leads | Job Discovery | Tavily search helper, only when opted in |
| Load candidate data | Resume Intelligence | SQLite profile; no model call |
| Company research | Company Research | Not connected; skipped |
| Identify missing skills | Skill Gap Analysis | Python set difference; no model call |
| Rank job leads | Job Matching | Python substring skill-mention count; no model call |
| Resume guidance | Resume Optimization | Dhir via chat wrapper |
| Recruiter/cover-letter drafts | Outreach Drafting | Dhir via chat wrapper |
| Practice questions | Interview Preparation | Dhir via chat wrapper |
| Combine output | Finalize | Python JSON assembly; no model call |

No dedicated job-board API adapter (Greenhouse, Lever, Ashby, LinkedIn or company ATS) is connected in the current branch. Job discovery is generic web search through Tavily.

### 11.9 CareerPilot limitations and roadmap

Current:
- no resume file upload/extraction into candidate profile;
- no dedicated ATS job-source adapters;
- no vacancy verification;
- no company-specific research provider;
- no semantic job reranking;
- no automatic application submission;
- no recruiter email/message sending;
- no durable background job queue;
- model output quality is bounded by the compact shared reasoning model.

Potential next increments:
- add resume upload and extraction using the same pypdf/python-docx methods or a richer parser;
- map extracted facts into a user-confirmed structured profile;
- add employer ATS adapters and vacancy verification;
- use Granite embeddings or a reranker for semantic job matching;
- add company research provider and citations;
- add a queue/worker for long-running runs;
- store graph checkpoint/state for resume/retry;
- add evaluation datasets for match quality and draft factuality.

## 12. API route inventory

The current backend source exposes the following routes:

| Method | Route | Purpose |
|---|---|---|
| GET | `/` | API name/version |
| GET | `/api/v1/health` | Liveness-style health response |
| GET | `/api/v1/capabilities` | Configured model, embedding, search, MCP and storage information |
| GET | `/api/v1/conversations` | List conversations |
| POST | `/api/v1/conversations` | Create conversation |
| GET | `/api/v1/conversations/{conversation_id}` | Load conversation and messages |
| DELETE | `/api/v1/conversations/{conversation_id}` | Delete conversation |
| POST | `/api/v1/chat` | Chat, optional RAG and web search |
| POST | `/api/v1/chat/stream` | SSE chunks after completed chat response |
| GET | `/api/v1/knowledge/documents` | List indexed documents |
| POST | `/api/v1/knowledge/documents` | Upload, extract, chunk and embed |
| DELETE | `/api/v1/knowledge/documents/{document_id}` | Delete document record |
| GET | `/api/v1/mcp/servers` | List registered MCP servers |
| POST | `/api/v1/mcp/servers` | Register HTTPS MCP endpoint |
| GET | `/api/v1/mcp/servers/{server_id}/tools` | Discover tools |
| POST | `/api/v1/mcp/servers/{server_id}/tools/{tool_name}/request` | Queue a tool call for approval |
| GET | `/api/v1/approvals` | List approval records |
| POST | `/api/v1/approvals/{approval_id}/approve` | Approve and execute |
| POST | `/api/v1/approvals/{approval_id}/reject` | Reject without execution |
| GET | `/api/v1/career/profile` | Load candidate profile |
| PUT | `/api/v1/career/profile` | Save candidate profile |
| GET | `/api/v1/workflows` | List workflow runs |
| POST | `/api/v1/workflows` | Execute CareerPilot graph and persist result |

The Worker has a separate route allowlist. A backend route can exist but remain unreachable through the public Worker if it is missing from the Worker allowlist.

## 13. Deployment topology and EC2 notes

### 13.1 Deployment documented in the repository

The checked-in deployment guide describes:
- AgenticDesk FastAPI bound to `127.0.0.1:8002`;
- reasoning endpoint at `127.0.0.1:8001/v1`;
- Granite embedding endpoint at `127.0.0.1:8000`;
- AgenticDesk systemd unit named `agenticdesk.service`;
- model service named `aura-qwen.service`;
- embedding service named `aura-ai.service`;
- Cloudflare Pages frontend;
- Cloudflare Worker API hostname;
- Cloudflare Tunnel/HTTPS backend origin.

This is the deployment runbook's topology, not a guarantee that every live checkout currently matches it.

### 13.2 Runtime observations from the EC2 investigation

The investigation in this project conversation observed:
- `aura-ai.service` active, with Uvicorn under `/home/ubuntu/aura-ai-server/.venv`, bound to `127.0.0.1:8000`;
- `aura-qwen.service` active, with `llama-server` under `/home/ubuntu/aura-ai-server/llama.cpp/build/bin/llama-server`;
- `agenticdesk.service` active, but its executable path was under `/home/ubuntu/agenticdesk/agenticdesk/.venv`, not the `agenticdesk-merged` working directory used for the source audit;
- a second Uvicorn process was observed under `/home/ubuntu/agenticdesk-merged/agenticdesk/.venv`, bound to `127.0.0.1:8003`.

This means at least two AgenticDesk code directories/process contexts were observed. Do not assume that the service-managed checkout and the separately launched 8003 process contain identical code. Before deployment, verify each process's full command, working directory, systemd unit and upstream Worker origin.

The complete llama-server model-file argument and its `-c` context setting were not visible in the captured terminal output. The owner has identified the intended runtime weights as Dhir 2B Q4_K_M; verify the exact live `-m` path and context flag on the model host before treating them as independently runtime-confirmed.

### 13.3 Cloudflare Worker configuration

The Worker source:
- keeps an explicit `ALLOWED_ORIGINS` set;
- keeps an explicit route regex allowlist;
- allows GET, POST, PUT, DELETE and OPTIONS;
- handles OPTIONS with 204;
- requires `BACKEND_ORIGIN` and `AGENTICDESK_GATEWAY_TOKEN`;
- rejects non-HTTPS backend origins;
- injects the gateway token server-side;
- proxies the request and returns CORS headers.

The Pages origin must exactly match an entry in `ALLOWED_ORIGINS`. A new preview deployment hostname is a different origin. If it is not allowlisted, the Worker returns 403 without `Access-Control-Allow-Origin`, which the browser reports as a CORS error. The deployed Worker and checked-in Worker source must be kept in sync.

### 13.4 Deployment safety

- Keep model and embedding ports private.
- Keep the gateway token and API keys in server-side environment/Worker secrets.
- Persist SQLite data and back it up before migrations.
- Persist uploads if a future version stores original files on disk.
- Deploy reviewed source from a clean worktree rather than pulling into a dirty live checkout.
- Restart only the AgenticDesk service for an AgenticDesk-only release; do not restart model services without a separate reason.
- Verify Worker routes and origin allowlist whenever Pages frontend deployment URLs change.

## 14. Security model and known gaps

Implemented protections:
- shared gateway-token middleware for protected API routes;
- constant-time token comparison via `hmac.compare_digest`;
- Worker-side origin, method and path allowlists;
- HTTPS-only MCP endpoint validation;
- blocking private/non-global IP addresses at MCP URL validation;
- redirect following disabled for MCP requests;
- MCP response size cap;
- pending approval before tool execution;
- tool re-discovery immediately before approved execution;
- rejection path does not call the tool;
- document/web results are labelled untrusted context in chat prompts.

Known gaps:
- shared gateway token is not user authentication, per-user authorization or workspace isolation;
- health/capabilities are intentionally unauthenticated;
- CORS allowlists require operational maintenance;
- DNS rebinding needs stronger mitigation through pinned resolution/network egress rules;
- MCP initialization/session negotiation is incomplete;
- no comprehensive audit-event table is present;
- no multi-tenant authorization boundaries;
- no token-aware context budgeting;
- no prompt-injection-proof tool policy; approval is a human control, not a guarantee that a tool is safe.

## 15. Tests and what they prove

The backend tests cover:
- health and capabilities response shape;
- conversation create/list/read/delete and summary column;
- chat persistence of user and assistant messages using a mocked model call;
- chunker output and overlap behavior;
- rejection of private/HTTP MCP destinations;
- rejection of a pending approval without invoking a tool.

Tests use a temporary SQLite database and monkeypatch the model call for chat. These tests validate selected backend behavior; they do not prove live EC2 model connectivity, production Cloudflare routing, live Tavily results, every MCP server's compatibility, or CareerPilot output quality. Run the suite and frontend build as separate release checks.

## 16. Interview-ready explanations

### "Explain the complete architecture."

"I built a React and TypeScript frontend hosted on Cloudflare Pages. It calls a Cloudflare Worker API gateway, which validates the origin and route, injects a server-side gateway token and forwards the request through the configured HTTPS tunnel to a FastAPI backend on EC2. FastAPI orchestrates SQLite persistence, a private llama.cpp reasoning endpoint serving Dhir 2B, the IBM Granite embedding endpoint, optional Tavily search and user-configured MCP servers. The frontend never receives model or gateway secrets."

### "How does your RAG pipeline work?"

"I accept PDF, DOCX, TXT and Markdown files. I extract PDF text using pypdf, DOCX paragraphs using python-docx, and decode text/Markdown directly. I normalise whitespace and split text into 900-character chunks with 120-character overlap, preferring a whitespace boundary. I embed each chunk using IBM Granite Embedding 97M Multilingual R2, which returns 384-dimensional vectors. I store chunk text and vectors as JSON in SQLite. At query time I embed the question, calculate cosine similarity in Python, sort candidates, and return up to four chunks with score at least 0.18. The retrieved excerpts are inserted into the model context as untrusted references. It is a custom SQLite-backed vector retrieval implementation, not FAISS."

### "How do you manage conversation memory?"

"I persist every turn in SQLite. The model does not receive the entire transcript. It receives the system prompt, the stored summary if available, up to ten previous messages, the current message, and optional RAG/web context. Once the message count reaches 12, and then every eight messages, I ask the model to update a concise factual summary from the previous summary plus up to twenty recent messages. The summary output is capped at 350 tokens and stored up to 5,000 characters. This is a count-based context policy, not a token-aware context manager."

### "Why Granite and not FAISS?"

"Granite is the embedding model; FAISS is a vector-search library. They solve different parts of retrieval. In this AgenticDesk implementation I chose a simple SQLite-backed store and Python cosine scoring to keep the first deployment small and inspectable. That is fine for a small corpus, but I would move to a dedicated vector index and add metadata filtering/reranking as corpus size and latency requirements grow."

### "How does CareerPilot qualify as multi-agent?"

"CareerPilot is a LangGraph StateGraph. An orchestrator converts the user's goal into structured fields and merges saved candidate preferences. Job discovery, profile loading and company research start as sibling branches. Resume/profile analysis feeds skill-gap analysis. Job discovery, skill-gap analysis and company research join before job matching. After matching, resume optimisation, outreach drafting and interview preparation run as parallel output nodes, and a final node merges the result. The nodes share typed state and reducers for events, errors and artifacts. Some nodes are deterministic or skipped when their provider is not connected, and the graph reuses one Dhir endpoint rather than spawning separate models."

### "How does MCP work here?"

"AgenticDesk acts as an MCP client. I register an HTTPS MCP server URL, validate the destination, send tools/list and display the available tools. A proposed call is checked against the discovered tool name and required input fields, then stored as pending. The user sees the exact arguments and approves or rejects it. Only the approval path re-discovers the tool and sends tools/call. The current adapter supports a constrained HTTP JSON-RPC flow, not every MCP transport or initialization/session requirement."

### "Can it explain a GitHub repository today?"

"Not end-to-end yet. The generic MCP client can connect to a compatible MCP server, but the current product does not include GitHub OAuth, a built-in GitHub MCP server, repository traversal/indexing or a codebase-explanation graph. That is the product direction I want to build next: read-only GitHub tools, repository tree/file retrieval, commit-aware indexing, code chunking with path/line metadata and grounded repository Q&A."

### "What are the limitations?"

"The current RAG store is SQLite with brute-force cosine scoring, chunking is character-based, there is no OCR or reranker, the SSE route chunks a completed answer rather than streaming model tokens, context selection is count-based, MCP session negotiation is incomplete, and CareerPilot's job discovery returns unverified web leads. Company research, ATS integrations, semantic job matching, resume-file ingestion into CareerPilot and application submission are not connected. I document these because I want to distinguish what is implemented from what I would build next."

## 17. Source-of-truth files

| Area | File |
|---|---|
| FastAPI app, chat, RAG, SQLite, MCP, approvals, profile and workflow routes | `agenticdesk/backend/app/main.py` |
| LangGraph nodes, shared state, reducers and edges | `agenticdesk/backend/app/careerpilot.py` |
| Backend dependencies | `agenticdesk/backend/requirements.txt` |
| React screens and API client | `agenticdesk/frontend/src/App.tsx` |
| Frontend dependencies | `agenticdesk/frontend/package.json` |
| Cloudflare Worker proxy and allowlists | `agenticdesk/worker/src/index.js` |
| Worker deployment config | `agenticdesk/worker/wrangler.toml` |
| EC2 deployment runbook | `agenticdesk/deploy/EC2_CONNECT.md` |
| Local development and test notes | `agenticdesk/docs/LOCAL_DEVELOPMENT.md` |
| Safe deployment and dirty-checkout warning | `agenticdesk/docs/EC2_SAFE_PULL_AND_DEPLOY.md` |

## 18. External model references

- IBM Granite Embedding 97M Multilingual R2 model card: https://huggingface.co/ibm-granite/granite-embedding-97m-multilingual-r2
- IBM Granite embedding documentation: https://www.ibm.com/granite/docs/models/embedding
- Original Dhīr 2B model: https://huggingface.co/zenteiq/Dhir-2B
- Dhīr 2B GGUF conversion: https://huggingface.co/dassomnath/Dhir-2B-GGUF
- LangGraph documentation: https://docs.langchain.com/oss/python/langgraph/overview
- Model Context Protocol documentation: https://modelcontextprotocol.io/

---

**Documentation maintenance rule:** when implementation changes, update the relevant section here and verify the exact source path/parameter before changing a value. Do not copy deployment defaults into runtime claims without checking the live service.
