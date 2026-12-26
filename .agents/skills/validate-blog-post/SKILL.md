---
name: validate-blog-post
description: Review an existing Hugo post for bilingual consistency, anchors, grammar, and formatting, or turn supplied text into a new post bundle when asked.
---

# Validate blog post

For an explicit request to create a post from supplied text, read [scaffolding](references/scaffold.md), then run the checks below. For review of supplied text alone, report on the text in chat. For an existing post, resolve the named path or slug first. If omitted, use the only changed or untracked post bundle under `content/posts/` as the target. Exclude section index files. Ask for the target if several or none match.

## Review

Read the [post guide](../../../specs/guides/add-new-post.md) and [frontmatter reference](../../../specs/data-model/frontmatter-reference.md). Review each existing language file and inspect the shared bundle assets as relevant.

- **Translations and metadata.** Check the bundle and language filenames, required fields, slug, dates, tag slugs, draft status and series membership. Compare values meant to stay in sync across translations. Flag an asymmetry that could affect publication or navigation. A single-language post is valid. Translate or add a language file when the user requests it.
- **Anchors.** Check all Markdown heading levels outside code fences. Each heading needs a unique explicit ASCII kebab-case anchor. Suggest a concrete replacement for a missing, invalid or duplicate anchor. Flag incoming links that could break if an existing ID changes.
- **Copy.** Report concrete grammar, spelling and punctuation issues with file, line, original and suggested wording. Preserve the author's voice and technical meaning.
- **Formatting.** Report Markdown and fenced-code issues. Apply mechanical edits when requested. Preserve list nesting, hard breaks, fence attributes, significant whitespace and code behavior. Code can contain indentation-sensitive syntax or multi-line literals.

A review is read-only. When the user requests edits, apply the requested fixes and inspect the diff for changes outside that scope. Build to a fresh temporary destination with `hugo --gc --minify`. Include `--buildDrafts` when the target is a draft and identify unrelated build failures separately. Verify that the expected page and language variants were generated. If Hugo is unavailable, state which checks remain unverified.

Report the files checked, translation and publication status, findings, edits and build result. Quote only the excerpts needed to understand each finding.
