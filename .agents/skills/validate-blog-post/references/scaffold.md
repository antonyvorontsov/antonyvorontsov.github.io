# Create a post from supplied text

Read the [post guide](../../../../specs/guides/add-new-post.md). Preserve the source's claims, examples, code and structure. Use the supplied title, description, tags and date when available. Derive a concise title and description from the text, reuse relevant existing tag slugs and use today's local date for unspecified metadata. An explicitly empty tag list is valid. Ask about language if it is ambiguous and about translation if the requested language set is unclear. Keep a single-language draft if the user requests one.

1. Choose a unique English kebab-case slug. Check both the bundle directory names and published slugs and aliases in the relevant languages.
2. Use the next available numeric prefix, padded to at least two digits. A backdated post can use that prefix too. Renumber other bundles only if requested.
3. Create `content/posts/<NN>-<slug>/index.<lang>.md` for each requested language. Include `title`, `description`, `date`, `tags`, `slug` and `draft: true` unless the user asks for a publication-ready post without the draft flag. Keep paired metadata in sync. Translate faithfully when requested.
4. Use the intro structure in the post guide and assign explicit unique ASCII anchors to every Markdown heading. Preserve usable anchors supplied with the source and keep corresponding anchors across translations where practical. Put supplied images in the post bundle and report any references with missing assets.
5. Run the review and build checks from the skill. Report the created paths, languages, slug, date, tags and draft status, including defaults you selected.
