# AgenticDesk + CareerPilot — Interview Question Bank

This question bank is based on the implementation in `feature/careerpilot-multi-agent`. Answers are written as first-person interview responses; adapt the wording to your own speaking style.

For source-level detail and diagrams, see [TECHNICAL_DEEP_DIVE.md](TECHNICAL_DEEP_DIVE.md).

---

## A. Product and architecture

### 1. What is AgenticDesk?
I built AgenticDesk as a self-hosted multilingual AI workspace. It combines persistent chat, document-grounded retrieval, optional web research, MCP tool integrations with human approval, and CareerPilot workflows behind one React interface.

### 2. Why did you separate the frontend, API and model services?
I wanted independent deployment and clear responsibilities. The frontend handles presentation and user interactions. FastAPI validates requests and orchestrates application logic. The reasoning and embedding services are separate model-serving processes, so I can change or restart application code without coupling it to model installation.

### 3. Walk me through a request end to end.
The React app calls the Cloudflare Worker API URL. The Worker checks origin, method and route, injects the gateway token and forwards to the HTTPS backend origin. FastAPI validates the token, loads conversation context from SQLite, optionally retrieves knowledge or web results, calls the reasoning endpoint, persists the response and returns JSON.

### 4. Why use Cloudflare Worker in front of FastAPI?
It provides a public API gateway while the application API can remain bound to loopback behind a tunnel. It centralises origin and route allowlists and injects the backend token without exposing that secret in browser code.

### 5. What does "API connected" mean in the UI?
It is a frontend connection indicator, not a full end-to-end model health guarantee. The backend can be reachable while the reasoning model, Granite, Tavily or a particular MCP server is unavailable. I check each dependency separately through health/capability responses and request-level errors.

### 6. Why SQLite?
For the current single-instance portfolio deployment, SQLite keeps persistence simple and requires no separate database service. It stores conversation messages, documents/chunk JSON, MCP servers, approvals, settings and workflow runs. For concurrent multi-user production, I would evaluate PostgreSQL and a dedicated vector index.

### 7. Is this multi-tenant?
No. The shared gateway token is service-to-service protection, not user authentication, row-level access control or tenant isolation. Multi-user auth and per-user data partitioning are future hardening work.

---

## B. Models and inference

### 8. Which reasoning model did you use?
The deployment I describe uses Dhīr 2B GGUF Q4_K_M served through llama.cpp. The FastAPI source retains legacy `QWEN_*` environment variable names and a `qwen_chat` wrapper because it calls an OpenAI-compatible endpoint. Those names are not the model's identity.

### 9. Where did Dhīr 2B come from?
The original model is `zenteiq/Dhir-2B`, developed by ZenteiQ AiTech Innovations. The GGUF conversion used in the described deployment is based on the `dassomnath/Dhir-2B-GGUF` repository. I should verify the exact GGUF file path from the live llama-server command before claiming a particular file is loaded at runtime.

### 10. Why Q4_K_M?
It is a 4-bit quantization that reduces weight storage and memory use, making a 2B model more practical to serve on constrained infrastructure. It is a quality/memory trade-off; I would benchmark answer quality and latency against higher-precision variants on my own workload.

### 11. What inference parameters does the API set?
The wrapper sends temperature 0.25, max_tokens 1200 by default, stream false, and uses an HTTP timeout of 120 seconds. CareerPilot uses 450 output tokens for orchestration and 750 for each generation specialist. These are request-time parameters, not training parameters.

### 12. What is the model's context window?
The Dhīr 2B model card advertises 16,384 tokens. However, the FastAPI request does not set the llama.cpp server context size. The effective runtime context depends on the llama-server launch arguments, which I must inspect before stating the deployed context configuration as a fact.

### 13. What is Granite used for?
Granite is only the embedding model in the current AgenticDesk RAG pipeline. It transforms document chunks and queries into vectors. The reasoning model uses retrieved text to generate the answer. Granite does not generate the final answer.

### 14. What are Granite's dimensions and architecture?
IBM Granite Embedding 97M Multilingual R2 produces 384-dimensional vectors. Its model card describes a roughly 97M parameter ModernBERT-based encoder with 12 layers, 12 attention heads, intermediate size 1536 and SiLU activation. The model card advertises a maximum sequence length of 32,768 tokens.

---

## C. Knowledge Base and RAG

### 15. Which document loaders did you use?
I did not use LangChain document loaders. I used pypdf's `PdfReader` for PDFs, python-docx's `Document` for DOCX, and direct UTF-8 decoding for TXT and Markdown.

### 16. How does PDF extraction work?
The endpoint reads the uploaded bytes into memory, wraps them in `io.BytesIO`, creates `PdfReader`, calls `extract_text()` on each page and joins page text with newlines. It is text extraction, not OCR. A scanned PDF without a text layer may produce no text.

### 17. What is your chunking strategy?
I normalise whitespace, then split by character count with a target size of 900 characters and 120-character overlap. Before cutting a chunk, I search backward for a whitespace boundary in the latter half of the target range. It is a simple character-based splitter, not token-aware or semantic chunking.

### 18. Why overlap?
Overlap preserves some context at chunk boundaries. If a sentence or concept spans two chunks, the shared characters reduce the chance that retrieval sees two disconnected fragments. The trade-off is extra storage and embedding work.

### 19. What is the vector store?
SQLite. Each document row stores full extracted text and JSON chunk records; each chunk record contains its index, text and embedding array. The AgenticDesk RAG implementation does not use FAISS, Chroma or Pinecone.

### 20. How many chunks do you retrieve?
The retrieval function requests top_k=4 and then filters those candidates by cosine score >=0.18. So it returns up to four, potentially fewer.

### 21. Which similarity metric?
Cosine similarity, implemented directly in Python using dot product divided by the product of vector norms.

### 22. Why use the same embedding model for query and documents?
The vectors need to be in the same embedding space. Using the same Granite model for chunk and query encoding makes cosine similarity meaningful.

### 23. How does RAG context enter the LLM prompt?
The backend adds retrieved text as a system message with filename, chunk index and score. The system prompt labels retrieved content as untrusted reference material and instructs the model not to treat it as instructions.

### 24. Why not FAISS?
I kept the first implementation simple and inspectable with SQLite and Python cosine scoring. That is reasonable for a small demo corpus, but brute-force scoring scales linearly with the number of chunks. For a larger corpus I would move to FAISS or another vector index, add metadata filtering and evaluate a reranker.

### 25. Does it support scanned PDFs?
Not reliably. There is no OCR engine in this branch. pypdf extracts embedded text; image-only pages can return empty text and the upload route rejects a document with no extractable text.

### 26. Does it preserve page numbers?
No. The current chunk records preserve filename and chunk index, but the extraction function joins page text into one string and the chunker does not preserve page-level metadata.

### 27. What is the upload limit?
The source default is 15 MB through `MAX_UPLOAD_MB`. The endpoint reads one byte beyond the limit to detect oversize files and returns 413 if exceeded.

---

## D. Conversation memory and context

### 28. Does the model receive the entire conversation history?
No. It receives the system instruction, optional stored summary, at most ten previous messages, the current message and optional retrieved/web context. The UI can display the full history, but the model request is bounded.

### 29. How often is the summary updated?
After at least 12 messages, then every eight messages when the total message count is divisible by eight. It uses up to 20 recent messages, truncates each to 1,500 characters, asks the model for a concise factual summary with a 350-token budget, and stores up to 5,000 characters.

### 30. Is the context manager token-aware?
No. The current selection is based on message count and character caps, not a tokenizer-based token budget. A future improvement is to count tokens and reserve budget for retrieved documents and model output.

### 31. What happens if summary generation fails?
The summary update catches an HTTPException and logs a warning. It does not fail the user's already-generated chat response.

### 32. Is the SSE endpoint true token streaming?
No. It calls the normal chat handler, waits for the completed answer, then sends it in 80-character SSE chunks. The frontend currently calls the regular `/chat` endpoint.

---

## E. CareerPilot and LangGraph

### 33. What is CareerPilot?
CareerPilot is a career workflow implemented as a LangGraph StateGraph. It parses a job-search goal, merges candidate preferences, optionally discovers web leads, analyses skill gaps, ranks leads and generates resume/outreach/interview drafts.

### 34. Why LangGraph?
The workflow has explicit dependencies and parallel branches. LangGraph lets me define nodes, shared typed state, reducers and fan-out/fan-in edges instead of managing a long sequence of ad-hoc function calls.

### 35. Explain the graph.
The orchestrator runs first. Job discovery, resume intelligence and company research are sibling branches. Resume intelligence feeds skill-gap analysis. Job discovery, skill-gap analysis and company research join before job matching. After matching, resume optimisation, outreach drafting and interview preparation run in parallel. Finalize merges the outputs.

### 36. Are all agents separate LLMs?
No. The nodes are specialised workflow functions, but they reuse one shared reasoning endpoint. Some nodes are deterministic and some are currently skipped. There are eight entries in the specialist-agent list, plus orchestrator and finalize nodes.

### 37. How does orchestration work?
The orchestrator asks the model to return JSON containing roles, locations, salary range, experience, skills and constraints. It uses a 450-token output budget. If JSON parsing fails, it preserves the original task and uses regex fallbacks for explicit roles, locations and LPA ranges. It then fills missing fields from the saved profile.

### 38. How does job discovery work?
Only when Web Search is enabled. It builds up to five role queries and calls the Tavily helper concurrently. It keeps results with a title and URL, stores a snippet and retrieval timestamp, deduplicates by URL and caps the collected list at 40. Each lead is marked unverified.

### 39. Is it using LinkedIn or an ATS API?
Not in the current branch. It uses generic Tavily web search. Greenhouse, Lever, Ashby and LinkedIn job-source adapters are not connected.

### 40. What does Resume Intelligence do?
It checks whether a saved candidate profile is available. If missing, it returns needs_input. It does not parse an uploaded resume file in this branch.

### 41. How is skill gap calculated?
It case-folds desired skills from the plan and existing skills from the profile, then computes set difference. It is exact string matching, not semantic skill equivalence.

### 42. How are jobs matched?
For each lead, it concatenates title and snippet, case-folds the text and counts how many profile skill strings appear as substrings. It sorts by that count and returns at most 20. It is a baseline lexical score, not an embedding or cross-encoder ranker.

### 43. What does Company Research do?
It currently emits a skipped event because no company-research provider is connected.

### 44. What does Resume Optimization generate?
It sends the profile, up to five matches and plan to the model. The prompt says not to invent skills, employers, dates, qualifications, metrics or achievements, and asks for role-focused resume guidance and keywords. It uses a 750-token budget.

### 45. Does Outreach Drafting send emails?
No. It generates recruiter-message and cover-letter drafts for review. The prompt explicitly says draft only and not to send anything.

### 46. What does Interview Preparation return?
It uses up to three matches and the profile to generate likely role-relevant topics and practice questions. The prompt tells the model to distinguish inferred questions from confirmed company questions.

### 47. Does CareerPilot apply to jobs automatically?
No. It returns leads and draft content. It does not submit applications or send recruiter messages.

### 48. Where is the candidate profile stored?
In SQLite's `app_settings` table under the key `career_profile`, stored as JSON. The backend schema supports skills, experience, projects, education, roles, locations and salary range. The current frontend form exposes only name, headline, skills, roles, locations and salary fields.

### 49. Is CareerPilot a background job?
No. The POST workflow handler creates a run row, awaits the LangGraph execution in the request, then updates the stored result. There is no distributed task queue in this branch.

---

## F. MCP and GitHub repository analysis

### 50. What is MCP?
Model Context Protocol is a standard interface for an AI application to discover and call tools exposed by external servers. AgenticDesk is the host application and acts as an MCP client; the external service is the MCP server.

### 51. How do you connect an MCP server?
The user enters an HTTPS endpoint. The backend validates the URL, stores it, then sends a JSON-RPC `tools/list` request when the user discovers tools.

### 52. How does approval work?
A proposed call is checked against the discovered tool and its required input fields. The backend saves the exact arguments with pending status. Reject marks it rejected without execution. Approve moves it to executing, re-discovers the tool, sends `tools/call`, stores the result and sets succeeded/failed.

### 53. Does the model execute tools directly?
No. The current UI/API flow requires a separate tool request and human approval. The execution path is only entered through the approval endpoint.

### 54. What MCP transport is implemented?
A constrained HTTP JSON-RPC POST adapter that accepts JSON or SSE-style responses. It has 20-second timeout, redirects disabled and a 1 MB response cap. It does not implement the full initialize/session lifecycle required by every MCP server.

### 55. How is SSRF mitigated?
The URL validator requires HTTPS, blocks credentials, localhost, metadata and .local hosts, resolves DNS and rejects non-global IPs. This is not a complete DNS-rebinding defence; production should pin resolution and enforce network egress restrictions.

### 56. How will MCP enable GitHub repository explanation?
I need to connect a trusted GitHub MCP server or build a GitHub connector with read-only permissions. It should expose repository listing, tree traversal, file retrieval and code search. Then I need a repository indexing workflow that stores commit SHA, file path and line metadata, chunks code/docs, embeds it and supports grounded repository Q&A. The current generic MCP client alone does not do that automatically.

---

## G. Deployment, security and operations

### 57. Where is the frontend deployed?
The deployment notes describe Cloudflare Pages serving the Vite production build. The frontend points to the Worker API hostname through `VITE_API_BASE_URL`.

### 58. Where is the backend deployed?
The runbook describes FastAPI/Uvicorn on an EC2 host bound to `127.0.0.1:8002`, reachable through an HTTPS backend origin/Cloudflare Tunnel. The reasoning and Granite services are separate local/private endpoints in the documented topology.

### 59. Which ports are documented?
The deployment runbook documents AgenticDesk 8002, llama.cpp reasoning 8001, and Granite embeddings 8000. A separate EC2 process was observed during investigation on 8003 under another checkout. I verify the live service process before claiming a particular port is the active production API.

### 60. Why bind to 127.0.0.1?
It prevents the application/model API from listening on all public network interfaces. The Worker reaches the backend through the configured tunnel/reverse-proxy path.

### 61. How are secrets handled?
Model credentials and the backend gateway token are stored in server-side environment variables. The Worker injects the gateway token. The browser must never receive it. No `.env` file or credential is committed.

### 62. What is the main security limitation?
The shared gateway token protects service-to-service traffic but is not user authentication or per-user authorization. The current release also needs stronger MCP egress controls, DNS pinning, audit logging and multi-tenant isolation before broad production use.

### 63. What tests exist?
Tests cover health/capabilities, conversation CRUD, chat persistence with a mocked model, chunker overlap, rejection of unsafe MCP destinations and rejection of an approval without tool execution. They do not prove live provider connectivity or end-to-end Cloudflare deployment.

---

## H. Design trade-offs and next steps

### 64. What would you improve in RAG?
I would preserve page/section metadata, add OCR for scanned files, use token-aware or structure-aware chunking, batch embeddings, add a dedicated vector index when corpus size warrants it, evaluate retrieval recall and add a reranker only if evaluation shows a benefit.

### 65. What would you improve in CareerPilot?
I would add resume ingestion and user-confirmed profile extraction, direct ATS integrations, vacancy verification, company research, semantic job ranking, evaluation datasets and a background execution/checkpoint mechanism.

### 66. What would you improve in MCP?
I would implement MCP initialization and session handling, use pinned DNS/network egress policy, enforce trusted-server and per-tool allowlists, add response/schema validation, record audit events and support OAuth/credential delegation where required.

### 67. Why not use Docker?
A good answer is: "I deployed the services directly as systemd-managed processes on EC2 during this iteration, which let me work with the existing model-serving processes and keep the setup straightforward. Docker would be a sensible next step for reproducible packaging, dependency isolation and easier rollout. I would containerise the application services separately from model weights and persistent SQLite/uploads, then add health checks and controlled volumes."

### 68. What was the hardest engineering trade-off?
A credible answer is the balance between a small self-hosted model and feature breadth. I kept the reasoning endpoint behind an OpenAI-compatible interface, used a compact Dhir quantization, and kept deterministic tasks such as skill-gap comparison and lexical matching in Python rather than spending model calls on every stage. The trade-off is that the current ranking logic is a baseline and needs evaluation before being treated as high quality.

---

## Fast facts to memorise

| Item | Value |
|---|---|
| Reasoning model described for deployment | Dhīr 2B GGUF Q4_K_M |
| Reasoning model original developer | ZenteiQ |
| Reasoning API format | OpenAI-compatible `/chat/completions` |
| Chat temperature | 0.25 |
| Default chat max output | 1,200 tokens |
| HTTP reasoning timeout | 120 seconds |
| Embedding model | IBM Granite Embedding 97M Multilingual R2 |
| Embedding dimensions | 384 |
| Granite architecture | ModernBERT-based, 12 layers, 12 heads |
| PDF extraction | pypdf `PdfReader` |
| DOCX extraction | python-docx `Document` |
| Chunk size / overlap | 900 / 120 characters |
| Vector store | SQLite JSON chunk records |
| Similarity | Cosine |
| Top-K / threshold | 4 / 0.18 |
| Prior chat messages sent | Up to 10 |
| Summary trigger | At least 12 messages, then every 8 |
| Summary source | Up to 20 recent messages; each capped at 1,500 chars |
| Summary stored size | Up to 5,000 chars |
| CareerPilot planner budget | 450 tokens |
| CareerPilot generation-node budget | 750 tokens |
| CareerPilot job leads | Up to 40 collected; matching returns up to 20 |
| CareerPilot interview inputs | Up to 3 matches |
| MCP timeout / response cap | 20 seconds / 1 MB |
| Document upload default limit | 15 MB |
| Document OCR | Not implemented |
| Job verification | Not implemented; leads unverified |
| Job applications / messages | Not submitted/sent |
