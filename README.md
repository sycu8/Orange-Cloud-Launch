# OCLaunch

[**Open OCLaunch**](https://launch.orangecloud.vn/) &nbsp; · &nbsp; [Quick start (local)](#quick-start-local) · [Documentation](#documentation) · [Scripts](#scripts)

OCLaunch helps founders collect product feedback, review proposed improvements and track releases on Cloudflare Workers.

Ghi nhận phản hồi, chọn thay đổi cần làm và theo dõi bản phát hành của từng sản phẩm.

> **Try it** · Follow one piece of feedback from a user report through review to the release that addresses it.

[Staging](https://launch-staging.orangecloud.vn/) · [Orange Cloud](https://orangecloud.vn/)

## Stack

- React + Vite + TypeScript + Tailwind (`apps/web`)
- Cloudflare Workers + Hono API + Static Assets (`workers/platform`)
- D1 (authoritative data) + private R2 (artifacts)
- Shared Zod schemas/tokens (`packages/shared`)

## Quick start (local)

```bash
npm install
npm run build -w @oclaunch/shared
npm run build -w @oclaunch/web
npm run db:migrate:local -w @oclaunch/platform
npm run dev -w @oclaunch/platform
```

Open `http://localhost:8787`. Use **Continue as local founder** on the sign-in page (labeled dev bypass) or register a passkey.

For a split Vite UI + API proxy:

```bash
npm run dev
```

UI: `http://localhost:5173` · API: `http://localhost:8787` (passkey CSRF allows both local origins)

## Scripts

| Command | Purpose |
|---------|---------|
| `npm run build` | Shared + web + worker dry-run bundle |
| `npm run typecheck` | TypeScript across workspaces |
| `npm test` | Unit tests |
| `npm run db:migrate:local` | Apply D1 migrations locally |

## Documentation

- [Architecture & binding map](docs/architecture.md)
- [Deployment checklist](docs/deployment.md)
- [Development & integrations](docs/development.md)

## Status

This repository implements the OCLaunch MVP control plane and UI. Browser Run human-tester snapshots are on by default. GitHub draft PR, Workers AI suggestions, Sandbox builds, and live project-domain DNS require owner credentials and deploy approval — see Integrations in the app and `docs/deployment.md`.
