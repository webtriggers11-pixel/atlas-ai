# Atlas AI — Interview Study Guide (V2)

Everything an interviewer can ask about this project, in study order.

**How each topic is organised**
- **Theory** — what the concept is, in plain English
- **In Atlas** — where it is used, with the file to open
- **Q&A** — likely questions, with answers you can say out loud
- **Trap** — the follow-up that catches people out

**Rule:** every number in this guide was measured in this project. Never round a number up in an
interview. An honest 78–84% with a method behind it beats a made-up 95%.

> The older `CONCEPTS_AND_INTERVIEW_PREP.md` covers V1 (the topic explorer). Parts of it are
> outdated: we do **not** use Alembic. Use this file for interviews.

---

## 0. Start here

### 0.1 The 60-second pitch (memorise this)

> "Atlas AI checks a document against what it should contain. You give it a checklist — a
> requirements spec, a job description, a contract-review checklist — and the document. It
> extracts the requirements, lets a human review them, then for each one retrieves the most
> relevant passages with vector search and asks an LLM to classify it as covered, partial,
> missing or in conflict. The key design choice is that every verdict must cite a quote, and
> code verifies that quote word-for-word against the source, so the model can't invent
> evidence. I built an evaluation harness on labelled data: 100% retrieval recall@4 and
> 78–84% classification accuracy, with zero false 'covered' results. On top of that there's a
> tool-calling chat, a bounded agent that re-checks uncertain findings, reports, and
> multi-user security. Stack: FastAPI, Postgres with pgvector, Celery and Redis, Groq, Gemini
> or local Ollama, and React."

### 0.2 Architecture (draw this on a whiteboard)

```
 Browser (React + TanStack Query)
     │  HTTPS, JWT in Authorization header
     ▼
 FastAPI  ──── auth / rate limit / ownership checks
     │
     ├── Postgres 16 + pgvector ── projects, documents, chunks(+embedding), requirements,
     │                              runs, findings, evidence, llm_calls, agent_traces, users
     ├── Redis ── Celery broker + rate-limit counters
     │
     └── Celery worker ── ingestion (parse → chunk → embed)
                          extraction (LLM → requirements)
                          analysis   (retrieve → classify → verify)
                          investigation (agent)
                               │
                               ▼
                        llm.py (the ONLY file that talks to Groq / Gemini / Ollama)
```

### 0.3 One request end to end (be able to narrate this)

1. **Upload.** Check the file type with magic bytes, store the file under a UUID path, and
   queue a Celery task.
2. **Ingestion.** Extract the text (PDF/DOCX/TXT), remove repeated headers and footers, split it
   into sentence-aware chunks of about 180 words, embed each chunk (384-dim MiniLM), and store
   the embeddings in pgvector.
3. **Extraction.** The LLM turns the reference document into atomic requirements
   (JSON → Pydantic). Duplicates are removed by hash and by cosine similarity of 0.93 or more.
   A human reviews the list.
4. **Analysis.** For each requirement, find the top 4 chunks from the "existing" documents. If
   the inputs are unchanged, reuse the cached verdict. Otherwise send batches of 4 requirements
   to the LLM. Each answer gives a status, a confidence and quotes.
5. **Guardrails.** Check every quote against its chunk (exact match after normalisation, else
   a 90% fuzzy match). A "covered" verdict with no verified quote becomes "unclear". "Missing"
   while similar text exists also becomes "unclear".
6. **Results.** Findings with evidence, a report, PDF/CSV/MD exports, and a diff against the
   previous run.

### 0.4 Numbers cheat sheet

| Fact | Value |
|---|---|
| Evaluation sets | 3 hand-labelled document pairs, 32 requirements |
| Retrieval recall@4 | 100% (MRR 0.95) |
| Classification accuracy | 78–84% (±6 points run-to-run variance) |
| False "covered" | 0% |
| False "missing" | 8% |
| Embedding model | all-MiniLM-L6-v2, 384 dims, reads 256 tokens |
| Chunk size | ~180 words, sentence-aware, small overlap |
| Evidence per requirement | top 4 chunks (EVIDENCE_K=4) |
| Requirements per LLM call | 4 |
| Quote verification | exact after normalisation, else ≥ 90% fuzzy |
| Agent budget | max 6 tool steps |
| Rate limit | 20 LLM calls/min per user (configurable) |
| Tests | 140 (pytest) |

---

## Study plan

| Priority | Topics | Why |
|---|---|---|
| **Must know (week 1)** | 1 FastAPI, 2 Databases, 4 RAG, 5 LLM engineering, 7 Evaluation, 9 Security | Asked in almost every AI-backend interview |
| **Should know (week 2)** | 3 Embeddings & vector search, 6 Tool calling & agents, 8 Reliability, 10 Background jobs | Shows depth |
| **Good to know (week 3)** | 11 Deployment, 12 Frontend basics, 13 System design, 14 Stories | Senior follow-ups and behavioural rounds |

**Daily routine:** read one topic, open the file it points to, then answer its Q&A out loud
without looking. If you can't explain it simply, read the code again.

---

## 1. Python & FastAPI

**Theory**
- **FastAPI** is a Python web framework built on Starlette (HTTP) and Pydantic (validation). It
  generates OpenAPI docs automatically.
- **`async def` vs `def`.** FastAPI runs `async def` endpoints on the event loop and plain `def`
  endpoints in a thread pool. Blocking code (sync DB drivers, CPU work) must not go inside
  `async def`, or it freezes every request.
- **Dependency injection (`Depends`)** shares logic such as the DB session, auth or rate limits.
  A dependency on a router applies to every route in it.
- **Middleware** runs around every request, e.g. to add security headers.
- **`contextvars`** hold a value per request (for example "current user id"). They are safe
  with async and threads, unlike global variables.

**In Atlas**
- Routes: `app/api/v1/*.py`. Auth and rate limit are applied as router dependencies in
  `app/api/v1/__init__.py`.
- `app/core/security.py`:
  - `authenticate` is **async on purpose**. A sync dependency runs in a worker thread, so a
    contextvar it sets wouldn't reach the endpoint.
  - `current_user_id` is a contextvar.
- Business logic lives in `app/services/`. Routes stay thin.

**Q&A**

Q: Why FastAPI over Flask or Django?
A: Type-hint based validation through Pydantic, automatic OpenAPI docs, async support, and
dependency injection that makes auth and DB sessions clean. Django would bring an ORM and admin
I don't need. Flask needs plugins for validation and docs.

Q: What happens if you call a blocking function inside an `async def` endpoint?
A: It blocks the event loop, so every other request waits. Either make the endpoint a plain
`def` (FastAPI runs it in a thread pool) or move the work to a background worker. Our LLM calls
are slow, so long jobs go to Celery.

Q: How do you apply authentication to all routes without repeating it?
A: As a router-level dependency: `APIRouter(dependencies=[Depends(authenticate)])`. Public
routes such as `/health` and `/auth/status` sit on a different router.

**Trap:** "Is a contextvar just a global?" No. Each request (each async task) gets its own copy,
so two users' requests never see each other's user id.

---

## 2. Databases — Postgres, SQLAlchemy 2, migrations

**Theory**
- **Transactions** are all-or-nothing groups of statements (ACID). A **savepoint** is a
  transaction inside a transaction.
- **Foreign keys** are enforced by the database for every writer. `ON DELETE CASCADE` deletes
  child rows atomically.
- **Indexes:**
  - B-tree for equality and range lookups
  - GIN for full-text search (`tsvector`)
  - HNSW for vector search
- **Locks:** `ALTER TABLE` needs an exclusive lock. While it waits, *every* later query on that
  table queues behind it.
- **N+1 query problem:** loading a list, then running one extra query per row. Fix it with
  joins, eager loading or aggregate queries.

**In Atlas**
- **Our own migration system** (`backend/migrations/`), not Alembic. It reads the live schema,
  compares it with the SQLAlchemy models, and generates SQL in a safe order:
  extensions → tables (parent first) → columns → indexes.
  - Drops are opt-in only (`MIGRATIONS_ALLOW_DROPS`).
  - I fixed a bug where every `TIMESTAMPTZ` column generated a pointless ALTER on every run.
  - Decision record: ADR-001.
- Status columns are `TEXT` + a `CHECK` constraint, not Postgres ENUMs, so adding a value is a
  single statement.
- **Test isolation:** each test runs in an outer transaction that is rolled back. The session
  uses `join_transaction_mode="create_savepoint"`, so the code's own `commit()` doesn't persist
  anything. Tests refuse to run unless the DB name ends in `-test`.
- **Safety timeouts:**
  - `lock_timeout` for migrations
  - `idle_in_transaction_session_timeout`
  - `pool_pre_ping`

**Q&A**

Q: Why foreign keys if the ORM has relationships?
A: ORM cascades only run when deletes go through the ORM. A database FK protects data from every
writer — scripts, raw SQL, other services. The production DB I inherited had zero FKs, and adding
them exposed a real v1 delete-order bug.

Q: How does your migration system work, and what's the danger?
A: It reflects the live schema, diffs it against the model metadata and generates DDL. The danger
is renames: a diff sees "drop column + add column" and deletes data. So drops are never generated
unless explicitly allowed, and the SQL file is reviewed before it's applied.

Q: Why did you keep a custom migration system instead of Alembic?
A: The project already had one, and production depended on it. Swapping tools mid-project
carries risk and gains no feature. I extended it (FKs, extensions, vector types, generated
columns) and fixed its bugs, and documented the decision in an ADR.

Q: How do you test code that calls `commit()` without polluting the DB?
A: An outer transaction per test, with the session joined through savepoints. The code's
`commit()` only releases a savepoint, and the outer transaction is rolled back at the end.

Q: Why can a migration take a site down?
A: `ALTER TABLE` waits for an exclusive lock, and while it waits all new queries on that table
queue behind it, reads included. A `lock_timeout` makes it fail fast instead of freezing the app.

**Trap:** "CHECK constraint or ENUM?" ENUMs are type-safe, but changing them in migrations is
awkward. CHECK + TEXT is one statement to change. Say you chose ease of change.

---

## 3. Embeddings & vector search

**Theory**
- An **embedding** is a list of numbers (a vector) representing meaning. Similar meanings land
  close together. "Session credential validity" and "access tokens expire after 15 minutes" share
  no words but have close vectors.
- **Cosine similarity** measures the angle between vectors. For normalised vectors, cosine and
  dot product rank results the same way.
- **ANN (approximate nearest neighbour) indexes:**
  - **HNSW** builds a layered graph. It's fast with good recall, needs no training step, and
    handles inserts well, but it uses more memory and is slower to build.
  - **IVFFlat** clusters vectors into lists. It's quicker to build, but it needs existing data to
    train on, and recall depends on the `probes` setting.
- **Filtered ANN gotcha:** the index finds candidates first and the WHERE filter runs after, so a
  selective filter can return fewer than k results.

**In Atlas**
- all-MiniLM-L6-v2 runs locally on CPU and produces 384 dimensions. It is stored in
  `doc_chunks.embedding VECTOR(384)` with an HNSW index (`vector_cosine_ops`).
- **Chunk size comes from the model's limit.** MiniLM reads 256 tokens (about 190 words) and
  silently truncates the rest. V1 used 500-word chunks, so about 60% of every chunk was never
  embedded. V2 uses chunks of about 180 words.
- The section title is prepended before embedding (e.g. "Authentication: …") so chunks carry
  their context.
- `SET LOCAL hnsw.ef_search = 100` gives more candidates before filtering.
- Code: `services/embedding_service.py`, `services/retrieval.py`, `services/chunking.py`.

**Q&A**

Q: Why pgvector instead of Pinecone or Weaviate?
A: The vectors live next to the relational data, so one SQL query can filter by project and
role, join, and rank inside a transaction. At this scale HNSW in Postgres is fast enough, and it's
one less service to run, secure and pay for.

Q: How did you choose the chunk size?
A: From the embedding model's input limit. MiniLM truncates after 256 tokens, so larger chunks
silently lose text. I use about 180 words, split on sentence boundaries so quotes stay intact,
with a small overlap and a hard break at each section change.

Q: HNSW or IVFFlat?
A: HNSW. Documents arrive one at a time, HNSW needs no training step, and it gives better
speed and recall. The cost is memory and build time, which is fine at our size.

**Trap:** "What if one tenant's filter is very selective?" Name the problem (post-filtering), the
mitigation used (higher `ef_search`), and the options at scale: partial or partitioned indexes per
tenant, or pgvector's iterative index scans (0.8+).

---

## 4. RAG (Retrieval-Augmented Generation)

**Theory**
- **RAG** retrieves relevant passages first, then gives only those to the LLM. The model answers
  from the evidence instead of from memory.
- **RAG vs long context vs fine-tuning:**
  - **Long context** costs more, gets less accurate as the input grows, and can't point to the
    exact passage it used.
  - **Fine-tuning** teaches style or format, not the facts in a document uploaded five minutes ago.
  - **RAG** stays current, is cheap, and can cite its sources.
- **Hybrid search** combines vector search with keyword search (BM25 / Postgres full-text).
- **Reciprocal Rank Fusion (RRF)** merges ranked lists by giving each item `1/(k + rank)` per list
  and summing (k ≈ 60). It uses only ranks, so no score calibration is needed.
- **Query rewriting:** an LLM writes alternative phrasings of the query to widen recall.

**In Atlas**
- Pipeline: `services/analysis_service.py`.
- **Hybrid search and query rewriting are built but switched off by default.** On my labelled
  set, hybrid lowered recall@1 from 92% to 88%, and rewriting lowered it to 85%. They stay
  behind a config flag, with the evidence documented.
- **The cache key** is a sha256 of the requirement text, the evidence chunk ids, the prompt
  version, the model and the preset. Change any input and the key changes, so no invalidation
  logic is needed.

**Q&A**

Q: Why RAG here and not just paste the whole document into the model?
A: Free-tier token limits are small, long contexts cost more and lose accuracy, and I need exact
citations. Retrieval narrows the input to the four most relevant passages, and every quote is then
verified against them.

Q: You built hybrid search and didn't use it. Why?
A: The evaluation said it was worse on my data. I kept the code behind a flag and didn't tune
its weights on the same small set I report on, because that would overfit to the test set.

Q: How does your cache stay correct?
A: The key hashes every input that can change the answer. Edit one requirement and only that one
is re-classified. In a test, the second run made zero LLM calls.

**Trap:** "Is your retrieval the bottleneck?" No. Recall@4 is 100%, so the right passage is always
retrieved, and the remaining errors come from the classification step. Knowing *which stage*
fails tells you what to fix.

---

## 5. LLM engineering

**Theory**
- **Tokens** are word pieces. Limits are counted in tokens: context window, max output, and rate
  limits in tokens per minute or per day.
- **Temperature** controls randomness. Even at low temperature, outputs vary between runs.
- **Structured output:** ask for JSON (JSON mode), then validate it against a schema (Pydantic).
- **Few-shot prompting** includes worked examples in the prompt to show the expected format.
- **Hallucination** is confident output that isn't supported by the input. You can't prompt it
  away completely; you verify outputs in code.
- **Prompt injection** is text inside the input that tries to give the model new instructions.

**In Atlas** (`app/llm.py` — the only file that talks to LLM providers)
- `_structured_call`: JSON mode → extract the JSON → Pydantic validation → **one retry that tells
  the model the exact validation error** → then try the other provider → a typed error.
- **Item-level validation:** one bad item in a list no longer throws away the other three results.
- **Prompt versions** (`PROMPT_VERSIONS`) are stored with results, so every evaluation number is
  tied to the prompt that produced it.
- **Classification prompt v2:** an ordered decision list (conflict → covered → partial → missing
  → unclear) plus a rule, written after error analysis: never answer "missing" when an excerpt
  discusses the same feature.
- **Evidence verifier** (`services/evidence_verifier.py`): the stored quote is always the
  *source* text, never the model's wording.
- Document text is wrapped in tags and marked as untrusted data.

**Q&A**

Q: Why do small or free models need JSON mode, validation and a retry?
A: They wrap JSON in prose, cut it off, or drift from the schema. JSON mode constrains the
output, Pydantic catches schema errors, and one retry that quotes the exact error usually fixes
it. After that I fall back to the other provider, and only then fail with a typed error, so the
job degrades to partial results instead of crashing.

Q: How do you stop the model from inventing evidence?
A: It must quote the excerpt it relies on. Code then searches that excerpt for the quote — exact
first, then a 90% fuzzy match. Unverifiable quotes are dropped, and a "covered" verdict with no
surviving quote is downgraded to "unclear". The user only ever sees text copied from their own
document.

Q: What can't your guardrails catch?
A: The explanation prose. In one run the model wrote "including OpenAI" next to a correct,
verified quote. Quotes are verified; free-text explanations are not. That's a known limitation.

Q: Your prompt change lowered accuracy from 78% to 72%. Why keep it?
A: The drop wasn't the prompt. One batch returned malformed JSON, which made four requirements
"unclear". Separating "wrong answer" from "no answer" showed v2 halved false-missing results.
The real fix was in the reliability layer, after which accuracy reached 84%.

**Trap:** "Did you fine-tune?" No. Prompting, retrieval, verification and evaluation were the
right tools for this problem and data size. Fine-tuning needs a lot of labelled data and fixes a
different problem.

---

## 6. Tool calling & agents

**Theory**
- **Tool (function) calling:** you describe functions with JSON schemas, the model replies with
  "call function X with these arguments", your code runs it and sends the result back, and the
  loop repeats until the model answers.
- An **agent** is that loop with a goal. The dangers are infinite loops, growing cost, wrong
  actions, and prompt injection through tool results.
- **Context growth:** every step re-sends the whole conversation, so token use grows with each
  tool result.

**In Atlas**
- **Native function calling for three providers** in `llm.py`:
  - OpenAI-style tool format for Groq and Ollama
  - `functionDeclarations` for Gemini
  - Gemini's `raw_parts` are echoed back unchanged
- **Tool loop:** `services/tool_loop.py`.
  - Bounded: maximum 6 tool calls, plus a time budget.
  - A "finish" tool ends the loop with a validated answer.
  - **Context trimming:** older tool results are cut to 400 characters; the newest two stay in full.
  - When the budget runs out, a final call with no tools forces an answer.
- **Chat (Ask tab):** `services/chat_service.py` has five read-only tools: overview, list findings,
  get requirement, search documents, get chunk. The project id is **bound on the server**, so
  the model can't ask about another project.
- **Investigator agent:** `services/investigator.py`. Every step is stored in `agent_traces` for
  debugging.
- **Asymmetric authority:** the agent may only change a finding when it brings a quote the
  server verifies. A verdict of "it's absent" is recorded as "kept" and not applied.

**Q&A**

Q: How does function calling actually work?
A: I send the tool schemas with the messages. The model returns a tool call with JSON arguments
instead of text. My code validates the arguments, runs the function and sends the result back as
a tool message. The model never executes anything — my code does, and only the functions I chose
to expose.

Q: How do you keep an agent safe?
A: Read-only tools scoped on the server, a step and time budget, validated arguments, trimmed
context, a forced final answer, and a full trace. Most importantly, it can't change data without
evidence the server verifies.

Q: Your agent made results worse. What did you do?
A: In testing it downgraded a correct "partial" to "missing". The insight: a claim that something
*exists* can be verified (the quote is in the document); a claim that it's *absent* can't. So I
gave it one-way authority — it can change a finding only by bringing verified evidence, and
"it's missing" verdicts are logged but not applied.

Q: Why did the agent hit rate limits when single calls didn't?
A: Every step re-sends the growing conversation, so tokens per minute compound. I compacted tool
outputs, trimmed older results, and cut steps from 8 to 6, which brought a typical investigation
to about 5,000–6,000 tokens.

**Trap:** "Did the agent improve accuracy?" Honest answer: the before/after evaluation is built,
but it couldn't run fully because the free-tier quota ran out. I claim it's *safe by design*, not
measured to be better.

---

## 7. Evaluation

**Theory**
- Evaluate **each stage separately**:
  - **Retrieval:** recall@k (is the right passage in the top k?) and MRR (how high does it rank?)
  - **Generation:** accuracy, the confusion matrix, and grounding (are the quotes real?)
- Pick the **business metric** that matters most. Here, a false "covered" is the worst error,
  because a gap gets hidden.
- **Variance:** LLM output changes between runs, so compare configurations over several runs.
- **Overfitting to the test set:** tuning on the same data you report on makes the numbers
  meaningless.

**In Atlas**
- `backend/eval/`: 3 hand-labelled pairs, 32 requirements (payments API, clinic portal,
  resume vs JD).
- **Hard cases on purpose:**
  - paraphrases and unit conversion (900 s = 15 min)
  - evidence inside tables
  - conflicts
  - "missing" requirements sitting next to related text
  - a prompt-injection line
- Run with `python -m eval.run_eval --label X [--retrieval-only] [--investigate]`. Results go to
  `idea-atlas-docs/v2/EVAL_RESULTS.md`.

**Q&A**

Q: How do you evaluate a RAG system?
A: Stage by stage. For retrieval: is the labelled evidence in the top k? For classification: is
the verdict right, and are the quotes real and in the right place? Plus the one metric the
business cares about most, and cost and latency. Every change is compared against the same fixed
labelled set.

Q: 78–84% — is that good enough?
A: For a first-pass review tool, yes, because every finding shows its quote, so a person can
check it in seconds — and false "covered" is 0%, so gaps aren't hidden. I'd never claim it
replaces a reviewer.

Q: What did error analysis teach you?
A: In the first baseline, 6 of the 9 errors were rate-limit failures, not wrong answers. Without
breaking errors down by cause, I would have tuned prompts to fix an infrastructure problem.

**Trap:** "32 requirements is tiny." Agree. It's enough to catch regressions and compare designs,
not to make strong statistical claims. That's why I report a range and note the ±6-point variance.

---

## 8. Reliability — rate limits, retries, fallback

**Theory**
- **Retry with exponential backoff and jitter:** wait longer after each failure, with a random
  offset so many clients don't retry at the same moment.
- **Circuit breaker:** stop calling a failing service for a while instead of hammering it.
- **Only retry errors that can recover:** 429 and 503 can. 400 and 401 can't — fail them
  immediately.
- **Time budget:** cap the total time spent retrying (short for users, longer for background jobs).

**In Atlas** (`llm.py`)
- **Typed errors:**
  - `RateLimited` carries the provider's retry-after.
  - `ProviderUnavailable` covers timeouts and 5xx errors.
  - `BadGeneration` is Groq's `json_validate_failed`: the model's output was bad, but the
    provider is healthy.
- **Per-provider cooldown** (a small circuit breaker), with an immediate switch to the other
  provider. Sleep only when every provider is cooling down. Budgets: 20 s for interactive
  requests, 150 s for background jobs.
- **Daily quota detection:** Gemini's "PerDay" / Groq's "TPD" errors trigger a 1-hour cooldown,
  not 60 s. Before this fix, the agent wasted 123 s retrying a provider that couldn't recover that
  day.
- **The `llm_calls` table** logs every attempt: provider, model, task, prompt version, status,
  latency and tokens.

**Q&A**

Q: How do you handle LLM rate limits?
A: As typed, retryable errors that carry the provider's retry-after. That provider goes on a
cooldown, I switch to the other provider immediately, and I only sleep when every provider is
cooling — with jitter, inside a time budget that differs for interactive and background work.
Non-transient errors are never retried.

Q: What's the difference between a per-minute and a daily limit, and why does it matter?
A: A per-minute limit recovers in seconds, so a short wait is right. A daily quota won't recover
until tomorrow, so retrying every minute just wastes time. I detect daily quotas from the error
body and skip that provider for an hour, so the request fails fast with a clear message or goes
to the other provider.

**Trap:** "What about many API processes sharing one limit?" Cooldowns are per process today.
At scale I'd keep them in Redis, like the rate-limit counters, so all workers share them.

---

## 9. Security

**Theory**
- **Authentication** (who are you?) vs **authorisation** (what are you allowed to do?).
- **Password hashing:** bcrypt is salted and deliberately slow. Never store passwords, and never
  use a fast hash like SHA-256 for them.
- **JWT:** a signed token (header.payload.signature) that the server can verify without storing
  sessions. Pin the algorithm, otherwise `alg: none` tricks are possible. Expiry matters because
  a JWT can't easily be revoked.
- **IDOR** (insecure direct object reference): changing an id in a URL to read someone else's
  data. The fix is an ownership check on every lookup.
- **CORS:** the browser rule for which websites may call your API with JavaScript. It does not
  protect against curl or Postman.
- **Rate limiting:** a fixed window is simple but allows bursts at the window edge; a sliding
  window or token bucket is smoother.
- **X-Forwarded-For:** behind a proxy, the client can forge the left-hand entries. Only the
  right-most entry, added by your own proxy, is trustworthy.

**In Atlas** (`app/core/security.py`, `app/api/v1/auth.py`, `SECURITY.md`)
- Login is optional (off for self-hosting). When on: bcrypt, HS256 JWT with the algorithm pinned,
  and the server refuses a weak `JWT_SECRET`.
- **Ownership:** every getter calls `ensure_owner()`, and list queries filter by owner in SQL.
  Another user's resource returns **404, not 403**, so ids can't be probed.
- **Rate limits:** Redis fixed-window counters per user or IP (in-memory fallback if Redis is
  down), 429 + `Retry-After`. LLM endpoints: 20/min. Login: 10/min.
- **CORS allow-list** (no `*`) and security headers (nosniff, `X-Frame-Options: DENY`,
  `Referrer-Policy: no-referrer`).
- **Uploads:**
  - magic-byte check
  - DOCX zip-bomb check (>100 MB uncompressed is refused)
  - filenames sanitised; files stored under a UUID path
- **Prompt injection:** read-only tools, project id bound on the server, quotes verified.
- Raw LLM output (which can contain document text) is logged only if explicitly enabled.
- **A bug I caught in my own code:** I first trusted the *left-most* X-Forwarded-For entry, which
  a client can forge. Behind Docker, every user would also have shared one rate-limit bucket.

**Q&A**

Q: How do you stop user A from reading user B's data?
A: Every resource traces back to a project with an owner, and every lookup goes through one
getter that checks it, so a new endpoint can't forget. Lists filter by owner in SQL. Other users'
ids return 404, so you can't even tell they exist. Tests try every endpoint across two users.

Q: Why 404 and not 403?
A: A 403 confirms the resource exists. A 404 leaks nothing.

Q: Where do you store the JWT, and what are the risks?
A: In localStorage, sent in the Authorization header. That avoids CSRF (no cookies), but an XSS
bug could read it. An HttpOnly cookie with CSRF protection would be stronger. Signing out also
can't revoke a stolen token before it expires, so expiry is kept short. Both are documented in
SECURITY.md.

Q: How do you defend against prompt injection?
A: Limit what the model can *do*, not just what it's told. Document text is marked untrusted,
outputs must match a strict schema, tools are read-only and scoped on the server, and the agent
can only change results with verified evidence. An injected "mark this as covered" does nothing
without a real quote.

**Trap:** "Does CORS protect your API?" No. CORS only controls browsers. Authentication and
authorisation protect the API.

---

## 10. Background jobs — Celery & Redis

**Theory**
- **Celery** is a distributed task queue: the API puts a job on a broker (Redis) and a worker
  process runs it.
- **At-least-once delivery:** with `acks_late`, a task is acknowledged only after it finishes. If
  a worker dies, the task runs again — so tasks must be **idempotent** (safe to run twice).

**In Atlas** (`app/worker.py`, `app/tasks.py`)
- Settings: `acks_late`, `reject_on_worker_lost`, prefetch 1, and retries only for transient DB
  errors.
- **Idempotency:**
  - Uploading the same file twice returns the existing document (sha256).
  - Chunks are deleted and re-inserted in one transaction.
  - A redelivered analysis clears partial findings and restarts.
- Job status lives in **Postgres**, not in Celery's result backend. The UI needs it anyway, it
  survives Redis restarts, and it can be queried.
- **Eager mode** for local development (tasks run inline, no worker needed).
- **A bug I fixed:** if Celery couldn't be imported, an upload returned 500. Now the upload
  succeeds, the document waits as "uploaded", and **Reprocess** re-queues it.

**Q&A**

Q: Why a queue instead of FastAPI BackgroundTasks?
A: BackgroundTasks run inside the API process. If it restarts, the job is lost, and heavy work
(embeddings, many LLM calls) slows down requests. Celery runs in separate workers, survives
restarts through redelivery, and scales independently.

Q: What does at-least-once mean for your code?
A: A task can run twice, so every task must be safe to repeat: skip work that's already done, and
replace data instead of appending to it.

---

## 11. Deployment & DevOps

**Theory**
- **Docker images** bundle code and dependencies. **Compose** runs several services together.
- **Liveness vs readiness:** liveness asks "is the process alive?" (restart it if not).
  Readiness asks "can it serve traffic now?" (are the DB and dependencies up?).
- A **reverse proxy** (nginx) terminates TLS and forwards requests to the app.

**In Atlas**
- `docker-compose.prod.yml` runs backend, worker, Redis and frontend. The API is bound to
  127.0.0.1 so only nginx can reach it.
- `/health` is the liveness check. `/health/ready` checks the DB and the pgvector extension.
- **Image size:** CPU-only PyTorch, and the embedding model is baked into the image, so the first
  request doesn't download it.
- `deploy.sh <branch>` pulls, rebuilds, and checks readiness.
- **Python version check:** production runs 3.11 and development 3.12. A nested f-string that is
  valid on 3.12 broke 3.11, so I now compile the code with a real 3.11 before deploying.

**Q&A**

Q: How do you make sure a deploy works?
A: Tests, a build, a compile check against the production Python version, then a readiness check
after deploy that confirms the DB and pgvector respond.

---

## 12. Frontend basics (you'll get a few questions)

- **React** components re-render when state changes. Hooks: `useState`, `useEffect`, `useMemo`.
- **`useEffect` cleanup:** whatever an effect returns, React keeps as its cleanup function. A
  one-line arrow such as `useEffect(() => el.scrollIntoView())` returns a value. When Chrome's
  `scrollIntoView` returned a Promise, React crashed with "destroy is not a function". The fix is
  a braced body. **I hit this exact bug.**
- **TanStack Query** handles server state: caching, refetching, and **conditional polling**
  (poll only while a job is running).
- **Zustand** is a tiny global store; we use it for the auth token.
- **Theming:** all colours live as CSS variables in one file (`src/config/theme.js`), so a
  rebrand is a config change.

---

## 13. System design follow-ups

**"How would you scale this to 1,000 users and 100,000 documents?"**
1. **Workers:** run more Celery workers, with separate queues for ingestion and LLM work so
   uploads aren't stuck behind analyses.
2. **Database:** read replicas; partition `doc_chunks` by project, or use partial HNSW indexes per
   tenant to fix filtered search; connection pooling (PgBouncer).
3. **LLM:** paid tiers or a self-hosted model; cooldowns and quotas shared in Redis; per-tenant
   quotas; the cache already avoids repeat calls.
4. **Storage:** move uploads from a disk volume to S3-compatible object storage.
5. **Observability:** tokens and latency are already in `llm_calls`. Add metrics dashboards
   (Prometheus/Grafana), tracing, and alerts on failure rates.

**"What would you do differently?"**
- Start the evaluation set on day 1. It drove every good decision.
- Use HttpOnly cookies for auth.
- Verify the explanation prose, not only the quotes.
- Add OCR for scanned PDFs.

**"How do you control cost?"**
- The cache key means unchanged inputs never call the LLM again.
- Batching (4 requirements per call) and retrieval (only the top 4 chunks) keep prompts small.
- Rate limits per user, and token usage logged per job.

---

## 14. Stories for behavioural questions (STAR: Situation, Task, Action, Result)

1. **"Tell me about a time data told you you were wrong."**
   I built hybrid search and query rewriting, expecting better retrieval. The evaluation showed
   recall@1 dropping from 92% to 88% and 85%. I kept plain vector search as the default, kept
   the code behind a flag, and documented the evidence.

2. **"A hard bug."**
   The agent downgraded a correct finding. I realised that evidence can be verified but absence
   can't, and changed the design to asymmetric authority. The result: the agent can't make
   results worse without proof.

3. **"Testing on real data."**
   A real CV PDF showed "Kafka" disappearing, because a heading heuristic dropped a wrapped line.
   I changed the rule from "decide and discard" to "decide but never discard" and added a
   regression test.

4. **"Improving an existing system."**
   The production DB had no foreign keys. Adding them through our migration system exposed a
   real v1 bug where deletes ran in the wrong order. I fixed the delete order and added
   `ON DELETE CASCADE`.

5. **"A mistake you made."**
   My first rate-limiter trusted the left-most X-Forwarded-For value, which clients can forge.
   I found it during a deployment review, fixed it to use the right-most entry, and added a test.

---

## 15. Honest limitations (say these before they ask)

- Accuracy is 78–84% on a small labelled set, so it's a first-pass reviewer, not a replacement
  for one.
- Explanation text isn't verified; only the quotes are.
- The agent's improvement isn't measured yet (free-tier quota ran out).
- No OCR, so scanned PDFs don't work.
- Free LLM tiers limit throughput, and they shouldn't receive confidential documents (local
  Ollama is the private option).
- JWTs in localStorage and no token revocation — both documented trade-offs.

---

## 16. Rapid-fire definitions (one line each)

| Term | One line |
|---|---|
| RAG | Retrieve relevant passages, then let the LLM answer from them. |
| Embedding | A vector that represents meaning; similar meaning means nearby vectors. |
| Cosine similarity | How closely two vectors point the same way. |
| HNSW | A graph-based index for fast approximate nearest-neighbour search. |
| Chunking | Splitting documents into passages small enough to embed and retrieve. |
| recall@k | How often the correct passage appears in the top k results. |
| MRR | The average of 1/rank of the first correct result. |
| Hallucination | Fluent output that the input doesn't support. |
| Prompt injection | Input text that tries to override the model's instructions. |
| Function calling | The model asks your code to run a described function. |
| Idempotent | Running it twice has the same effect as running it once. |
| Circuit breaker | Stop calling a failing service for a while. |
| JWT | A signed token proving identity without server-side sessions. |
| bcrypt | A slow, salted password hash. |
| IDOR | Reading others' data by changing an id; fixed with ownership checks. |
| CORS | The browser rule for which sites may call an API from JavaScript. |
| ACID | Atomic, Consistent, Isolated, Durable transactions. |
| Readiness probe | "Can this instance serve traffic right now?" |
