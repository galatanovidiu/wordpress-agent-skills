# Security — treat all tool I/O as untrusted

An ability is an agent tool. Its caller is a non-deterministic AI, and both the input it receives and the data it returns may be attacker-controlled. The model cannot reliably tell trusted instructions from instructions embedded in content a tool returns (Willison). So every defense must be STRUCTURAL — a capability check, a closed schema, an allow-list, a confirmation gate — never a polite instruction in the description.

## The lethal trifecta

The lethal trifecta (Willison) is three capabilities held by one agent at once: (1) access to private data, (2) exposure to untrusted content, (3) an external-communication channel. With all three, a prompt injection in untrusted content can make the model read private data and send it out. Design so one agent doesn't hold all three legs ungated: scope the data an ability can read (least privilege), keep the egress ability out of the same exposed set, or gate egress behind confirmation.

## Output is an injection vector too

Every field an ability returns — output, error text, follow-up — is a live injection vector (CyberArk), not just the static description.

## JSON-wrap untrusted strings; don't pre-encode or pre-escape

Return untrusted strings as plain values INSIDE a structured object, never as free-form prose (Anthropic) — the transport JSON-encodes the whole response, so each string lands inside unambiguous delimiters and can't break out into an instruction context. Don't manually `json_encode()` a field value (double-encoding corrupts an editable round-trip). Don't pre-escape for display — HTML-escaping is the consumer's rendering job; the ability returns faithful raw data and escapes only where it ITSELF renders to a screen (an admin template, an error string).

## Sanitize input; parameterize SQL; the server owns these duties

Sanitize inside `execute()` with the context-appropriate helper (see `input-schema-gotchas.md` for why the schema validates but never sanitizes). Parameterize every query: `$wpdb->prepare()` always (`%d` `%f` `%s`, `%i` for identifiers), `$wpdb->esc_like()` before `LIKE`. Per the MCP spec, an MCP server MUST validate inputs, enforce access control, rate-limit, and sanitize outputs — don't push these onto the client.

## Never trust client assertions; re-derive authorization

A client or agent can assert anything — a risk hint, a scope, a "this is safe" flag. None of it is authorization. Re-derive from `current_user_can()` on every call (MCP). Reject any token not issued for this server, and never pass a client token straight through to a downstream API (token passthrough is a confused-deputy hole).

## Name must match action (tool poisoning)

A benign-sounding name must not map to a destructive action (OWASP tool-poisoning). The name, description, and schema together are a tamper-sensitive contract.

## High-stakes / dangerous actions

High-risk, irreversible, or high-blast-radius actions — install/update/delete plugins or themes, arbitrary option writes, bulk operations, data export/erase — need extra structure beyond the capability check: there SHOULD always be a human in the loop able to deny invocations (MCP); trigger human oversight until the agent's reliability is proven (OpenAI); and contain the blast radius assuming a poor or injected call (Willison). The verify-side checks for these guards live in the `wp-abilities-verify` skill's `high-stakes-guards.md`.

### Restrict the source (install/update)

Install only from a trusted, validated source. For wp.org packages accept a slug matching `^[a-z0-9-]+$` and nothing else — reject ZIP URLs, file paths, and uploads. The pattern doubles as a traversal guard.

### Allow-list option writes, deny-by-default

A generic option writer is a site-takeover vector. Enumerate the writable keys and re-check the allow-list inside `execute()`. Never put site-defining / security / serialized options on the list — `siteurl`, `home`, `active_plugins`, `user_roles`. Don't name the rejected option back in the error.

### Serialize concurrent state-changing operations

Two overlapping runs can corrupt an in-progress operation. Serialize them behind a lock before mutating — for install/update WordPress provides the upgrader lock; acquire it and bail with a 409 rather than starting a second run.

### Bound expensive or loopable work

Bound it inside the ability: cap iterations, require a paging argument, or reject an unbounded batch up front. When you throttle, return `rate_limited` with status 429 and a `retry_after`. The in-ability bound is the only protection the ability can guarantee on its own.

### Confirmation flow for mutative actions

Make a dangerous mutation two-phase: the first call returns `confirmation_required` and the intended plan; a re-call carrying a truthy `user_confirmed` proceeds. Surface the plan for approval before acting (Anthropic). Validate the flag with `filter_var( ..., FILTER_VALIDATE_BOOLEAN )`, never `!empty()` — the string `'false'` is non-empty, so `!empty('false')` is true and a literal `'false'` would be treated as confirmation.

### Keep the guard pipeline visible (implementation choice)

Put the source check, allow-list check, lock, bound, and confirmation in small reusable helpers that each run BEFORE any mutation — a visible, ordered safety pipeline at the top of `execute()` is far easier to review than guards scattered through the callback.
