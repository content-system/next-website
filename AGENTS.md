# Instructions for AI coding agents

Read this file before changing the project. Read the relevant documents under `docs/` and inspect the source files named by those documents before implementing a feature. The source code is authoritative when it differs from documentation.

## 1. Preserve the existing architecture

- This is a Next.js App Router project. Add routes under `app/` using the existing route-segment conventions.
- Keep route components focused on request parsing, calling a service, and rendering the result.
- Keep domain types and `onecore` `Attributes` metadata in `service/<domain>/<domain>.ts`.
- Keep database access in repositories under `service/<domain>/repository.ts`.
- Keep application/use-case behavior in `service/<domain>/service.ts`.
- Expose a lazily initialized service from `service/<domain>/index.ts`, following the existing `getArticleService`, `getJobService`, `getContactService`, and `getContentService` pattern.
- Reuse `components/`, `lib/`, and `resources/` before creating duplicate infrastructure.
- Do not move SQL into React page components.

## 2. Server and client components

- Treat route pages and layouts as Server Components by default.
- Add `"use client"` only when a component needs React client hooks, browser APIs, or event handlers.
- Keep client-only behavior in a small dedicated component when it can be separated from server data loading.
- In this Next.js version, route `params` and `searchParams` are typed and consumed as Promises, as shown in the existing dynamic pages and search pages.
- Use Next.js `Link`, `next/form`, `redirect`, `headers`, and `cookies` in the same contexts as the current source.
- Server actions must include the `"use server"` directive in the action module or function body.

## 3. Domain and database conventions

- Domain interfaces use camelCase properties; PostgreSQL columns use snake_case.
- Describe table-column mapping in an `Attributes` object. Use `column` for non-default column names and `type` for dates, integers, or arrays where shown in existing models.
- Reuse `SearchRepository` for searchable/paged collections and `CRUDRepository` for straightforward CRUD cases when their behavior fits.
- For custom SQL, use bound parameters. Never concatenate request values into SQL strings.
- For search repositories, keep query construction in a `buildQuery(filter): Statement` function and use the existing `buildSort(filter.sort, model)` helper where appropriate.
- Keep a repository interface and service interface in the domain model file. Keep the use-case class as a thin adapter unless the feature genuinely needs business logic.
- Follow the database DDL supplied for actual column names, lengths, nullability, and primary keys. Do not silently add or rename schema objects.
- The supplied DDL does not declare foreign-key constraints. Treat name-based links as logical relationships unless a migration or live schema confirms constraints.
- Some project/schema mismatches are documented in `docs/database.md`. Do not copy those mismatches into new code.

## 4. Forms, validation, and user-facing messages

- Use `fromFormData` from `web-one` and `validate` from `validation-core` for server-side form conversion/validation when consistent with the existing feature.
- Keep validation metadata in the domain `Attributes` model or the route-specific model, then pass the current language resource map to `validate`.
- Use `formatText` from `components/format.ts` for parameterized resource messages.
- Add user-visible messages to both `resources/en.ts` and `resources/vi.ts`; authentication messages belong in the corresponding files under `resources/authentication/`.
- Preserve the current query-language convention: English is the default, list pages accept `?lang=vi`, and CMS Vietnamese routes use `/vi`.

## 5. UI and styling conventions

- Use the existing CSS class system and layout classes (`row`, `col`, `s12`, `m6`, `l4`, `card`, `article`, etc.) rather than introducing a new styling framework.
- Global styles are imported through `assets/css/globals.css`; add or update an appropriate stylesheet under `assets/css/` and import it there when a reusable style is needed.
- Prefer existing shared components such as `Error`, `BackButton`, `Search`, `Sort`, `Pagination`, and `Input` where their behavior matches.
- Keep interactive components in client modules and preserve their current DOM IDs/classes when those are used by `public/static/script.js` or `components/ui.ts`.
- Follow the existing Prettier configuration: 2-space indentation, double quotes, no semicolons, trailing commas, and a 160-character print width.

## 6. Security and correctness requirements

- Never use the fallback secret or fallback database credential from `config.ts` in production. Read `DB_URL` and `TOKEN_SECRET` from environment configuration.
- Do not log passwords, passcodes, JWTs, complete authentication payloads, or private contact/user data.
- Use `httpOnly` cookies for authentication tokens. Review cookie `secure`, `sameSite`, and lifetime behavior when changing authentication.
- Do not trust client-side validation; validate all submitted data on the server.
- Keep SQL parameterized.
- Treat database HTML rendered with `dangerouslySetInnerHTML` as untrusted until its content source and sanitization policy are confirmed. Do not introduce new raw HTML rendering without a security review and a sanitization strategy.
- Do not assume that a link in the header or login form is a working feature. Confirm a matching route/action exists before extending its behavior.
- Do not invent filters or status semantics absent from the current implementation or schema. Confirm intended business rules before applying them.

## 7. Verification

- Run `npm run build` after meaningful changes when dependencies and a configured database/runtime are available.
- Run `npm run lint` and report any existing script/tooling limitation accurately.
- There are no test files or test scripts in the supplied archive. Add focused tests if a test framework is introduced; do not claim tests passed when none were run.
- Review the generated route and schema documentation whenever a feature changes the architecture, route map, or table usage.

## 8. Required reading

- `docs/architecture.md` — request flow, runtime boundaries, service architecture.
- `docs/database.md` — supplied schema, implemented table usage, and known mismatches.
- `docs/features-and-routes.md` — current route behavior and known unimplemented links.
- `docs/development-guide.md` — naming, TypeScript, SQL, forms, and UI patterns.
- `docs/ai-playbook.md` — step-by-step feature implementation workflow.
