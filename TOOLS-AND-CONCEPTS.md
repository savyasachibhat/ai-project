# Tools & Concepts Used — AI Portfolio

A single, scannable reference for everything used across the portfolio's 5 projects, and *why*
each one was chosen, for a last read-through before pushing. Each project's own README explains
things in more depth and with the real "found this bug while testing" stories — this doc is the
checklist version. Plain language throughout, same bar as every other doc in this portfolio.

---

## 01-knowledge-agent (Milestones 1, 2, 3, 4, 5, and an early slice of 7)

| Tool / Concept | What it is | Why it's used here |
|---|---|---|
| **ASP.NET Core minimal APIs** | Define HTTP endpoints as small functions (`app.MapPost(...)`) instead of full MVC controller classes | Keeps each endpoint's code next to its route — easy to read for a portfolio-scale app with ~10 endpoints |
| **Official Anthropic .NET SDK** | Anthropic's own C# library for calling Claude | The direct, supported way to call Claude — no unofficial wrapper, no raw HTTP needed |
| **Claude Haiku 4.5** | Anthropic's cheapest, fastest current model | Used for every day-to-day call — real money is spent per request, so the cheap tier is the default everywhere except the one place a stronger model is the point |
| **Claude Sonnet 5** | A stronger, pricier Claude model | Used only as the "judge" in the prompt-eval harness (Milestone 2), where comparing a cheap vs. a stronger model's *judgment* is the actual point |
| **System prompts** | Text that sets the model's persona/behavior before the user's message | Lets the same model answer the same question differently depending on instructions (used to demo persona control and in the eval harness's 3 prompt variants) |
| **Streaming (Server-Sent Events)** | The model's reply arrives piece by piece instead of all at once | Shows the token-by-token pattern real chat UIs use, instead of a user staring at a blank screen until the whole answer is ready |
| **Structured output** (`output_config.format` + JSON Schema) | Forces Claude's reply to be valid JSON matching a schema you define | Turns free text into a typed object your code can use directly (support-ticket extraction, the eval judge's score, the NL-search filters in the inventory project) — no fragile regex-parsing of prose |
| **Prompt evaluation harness** | Running the same test questions against several differently-worded system prompts, then scoring each | The actual practice of "prompt engineering" — not guessing which wording is better, but measuring it |
| **LLM-as-judge** | Using a second model call to grade the first model's answer | A standard way to evaluate quality at scale, since reading every answer by hand doesn't scale — paired here with a cheap deterministic check so one failure mode doesn't hide the other |
| **Embeddings** (Voyage AI, `voyage-4-lite`) | A model that turns text into a list of numbers representing its *meaning*, not text that generates more text | The other half of "AI" that isn't chat — lets you compare meaning, not just matching words. Claude has no embeddings endpoint of its own, so Voyage (Anthropic's own recommended partner for this) fills that gap |
| **Semantic search** | Finding the most relevant documents for a query by comparing embedding vectors, not keyword matching | Proven live with queries sharing *zero words* with the correct answer (e.g. "broken" finding a document that says "damaged") — the actual point of embeddings over `Contains()`-style search |
| **Semantic Kernel Vector Store** (`Microsoft.SemanticKernel.Connectors.InMemory`) | Microsoft's own AI-orchestration SDK's abstraction for storing/searching vectors | A real, specific .NET-AI resume keyword; its vector-store piece is provider-agnostic (just stores float arrays) so it was safe to use directly, unlike Semantic Kernel's Anthropic *chat* connector (see below) |
| **Document chunking** | Splitting a long document into smaller paragraphs before embedding | Both the embedding model and the chat model that later reads retrieved chunks work better on focused pieces than one giant block of text |
| **RAG — Retrieval-Augmented Generation** | Retrieve the few relevant pieces of text first (via embeddings), then have the chat model write an answer grounded in just those pieces | Cheaper and more accurate than stuffing an entire document library into every prompt, and the actual architecture behind "chat with your documents" features |
| **Claude's citations feature** (`DocumentBlockParam` + `CitationsConfigParam`) | A real Claude capability that returns the exact source text and document for each claim in its answer | Structured, checkable sourcing — not just asking the model to politely mention where it got something and hoping it's accurate |
| **Tool use / function calling** (Claude's native `tool_use`) | Giving the model a list of functions it can ask to call, with it deciding for itself whether/when to use them | The real mechanism behind "AI agents" — verified live that Claude genuinely picks the right tool for the right question type, not just always calling the same one |
| **Agent loop** | Code that: sends a message → sees the model asked for a tool → runs it → sends the result back → repeats until a final answer | How tool use actually becomes multi-step behavior instead of one function call |
| **Rate limiting** (ASP.NET Core fixed-window limiter) | Caps how many requests an endpoint accepts per minute | Every call here costs real money with no free tier and no built-in spending cap (unlike Azure) — this is the backstop against a bug or retry loop burning through credit |
| **`IExceptionHandler` + `ProblemDetails`** | ASP.NET Core's built-in pattern for turning exceptions into a consistent JSON error shape | Turns a raw 500 stack trace into a clean, typed error response a real client could actually parse and react to |
| **Refusal handling** (`StopReason.Refusal`) | Claude's safety classifiers can decline a request — this comes back as a normal (if unhelpful) response, not an error | Surfacing this explicitly instead of silently returning an empty string that looks like a working-but-unhelpful answer |
| **Live, self-skipping integration tests** | Tests that call the real API and assert on the real result, but skip (not fail) when no key is configured | A test that only checks "did this throw" proves almost nothing; a test that checks "did it return the *correct* document for a tricky paraphrased query" proves the feature actually works — and self-skipping means a fresh clone/CI run without secrets doesn't look broken |
| **xUnit collection fixtures** | A way to share one expensive setup (like a seeded test database) across several test classes, and to force them to run one-at-a-time instead of in parallel | Found live: 3 test classes each independently re-seeding embeddings, run in parallel by xUnit's default, blew past Voyage's free-tier rate limit even though each test passed alone — fixed by sharing state and running sequentially |
| **Reflection probes** | A throwaway scratch console app that inspects an installed NuGet package's real classes/methods via .NET reflection | Used repeatedly to confirm the Anthropic SDK's *actual* shape before writing real code — the SDK's own docs showed an outdated pattern more than once, and this caught the mismatch before wasting time on failed builds |

**No official Semantic Kernel Anthropic connector exists** (confirmed by searching NuGet directly) — this is why Milestone 5's tool-use and the chat calls throughout this project go straight through the Anthropic SDK rather than through Semantic Kernel's chat abstraction.

---

## 02-inventory-ai (Milestone 6)

Reuses the backend portfolio's real inventory domain (EF Core + SQL Server, Product/Category entities) rather than a toy app, then layers 3 AI features on top.

| Tool / Concept | What it is | Why it's used here |
|---|---|---|
| **Structured output for intent parsing** | Same Claude JSON-schema feature as above, applied to turning a free-text search into typed filter fields | Natural-language search ("electronics under 500 rupees that are in stock") becomes the *exact same* typed query object the existing REST filters already accept — no separate, parallel search implementation |
| **Dynamic enum constraints built from real DB data** | The JSON schema's allowed category names are fetched from the database at request time, not hardcoded | Guarantees Claude can only pick a category that actually exists — structurally impossible to hallucinate a fake one |
| **Deliberately no embeddings/Voyage AI here** | — | All 3 features (search-intent parsing, report summarization, category classification) are small-known-set classification problems, not "find similar meaning across a big corpus" problems — embeddings would have added nothing, so they weren't forced in just because the stack elsewhere uses them |
| **Shared filter-building helper** | One function that applies search/category/price/stock filters to a database query | Avoids the new AI search endpoint becoming a *third* copy of filter logic that already existed twice (once per API version) |
| **3-way stock filter** (`Any` / `InStockOnly` / `OutOfStockOnly`) | A fix found by testing: the existing filter could only express "require in stock," never "require out of stock" | A real domain-model gap the AI correctly exposed by testing an awkward query — not an AI mistake, a gap in what the underlying system could even express |

---

## 03-demand-forecast (Milestone 8)

The one project with no external API — classic machine learning, not an LLM.

| Tool / Concept | What it is | Why it's used here |
|---|---|---|
| **ML.NET** | Microsoft's .NET machine-learning library | Kept the whole portfolio in one ecosystem instead of switching to Python/scikit-learn just for one milestone |
| **SDCA regression** | A linear-model training algorithm (Stochastic Dual Coordinate Ascent) | A standard, fast trainer well-suited to a small synthetic dataset's price/season/category features |
| **Feature normalization** (`NormalizeMinMax`) | Rescaling all input numbers to a common small range before training | Linear trainers like SDCA are sensitive to features being on wildly different scales (price in thousands vs. a 0/1 flag) — omitting this caused a real, caught bug (R² of -1.69 billion) |
| **One-hot encoding** | Turning a category label into several 0/1 columns the model can use as numbers | Lets a model that only understands numbers use a non-numeric feature like "category" |
| **R², RMSE, MAE** | Standard regression-quality metrics | How "is this model actually any good" gets checked, instead of just confirming it runs without error |

---

## 04-llm-provider-playground (Groq, Gemini, Anthropic)

A genuine scope addition beyond the original 8 topics, for hands-on comparison across providers.

| Tool / Concept | What it is | Why it's used here |
|---|---|---|
| **Common provider interface** (`ILlmChatProvider`) | One shared interface (`CompleteAsync`/`StreamAsync`) with one implementation class per provider | Lets the same two endpoints (`/api/chat/{provider}`, `.../stream`) work for any provider, and makes the provider differences (below) genuinely comparable side by side instead of three disconnected demos |
| **Groq via the official OpenAI .NET SDK** | Groq's API is intentionally OpenAI-compatible, so the OpenAI SDK works against it with just a different base URL | The real, standard integration pattern for any "OpenAI-compatible" provider — no Groq-specific SDK needed |
| **Gemini via raw HTTP** | Direct HTTP calls to Google's REST API | Google has no official first-party .NET SDK, so this is the honest option (same reasoning as Voyage AI in the knowledge-agent project) |
| **Anthropic via the official SDK** | Same SDK as `01-knowledge-agent` | Consistency — once the pattern was proven there, reusing it here was the lower-risk choice over inventing something new |
| **Streaming-granularity comparison** | Watching how differently each provider chunks a streamed response | A real, found difference: Gemini sent a short reply as one single chunk, while both Groq and Anthropic streamed it token-by-token — not a bug anywhere, just a genuine provider behavior difference, exactly what this project exists to surface |

---

## Cross-cutting, portfolio-wide

| Tool / Concept | What it is | Why it's used here |
|---|---|---|
| **`dotnet user-secrets`** | A per-project local secret store outside the source tree | Keeps real API keys out of `appsettings.json` and out of git entirely — every project in this portfolio follows this, no exceptions |
| **Cost-discipline by default model choice** | Defaulting to the cheapest model tier everywhere except where a stronger one is specifically the point | Unlike the fully-local backend/frontend portfolios, every call here costs real money with no free tier — this is the main lever for keeping that cost small |
| **Indian demo/seed data** | Product names, test questions, and documents use Indian names/contexts (e.g. Basmati Rice, Priya Rewards, Diwali sale policy) | A deliberate, consistent portfolio convention across all 4 legs (backend/frontend/cloud/AI), not specific to this one |
| **"Verify before asserting"** | Confirming real SDK behavior (via reflection probes or live calls) instead of trusting training data, cached docs, or a single web search | This habit directly caught several real, otherwise-invisible bugs this session — see each project's README for the specific stories |
