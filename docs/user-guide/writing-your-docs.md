# Writing Your Docs

Documentation source lives entirely in the `docs/` directory as plain Markdown files. There's no MDX, no front matter requirement, and no special file extension — a page is just a `.md` file.

## Adding a page

Create a Markdown file anywhere under `docs/` and add it to the `nav` section of `mkdocs.yml`:

```yaml
nav:
  - Home: index.md
  - Getting Started: getting-started.md
  - User Guide:
      - Writing your docs: user-guide/writing-your-docs.md
      - Styling your docs: user-guide/styling-your-docs.md
```

If you omit the `nav` key entirely, MkDocs falls back to an automatically generated navigation based on the files it finds in `docs/`.

## Folders become nested sections

Nesting a file inside a subfolder — like `user-guide/writing-your-docs.md` — and grouping it under a heading in `nav` is what produces the collapsible sidebar section you see on the left of this page.

## Linking between pages

Internal links use normal relative Markdown links and point at the source `.md` path, not the built URL:

```markdown
See [Styling your docs](styling-your-docs.md) for theme options.
```

MkDocs rewrites these to the correct output path at build time.
