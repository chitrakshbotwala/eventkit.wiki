# Branches and Repository Layout

## Layout

```
packages/shared   Zod schemas, canonical JSON, Ed25519 manifest signing, rotating QR codes,
                  hash chain, compliance policy, Flutter release + doctor parsers
apps/server       Fastify API, Prisma schema + seed, manifest resolver, mirror, scripts
apps/admin        React admin site (Vite, Tailwind, TanStack Query)
apps/desktop      Electron main (setup engine, phase-2 monitor), preload, React renderer
deploy            VPS files: Caddyfile, systemd unit, production .env template, update and backup scripts
```

## Branches

| Branch    | Contents                                                  | Deployed as                                        |
| --------- | --------------------------------------------------------- | -------------------------------------------------- |
| `main`    | Everything. All development happens here and CI runs here | (source of truth)                                  |
| `server`  | `packages/shared`, `apps/server`, `apps/admin`, `deploy/` | Cloned on the VPS, updated with `deploy/update.sh` |
| `desktop` | `packages/shared`, `apps/desktop`, the release workflow   | Tag `v*` here to build installers                  |

`server` and `desktop` are generated from `main` by `scripts/split-branches.mjs`. The `Sync deploy branches` workflow runs it after CI passes on `main`. Each sync adds a commit on top, with no force pushes, so `git pull` keeps working on the VPS. Never commit to those branches directly.

## How the sync works

`scripts/split-branches.mjs` builds each branch's tree from `main` with git plumbing:

1. Read `main` into a temporary index.
2. Remove the paths that branch doesn't need.
3. Add a `BRANCH.md` note.
4. Commit the tree on top of the branch's previous head.

Because it never force-pushes, `git pull --ff-only` keeps working on the VPS. Each branch is fully buildable on its own, and the full pnpm lockfile stays valid, so `pnpm install --frozen-lockfile` works.

Run it by hand with `node scripts/split-branches.mjs --push`. Normally the **Sync deploy branches** workflow runs it after CI passes on `main`.
