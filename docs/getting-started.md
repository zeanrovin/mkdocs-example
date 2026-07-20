# Getting Started

Install MkDocs with pip:

```bash
pip install mkdocs
```

Scaffold a new project:

```bash
mkdocs new my-project
cd my-project
```

That creates two things: a `mkdocs.yml` configuration file at the project root, and a `docs/` folder containing a single `index.md` page.

Start the live-reloading dev server:

```bash
mkdocs serve
```

The site is served at `http://127.0.0.1:8000` by default, and rebuilds automatically whenever a Markdown file changes.

When you're ready to publish, build the static site:

```bash
mkdocs build
```

This writes a fully static `site/` directory that you can deploy anywhere — no server-side runtime required.
