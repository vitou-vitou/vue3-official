# Vue Example Starter

Minimal Vite + Vue single-file component app. It depends on the local monorepo `vue` package (`workspace:*`), not npm `latest`.

## Prerequisites

- Node.js 20+
- Dependencies installed from repo root: `pnpm i`
- Built Vue monorepo artifacts (on a fresh clone):

```bash
# from repo root
pnpm run build-all-cjs && pnpm run build-runtime-esm
```

This builds CJS packages for Node (required when Vite loads `@vitejs/plugin-vue`) and ESM runtime bundles for the browser.

## Run

From repo root:

```bash
pnpm --filter vue-example-starter dev
```

Or from this directory:

```bash
pnpm dev
```

Open the URL Vite prints (usually `http://localhost:5173`). Click the button to increment the counter.

## Build

```bash
pnpm build
pnpm serve
```
