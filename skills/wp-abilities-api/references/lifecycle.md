# Lifecycle — versioning, deprecation, removal

A registered ability name is a LIVE CONTRACT. Agents call it by name, and consumers persist it in saved settings (an MCP exposure list, an approval allow-list). Renaming or removing one is a first-class, user-visible event — not a cleanup you do in passing.

## Rename via an alias, never a hard rename

When a name must change, keep the OLD name resolving so saved settings migrate silently and a legacy `tools/call` for the old name still works — while discovery (`tools/list`, search) shows only the canonical new name. Aliases are for renames only — one old name pointing at one canonical ability; don't use an alias to group several abilities (that's a facade, see `token-efficiency-and-scale.md`).

## Deprecate before removal

When core or another plugin ships the official replacement for an ability this plugin defined as a stopgap, deprecate first and remove later. Fire the standard WordPress deprecation notices: `_deprecated_function()` / `_deprecated_hook()` for the ability and any function it exposes; `apply_filters_deprecated()` / `do_action_deprecated()` for any hook it owns. Name the replacement in the deprecation message AND in the description, then remove in a LATER release.

## Route the agent to the successor during the window

A deprecation notice is for integrators reading logs; the agent never sees it. So during the window, name the successor where the AGENT reads it: in the description ("Deprecated — use `core/get-thing` instead.") and in the `WP_Error` recovery path if the old ability now refuses to run.

## Removal is a user-visible change

Removing an ability is a user-visible behaviour change. Announce it in release notes, do it on a major-version boundary where you can, and only after the deprecation window has given consumers time to migrate to the named successor.
