---
name: add-post-to-series
description: Add or move Hugo posts in a series, create its landing pages, or change its reading order across Russian and English.
---

# Edit post series

Read the [series spec](../../../specs/components/series.md) and [frontmatter reference](../../../specs/data-model/frontmatter-reference.md). A series ID is the English kebab-case basename of its landing pages. Post membership lives in YAML frontmatter as `series: {name: <id>, number: <integer>}`.

## Resolve the change

- **Attach or move.** Resolve the named post bundle and series first. If the post is omitted, use the only changed or untracked post bundle, excluding section indexes. Ask when the target is ambiguous. Use both existing translations unless the request is language-specific. If a post already belongs to another series, confirm the move only when the request does not already specify one. If it already has the requested assignment, keep its number unless a change was requested.
- **Create.** Resolve the ID and required languages from the request and target post. Use an existing landing page in the same language when present. For missing pages, use the series spec's explicit localized `url`, `outputs: [html]`, title and description. Derive the description from the supplied topic or material when sufficient. Add `draft: true` for a new landing page without a published member on that language. A standalone new series starts as a draft.
- **Reorder.** Determine the final order or number mapping before editing. Carry each post's final number across its in-scope translations. Preserve the order of unaffected entries and avoid renumbering gaps unless the requested order requires it. Include the old series when a move changes its membership.

## Check and apply

Inventory YAML frontmatter for all affected series and languages, including drafts and future-dated posts. Reserve a number if it is already used in any language being edited. Treat a legacy quoted integer as the same number for collision checks. For an append, default to the highest reserved number across those languages plus one, or one for a new series. Use positive unquoted integers for edited entries. If a requested slot conflicts, propose a collision-free mapping and ask only if the intended outcome is unclear.

Apply a fully specified request directly. Keep title, slug, date, tags, body, and publication status of existing posts intact. Review landing-page draft flags independently by language. When the user publishes the first member or asks to publish the series, remove the corresponding flag. If attaching an already published post to an existing draft series would leave a fallback link, surface the publication decision before applying that assignment.

Run `hugo --gc --minify` in a fresh temporary destination and a separate build with `--buildDrafts` when affected pages or members are drafts. Inspect the affected landing pages and post links in each language. Report the paths changed, final order and draft status per language. Distinguish public routes from draft preview routes.
