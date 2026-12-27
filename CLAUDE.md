# mediateka-api

REST API for a personal media list (books, movies, series, games). Express 5, Prisma 7 + SQLite, Zod 4. Node >=24 runs the `.ts` files directly.

## Docs

- `PRD.md` — read before changing behaviour, adding a feature, or answering a product question. It holds the business rules and the open questions.
- `ROADMAP.md` — read when picking the next task or asked what is planned.

## Reuse before writing

Layering is router → `validate` → controller → service → Prisma. Feature folders: `src/auth/`, `src/media/`.

- Request validation: `validate({ body, query, params })` in `src/middleware/validate.ts`. Parsed query and params are in `res.locals.query` / `res.locals.params`; only body replaces `req.body`.
- Media schemas in `src/media/media.schema.ts`: `createMediaSchema`, `updateMediaSchema`, `listMediaQuerySchema`, `mediaIdParamsSchema`, `ratingSchema`, `mediaTypeSchema`, `mediaStatusSchema`. Extend these; do not redefine title, rating or enum rules.
- Auth schemas in `src/auth/auth.schema.ts`: `emailSchema`, `registerSchema`, `loginSchema`.
- Status/rating/`completedAt` logic: `applyCompletionRule` in `src/media/completion-rule.ts`. Every create and update goes through it.
- Errors: throw `createError(status, message)` (http-errors) or let a `ZodError` propagate; `src/middleware/error-handler.ts` shapes both. Unknown errors become 500.
- Auth: `authenticate`, `getAuthUser`, and the cookie helpers in `src/middleware/authenticate.ts`; `hashToken` in `src/helpers/hash-token.ts`.
- Env: read config from `env` in `src/config/env.ts`, not `process.env`.
- Prisma client: `src/db/prisma.ts`. Logging: `src/logger.ts`.

## Checks

Run with Node 24 (`engines`, `.npmrc` has `engine-strict=true`). Each of these passed on the current tree:

- `npm run lint`
- `npm run typecheck`
- `npm run format:check`

Fix formatting with `npm run format`.

## Pitfalls

- Every media query filters by `userId`. A foreign id answers 404, never 403.
- Input schemas are `z.strictObject`; unknown fields give 400. `completedAt` is not an input field.
- Imports use the `.ts` extension, and TypeScript must stay erasable (`erasableSyntaxOnly`): no enums, namespaces or parameter properties. Use the Prisma-generated enums from `generated/prisma/enums.ts`.
- `generated/` (Prisma client) is gitignored; `npm run setup` creates it.
- `npm run db:reset` wipes `dev.db` and reseeds. The test suite's global setup (`vitest.global-setup.ts`) deletes `test.db` and runs `prisma migrate deploy` against it. Run neither without the user's say-so.
- Seed login: `demo@example.com` / `password123`.
- `NODE_ENV=test` silences the logger; the `secure` cookie flag is on only when `NODE_ENV=production`.
- Tests are supertest integration tests that import `app` directly; follow `src/media/media.router.test.ts` for style.
