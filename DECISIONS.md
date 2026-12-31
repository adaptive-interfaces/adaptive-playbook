# DECISIONS.md (adaptive-playbook)

Design rationale for this repository.

These decisions were collected in December 2026, before archiving,
from `PLAYBOOK.md`, `README.md`, `MANIFEST.toml`, and `patterns/scaffold-new-repo.md`.
Each one names its source.

## D-001. Purpose of this repository

The playbook defines a repeatable execution protocol for configuring agents.
It is operational, not conceptual.
The manifest separates it from the guide and skill repositories
to prevent conceptual and operational drift.

Source: [README.md](./README.md), sections 1 and 2; [MANIFEST.toml](./MANIFEST.toml), `WHY.1`.

## D-002. Configure context rather than tune prompts

Output quality is determined by context configuration.
Prompts are task instructions; priors are the system.

Source: [README.md](./README.md), section 6; [PLAYBOOK.md](./PLAYBOOK.md), section 2.

## D-003. Load the layers in a fixed order

The order is ACS, ATD if applicable, AO config, AO context, and domain context.

Source: [PLAYBOOK.md](./PLAYBOOK.md), section 3.

## D-004. Require domain context for domain-driven work

Without it, output may be well-structured but incorrect.

Source: [PLAYBOOK.md](./PLAYBOOK.md), sections 4.3 and 5.4.

## D-005. Keep an engineer in the setup process

The agent infers conventions from evidence.
The engineer verifies them, corrects them, and fills gaps.
The playbook does not replace engineering judgment or eliminate review.

Source: [PLAYBOOK.md](./PLAYBOOK.md), sections 5.3 and 11.

## D-006. Discover the scaffold instead of listing its files

A new repository names its conventions source in `MANIFEST.toml`.
The agent discovers what belongs in the scaffold from that source and the target manifest,
not from a hard-coded list of files.

Source: [patterns/scaffold-new-repo.md](./patterns/scaffold-new-repo.md), Commit 3.

## D-007. Generate scaffolds in a separate review folder

The agent does not write into the target repository.
The user reviews the scaffold and decides what to copy.

Source: [patterns/scaffold-new-repo.md](./patterns/scaffold-new-repo.md), Commit 3.

## D-008. Author decisions and operating guides fresh

`DECISIONS.md` and `SKILL.md` cannot be derived from the conventions source.
Each repository needs its own.

Source: [patterns/scaffold-new-repo.md](./patterns/scaffold-new-repo.md),
"What gets authored fresh".
