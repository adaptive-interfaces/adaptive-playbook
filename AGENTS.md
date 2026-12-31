# AGENTS.md (adaptive-playbook)

## Scope

This repository provides the execution protocol for configuring agents.
Changes must preserve:

- the operational role; conceptual explanation belongs in `adaptive-guide`
- the order of the context layers in `PLAYBOOK.md`, section 3
- human review of generated scaffolds before anything is copied into a repository

Do not add behavior protocols, tool registries, team context schemas,
or domain-specific implementations to this repository.

## Requirements

This is a documentation repository.
It has no Python package and no test suite.
Commands and guidance must work on Windows, macOS, and Linux.
If shell-specific commands are unavoidable, provide both:

- PowerShell (Windows)
- bash/zsh (macOS/Linux)

## Common Tasks

Lint and format Markdown:

```shell
npx markdownlint-cli2 --fix
```

Run all hooks:

```shell
uvx pre-commit run --all-files
```

## Formatting Conventions

Document titles use the filename and repo name in parentheses:
`# DECISIONS.md (adaptive-playbook)`

Numbered decision sections use periods:
`## D-001. Purpose of this repository`

Avoid emdashes and endashes;
prefer semicolons, commas, or starting a new sentence.
Start each sentence on a new line to assist diffs.
Keep line length to 100 characters wherever possible.
Do not remove comments or annotations (e.g. WHY:).

## Agent Task Assignment

Before generating any content:

1. Read `SKILL.md`; it is the operating guide, not optional documentation.
2. Read `DECISIONS.md`; it explains why the project is the way it is.
