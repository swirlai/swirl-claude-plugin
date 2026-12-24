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

- **Community**: two ways. (A, recommended) in the admin console open AI
  Providers and edit the preloaded `OpenAI GPT` or `Azure OpenAI` row:
  the user adds the key and ticks Active, keeping `rag` in tags and
  defaults. No restart. (B) With no active `rag` provider SWIRL falls
  back to the environment: `OPENAI_API_KEY=<api-key>` together with
  `SWIRL_RAG_MODEL=<model>` (or the Azure equivalents `AZURE_OPENAI_KEY`,
  `AZURE_OPENAI_ENDPOINT`, `AZURE_MODEL`, `AZURE_API_VERSION`) in the
  shell or the compose file's `environment:` block, then restart. The
  key alone is not enough: without a model it fails with "No SWIRL_*
  model configured". Community's AI Provider API takes username and
  password sign-in, not a token, and it has no cross-encoder or
  Assistant; the roles table, ranking-model and Assistant parts below
  are Enterprise. Verification and the retrieval-side tuning advice
  apply to both editions.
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
    -H "Authorization: Token <swirl-token>" \
    | python3 -c "import sys,json; [print(p['id'], p['name'], p['model'], p['active'], p['tags'], p['defaults']) for p in json.load(sys.stdin)]"
  ```
- `model` - a LiteLLM model string, e.g. `gpt-5`, `claude-sonnet-4-6`,
  `azure/<deployment-name>`, `ollama/llama3.1:8b` (the `ollama/` prefix
  is required). `<swirl-token>` above is the user's SWIRL API token, not
  the model provider's key.
- `config` - endpoint URL, API version, token limits.
- `tags` / `defaults` - `tags` are the roles a provider can serve,
  `defaults` the roles it serves by default. The provider that answers
  is the active one with `rag` in `defaults`; if no active provider
  lists the role in `defaults`, an active one that has it in `tags` is
  used.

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

1. Pick the LLM. Cloud (OpenAI/Anthropic/Azure) needs an `<api-key>`.
   Bundled Ollama sidecar (Compose or Helm): its address is
   `http://ollama:11434`, the models `llama3.1:8b` and
   `mxbai-embed-large` are already in its image, and set-up points the
   preloaded Ollama rows there; a new row you create must use that
   address as `api_base` inside its `config`
   (`{"api_base": "http://ollama:11434"}`). Ollama on the host instead: pull the model
   first and use `http://host.docker.internal:11434` from containers
   (`http://localhost:11434` for a source install). Note: some client libraries require the `api_key` field to
   be non-empty even for local Ollama - use any placeholder string.
2. Create/activate the provider with role `rag` and confirm it's the
   default for that role. Most preloaded rows ship inactive with an empty
   `defaults` list (only the Azure/OpenAI and OpenAI rows list defaults):
   after activating one, add `rag` to its `defaults`, and `chat` too for
   the Assistant - the Assistant looks at `defaults`, not `tags`. Remove
   the role from any other provider's `defaults`.
   **Bundled Ollama, check the model name first:** the preloaded
   "Ollama (LLama, Qwen, DeepSeek etc.)" row ships with the model written
   as `llama3.1:8b`. Change it to `ollama/llama3.1:8b` before activating
   it; without the `ollama/` prefix every call fails at once and the log
   says `LLM Provider NOT provided`.
3. Check the token limits, which live in the provider's `config`:
   `max_tokens` is the budget for retrieved passages, and
   `max_input_tokens` / `max_output_tokens` describe the model. SWIRL 5.1
   Enterprise reserves room for the answer, the prompt and a safety
   margin, and clamps a budget that is too large for the model, logging
   "clamped to". A provider with no budget and no known model data gets
   3000 tokens (`SWIRL_RAG_TOK_DEFAULT`). Up to 10 results are read
   (`SWIRL_RAG_MAX_TO_CONSIDER`).
4. Test end-to-end with a question whose answer you can verify in the
   sources:
   ```bash
   curl -s "http://localhost:8000/api/swirl/sapi/search/?qs=<question>&rag=true" \
     -H "Authorization: Token <swirl-token>"
   ```
   `rag=true` works on both editions; Enterprise also accepts
   `do_rag=true`, Community only recognises `rag`.
   The request waits for the answer and returns it as `ai_summary` in the
   same response, next to `results` - give curl a generous `-m` timeout.
   A cloud model takes seconds; a local model on CPU can take minutes.
   URL-encode the question. Reading the response: the answer is in
   `ai_summary[0].body`, a one-item list when the answer has citations
   and possibly a plain string when it has none - handle both. The
   sources are at `ai_summary[0].additional_content.sources`: on
   Enterprise `url`, `title`, `quote` (what the model cited); on
   Community `url` and `title` (the results that were given to the
   model). Without the `rag` parameter, `ai_summary` is an empty list.

## Ranking models: cross-encoder and embeddings (Enterprise)

When the user asks about the cross-encoder, embedding models, the
re-ranker, or "replacing spaCy": **do not go hunting through settings
files, environment variables, or Python source** - ranking models are
configured as AI Providers, the same surface as everything else in this
skill. Enterprise images ship compiled code; the admin-facing
configuration surfaces are the AI Providers (in the database) and the
`.env` file, and which ranking model runs is set in AI Providers. Two
numeric knobs are environment settings: `SWIRL_CROSS_ENCODER_TOP_N`
(default 20) and `SWIRL_CROSS_ENCODER_BLEND_WEIGHT` (default 0.6). The
Semantic Cache has its own embedding model (`SWIRL_EMBEDDING_MODEL`),
separate from the `reader`.

What to know before touching anything:

- Relevancy in SWIRL 5 Enterprise is three passes: term and phrase matching, embedding
  re-ranking (the `reader` role), then a **cross-encoder** that reads
  query and document together. The cross-encoder ships **on by default**
  as the final pass - there is nothing to enable. Confirm it rather than
  configure it: the top 20 results carry `explain.cross_encoder_score`;
  lower-ranked results do not, and that is normal.
- The **embedding model is whatever AI Provider holds the `reader` role.**
  The default reader is spaCy: small, CPU-cheap, fine for getting started.
  To use a larger model, activate (or create) a reader-role AI Provider
  pointing at it and make it the reader default, taking `reader` out of
  the spaCy row's `defaults` (deactivate a row only to switch it off
  entirely). The Enterprise compose stack's Ollama sidecar can serve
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
  prompt shortened. SWIRL gives each model call 90 seconds by default
  (`SWIRL_LITELLM_TIMEOUT`, in seconds; add it to `.env` and restart); a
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
- Search-only mode (5.1+, `SWIRL_SEARCH_ONLY`; the bundle ships `auto`,
  which turns it on when the license has neither the Assistant nor the
  Semantic Cache) has no Ollama container: the local Ollama AI Providers
  stay inactive, AI answers are off, and the Assistant is hidden even if
  a cloud provider is added. The spaCy reader and the cross-encoder keep
  working; `mxbai-embed-large` is not available. For AI answers and the
  Assistant, turn the mode off (see `/swirl:install`).

## Verification checklist

- Answer cites real result URLs - they are in
  `additional_content.sources`, not in the answer text (spot-check one
  against the doc).
- A question with no answer in the sources yields an answer that says it
  cannot answer from the sources, not a hallucination.
- Latency acceptable (cloud: seconds; the bundled local model on CPU: minutes - set
  expectations).
