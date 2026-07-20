# Styling Your Docs

MkDocs ships with two built-in themes, selected via the `theme` key in `mkdocs.yml`:

```yaml
theme: mkdocs
```

- **`mkdocs`** — the default theme used on this page, with a top navigation bar and a collapsible left-hand sidebar.
- **`readthedocs`** — a theme modeled on the classic Read the Docs layout.

Neither requires any extra installation; both are bundled with the `mkdocs` package itself.

## Beyond the built-ins

Most real-world MkDocs sites use a third-party theme instead, and the most common choice by far is [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/), which adds things like instant search-as-you-type, dark mode, and a much larger set of Markdown extensions. Swapping to it is a one-line change:

```yaml
theme:
  name: material
```

This project intentionally sticks with the built-in default so the screenshots reflect what MkDocs gives you before you reach for anything else.
