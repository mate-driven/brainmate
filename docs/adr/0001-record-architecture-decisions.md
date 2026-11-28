# ADR-0001: Record architecture decisions

- **Status:** Proposed
- **Date:** 2026-11-28

## Context

Some decisions shape everything built after them: the stack, the data model, the license. The code shows what was decided, but not why, which alternatives were considered, or which constraints applied at the time.

Without that context, every new decision starts from scratch. It is hard to tell whether an earlier choice still holds, whether it can be changed safely, or whether an idea was already considered and discarded. Keeping the reasoning alive next to the code makes each later decision easier to make and to sustain.

## Options

- **Not recording them.** No effort today, but the reasoning lives only in people's memory and in scattered chats.
- **A wiki or a shared document.** Easy to write, but it lives apart from the code, goes out of date silently, and changes without review.
- **Architecture Decision Records (ADRs) in the repository.** Short documents, versioned with the code and reviewed in pull requests like any other change.

## Decision

We record every hard-to-undo decision as an ADR in `docs/adr/`, using [`template.md`](template.md).

- Files are numbered in order: `NNNN-short-title.md`.
- An ADR is proposed in a pull request with status Proposed, and becomes Accepted when the team agrees and the pull request is merged.
- An accepted ADR is never edited to change its decision. When a decision changes, a new ADR supersedes it, and the old one is marked Superseded with a link to the new one.
- Which decisions need an ADR follows the "hard to undo" tier in our [working agreements](https://github.com/mate-driven/.github/blob/main/working-agreements.md).

## Consequences

- Anyone can read why the project is the way it is, including the options we discarded.
- Important decisions take a little longer: someone has to write the ADR and the team has to review it.
- We need the discipline to write the ADR when the decision is made, not weeks later.
