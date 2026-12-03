# tex-style
My tex style

Repo link: https://github.com/williamradaic/tex-style

Git local path: `~/phd/tools/tex-style`

## Installation

TeX finds these files through a symlink in TinyTeX's local tree, so edits in the repo take effect immediately (no syncing):

```
~/Library/TinyTeX/texmf-local/tex/latex/wr-style -> ~/phd/tools/tex-style
```

To recreate it on a new machine:

```bash
ln -s ~/phd/tools/tex-style "$(kpsewhich -var-value TEXMFLOCAL)/tex/latex/wr-style"
```

For Overleaf, upload `wrp.sty` and the class file(s) a document uses to the project root.

## Auto-built PDFs (GitHub Actions)

`.github/workflows/build-pdf.yml` is a reusable workflow. It compiles every root `.tex` file in a repo (any file with a `\documentclass` line, except `subfiles` children and the `local/`, `overleaf/`, `dropbox`, `build/` folders) using LuaLaTeX and these style files. It then publishes the PDFs as assets of a rolling GitHub Release tagged `latest`, so compiled PDFs never have to be committed.

To use it in a repo, add `.github/workflows/build-pdf.yml` (copy one from `econ230a-fall2026`), whose job is:

```yaml
jobs:
  build:
    uses: williamradaic/tex-style/.github/workflows/build-pdf.yml@main
```

PDFs: `https://github.com/williamradaic/<repo>/releases/latest`. Direct link: `.../releases/download/latest/<name>.pdf`, where `<name>` is the `.tex` basename, or its path with `/` replaced by `-` when two documents share a basename. If a document fails to compile, its previous PDF stays up, the release notes list the failure, and the run is marked failed.
