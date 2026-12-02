# ms-post

Posts and comments service of the Volontariapp platform, exposed over gRPC.

## Overview

- Owns posts and comments in a dedicated PostgreSQL database (`ms_post`): create, update, delete and list posts, create, delete and list comments.
- Headless service: it only exposes gRPC endpoints (contracts from `proto-registry`, consumed through `@volontariapp/contracts` and `@volontariapp/contracts-nest`), called by the `api-gateway` with a signed internal token checked by `@volontariapp/auth`.
- Business logic, entities and repositories live in the shared package `@volontariapp/domain-post` (in `npm-packages`).
- Calls `ms-storage` (through `@volontariapp/storage-client`) to confirm the files attached to a post, and `ms-social` (`GetEventsRelatedToPosts`) to resolve the events linked to posts.
- Publishes domain events through the transactional outbox (`event_queue` table), relayed to Redis Streams by `outbox-runners`.

## gRPC API

`PostService`, implemented in `src/modules/post/controllers/`:

| Kind | Methods |
| :--- | :--- |
| Commands | `CreatePost`, `UpdatePost`, `DeletePost`, `CreateComment`, `DeleteComment` |
| Queries | `GetPost`, `ListPosts`, `ListPostsByIds`, `ListRecentPostsByAuthors`, `ListComments`, `ListCommentsByAuthor` |

Behaviour worth knowing:

- **Idempotent creation**: the post id is a UUID v5 derived from `<userId>:<idempotencyKey>` in the `POST_ID_NAMESPACE` namespace, so a retried `CreatePost` maps to the same post.
- **Media**: when a post has files, `CreatePost` asks `ms-storage` to confirm the attachment. If `ms-storage` is unavailable, the post is created with `media_status=PENDING` and the attachment is resolved asynchronously.
- **Saga status**: posts and comments carry a `saga_status` column (`PENDING` by default, `DONE`, `CANCEL`).
- **In-memory caches**: bounded TTL caches per pod for the post list total (10 s) and for post to event links (30 s for a link, 5 s for no link), see `src/modules/post/providers/`.

## Events

Written to `event_queue` by `@volontariapp/domain-post`:

| Event | When |
| :--- | :--- |
| `post.created`, `post.deleted` | A post is created or deleted |
| `post.comment.created`, `post.comment.deleted` | A comment is created or deleted |

## Getting started

### Prerequisites

- Node.js 24 (the version used by the `Dockerfile`)
- Yarn 4 (`corepack enable`)
- A PostgreSQL instance; the shared local stack (PostgreSQL, Redis, and more) is provided by [`ci-tools`](https://github.com/Volontariapp/ci-tools)
- The internal token public key referenced by `auth.internalPublicKeyPath` (`certs/internal.pub` by default)

### Install and run

```bash
yarn install

# Run the database migrations against the local database
yarn migration:run:local

# Start with hot reload (NODE_ENV=local, or start:dev for NODE_ENV=development)
yarn start:local
```

The process serves gRPC on `microServices.msPostUrl` (default `localhost:5002`) and an HTTP server on `port` (default `3002`) for the health endpoint.

### Tests and lint

```bash
yarn test        # unit tests (*.spec.ts under src/)
yarn test:cov
yarn lint
```

End-to-end tests run in CI through the shared `ci-tools` E2E orchestrator.

### Migrations

```bash
yarn migration:generate
yarn migration:run:<local|dev|test|prod>
yarn migration:revert:<local|dev|test|prod>
```

`src/migrations/common/` holds the outbox and job audit tables shared across services; `src/migrations/domain/` holds posts, comments, media status, saga status and feed indexes.

## Configuration

Configuration is loaded by `@volontariapp/config` from `config/*.config.json` (selected by `NODE_ENV`) and validated against `CustomConfig` (`src/config/base-config.ts`). Environment variables override values through `config/custom-env-vars.json`:

| Variable | Config key | Purpose |
| :--- | :--- | :--- |
| `PORT` | `port` | HTTP port (health) |
| `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME`, `DB_MAX_POOL_SIZE`, `DB_SSL` | `db.*` | PostgreSQL connection |
| `LOGGER_LEVEL`, `LOGGER_FORMAT` | `logger.*` | Logging |
| `AUTH_INTERNAL_PUBLIC_KEY_PATH` | `auth.internalPublicKeyPath` | Verifies the internal token minted by the gateway |
| `MS_USER_URL`, `MS_POST_URL`, `MS_EVENT_URL`, `MS_SOCIAL_URL`, `MS_WS_URL`, `MS_STORAGE_URL` | `microServices.*` | gRPC addresses (own listen address and peers) |
| `POST_ID_NAMESPACE` | `postIdNamespace` | UUID namespace used to derive post ids (must be a UUID) |

## Project structure

```text
src/
├── main.ts                 # Bootstrap: config, logger, gRPC microservice
├── app.module.ts
├── config/                 # CustomConfig, AppConfigService, TypeORM data source
├── grpc/                   # gRPC client registrations
├── common/                 # Cache helpers, exception filter, validation pipe
├── migrations/             # common/ (outbox) and domain/ (posts, comments)
├── providers/database/     # TypeORM module
└── modules/post/           # Controllers, DTOs, transformers, caches, ms-social client
```

See [ARCHITECTURE.md](./ARCHITECTURE.md) for the split between this service and `@volontariapp/domain-post`.

## CI/CD

`.github/workflows/ci.yml` calls the reusable workflows of `ci-tools` (lint, tests, Docker image, E2E) and, on `main`, updates the submodule in the `deploy` repository (GitOps with ArgoCD).

## Related repositories

- [api-gateway](https://github.com/Volontariapp/api-gateway): REST entry point that calls this service
- [npm-packages](https://github.com/Volontariapp/npm-packages): `@volontariapp/domain-post` and the shared packages
- [proto-registry](https://github.com/Volontariapp/proto-registry): gRPC contracts
- [ms-social](https://github.com/Volontariapp/ms-social), [ms-storage](https://github.com/Volontariapp/ms-storage): services called by `ms-post`
- [outbox-runners](https://github.com/Volontariapp/outbox-runners), [post-processors-runner](https://github.com/Volontariapp/post-processors-runner)
- [ci-tools](https://github.com/Volontariapp/ci-tools), [deploy](https://github.com/Volontariapp/deploy)
- Organization: https://github.com/Volontariapp
