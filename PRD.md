# PRD: mediateka-api

## Product

A REST API (no frontend) where each user keeps one personal list of books, movies, series and games, and tracks progress and a rating. Each user is one person managing their own list. Users never see each other's items.

## Features

- Register, log in, log out, and read the current user (`/auth/*`). Registering logs the user in.
- Create, list, read, update and delete media items (`/media`).
- List filters by `status` and paginates (`page`, `perPage`), newest first.

## Business rules

Confirmed by the product owner:

1. Each user has a private list; other users' items are invisible.
2. Rating is an integer from 1 to 5.
3. Rating exists only on completed items.
4. There are no other rules or features.

Treated as in scope by that last statement (derived from code, not stated separately):

- Rating is optional on a completed item.
- `completedAt` is set by the server only.
- Duplicate titles are allowed.
- No extra filters, search, or account management.

## Open questions

The owner answered "no other rules", so these stay as recorded behaviour. Revisit if the owner wants otherwise:

- Can a rating be removed once set? Today `PATCH {rating: null}` is a 400.
- Is losing rating and `completedAt` when leaving `completed` intended?
- Should the client be able to backdate `completedAt`?
- Login protection (rate limiting), maximum password length, and session lifetime beyond a fixed 7 days.
- The next task for this project: not yet decided.

## Business rules taken from code

| Rule | Where |
| --- | --- |
| Rating allowed only when status is `completed`; otherwise 400 | `src/media/completion-rule.ts:22-31` |
| Leaving `completed` clears rating and `completedAt` | `src/media/completion-rule.ts:32` |
| Becoming `completed` sets `completedAt` to now; rating is the one sent or null | `src/media/completion-rule.ts:43` |
| Staying `completed` keeps `completedAt`; rating is new or old | `src/media/completion-rule.ts:35-41` |
| Rating is an integer 1-5 | `src/media/media.schema.ts:9` |
| Title is trimmed, 1-100 characters | `src/media/media.schema.ts:7` |
| Status defaults to `planned` on create | `src/media/media.schema.ts:14` |
| Types: book, movie, series, game; statuses: planned, in_progress, completed | `prisma/schema.prisma:11-22` |
| PATCH needs at least one field; unknown fields rejected | `src/media/media.schema.ts:18-29` |
| `perPage` 1-100 (default 20), `page` >= 1 | `src/media/media.schema.ts:33-34` |
| List newest first; response has `totalItems`, `totalPages` | `src/media/media.service.ts:51-63` |
| Items are scoped by `userId`; another user's item gives 404 | `src/media/media.service.ts:66-75`, `95-117`, `119-126` |
| Password at least 8 characters; email lowercased | `src/auth/auth.schema.ts:3-8` |
| Duplicate email gives 409 | `src/auth/auth.service.ts:48-53` |
| Session lasts 7 days; only the token hash is stored | `src/auth/auth.service.ts:9`, `src/helpers/hash-token.ts:3-5` |
| All `/media` routes require authentication | `src/media/media.router.ts:14` |
