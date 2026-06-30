# PHP registration quick guide

Key concepts and entrypoints for the WordPress Abilities API:

- Register ability categories and abilities in PHP.
- Use the Abilities API init hooks to ensure registration occurs at the right lifecycle time.

## Hook order (critical)

**Categories must be registered before abilities.** Use the correct hooks:

1. `wp_abilities_api_categories_init` — Register categories here first.
2. `wp_abilities_api_init` — Register abilities here (after categories exist).

**Warning:** Registering abilities outside `wp_abilities_api_init` triggers `_doing_it_wrong()` and the registration will fail.

```php
// 1. Register category first
add_action( 'wp_abilities_api_categories_init', function() {
    wp_register_ability_category( 'my-plugin', [
        'label' => __( 'My Plugin', 'my-plugin' ),
    ] );
} );

// 2. Then register abilities
add_action( 'wp_abilities_api_init', function() {
    wp_register_ability( 'my-plugin/get-info', [
        'label'               => __( 'Get Site Info', 'my-plugin' ),
        'description'         => __( 'Returns basic site information.', 'my-plugin' ),
        'category'            => 'my-plugin',
        'execute_callback'    => 'my_plugin_get_info_callback',
        'permission_callback' => 'my_plugin_get_info_permissions',
        'meta'                => [
            'show_in_rest' => true,
            'mcp'          => [
                'public' => true, // Expose via the bundled WordPress MCP adapter.
            ],
            'annotations'  => [
                'readonly'    => true,
                'destructive' => false,
                'idempotent'  => true,
            ],
        ],
    ] );
} );
```

## Common primitives

- `wp_register_ability_category( $category_id, $args )`
- `wp_register_ability( $ability_id, $args )`

## Key arguments for `wp_register_ability()`

| Argument | Required? | Description |
|----------|-----------|-------------|
| `label` | **Required** | Human-readable name for UI (e.g., command palette). |
| `description` | **Required** | Detailed and agent-facing — the single biggest factor in whether a model selects the ability correctly. Cover what it does, when to use it, when *not* to, and what it returns. See [naming-and-description.md](naming-and-description.md). |
| `category` | **Required** | Category ID (must be registered first via `wp_abilities_api_categories_init`). |
| `execute_callback` | **Required** | Function that runs when the ability is invoked. Receives mixed input (per `input_schema`), returns mixed result or `WP_Error`. |
| `permission_callback` | **Required** | Function that checks whether the current user may execute. Receives the same mixed input as `execute_callback`; returns `bool` or `WP_Error`. WP core throws `InvalidArgumentException` if this is missing — there is no implicit default. |
| `input_schema` | Optional | JSON Schema for expected input (enables validation). Required when the ability accepts input; for a no-input ability omit the key or pass a bare `array()` (equivalent at the API level). |
| `output_schema` | **Required per WP API docs** (runtime lenient) | JSON Schema for the result. The runtime registers without it and then skips output validation — so always declare one and treat a missing `output_schema` as a bug. |
| `ability_class` | Optional | A class extending `WP_Ability`, for an ability that needs custom runtime behaviour beyond the callback pair. |
| `meta.show_in_rest` | Optional (default `false`) | Set `true` to expose via the `wp-abilities/v1` REST API namespace. |
| `meta.mcp.public` | Optional (default `false`) | Set `true` to expose the ability as a tool via the bundled WordPress MCP adapter. Independent from `show_in_rest`. |
| `meta.mcp.type` | Optional (default `'tool'`) | One of `'tool'`, `'resource'`, `'prompt'`. Controls how the bundled MCP adapter projects the ability. Values outside this enum silently coerce to `'tool'`. |
| `meta.annotations.readonly` | **Strongly recommended** (default `null`) | `true` if the ability does not modify its environment. |
| `meta.annotations.destructive` | **Strongly recommended** (default `null`) | `true` if the ability may perform destructive updates. `false` for additive-only updates. |
| `meta.annotations.idempotent` | **Strongly recommended** (default `null`) | `true` if calling the ability repeatedly with the same arguments has no additional effect. |

The three annotations under `meta.annotations` are *hints* for tooling and documentation — core does not enforce them at runtime, so a missing or `null` value is silently legal. That permissiveness is exactly why every registration should populate them explicitly: MCP / Command Palette / agent surfaces and review tooling reason about ability safety from these values *without* invoking the callback. A `readonly: null` ability is treated as "behavior unknown," which is a worse signal than either `true` or `false`. Treat the absence of an annotation as a bug, not a default.

> **Capability is the only real lock.** The `permission_callback`'s server-side `current_user_can()` check is the sole authorization boundary, and it runs on every call. The `meta.annotations` hints above carry zero security weight — a consumer or an untrusted server can claim `readonly: true` and mutate anyway, so never gate authorization on an annotation. Treat every tool input *and* output as hostile and defend with structure, not prose — see [security.md](security.md).

### `show_in_rest` vs `mcp.public` — they target different surfaces

These two meta keys answer different questions and do not imply each other:

- `show_in_rest` controls visibility on the WordPress core REST namespace `wp-abilities/v1` (the abilities REST API). Clients that talk to that namespace see the ability iff this is `true`.
- `mcp.public` is read by the bundled WordPress MCP adapter package. The adapter's default MCP server only surfaces abilities whose `meta.mcp.public` is strictly `true`. Without it, the ability is registered but invisible to MCP clients connecting through that adapter.

A plugin can set both, either, or neither. If you want the ability discoverable to agents through MCP, set `mcp.public => true`. If you also want it on the abilities REST namespace (for tooling that talks to `wp-abilities/v1` directly), set `show_in_rest => true`. The two surfaces are independent.

## Recommended patterns

- Namespace ability IDs as `<plugin-slug>/<verb-noun>` (e.g., `my-plugin/get-info`, `my-plugin/update-thing`). Slash-separated.
- Treat IDs as stable API; changing an ID is a breaking change for any consumer that holds a reference.
- Use `input_schema` and `output_schema` for validation and to help AI agents understand usage.
- **Always include a `permission_callback`.** It is required on every registration — there is no implicit default.
- **Always set all three `meta.annotations` keys (`readonly`, `destructive`, `idempotent`) explicitly.** Leaving them at the `null` default broadcasts "behavior unknown" to every consumer that reads this metadata before invoking the ability. The cost of writing them is three lines; the cost of omitting them is opaque safety surface.

## Schema declaration policy

- `output_schema`: always declare one. The WP API docs mark it required, but the runtime is lenient — registration succeeds without it and the result then goes entirely unvalidated. Treat a missing `output_schema` as a bug.
- `input_schema`: the author's call; the tool-layer schema is the adapter's job. A no-input ability needs only an empty schema (a bare `array()` or omit the key). MCP and function-calling tools require an input schema, but the MCP adapter synthesizes an empty-object one (`{"type":"object"}`) — defining it is not the ability's responsibility.

## Keep registration cheap at boot

Registration is lazy: `wp_abilities_api_init` fires once, the first time the registry is accessed in a request — not on every page load. But when it fires, *every* registered ability's registration code runs, even if the request uses one or none. So do no DB queries, remote calls, directory scans, or `wp-admin/includes` loads in the constructor or while building `$args`. Build schemas from constants; defer real work to the callbacks, which run only when the ability is actually called.

## Default the callback's input argument

Declare both callbacks as `function ( $input = null )`. WordPress forwards `$input` only when `input_schema` is non-empty; without a PHP default, a no-input ability fatals with `ArgumentCountError` on the validated (indirect) path. See [input-schema-gotchas.md](input-schema-gotchas.md).

## Naming and parameter charset

Ability name: only `a-z`, `0-9`, `-`, and exactly one `/`, with the plugin slug as the namespace. Category slug: only `a-z`, `0-9`, `-` — no slash, no leading/trailing/doubled dash. How to *choose* a name and write parameter descriptions so a stranger could call it correctly: [naming-and-description.md](naming-and-description.md).

## Output shape (authoring)

Return a flat, closed, high-signal projection — only the fields the AI needs, never the raw REST/core body. Wrap every collection in a named object field (`array( 'items' => $rows, 'total' => $n )`), never a bare top-level list: projected through MCP the return lands in `structuredContent`, which must be an object. (The verify-side lint for this lives in the `wp-abilities-verify` skill's schema-lints reference.)

## Annotations: absent-value defaults and the MCP-only hints

Building on "set all three explicitly" above, know what an *absent* annotation means, because each consumer fills the gap differently. WordPress stores `null`; the MCP client then treats absent `readonly` as `false`, absent `destructive` as **`true`**, and absent `idempotent` as `false`. So an unmarked write is treated as destructive — but that default lives in the MCP client, not WordPress. Only `readonly`/`destructive`/`idempotent` are WP-core annotations (the adapter maps them to `readOnlyHint`/`destructiveHint`/`idempotentHint`). `openWorldHint` and `title` are MCP-only `ToolAnnotations` with no core counterpart; the adapter forwards `openWorldHint` if you add it to `meta.annotations`, and non-MCP consumers ignore it. When targeting MCP, set `openWorldHint: false` for closed-world local-DB abilities and `true` for anything reaching the open internet. For a many-author catalog, consider a standing structural test that fails the build when a write (`readonly !== true`) ships without an explicit `destructive` boolean — so the classification can't be forgotten.

## Idempotency and reversibility

Set `idempotent` to the ability's real per-call semantics, because a consumer's retry-after-ambiguous-failure depends on it: detach-terms is idempotent (removing absent terms no-ops); append-terms is not. Where the resource supports it, prefer a reversible trash ability over permanent delete; reserve permanent, no-trash deletion for a separate ability that requires explicit `force: true` plus a confirmation step, with a description that leads with "Permanently" and closes with "This cannot be undone."

## Multisite: switching sites safely

Switch with `switch_to_blog()` only inside a `try`/`finally` that always calls `restore_current_blog()`, even on error. Resolve the site identifier through one central resolver (numeric id or URL → blog id; exact domain first, then `www` fallback). Never hand-roll per-ability site parsing. An ability has no core `scope` field, so record network / install-wide / user-identity scope as a design discipline (see the `wp-abilities-audit` skill).

## Lifecycle

An ability ID is a live contract that agents and saved consumer settings depend on. Rename via an alias, deprecate before removal, and point the agent at the successor — see [lifecycle.md](lifecycle.md).

## References

- Abilities API handbook: https://developer.wordpress.org/apis/abilities-api/
- Dev note: https://make.wordpress.org/core/2025/11/10/abilities-api-in-wordpress-6-9/
- WordPress MCP adapter package — source of `meta.mcp.public` / `meta.mcp.type` contract. The adapter ships as a packaged dependency; verify the meta-key names against the package version your plugin pulls in.
