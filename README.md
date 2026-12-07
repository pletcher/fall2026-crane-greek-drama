# My Edition

A reading environment built with [salpinx](https://github.com/PerseusDLCode/salpinx).

## Setup

```sh
uv sync
```

## Add your content

- Put TEI XML files (each declaring a `citeStructure`) in `tei/` -- see
  `tei/README.md`.
- Put Markdown commentary files in `commentary/` -- see
  `commentary/README.md`.

## Development

```sh
uv run salpinx dev
```

Then open http://localhost:4000.

## Build

```sh
uv run salpinx build
```

Writes the static site to `output/`. Deployment to GitHub Pages is handled
by `.github/workflows/deploy.yml` on every push to `main` -- enable GitHub
Pages for this repo (Settings -> Pages -> Source: GitHub Actions) once you
push.