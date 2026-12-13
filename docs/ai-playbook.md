# AI feature implementation playbook

Use this workflow when adding a feature. It is designed to preserve the current project structure and coding style while avoiding assumptions that are not supported by the source or supplied schema.

## Step 1: Confirm the feature boundary

1. Identify the route/page and user interaction required.
2. Check whether the feature is public website functionality or part of an unimplemented backoffice/account area.
3. Search existing routes, components, services, and SQL before creating new files.
4. Verify every table and column against `docs/database.md` and the supplied DDL.
5. Identify unresolved business rules (status values, publication rules, ownership, permission checks, and language fallback) rather than inventing them.

## Step 2: Choose the correct implementation layer

- Presentation-only feature: add/update a component under `components/` or the relevant route.
- Route-specific server submission: use a server action in the page or a dedicated action module.
- Reusable client behavior: add a small Client Component with `"use client"`.
- New domain/data behavior: add a domain folder under `service/`.
- Cross-domain infrastructure: add to `lib/` only when the behavior is genuinely shared.

Do not put SQL in a page or a React component.

## Step 3: Add or update a domain service (when needed)

Follow the existing four-file structure:

1. `<domain>.ts`: entity/filter interfaces, repository/service contracts, and `Attributes` metadata.
2. `repository.ts`: SQL repository, parameterized query, and any `buildQuery()` function.
3. `service.ts`: use-case class implementing the service contract.
4. `index.ts`: lazy factory using the shared `db` and public exports.

Use `SearchRepository`, `CRUDRepository`, or a custom `DB` repository according to the required operation. Keep the use-case thin unless there is an actual business rule to implement.

## Step 4: Implement safe database access

- Match the schema's exact table and column names.
- Use `DB.param()` or the established `postgres-kit` `param()` helper.
- Keep parameter values separate from SQL text.
- Use `Attributes.column` for snake_case mappings where the model metadata is consumed.
- Check array, date, integer, and nullable behavior against the PostgreSQL DDL.
- Check whether a repository base class already supplies paging/count/CRUD behavior.
- Do not use `saved_articles` until its schema is confirmed; it is referenced by article SQL but absent from the provided DDL.

## Step 5: Add the route or server action

For a new list page, use the current `app/news/page.tsx` or `app/careers/page.tsx` as the nearest reference:

- await Promise-based `searchParams`;
- resolve language and resources;
- build the typed filter with `buildFilter()`;
- apply explicit route defaults;
- call the domain service;
- render existing search/sort/pagination controls where useful;
- preserve query parameters in links;
- return the shared `Error` component for errors.

For a detail page, use the corresponding `[slug]` page and handle a `null` load result explicitly.

For a form, use `fromFormData`, server-side `validate`, and a model. Do not rely only on browser validation.

## Step 6: Localize and style

- Add new common text to both `resources/en.ts` and `resources/vi.ts`.
- Add authentication-specific text to both language files in `resources/authentication/`.
- Reuse the shared CSS class system and component library.
- For reusable styles, add a stylesheet under `assets/css/` and import it from `assets/css/globals.css`.
- Keep interactive behavior in Client Components; do not turn a route into a Client Component just to handle one button.

## Step 7: Review security and UX

Check:

- authentication and authorization requirements;
- ownership checks for user-specific records;
- server-side validation;
- parameterized SQL;
- exposure of private data in logs or errors;
- cookie behavior if authentication changes;
- HTML sanitization if displaying DB-stored HTML;
- the actual existence of destination routes and API endpoints;
- accessibility labels and keyboard behavior for new controls.

## Step 8: Verify and document

Run the available scripts when the runtime is configured:

```bash
npm run lint
npm run build
```

The supplied archive has no test framework or test files. Do not state that tests passed unless tests are added and run.

Update the relevant documentation when you add a route, use a new table, change a service boundary, or introduce a new cross-cutting convention. Report any unresolved schema/business-rule assumptions explicitly in the implementation summary.

## Existing files to use as implementation references

| Feature type | Reference files |
| --- | --- |
| Search/list route | `app/news/page.tsx`, `app/careers/page.tsx` |
| Detail route | `app/news/[slug]/page.tsx`, `app/careers/[slug]/page.tsx` |
| Form/server action | `app/contact/page.tsx` |
| Login action and client form | `app/login/actions.ts`, `app/login/LoginForm.tsx` |
| Search repository | `service/article/repository.ts`, `service/job/repository.ts` |
| CRUD repository | `service/contact/repository.ts` |
| Custom query repository | `service/content/repository.ts` |
| Service factory/use case | `service/article/index.ts`, `service/article/service.ts` |
| Shared layout/navigation | `components/layout.tsx`, `components/nav.tsx`, `components/page-header.tsx` |
| Shared input and DOM validation | `components/form.tsx`, `components/client-script.ts` |
| Localization | `resources/index.ts`, `resources/en.ts`, `resources/vi.ts` |
