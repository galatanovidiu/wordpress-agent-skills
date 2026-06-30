# High-Stakes Guard Checks

For abilities that install/update/delete plugins or themes, write arbitrary options, run bulk/loopable operations, or export/erase data, the capability gate alone is not enough. Read each such callback and confirm the structural guards are present — these must run BEFORE any mutation. The authoring side of these guards lives in `../../wp-abilities-api/references/security.md`.

| Guard | Confirm | Result if missing |
|---|---|---|
| Source restriction | The install path accepts only a validated source (e.g. a wp.org slug matching `^[a-z0-9-]+$`); rejects ZIP URLs, file paths, uploads. | FAIL — arbitrary-source install is RCE-adjacent. |
| Option allow-list | A generic option writer enumerates writable keys and re-checks an allow-list inside `execute()`; never exposes `siteurl`/`home`/`active_plugins`/`user_roles`. | FAIL — deny-by-default missing. |
| Concurrency lock | Concurrent state-changing ops (the upgrader) are serialized via a lock. | WARN. |
| Bounded work | Loopable/expensive ops cap iterations or require a paging arg; emit `rate_limited` 429 + `retry_after` when throttling. | WARN — one injected call can fan out. |
| Confirmation | Mutative facade actions return `confirmation_required` first; a re-call with a truthy `user_confirmed` proceeds, validated with `filter_var( ..., FILTER_VALIDATE_BOOLEAN )`, NOT `!empty()` (which treats `'false'` as confirmed). | WARN; `!empty()` on the confirm flag → FAIL. |

"There SHOULD always be a human in the loop able to deny invocations" (MCP); contain the blast radius assuming a poor or injected call (Willison). Never trust a client-supplied risk hint, scope, or "this is safe" flag — re-derive authorization from the capability check every time (MCP).
