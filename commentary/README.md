# Commentary

Put Markdown commentary files here (one per contributor, or however you'd
like to organize them -- salpinx reads every `*.md` file directly in this
directory). Each file:

```markdown
---
author: Casey Dué
shortname: due
---

@urn:cts:greekLit:tlg0012.tlg001:1.1
:tags: rage, Achilles, proem, epic poetry
:contributors: username, username2

Markdown body of the comment on the above citation.

---

@urn:cts:greekLit:tlg0012.tlg001:1.2

Another comment.
```

- YAML front matter (`author` or `authors: [...]`, plus anything else you
  want) describes the contributor.
- Each entry starts with a bare `@urn:cts:<work>:<citation>` line -- the
  citation can be a single reference (`1.1`) or a range (`2.10-2.15`).
- Optional `:key: value` metadata lines follow, then a blank line, then the
  Markdown body.
- Entries are separated by a line containing only `---`.
- A heading (e.g. `## Book 1`) before an entry sets a `section` label shown
  above that entry and any that follow, until the next heading.
