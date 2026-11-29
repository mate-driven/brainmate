# ADR-0003: Choose the license

- **Status:** Proposed
- **Date:** 2026-11-28

## Context

We want to share BrainMate with the community: as portfolio work for each of us, and as a tool other groups can use and improve. The repository is already public, but without a license nobody can legally use, copy or modify the code, so the license has to be chosen before the first lines of code.

It is also hard to undo. Changing a license later needs the agreement of everyone who has contributed.

## Options

- **MIT.** Short and permissive: anyone can use, modify and redistribute the code, including in closed products, as long as they keep the copyright notice. It is the most common license in the JavaScript ecosystem and the easiest to understand.
- **Apache 2.0.** Just as permissive, plus an explicit patent grant. Longer, and it asks for modified files to be marked.
- **AGPL.** Copyleft: anyone who offers a modified version as a service has to publish their changes. It protects the project from closed forks, but many companies and contributors avoid it, which limits adoption.

## Decision

We license BrainMate under the **MIT License**, with the copyright held by the project's contributors.

## Consequences

- Anyone can use and build on the project with no friction, which is what we want for adoption and for our portfolios.
- Someone could build a closed product on top of our code without sharing their changes. We accept that.
- Contributions are made under the same license, with no extra agreement to sign.
- Every dependency we add has to have a license compatible with MIT. We check it when the dependency is added.
