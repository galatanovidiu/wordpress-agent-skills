# Schema Lints

Static lints against an ability's `input_schema`, `output_schema`, and
its name / label / description. Schema and prose hygiene is about *agent
legibility*: orchestrating agents read these to figure out whether and how
to call the ability. A schema that's hard to parse, ambiguous, or misleading
wastes turns even when the ability itself works.

These lints group into input-schema (Lints 1–6 plus the input-schema
extensions below), output-schema, and naming/prose. Apply them by reading the
schema and the registration, not by mechanically grepping — most plugins use
enough formatting variety that grep recipes drift.

## Lint 1 — `additionalProperties: false` for object schemas

For top-level `'type' => 'object'` schemas, declare
`'additionalProperties' => false` unless you deliberately accept
extras. Without this, an agent passing a typo (`par_page` instead of
`per_page`) gets accepted silently and falls through to the backing,
which ignores the unknown key.

- `additionalProperties: false` declared → OK.
- `additionalProperties: true` declared → WARN, unless the schema is
  for genuinely free-form metadata (payment custom fields, form
  free-text); document the reason inline.
- Not declared on an object schema → WARN.
- Non-object root (string with enum, integer, etc.) → N/A. The lint
  applies only to objects.

## Lint 2 — every required field has a non-empty description

For each entry in `required`, the matching `properties` entry must
declare a non-empty `description`. Required fields are where agents
most need guidance; an opaque required key forces the agent to guess
from the field name alone. Empty / missing → FAIL.

Optional-field descriptions are nice-to-have — absence is WARN.

## Lint 3 — enums are non-empty

`'enum' => []` accepts no values, rejecting every input. Almost always
a bug. → FAIL.

A single-value enum (`'enum' => [ 'pending' ]`) is legal but unusual;
WARN and prompt for review — often a copy-paste that lost the other
values.

## Lint 4 — no `$ref`

Agents read the schema via REST introspection. A `$ref` forces the
agent to follow a reference to see the field shape — wastes a turn and
often breaks because the referenced schema isn't in the same document.
Inline the shape instead.

Any `'$ref'` in the schema → FAIL.

## Lint 5 — defaults are statically constant

Each `'default'` value must evaluate to the same shape on every call:

- Scalar literals — `true`, `false`, integer, float, quoted string,
  `null` → OK.
- Empty or all-literal arrays — `[]`, `array()`, `[ 'a', 'b' ]` → OK.
- Literal cast to an empty object — `(object) array()`, `(object) []`
  → OK. This is the recommended top-level default for zero-arg-allowed
  abilities; see
  `../../wp-abilities-api/references/input-schema-gotchas.md` §4.
- `new stdClass()` with no arguments → OK.
- A function call (`gmdate('c')`, `wp_generate_uuid4()`, `time()`),
  variable reference, or other computed expression → FAIL.

The principle: defaults that vary per call are both non-deterministic
and surprising to agents that expect defaults to be static.

## Lint 6 — `reference_ability: true` implies no required inputs

If an audit doc is provided and an ability has
`reference_ability: true`, its `input_schema.required` array must be
empty or absent. The reference ability is the smallest, safest
bootstrap call an implementer lands first; it must work with
`execute([])`. Required inputs on the reference ability → FAIL.

(No audit provided → this lint is skipped — no reference ability is
declared.)

## Input-schema lints (beyond Lints 1–6)

### Lint — close every object level

`additionalProperties: false` (Lint 1) applies to EVERY object level, not just the root: nested object properties and array-item (`items`) object schemas. Walk the schema recursively → WARN on any object level that omits it. Relatedly, `required` must list only genuinely-required keys; a key the callback treats as optional appearing in `required` → WARN.

### Lint — every property typed and described; enum anti-near-miss

Every property (not just required ones) declares a `type` and a plain-language `description` that resolves meaning and units rather than echoing the key → WARN on an untyped or name-echoing description. Enum fields quote the accepted values and add anti-near-miss copy ("exactly `approve`, not `approved` or `publish`") → WARN on an enum whose description doesn't disambiguate confusable values.

### Lint — every ID input names its producing sibling and its form

Each identifier property's description names the exact sibling ability that produces it ("find it with `<plugin>/list-comments`") and states its form (numeric id vs slug vs file path vs URL) → WARN on a missing producer reference or an ambiguous form.

### Lint — no-input schema uses an empty schema, not empty properties

A no-input ability uses a bare `array()` or omits `input_schema`. `'properties' => array()` / `'required' => array()` serialize to `[]` and clients reject them → WARN. Never cast the whole `input_schema` with `(object)`.

### Lint — argument count and sanitization seam

An `input_schema` with ~20+ properties → WARN (past the in-distribution envelope). And because the API validates but never sanitizes — `sanitize_callback` / `validate_callback` are a `register_rest_route` feature that does NOT fire on the direct ability path — a hand-written callback that passes validated-but-unsanitized input straight into a write → WARN.

## Output-schema lints

Agents read the output schema too, and the output is where the "registers but won't run" serialization traps live.

### Lint — output_schema is declared

Every ability should declare `output_schema`. The WP API docs mark it required; the runtime is lenient (registers without it, leaving the return unvalidated). Missing `output_schema` → WARN — it still registers and runs, so this is not a FAIL. Declare one even for a single-field return.

### Lint — top-level return is an object

Exposed via MCP, the return is dropped into `structuredContent`, which must be an object; a top-level array is rejected (`-32602 "expected record, received array"`). Output-schema root `type: object` → OK; root `type: array` → FAIL — wrap the collection in a named field (`array( 'items' => $rows, 'total' => $n )`).

### Lint — empty object return value casts to {}

An object-typed field or result whose value is empty must be cast `(object) array()` (or `new stdClass()`); a bare PHP `array()` encodes to `[]` and fails the `type: object` check.

### Lint — output field shape

A nullable field declares a `['string','null']`-style union, not a bare scalar → WARN. Prefer natural-language identifiers (name, slug, title) over opaque IDs where one exists (advisory WARN), ISO datetimes over UNIX timestamps, and flatten deep nesting.

## Naming and prose lints

### Lint — ability name format

The name is `namespace/verb-noun`: only `a-z`, `0-9`, `-`, and exactly one `/`, with the plugin slug as the namespace → WARN on a disallowed char, zero or multiple slashes, or a wrong namespace. A bare-noun name (`<plugin>/comment` vs `<plugin>/get-comment`) → WARN.

### Lint — parameter names are unambiguous

A bare `id` (or `comment`, `plugin`) → WARN; the legible form names the resource and form (`comment_id`, `plugin_slug`).

### Lint — label hygiene

`label` should be Title Case Verb+Noun, 2–4 words, `__()`-wrapped, no trailing punctuation, no risk word ("Delete", "Permanently") → WARN if not `__()`-wrapped, longer than ~4 words, or carrying a risk word. Keep it distinct from the description.

### Lint — description is instructional, not terse

The description is the single biggest factor in correct tool selection. A one-line description on a non-trivial ability → WARN. The standard is 3–4+ sentences covering what it does, when to use it, when NOT to, what it returns (front-loaded), and any limitation.

### Lint — category is declared and resolves

Every ability sets `category` to a slug registered first on `wp_abilities_api_categories_init`. A missing category, or a slug with no matching `wp_register_ability_category()` call → FAIL.

> Together with the write-classification check in `annotation-correctness.md` and the write permission-gate FAIL in `permission-roundtrip.md`, these lints form a standing structural guard across the whole ability set. Treat it as fixed: if a lint must be loosened to make a new ability pass, that's a changed rule, not a fixed test — escalate, don't quietly edit the guard.

## Cross-reference: gotchas 1-3 (callback hardening) and gotcha 4 (structural default)

Static lints catch shape; the four runtime gotchas in
`../../wp-abilities-api/references/input-schema-gotchas.md` split into
two kinds.

Gotchas 1-3 need defensive code in the execute callback —
`array_key_exists` instead of `isset`-only for property defaults,
pagination key translation, ID validation that accepts `"0"`. These
are runtime behaviors the callback itself must handle; static schema
lints can't enforce them.

Gotcha 4 — the direct vs indirect invocation strictness — is what
motivates the `(object) array()` top-level default that Lint 5
explicitly accepts. This one IS structural and Lint 5 carries the
enforcement.

## Output format

```markdown
## Schema lints

| Ability | Lint | Result | Detail |
|---|---|---|---|
| <ability> | additionalProperties (object schemas) | WARN | not declared on object schema |
| <ability> | required-field descriptions | OK | 3/3 required fields documented |
| <ability> | enum non-empty | OK | no enums |
| <ability> | no $ref | OK | inline |
| <ability> | static defaults | FAIL | `created_at` uses `gmdate('c')` |
| <ability> | reference_ability implies no required | N/A | not reference ability |
```

A FAIL on any lint flips that ability to FAIL in the run summary.
WARNs surface but don't block.
