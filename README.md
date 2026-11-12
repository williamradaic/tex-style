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
