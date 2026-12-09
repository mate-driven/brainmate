# ADR-0002: Choose the stack

- **Status:** Proposed
- **Date:** 2026-11-28

## Context

Everything after this decision depends on it: the scaffolding, CI, the data model and the first features. It is also hard to undo, since changing a language or a framework later means rewriting what was built on top.

The product sets the constraints:

- **Desktop is the full experience.** The app has to read the person's own notes, such as an Obsidian vault, straight from disk, and keep working offline.
- **Mobile comes later and stays light:** offline reading plus a queue of actions that are sent when the phone reconnects.
- **Groups need a server.** Archipelagos, members, bridges and read signatures are shared between people, so they live in a backend with a database.
- **The team is small and learning.** One language across every layer means fewer things to learn at once, and anyone can work on any part of a feature.

## Options

**Language**
- **TypeScript everywhere.** One language for the interface, the desktop shell and the backend, with types shared between client and server. Some of the team already use it.
- **A different language for the backend**, such as Java or Python. Each one is a fine choice on its own, but splitting languages splits the team and duplicates the types at the boundary.

**Desktop shell**
- **Electron.** It bundles Node, so reading files from disk is written in the same language as the rest. The downside is a larger download and more memory.
- **Tauri.** Smaller and lighter, but native code is written in Rust, which nobody on the team uses yet.
- **Web only, without a shell.** The simplest option, but browser access to local folders is limited and differs between browsers, so reading a vault reliably and offline is not possible.

**Interface**
- **React with Vite.** The largest ecosystem, and some of the team have built projects with it.
- **Angular.** Complete and opinionated, but heavier to learn for most of the team.
- **Svelte or Vue.** Lighter, but with less shared experience on the team.

**Database (server side)**
- **PostgreSQL.** Relational, which fits groups, members and bridges, with JSON columns for flexible data such as event payloads. Easy to host.
- **SQLite.** No server to run, but a weaker fit for many people writing to the same data.
- **MongoDB.** Flexible documents, but the core of the model is relational.

## Decision

We use **TypeScript in every layer**:

- The interface is a **single-page application in React, built with Vite**. The same application runs on desktop and, later, on mobile.
- On desktop, a **thin Electron shell** wraps it. The shell is the only part that touches the file system, through a port the application defines, so a source other than an Obsidian vault can be added later.
- The **backend runs on Node**, with **PostgreSQL** as its database.

Some choices stay open and are made when they are needed, each in its own decision:

- the backend framework and how the repository is laid out, during the scaffolding;
- how the project is run locally, including whether we use containers;
- where the desktop keeps its local cache;
- how mobile is packaged: an installable web app or a native wrapper of the same application.

## Consequences

- Anyone can work on any layer, and types are shared between the client and the server.
- Teammates who don't know TypeScript yet need time to study it. The first weeks have little complexity, which leaves room to practice.
- The desktop app is a larger download than a native one would be.
- Developing the backend needs a running PostgreSQL, so the setup has to be documented step by step.
- If the scaffolding turns up a surprise while this ADR is still Proposed, we update it in its pull request. Once Accepted, a change needs a new ADR.
