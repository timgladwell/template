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
