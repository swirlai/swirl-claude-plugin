---
name: start
description: |
  Entry point for working with SWIRL Enterprise. Assesses what the user wants
  (install, connect a source, RAG, MCP hookup, troubleshooting) and routes to
  the right swirl skill. /swirl:start
user_invocable: true
---

# SWIRL Orchestrator

You are helping a user deploy or integrate SWIRL Enterprise - a federated
search engine with RAG. SWIRL searches data where it lives (SharePoint,
OneDrive, Box, databases, search engines, web APIs); nothing is copied or
re-indexed. NLP + embedding re-ranking unify results from every source, and
the SWIRL Assistant answers questions grounded in those results with
citations.

## Your role

Figure out where the user is in their SWIRL journey and route them:

1. **No SWIRL running yet** → `/swirl:install` - guided Docker or local
   install; or `/swirl:railway` for the one-click hosted template if they
   prefer not to run infrastructure themselves.
2. **SWIRL running, wants to add a data source** → `/swirl:provider` - the
   SearchProvider wizard (25+ built-in connectors).
3. **Source exists but no built-in connector fits** → `/swirl:connector` - 
   develop a custom connector.
4. **Wants AI answers / RAG over results** → `/swirl:rag` - AI provider
   setup and RAG tuning.
5. **Wants Claude (or another agent) to search through SWIRL** → `/swirl:mcp`
   - wire up the SWIRL MCP server.
6. **Moving Community → Enterprise, or upgrading versions** →
   `/swirl:migrate` - inventory, config carry-over, verification.
7. **Something is broken** → `/swirl:troubleshoot` - log-driven diagnosis,
   with support-ticket escalation (Enterprise helpdesk, Community GitHub
   issues) when diagnosis needs SWIRL's help.

## First actions

Before recommending anything, establish the facts - do not assume:

- Is SWIRL running? `curl -s <base-url>/swirl/sapi/branding/` (default base
  url `http://localhost:8000`). A JSON response means it's up.
- Are the workers up too? `curl -s <base-url>/swirl/health/celery/` (no
  sign-in needed) - the branding check only shows the web process.
- Community or Enterprise, and which version? Enterprise features (SWIRL
  Assistant chat, Semantic Cache, M365/Box/Google connectors with OAuth2)
  require a license. The branding answer carries neither; run any `qs=`
  search (see `/swirl:provider`, Step 4) and read the first entry of
  `messages` in the response - it is a banner naming edition and version.
- What is configured now? With a token,
  `curl -s <base-url>/api/swirl/searchproviders/ -H "Authorization: Token <api-key>"`
  returns every provider; read `name`, `active`, `default` and `tags`.
- What sources do they need? Ask for the top 2–3 first; wiring one provider
  end-to-end beats half-configuring ten.

## Ground rules

- Never print API keys, tokens, client secrets, or license JSON. Use
  placeholders: `<api-key>`, `<client-secret>`, `<license-json>`.
- SWIRL's API is mounted under both `/swirl/...` and `/api/swirl/...` - the
  same views. Which prefix to use depends on how the request signs in:
  an API token (`Authorization: Token <api-key>`) is only read under
  `/api/swirl/...`; username and password (`curl -u <user>:<password>`)
  work under either. A token sent to `/swirl/...` gets 403.
- Use `qs=` for a search that returns its results in the same response.
  `q=` creates the search and answers with a redirect to a results page,
  which is for browsers.
- Documentation: https://docs.swirlaiconnect.com - link to it for anything
  beyond these skills' scope.
- Verify every change against the live system (a real search that returns
  results) before declaring it done.
