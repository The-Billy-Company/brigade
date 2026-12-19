---
doc_radar:
  sentinels:
    - file: .markdownlint-cli2.jsonc
      contains: ['"filter": ["changelog.d/*.md", "!changelog.d/README.md"]', '"config": { "MD041": false }', '"combine": "merge"']
    - file: .github/workflows/release.yml
      contains: ['command: notes', '--notes-file /tmp/release-notes.md']
    - file: release-please-config.json
      contains: ['"always-update": true', '"include-component-in-tag": false', '"force-tag-creation": true']
      absent: ['"package-name"']
    - file: brigade.zig
      contains: ['.init(std.heap.page_allocator', 'allocation_check != 0', 'std.enums.EnumIndexer(std.log.Level)']
    - file: build.zig.zon
      contains: ['.minimum_zig_version = "0.16.0"', '.dependencies = .{}']
    - file: .github/workflows/ci.yml
      contains: ['ZIG_VERSION: 0.16.0', 'zoning==1.4.0', 'zizmor==1.30.1', 'version: "0.12.17"', "group: ci-${{ github.ref == 'refs/heads/main' && github.sha || github.ref }}"]
    - file: .github/workflows/release-please.yml
      contains: ['towncrier==26.9.0', 'export SOURCE_DATE_EPOCH', 'git diff --quiet HEAD -- CHANGELOG.md changelog.d']
---

# `changelog.d/`

`changelog.d/` holds per-change release fragments for `brigade`. Rather than
having every pull request edit [`../CHANGELOG.md`](../CHANGELOG.md) and fight
over merge conflicts, each change drops one standalone Markdown file here and
`towncrier` folds them into the changelog at release time.

```sh
towncrier create +<slug>.<type>.md
# write the fragment body, then on release:
towncrier build --version x.y.z
```

## Fragment rules

- **Naming**: `+<slug>.<type>.md`, where `<type>` is one of the categories
  defined in [`../towncrier.toml`](../towncrier.toml): `added`, `changed`,
  `deprecated`, `removed`, `fixed`, or `security`. Because `ignore` in
  `towncrier.toml` lists only `.gitkeep` and `README.md`, any typo in a
  filename fails the release build loudly instead of silently dropping the
  entry.
- **When to write one**: Include a fragment in the same PR as any
  user-visible, API, behavior, performance, or security change. Skip only for
  comment-only, formatting-only, or pure-internal refactors with zero
  observable delta — when in doubt, write one.
- **Formatting**: `wrap = false` in [`../towncrier.toml`](../towncrier.toml)
  preserves each fragment's own layout across paragraphs, lists, and fenced
  code blocks. Use dash bullets and fenced blocks to match
  [`../CHANGELOG.md`](../CHANGELOG.md).
