---
name: qshield
description: Inspect post-quantum hybrid TLS readiness and safely inject QShield monitor hooks into Node.js, Next.js 15/16, Express 4/5, Fastify 4/5, Hono 4, or Cloudflare Worker projects.
---

# QShield Agent Skill

Use this skill when a user asks to check post-quantum readiness, audit cryptographic calls, or integrate QShield into a web application.

## Rules

1. Prefer `npx qshield@latest` (or `node node_modules/qshield/cli/index.js` if installed) so the target project's `package.json` and lockfiles remain untouched.
2. Always use `--format json` when parsing output programmatically.
3. Always run `--dry-run` before `--apply` for `init` and `eject`.
4. Never enable live denial, modify TLS termination settings, or commit `.qshield-journal`, `.qshield-stage`, or `.qshield-lock`.

## Workflow

### 1. Check runtime capability and static crypto usage

```sh
npx qshield@latest doctor --format json
npx qshield@latest audit --format json
```

- `doctor` reports whether Node.js WebCrypto advertises `ML-KEM-768` key generation support. It does not prove live connection negotiation.
- `audit` performs an offline AST scan of `.js`/`.ts` files without executing project code.

### 2. Identify the target app directory (`--target`)

In a monorepo (e.g., `apps/web`), pass `--target apps/web`. In a single-app repo, pass `--target .`.

Supported layouts:
- **Next.js 15 / 16** (`app/` or `src/app/`, no existing `instrumentation.*`) -> creates `instrumentation.js` or `src/instrumentation.js` (auto-loaded by Next.js).
- **Express 4 / 5** (`app.js` exporting `app` without `listen`) -> creates `qshield-server.mjs`. Update the separate server launcher to import `{ server } from "./qshield-server.mjs"`.
- **Fastify 4 / 5** (`app.js` ESM exporting `app` without `listen`) -> creates `qshield-fastify.mjs`. Import `{ app } from "./qshield-fastify.mjs"` in the separate launcher.
- **Hono 4** (`app.js` ESM exporting `app` without `serve(`) -> creates `qshield-hono.mjs`. Import `{ fetch } from "./qshield-hono.mjs"` in your server or Worker.
- **Cloudflare Worker** (`wrangler.toml`, `wrangler.jsonc`, or `wrangler.json`) -> creates `qshield-worker.mjs`. Call `observe(request)` inside the `fetch` handler.

### 3. Preview, apply, and verify

```sh
npx qshield@latest init --target <dir> --dry-run --format json
npx qshield@latest init --target <dir> --apply --format json
```

After `--apply`:
- Remind the user to keep `.qshield-journal`, `.qshield-stage`, and `.qshield-lock` in `.gitignore`.
- Run the app's existing typecheck/build command to confirm clean integration.

### 4. Rollback

```sh
npx qshield@latest eject --target <dir> --dry-run --format json
npx qshield@latest eject --target <dir> --apply --format json
```
