# BrainMate

> Provisional name.

A space where a small team's AI works over the knowledge the team itself has read and curated.

Each person keeps their own notes, private by default, and chooses which ones to share with their group. The AI only cites material that someone in the team has read, and every answer shows who read each source and when.

## Status

Early design. The first decisions will be recorded as ADRs in [`docs/adr/`](docs/adr/).

## Development

You need [Node.js](https://nodejs.org/) 26 and [pnpm](https://pnpm.io/). The repository pins the pnpm version, so either of these works:

```bash
corepack enable pnpm   # if corepack is installed
npm install -g pnpm    # otherwise
```

Then install the dependencies from the repository root:

```bash
pnpm install
```

| Command          | What it does                           |
| ---------------- | -------------------------------------- |
| `pnpm check`     | Lints and checks formatting with Biome |
| `pnpm check:fix` | Fixes what Biome can fix on its own    |
| `pnpm typecheck` | Type-checks every package              |
| `pnpm test`      | Runs every package's tests             |
| `pnpm build`     | Builds every package                   |

The project is a pnpm workspace: applications live in `apps/` and shared code in `packages/`. If you use VS Code, install the recommended Biome extension: the workspace settings already format and organize imports on save.

## Contributing

See the organization's [contributing guide](https://github.com/mate-driven/.github/blob/main/CONTRIBUTING.md) and [working agreements](https://github.com/mate-driven/.github/blob/main/working-agreements.md).

## License

To be decided, in an ADR.
