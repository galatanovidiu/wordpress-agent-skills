# Token efficiency and scale (when exposed to agents)

Context is finite and scarce. Every token a tool spends — on its definition or its output — is a cost the agent pays out of a fixed budget (Anthropic).

> **Scope note.** This reference covers the PROJECTION layer — how abilities are exposed to and consumed by an agent at scale. Domain-layer granularity (how many abilities to register) is governed by `grouping-heuristic.md`.

## Don't expose one flat tool per ability at scale

Auto-registering hundreds of ability definitions as one flat MCP tool each can burn roughly a fifth of the context window before the agent does anything (Anthropic, EclipseSource). The WordPress MCP Adapter's default server avoids this: public abilities are reached through bounded meta-tools — `discover-abilities`, `get-ability-info`, `execute-ability` — rather than one-per-tool in `tools/list` (mcp-adapter). Set `meta.mcp.public = true` to expose an ability on that default server; discovery cost then tracks the result set, not the catalog size.

## Keep the active tool set small

Tool-selection accuracy degrades as the number of available tools grows. Two vendor signals, treated as separate guidance, not one law: Anthropic — accuracy drops past roughly 30–50 tools; OpenAI (soft) — keep fewer than ~20 tools active at a turn's start, within an envelope of <100 tools and <20 arguments each. The shared takeaway: fewer, well-chosen tools win.

## Paginate, filter, and shape every result set

Every unbounded result set must be paginated and filtered with sensible default limits, so one call can't dump thousands of rows into context (Anthropic). Give a list/search ability a default page size and the filters a user would ask for. Shape the result inside the ability before it reaches the model — a flat high-signal row, not the raw backing body. When the backing reads a non-standard pagination key, translate it (see `input-schema-gotchas.md`).

## At very large scale: a list/describe/execute facade

When one coherent domain has so many operations that even meta-tool discovery is heavy, a facade tool exposing `list` / `describe` / `execute` actions over that one domain keeps the tool count low. Use it only when the operations genuinely share a domain surface — never to hide unrelated tools behind one action string.

This is a PROJECTION-layer choice and does NOT contradict the action-bundle "Avoid" verdict in `grouping-heuristic.md`. That verdict rejects bundling at the DOMAIN layer (registering one ability with an action enum, which hides the ability surface from introspection). Here the domain layer stays as many well-named single-purpose abilities; the facade is a thin projection over that settled layer.
