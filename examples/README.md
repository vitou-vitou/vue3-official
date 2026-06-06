# Examples

Local learning and experimentation apps at the repo root. Each subfolder is a standalone Vite project wired to the monorepo via `vue: "workspace:*"`.

## How this differs from other demo locations

| Location | Purpose |
| -------- | ------- |
| `examples/` (here) | Your sandbox — quick apps against local `vue` |
| `packages/vue/examples/` | Official static HTML demos (classic / composition API) |
| `packages-private/` | Maintainer tooling (SFC playground, template explorer, dts tests) |

## Available examples

- **[starter](./starter/)** — minimal Vite + Vue SFC counter app

## Run the starter

From the repo root (after `pnpm i`):

```bash
pnpm --filter vue-example-starter dev
```

Or from the example directory:

```bash
cd examples/starter && pnpm dev
```

If dev fails because local `vue` packages are not built yet, run from repo root:

```bash
pnpm run build-all-cjs && pnpm run build-runtime-esm
```

This builds the CJS artifacts Vite needs to load `@vitejs/plugin-vue`, plus the ESM runtime the app imports.
