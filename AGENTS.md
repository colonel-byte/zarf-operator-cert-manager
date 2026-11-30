# Working in this repository

This repository packages [cert-manager](https://cert-manager.io) as a Zarf package. The upstream jetstack chart (`oci://quay.io/jetstack/charts/cert-manager`) is the single source of truth: the package version, the `x-artifacts.chart` ref, and the chart tag in `common/zarf.yaml` all pin the same chart version and move together via renovate, and the images list is derived from that chart - never edited by hand.

## How the package fits together

- [`zarf.yaml`](zarf.yaml) holds metadata and two components per flavor: `cert-manager-images` (the image list) and `cert-manager-chart` (imports the chart from [`common/zarf.yaml`](common/zarf.yaml) and layers a per-flavor values file on top).
- **Do not hand-edit the images list.** [`.github/hack/zarf.sh`](.github/hack/zarf.sh) regenerates it from `zarf dev find-images` on every renovate PR; hand-written per-image fields (`id`, `source`) survive because the splice matches on the repository. New images belong in the chart or in `x-artifacts.chart`, not in the list directly.
- Every pinned version carries a `# renovate: datasource=... depName=...` comment on the line above it - that comment is what lets renovate move the pin. A pin without one never updates.
- Build and lint locally with `zarf package create --confirm . --flavor upstream` and `zarf dev lint .`.

# Markdown line formatting

## Do not hard-wrap lines in Markdown documents

Markdown files should NOT have hard-wrapped or truncated lines. Instead, write full paragraphs and list items on single, continuous lines without manual line breaks, letting editors and renderers handle line wrapping dynamically.

- Write entire paragraphs or list items on a single line without manual line breaks / hard wraps.
- Let editors and rendering tools handle line wrapping dynamically.

## Pad table cells so the columns line up

Tables are written in their aligned form, so that the source reads as a table and a reviewer can see the columns without rendering the file. Pad every cell with spaces to the width of the widest cell in its column, keep one space of padding inside each pipe, and run the dashes of the delimiter row out to that same width. Every line of the table then has the same length.

Write this:

```markdown
| Path                                   | What it holds     |
| -------------------------------------- | ----------------- |
| `.spec.config.registries[N].auth.user` | Registry username |
```

Not this:

```markdown
| Path | What it holds |
| --- | --- |
| `.spec.config.registries[N].auth.user` | Registry username |
```

Adding a row that is wider than the column repads the whole table, which is expected - the alignment is part of the content, not a one-time cleanup.

## Writing style

Use `-` (hyphen), not `—` (em dash), wherever a hyphen reads fine.

# Git

## Commit messages

Keep commit messages to a short title only - no body paragraph explaining the change. End with a `Co-Authored-By` trailer.

```
chore(resources): updated resources files

Co-Authored-By: Claude Sonnet 5 <noreply@anthropic.com>
```
