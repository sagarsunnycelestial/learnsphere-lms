# AGENTS.md

## Stack

- Client: React 19 + Vite, Apollo Client, TanStack Query, Redux Toolkit, React Router (`react-router`, not `react-router-dom`).
- Server: Express 5, Apollo Server (SDL-first GraphQL), TypeORM on Postgres.
- Root, `client/` and `server/` are separate npm projects; install each.

## Conventions

- Server is ESM: relative imports in `.ts` files end in `.js`.
- No comments or `any` in production code (ESLint errors). Test files may start with `/* eslint-disable */` for `any` mocks.
- Schema lives in `server/src/graphql/typeDefs.ts`. Resolvers only check auth/role, then delegate to `server/src/controllers/*.controller.ts`.
- Controllers throw `GraphQLError` using messages from `ERROR_MESSAGES` (`server/src/constants/messages.ts`) and are wrapped in `withErrorHandling`, never try/catch.
- Colocate tests as `<module>.test.ts(x)` beside the source; no `__tests__` folders. Cover success and failure paths.

## Boundaries

- DB access only through repos exported from `server/src/entities/repos.ts`; never `AppDataSource.getRepository` in controllers.
- Server-side RBAC is authoritative; `client/src/permissions/auth.ts` only gates UI. Instructor ownership checks live in controllers.
- Never hand-edit `client/src/generated/**`; regenerate with codegen (server running on :3000, then `cd client && npx graphql-codegen --config codegen.yml`).
- Schema changes only through migrations; never enable TypeORM `synchronize`.
- Never commit `.env` secrets. Never commit to `main`.

## Tests

- Server (root Jest): `npx jest <path>`. Repos and external services are mocked; no DB or running server needed.
- Client (Vitest): `npm --prefix client run test -- <path>`. Never put client tests in Jest or server tests in Vitest.
- Typecheck: `npx tsc --noEmit -p server/tsconfig.json`. Lint: `npm run lint`.
- Husky pre-commit runs the full `npm test`.