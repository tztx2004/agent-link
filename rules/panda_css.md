# Panda CSS

Applies only when the project uses Panda CSS (a `panda.config.ts` exists). Tailwind rules in `style_guidelines.md` §3 do not apply to these projects.

## Start from the project's real config

Before writing styles, read the project's Panda setup — through the Panda MCP tools when available (`get_config`, `get_tokens`, `get_semantic_tokens`, `get_recipes`, `get_patterns`, `get_conditions`, `get_text_styles`, `get_layer_styles`, `get_usage_report`), otherwise `panda.config.ts` and the generated `styled-system/`. Check current API syntax (`cva()`, `sva()` options) with context7 rather than memory.

## Standards

- **Styling API**: `css()`, `cva()`, `sva()`, `styled()` from the generated styled-system. No inline styles, no Tailwind.
- **Tokens**: reference design tokens (`colors.primary`, `spacing.4`), never raw values. New tokens go in `panda.config.ts` and are wired to semantic tokens.
- **Patterns first**: use built-in patterns (`flex`, `grid`, `stack`, `container`) before custom `css()` calls.
- **Recipes**: `cva()` for single-part variants, `sva()` slot recipes for multi-part components. Check that no existing recipe already covers a new one.
- **Property order inside `css()`**: layout → box model → typography → visuals → transitions.

## Checks

Confirm every token and recipe you reference exists in the project's config, re-read it after adding tokens, and when styles are missing from the build output, check the extraction settings (`include`, `exclude`, `jsxFramework`) first.
