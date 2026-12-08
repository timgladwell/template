# CLAUDE.md

Guidance for Claude Code in this repository. It holds only what applies
repo-wide; anything tied to specific code is a comment on that code, so read
the file before changing it.

Where every kind of information lives, and how work moves through issues,
branches, PRs and commits:

@CONTRIBUTING.md

<!-- TEMPORARY(until: 2027-02-28, issue: #14): a first-draft skeleton. A repo
created from this template replaces each section's comment with its own
content, and deletes sections it doesn't need. Whether CONTRIBUTING.md stays a
whole-file import is decided in #10. -->

## Purpose

<!-- What this repo is for, its kind of work (product, infrastructure, website,
...) and anything about its users that shapes every change. -->

This repo holds the development process, conventions and repository settings
common to Tim's repos. Repos adopt it, and changes that prove common in a repo
move back up to it (#1).

## Boundaries

<!-- What Claude must not touch, and the exceptions. For example: production
is changed only by a person running the command Claude writes out; read-only
access through a scoped tool may be allowed. -->

## Principles

<!-- The principles every change is held to, for this repo's kind of work. -->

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

## Commands

<!-- Build, test, and run what CI runs, locally. Name the subagent in
.claude/agents/ that runs the checks. -->

## Architecture

<!-- The system in outline, with a table linking each decision to its ADR. -->

## When to read what

Open these only when the trigger applies. The fact each one is most often
needed for is inlined, so the common case needs no read.

| File | Open it when | Fact you usually want |
| --- | --- | --- |
| [`docs/adr/README.md`](docs/adr/README.md) | Writing or revising an ADR | The changelog goes directly after the header, newest row last |
| [`docs/runbooks.md`](docs/runbooks.md) | Before a change a runbook covers | Runbooks are listed by kind: operational, maintenance, provisioning |
