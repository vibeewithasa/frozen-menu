# Local development

This project is a React + TypeScript single-page application built with Vite.

## Prerequisites

- Node.js and npm
- A current browser for manual checks

## First run

```bash
npm ci
npm run dev
```

`npm ci` installs the dependency versions recorded in `package-lock.json`. Open the local URL printed by Vite.

## Validation commands

```bash
npm run typecheck
npm run lint
npm run build
npm run preview
```

`typecheck` runs TypeScript without emitting files; `lint` checks the source files with ESLint; `build` creates a production bundle in `dist/`; `preview` serves that bundle locally.

## Suggested change workflow

1. Make one focused change.
2. Run type checking and linting.
3. Build the app, then inspect the affected page in a browser.
4. Check desktop and mobile widths before committing.

The repository does not currently declare a `test` npm script. Use the manual testing checklist until automated coverage is added.

## Build and type-check separation

The current `build` script is `vite build`, while `typecheck` runs `tsc --noEmit`. Run both independently: a successful bundle is not evidence that the TypeScript check passed. The `lint` script treats warnings as errors. Record each exit status separately when handing off a change.

## When preview shows an older menu

`npm run dev` serves the source with live updates. `npm run preview` serves the existing `dist/` output, so edits to the catalog or public images need a fresh `npm run build` first. Check the URL printed by the command and reopen the preview after rebuilding. If an image still looks old, use the [cache verification steps](deployment.md#cache-verification-for-updated-images).
