# AGENTS.md

This repository is Anton Vorontsov's bilingual Hugo blog. Use the existing Hugo templates, vanilla HTML/CSS/JS and shared partials. See the [stack](specs/architecture/tech-stack.md) for architectural constraints and the [spec index](specs/README.md) for the documentation map. Specs describe current behavior. Verify discrepancies against the implementation and update the affected spec when changing behavior.

<!-- CODEGRAPH_START -->
## CodeGraph

If the repository root contains `.codegraph/`, use CodeGraph before searching or reading source to understand or locate code. Prefer `codegraph_explore` when available, or run `codegraph explore "<symbols or question>"`. When there is no index, use ordinary source navigation.
<!-- CODEGRAPH_END -->

## Before editing

- **Content and templates** — Read the [bilingual model](specs/conventions/bilingual-model.md). Russian is unprefixed and English lives under `/en/`. Preserve translation pairing and update both language files for shared UI strings or menu changes. Intentional single-language posts are supported.
- **Posts** — Follow the [post guide](specs/guides/add-new-post.md) and [frontmatter reference](specs/data-model/frontmatter-reference.md). Use `content/posts/<NN>-<slug>/index.<lang>.md`, an explicit English `slug` shared by translations, and bundle-local images. Hugo requires explicit, unique ASCII anchors on post Markdown headings.
- **Editorial workflows** — Use [`$validate-blog-post`](.agents/skills/validate-blog-post/SKILL.md) for post review or scaffolding, and [`$add-post-to-series`](.agents/skills/add-post-to-series/SKILL.md) for series membership and ordering. If the user asks to delegate, use [`blog-post-validator`](.codex/agents/blog-post-validator.toml) or [`series-editor`](.codex/agents/series-editor.toml). Claude Code uses the same workflows through its local skill entry points.
- **Features** — Start with the [feature guide](specs/guides/add-new-feature.md) and [component map](specs/components/README.md). Tags use Hugo's taxonomy. Series use a content section with manual ordering. Reuse shared partials and independently guard render code after `errorf`, which allows the template to continue executing.
- **URLs and SEO** — Preserve the [flat URL scheme and relative HTML links](specs/data-model/url-scheme.md). Keep the production base URL supplied by Pages in CI. Use `.RelPermalink | absURL` for crawler-facing page URLs in custom templates.

## Verify

1. Run `hugo --gc --minify` with Hugo Extended. The [build guide](specs/architecture/build-and-deploy.md) links to the deployment and PR workflows, which pin the same version.
2. Use a fresh output directory when verifying removed pages or draft exclusion. Preview drafts with `hugo server -D --renderToMemory` to keep their HTML out of the regular output directory.
3. Use `hugo server` to check the affected routes in both languages and follow the relevant [checklist](specs/guides/checklists.md). Use HTTP for search and check regular navigation separately if changing `file://` compatibility.
4. For SEO or URL changes, build with an explicit test `--baseURL` and inspect the generated metadata and sitemap. For comments, see the [Giscus configuration and opt-out](specs/components/comments.md).

A push to `master` triggers GitHub Pages deployment. PRs into `master` run a build check.
