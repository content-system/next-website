# Features and routes

This document records behavior implemented in the supplied source archive. It distinguishes working route code from navigation links that do not have matching route files.

## 1. Route inventory

| Route | Component | Behavior |
| --- | --- | --- |
| `/` | `app/page.tsx` | Static English marketing/home content. Does not load CMS records. |
| `/leadership` | `app/leadership/page.tsx` | Static leadership content. |
| `/contact` | `app/contact/page.tsx` | Renders and processes a contact form through a page-local server action. |
| `/careers` | `app/careers/page.tsx` | Builds a `JobFilter` from URL search parameters, defaults sort to newest `publishedAt`, and renders results with search, page size, sort, and pagination controls. |
| `/careers/[slug]` | `app/careers/[slug]/page.tsx` | Loads one job by slug and renders its location, publish date, quantity, and HTML description. |
| `/news` | `app/news/page.tsx` | Builds an `ArticleFilter` from URL search parameters, defaults sort to newest `publishedAt`, and renders results with search, page size, sort, and pagination controls. |
| `/news/[slug]` | `app/news/[slug]/page.tsx` | Loads one article by slug and renders its title, description, publication date, and HTML content. |
| `/[id]` | `app/[id]/page.tsx` | Loads English CMS content by ID and renders the HTML body. |
| `/vi` | `app/vi/page.tsx` | Loads the Vietnamese CMS record with ID `home`. |
| `/vi/[id]` | `app/vi/[id]/page.tsx` | Loads Vietnamese CMS content by ID; service fallback to English is available. |
| `/login` | `app/login/page.tsx` | Resolves the language resource and renders the client login form. |

## 2. News and article flow

The `/news` page:

1. Awaits `searchParams` and resolves `lang` using `getLang()`.
2. Gets the resource dictionary for that language.
3. Uses `buildFilter<ArticleFilter>(query, defaultLimit, ['publishedAt'])`.
4. Defaults `filter.sort` to `-publishedAt` when no sort parameter is supplied.
5. Calls `getArticleService().search(filter, filter.limit, filter.page)`.
6. Renders the search form, sort dropdown, pagination, and article cards.
7. Adds `?lang=vi` to links for non-default language.

The detail route loads by `slug`. The current route does not pass a logged-in user ID to the optional user-specific repository load, and it does not explicitly apply the `Published` constant.

The repository includes saved-article SQL branches, but the current routes do not expose a saved-news page and the referenced `saved_articles` table is absent from the supplied DDL.

## 3. Careers flow

The `/careers` page follows the same search-page shape as news, but uses `JobFilter` and `getJobService()`. It supports title keyword matching, skills/date filters at repository level, sorting, page size, and pagination as implemented by the filter builder and repository.

The detail page loads a job by slug. It renders description HTML directly. Current repository SQL does not impose status or expiry conditions.

## 4. Contact form flow

`app/contact/page.tsx` is an async Server Component that resolves language resources and renders reusable `Input` controls.

The nested server action:

1. Converts the submitted `FormData` using `fromFormData<Contact>(..., contactModel)`.
2. Validates with `validate()` and `contactModel`.
3. Calls `getContactService().submit()` when validation succeeds.
4. The service assigns an ID and submission timestamp, then the repository inserts the row.

Current redirect behavior is `/works` after validation failure, `/news` after a positive insert result, and `/leadership` after a non-positive result. Those destinations are the behavior in the source; confirm intended UX before changing them.

The current page also logs submitted contact values to the server console using debug helper code. Avoid adding or retaining logs of personal contact data in new code; review this existing behavior as a security/privacy concern.

## 5. Login flow

The login UI is a Client Component that:

- maintains controlled username/password state;
- performs basic blank-field validation in the browser;
- submits through React `useActionState` to `loginAction`;
- navigates to `/` or `/vi/` after a successful response.

The server action performs authoritative validation and authentication. On success it signs a JWT with the configured secret and writes it to the `token` cookie as `httpOnly`.

The login page contains a “remember me” checkbox, but the server action does not read or apply the submitted value. It also links to `/forgot-password` and `/signup`, for which there are no route directories in this archive.

## 6. Layout and navigation

`lib/menu.ts` loads active menu items from `categories`. `components/layout.tsx` composes the menu, account header, language resources, and page body. The login path is displayed without the normal navigation shell.

`components/page-header.tsx` conditionally renders an account menu when `getCurrentUser()` returns an account. The links currently include:

- `/my-profile`
- `/settings`
- `/my-articles`
- `/saved-news`
- `/saved-jobs`
- `/logout`

No matching route implementations are included in the archive. Treat them as unresolved navigation references, not as completed functionality.

## 7. Current helper components

- `Error`: consistent error content block.
- `BackButton`: calls `router.back()`.
- `Search`, `Limit`, `Sort`, `SearchLink`, `ToggleDropdown`: URL-driven search controls.
- `Pagination`: renders page links while preserving supplied search query text.
- `Input`: shared client-side focus/blur validation behavior built on `client-script.ts`.
- `SubmitButton`: generic fetch-based API submit control with validation, confirmation, loading, and response handling. It expects an API URL supplied by its caller; no API route is present in this archive.
- `components/ui.ts`: shared toast, loading, alert, and confirmation helpers that use DOM IDs declared by the root layout.

## 8. Not implemented in this archive

Do not assume the following are implemented merely because the database schema or navigation text contains them:

- user profile, settings, logout, sign-up, forgot/reset password pages;
- saved news or saved jobs pages and their full persistence model;
- article draft submission, approval, and publication workflows;
- role/module administration or permission enforcement;
- audit log, history, and notification screens or services;
- generic API route handlers under `app/api`.
