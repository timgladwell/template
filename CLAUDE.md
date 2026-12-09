# CLAUDE.md

Guidance for Claude Code in this repository. It holds only what applies
repo-wide; anything tied to specific code is a comment on that code, so read
the file before changing it.

Where every kind of information lives, and how work moves through issues,
branches, PRs and commits:

@CONTRIBUTING.md

## Purpose

This repo holds the development process, conventions and repository settings
common to Tim's repos. Repos adopt it, and changes that prove common in a repo
move back up to it (#1).

## Principles

1. **The template proposes; each repo decides.** Every repo owns every one of
   its files, those that started as template copies included, and keeps
   changing them as its process evolves. A process is defaults plus the
   exceptions a repo needs, because no single process fits every kind of
   work. The template's job is to spread practice, not to enforce it: a
   practice that proves itself in one repo moves up here, and from here it is
   offered to the others, which adopt, adapt or decline it.

   So a change moves up from a session in this repo, and down from a session
   in each receiving repo, because that repo knows best how the change lands
   there. A difference between a repo and the template is not drift to
   correct. A deliberate override is the repo's decision, changed while working
   on that repo, never while syncing. A template change the repo declined is a
   decision too, and each sync reconsiders it in light of what has been
   learned since.

## Architecture

- **`skeleton/`** is what the template offers: the files a repo copies, at the
  paths it copies them to. A change there is a change to the template.
- **The root** is this repo's own copy of the skeleton. This repo is the
  skeleton's first consumer, and takes in a change to `skeleton/` the way any
  receiving repo would. Its copy may differ from `skeleton/`.

## When to read what

Open these only when the trigger applies. The fact each one is most often
needed for is inlined, so the common case needs no read.

| File | Open it when | Fact you usually want |
| --- | --- | --- |
| [`docs/adr/README.md`](docs/adr/README.md) | Writing or revising an ADR | The changelog goes directly after the header, newest row last |
| [`docs/runbooks.md`](docs/runbooks.md) | Before a change a runbook covers | Runbooks are listed by kind: operational, maintenance, provisioning |
| [`docs/runbooks/change-a-template-derived-file.md`](docs/runbooks/change-a-template-derived-file.md) | Changing a root file that came from `skeleton/` | The PR body gets a `## Template change` section: the gap, the change, and whether it might suit every repo |
