---
name: adaptive-playbook
description: >
  Use to configure an agent, step by step,
  so its output conforms to team conventions, structure, and domain expectations.
  Activate when setting up agent context for a repository,
  running a configured task,
  or scaffolding a new repository from a manifest.
---

# Adaptive Playbook (operating guide)

This file tells an agent how to use this repository.
The full process is [PLAYBOOK.md](./PLAYBOOK.md).
To start a new repository, use
[patterns/scaffold-new-repo.md](./patterns/scaffold-new-repo.md).

## 1. Scope

Use the playbook to set up priors, load context layers, run a task,
and evaluate the output.

Do not use it for:

- conceptual explanation; see `adaptive-guide`
- behavior, tool, or team context schemas; see ACS, ATD, and AO

## 2. Required Inputs

| Input | Required |
| --- | --- |
| Behavior discipline (ACS) | yes |
| Tool registry (ATD) | only when tools are non-trivial |
| AO config, declared conventions | yes |
| AO context, observed patterns | yes |
| Domain context | yes, for domain-driven work |

These files belong to the repository being configured.
Their locations are in section 4 of [PLAYBOOK.md](./PLAYBOOK.md).

Load them in this order, then read the task.

## 3. Who Does What

The agent generates the AO context from repository evidence.
The engineer reviews and corrects it, writes the domain context, and confirms priors.
Do not confirm a prior on the engineer's behalf.

## 4. Execution Rules

- Follow the repository structure exactly.
- Use config-driven values; do not inline constants.
- Conform to naming and layout conventions.
- Align logic with the domain definitions.

## 5. Evaluation

Check the output against sections 7 and 8 of [PLAYBOOK.md](./PLAYBOOK.md).
If it fails, identify the failure category,
update the matching config or context, and run the task again.
Iterate on priors, not prompts.

## 6. Stopping Conditions

- Stop if required information is missing.
- Stop when evidence is insufficient; do not guess.
- When scaffolding, write only to the separate review folder, never to the target repository.
