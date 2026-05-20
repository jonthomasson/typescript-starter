# TypeScript Starter — Learn by Doing

A pre-configured TypeScript environment for the [Learn by Doing](https://learnbydoing.io) TypeScript course. Spins up in ~30 seconds on GitHub Codespaces — no local toolchain setup required.

## Quick start (Codespaces)

1. Open a TypeScript lesson on Learn by Doing.
2. Click **Open in Codespaces** in the lesson's environment bar.
3. Wait for the container to build (~30s first time, cached after).
4. Edit `src/main.ts` as the lesson guides you.
5. **Run your code** — pick whichever you like:
   - `Ctrl+Shift+B` (Mac: `Cmd+Shift+B`) → runs `npx tsx src/main.ts` (default build task).
   - `F5` → runs with the debugger attached (set breakpoints in the gutter).
   - `npx tsx src/main.ts` or `npm start` in the integrated terminal.

## What's in the box

- **Node.js LTS + TypeScript 5.9** on Debian (`mcr.microsoft.com/devcontainers/typescript-node:latest` image).
- **`tsx`** — runs `.ts` files directly with no separate compile step. Used for the dev loop.
- **VS Code TypeScript** support is built-in; this repo pins the workspace TS version via `typescript.tsdk` so the editor and the CLI agree on language features.
- **ESLint + Prettier** extensions recommended (format-on-save). Add the configs you want — none are pre-shipped, so the starter stays opinion-free until you ask.
- **GitHub CLI** pre-installed for pushing your work to a fork.
- A minimal `playground` package with `src/main.ts` as the entry point.

The `tsconfig.json` ships with **strict mode**, `noUncheckedIndexedAccess`, and `verbatimModuleSyntax` — the modern defaults the course teaches. `moduleResolution: "bundler"` matches what `tsx` expects and lets you write imports without `.js` extensions.

## Working locally instead

- **macOS / Linux:** install Node.js via [nodejs.org](https://nodejs.org/) or `nvm`.
- **Windows:** install Node.js from [nodejs.org](https://nodejs.org/), or use WSL2 + the Linux instructions.

Then `npm install && npm start` in the project root.

## Run, build, type-check, test

The package.json scripts mirror the VS Code tasks:

```
npm start          # tsx src/main.ts        — run without building
npm run typecheck  # tsc --noEmit           — verify types, no output
npm run build      # tsc                    — compile to dist/
npm test           # placeholder            — wire up your runner
```

## Using this as a template

This repo is published as a GitHub Template. To make your own copy:

1. Click **Use this template** at the top of the repo page.
2. Give your copy a name and create it.
3. Open the new repo in Codespaces (or clone locally).

The `codespaces.new` link on Learn by Doing handles step 1 and 2 automatically — it provisions a fresh Codespace from this template every time.
