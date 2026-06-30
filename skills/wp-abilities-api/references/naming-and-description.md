# Naming and description

How to name an ability and write its description as agent-facing tool-use instructions. This is the single biggest lever on whether an agent uses the ability correctly. `php-registration.md` covers the mechanics (the `label`/`description`/`category` arguments and the name charset); this reference covers how to *choose* the words.

## The words are the product

The AI never reads your `execute_callback`. It decides whether to call an ability, and with what arguments, entirely from the words you write: the name, label, description, per-property descriptions, schemas, and error strings. Those words ARE the product (Anthropic). Its caller is a non-deterministic AI that never reads docs and cannot ask for clarification — it forms its entire belief from the name, description, and parameter strings. Write for that reader.

## The description is the product

The description is by far the single biggest factor in whether the AI picks and uses the ability correctly (Anthropic). Treat it as tool-use instructions, not documentation. Cover, in order: what it does, when to use it, when NOT to use it, what each parameter means, and what it returns.

## Name so a stranger could guess it

Use `<namespace>/verb-noun` and unambiguous parameter names: `comment_id` not `id`; `my-plugin/get-comment` not `my-plugin/comment`.

- **Name format.** Only `a-z`, `0-9`, `-`, and exactly one `/`. Use the plugin slug as the namespace.
- **Verb-noun.** kebab-case; a stable verb vocabulary (`get`/`list`/`create`/`update`/`delete`/`search`); a singular noun for one item, plural for a collection (`get-comment` vs `list-comments`).
- **Namespace by service** so related tools stay distinguishable as the set grows — `asana_search` vs `jira_search`, not two bare `search` tools (Anthropic).

## Two checks for a name

- **Principle of least surprise** (OpenAI): a tool that does something other than its name implies is a reliability hazard.
- **The intern test:** could a competent stranger call it correctly from only the name + description + parameter docs?

## Name parameters unambiguously

Use the specific noun: `comment_id` not `comment`; `plugin_slug` not `plugin` (Anthropic, OpenAI). Distinguish id vs slug vs file-path vs URL explicitly, and have each ID parameter's description name the sibling ability that produces it.

## Make the ability discoverable

Agent tool-search ranks on all text fields, so put discoverable keywords in the name AND description AND argument descriptions. If the ability should be found for "spam", the word "spam" must appear.

## Label

Title Case, Verb + Noun, 2–4 words, translatable (`__()`), no trailing punctuation. Keep it distinct from the description. No risk word in the label ("Delete Comment" looks as neutral as "Get Comment") — risk lives in `meta.annotations`.

## How much to write

Write 3–4+ sentences for any non-trivial ability (Anthropic, OpenAI), scaling with how confusable or dangerous it is. Spell out: what it does, when to use it (and when NOT), what each parameter means, what it returns, and any limitation. Front-load what it does and name the highest-value returned fields, so the AI knows the result shape without a second lookup.

## Disambiguate and chain forward

Name the exact sibling ability to disambiguate, and chain the workflow forward — "To remove a post recoverably, use `my-plugin/trash-post` instead"; "Use the returned slug with `my-plugin/install-plugin`." Overlapping or vague descriptions make the model call the wrong tool or hesitate to call any (OpenAI).

## State negative scope

State what the ability does NOT do or find, so an empty result doesn't read as "nothing exists".

## Writes describe their consequences

For a write, state reversibility, blast radius, and user-visible impact. Lead an irreversible write with "Permanently" and close with "This cannot be undone." Name cascades and, on multisite, any network-wide effect.

## Surface implicit knowledge

Surface what the model can't infer (Anthropic): niche terms, special formats, how resources relate, what "hold" vs "spam" means, that comment IDs are post-scoped.

## Where agent-facing guidance lives

Put deep how/why in the PHPDoc (maintainer-facing). Put ALL agent-facing guidance in the `description` — the only field guaranteed to reach the model across surfaces (MCP, Anthropic, and OpenAI all read it; Anthropic also reads `input_examples`). If the description isn't enough, make it longer or add input examples; don't move guidance into metadata a consumer may not surface.
