---
name: rag
description: |
  Set up AI providers and RAG in SWIRL: connect an LLM (OpenAI, Anthropic,
  Azure, Ollama, ...), assign roles, tune grounded question-answering over
  federated results, and configure the ranking models (embedding reader,
  cross-encoder). /swirl:rag
user_invocable: true
---

# AI Providers and RAG

SWIRL's RAG pipeline: federate the search, re-rank with embeddings, select
and deduplicate the best passages under a token budget, then make a single
LLM call that returns a grounded answer with citations. One call - not a
chain - so token cost stays flat as sources grow.

**Ask which edition first - configuration differs:**

- **Community**: bring your own OpenAI key via the environment - 
  `OPENAI_API_KEY=<api-key>` in the shell or the compose file's
  `environment:` block - then restart the stack. That's the whole setup;
  the "AI provider model" section below is Enterprise-only. Verification
  and the retrieval-side tuning advice apply to both editions.
- **Enterprise**: multiple configurable AI providers (OpenAI, Anthropic,
  Azure, Ollama, and more) with per-role assignment, managed as data - 
  continue below.

## AI provider model (Enterprise)

AI providers are configured objects (admin UI → AI Providers, or
`/api/swirl/aiproviders/` API with a token) with:

- `api_key` - never print it; placeholder `<api-key>`. An
  administrator's request to the AI provider API gets the stored
  configuration back, so **never run a bare curl on it** in a session
  that is being recorded or shared. List providers with only the safe
  fields:
  ```bash
  curl -s http://localhost:8000/api/swirl/aiproviders/ \
    -H "Authorization: Token <api-key>" \
    | python3 -c "import sys,json; [print(p['id'], p['name'], p['model'], p['active'], p['tags'], p['defaults']) for p in json.load(sys.stdin)]"
  ```
- `model` - e.g. `gpt-4o`, `claude-sonnet-5`, a local Ollama model tag.
- `config` - endpoint URL, API version, token limits.
- `tags` / `defaults` - `tags` are the roles a provider can serve,
  `defaults` the roles it serves by default. The provider that answers
  is the active one with `rag` in `defaults`.

Roles (a provider can hold several):

| Role | Used for |
|---|---|
| `rag` | The answer-generating LLM call |
| `reader` | Embedding re-ranking of results |
| `query` | Query understanding/rewriting |
| `connector` | GenAI-as-a-source providers |
| `chat` | The SWIRL Assistant |
| `reranker` | The cross-encoder pass (see ranking models below) |
| `improvement`, `date_extraction`, `pin_display` | Background helpers, preloaded on a local model (5.1) |

Assume one active default per role. Activating/deactivating a provider is a
runtime behavior change - flag it as such.

## Setup steps

1. Pick the LLM. Cloud (OpenAI/Anthropic/Azure) needs an `<api-key>`;
   local Ollama needs the model pulled and the endpoint reachable from the
   SWIRL containers (on Docker for Mac that's `host.docker.internal`, not
   `localhost`). Note: some client libraries require the `api_key` field to
   be non-empty even for local Ollama - use any placeholder string.
2. Create/activate the provider with role `rag` and confirm it's the
   default for that role. For the Assistant it also needs the `chat` role.
   **Bundled Ollama, check the model name first:** the preloaded
   "Ollama (LLama, Qwen, DeepSeek etc.)" row ships with the model written
   as `llama3.1:8b`. Change it to `ollama/llama3.1:8b` before activating
   it; without the `ollama/` prefix every call fails at once and the log
   says `LLM Provider NOT provided`.
3. Verify model + token limit compatibility: the configured context limit
   must exceed SWIRL's RAG passage budget plus prompt overhead, or answers
   silently truncate.
4. Test end-to-end with a question whose answer you can verify in the
   sources:
   ```bash
   curl -s "http://localhost:8000/api/swirl/sapi/search/?qs=<question>&do_rag=true" \
     -H "Authorization: Token <api-key>"
   ```
   The request waits for the answer and returns it as `ai_summary` in the
   same response, next to `results` - give curl a generous `-m` timeout.
   A cloud model takes seconds; a local model on CPU can take minutes.
   URL-encode the question. Reading the response: the answer text is at
   `ai_summary[0].body[0]`, the sources it used at
   `ai_summary[0].additional_content.sources` (`url`, `title`, `quote`);
   without `do_rag`, `ai_summary` is an empty list.

## Ranking models: cross-encoder and embeddings (Enterprise)

When the user asks about the cross-encoder, embedding models, the
re-ranker, or "replacing spaCy": **do not go hunting through settings
files, environment variables, or Python source** - ranking models are
configured as AI Providers, the same surface as everything else in this
skill. Enterprise images ship compiled code; the admin-facing
configuration surfaces are the AI Providers (in the database) and the
`.env` file, and ranking lives in AI Providers.

What to know before touching anything:

- Relevancy in SWIRL 5 Enterprise is three passes: keyword/BM25, embedding
  re-ranking (the `reader` role), then a **cross-encoder** that reads
  query and document together. The cross-encoder ships **on by default**
  as the final pass - there is nothing to enable. Confirm it rather than
  configure it: each result's `explain` holds `cross_encoder_score`.
- The **embedding model is whatever AI Provider holds the `reader` role.**
  The default reader is spaCy: small, CPU-cheap, fine for getting started.
  To use a larger model, activate (or create) a reader-role AI Provider
  pointing at it and make it the reader default, deactivating the spaCy
  reader. The Enterprise compose stack's Ollama sidecar can serve
  `mxbai-embed-large` (1024 dimensions) for exactly this - no new
  infrastructure needed.
- **AI Provider changes take effect immediately at query time.** No
  restart, no redeploy.

Verify the swap with a live search, not by re-reading config: the
per-result explain output shows the ranking passes that actually ran, and
the Ollama container's logs show embedding calls landing during the query.
Larger embeddings cost latency per result - if search gets noticeably
slower, that's the trade the user chose; say so rather than debugging it.

## Tuning knobs (change one at a time, re-test)

- **Source scope**: RAG quality tracks retrieval quality. Scope the search
  to providers that actually contain answers before touching the LLM side.
- **Token budget / passage count**: more passages ≠ better answers; the
  default (~3000 tokens of curated passages) beats stuffing the context.
- **Prompts**: system/RAG prompts are configurable per deployment (and
  overridable per model family). Keep the grounding instruction - "answer
  only from the provided sources, cite them" - intact in any custom prompt.
- **Timeouts**: slow local models need the timeouts raised, not the
  prompt shortened. SWIRL gives each model call 90 seconds by default; a
  CPU-only local model can exceed that on longer prompts, and the
  Assistant's Thoughtful mode makes several calls in a row. For MCP
  clients see `SWIRL_MCP_RAG_POLL_TIMEOUT` in `/swirl:mcp`.

## What the bundled local model can and cannot do

The compose stack's Ollama sidecar runs `llama3.1:8b` on CPU unless the
host gives the container a GPU. Set expectations before the user judges
SWIRL by it:

- It needs about 5 GB of memory on top of SWIRL's own 8 GB or so; if the
  Ollama log shows `llama-server process has terminated: signal: killed`,
  Docker has too little memory (see `/swirl:install`).
- An AI summary takes minutes, not seconds. The Assistant's Quick mode
  works; Thoughtful mode makes several calls in a row and on CPU one of
  them usually runs past SWIRL's 90-second limit per model call.
- Answer quality is that of a small model. For an evaluation that
  reflects the product, connect a cloud provider or a GPU-backed model.
- Search-only mode (5.1+) has no local language model at all; AI answers
  there need a cloud AI provider.

## Verification checklist

- Answer cites real result URLs - they are in
  `additional_content.sources`, not in the answer text (spot-check one
  against the doc).
- A question with no answer in the sources yields "not found in sources",
  not a hallucination.
- Latency acceptable (cloud: seconds; local 70B-class: a minute+ - set
  expectations).
