# Architecture

## 1. Application shape

The project is a server-rendered website built with the Next.js App Router. Route pages are primarily Server Components. Reusable interactive controls and browser-driven layout behavior are isolated in Client Components.

```mermaid
flowchart TD
    Browser[Browser request] --> Proxy[proxy.ts]
    Proxy --> AppRouter[Next.js App Router]
    AppRouter --> Page[Route page or layout]
    Page --> Resource[Language resources]
    Page --> Component[Shared UI components]
    Page --> DomainService[Domain service factory]
    DomainService --> UseCase[Use-case class]
    UseCase --> Repository[Repository]
    Repository --> DB[onecore DB]
    DB --> PG[PostgreSQL]
    Component --> CSS[Global CSS]
    Component --> ClientBehavior[Client hooks and DOM helpers]
```

The main directories have distinct responsibilities:

- `app/`: route composition, request parameters, page rendering, and route-specific actions.
- `components/`: shared React components, client controls, form helpers, and DOM/UI utilities.
- `service/`: domain types, validation metadata, repository contracts/implementations, use cases, and factories.
- `lib/`: cross-domain infrastructure for database connections, authentication, account extraction, logging, and navigation data.
- `resources/`: localized text and language/date helpers.
- `assets/`: CSS, fonts, and image assets.
- `public/`: browser-served static files.

## 2. Request headers and language selection

`proxy.ts` runs for application routes except the configured static-file exclusions. It forwards two request headers:

- `x-current-fullpath`: pathname plus query string.
- `x-current-path`: pathname only.

When the request URL has a `lang` query parameter, the proxy also forwards it as `x-language`.

`components/layout.tsx` chooses the UI language in this order:

1. `account.language`, when a logged-in account has one.
2. The `x-language` header added by the proxy.
3. `getDefaultLang()`, currently `en`.

`resources/index.ts` combines the common English/Vietnamese dictionaries with the authentication dictionaries. Unsupported resource languages fall back to English. `getDateFormat()` uses `locale-service` and falls back to the US locale.

The route conventions are mixed by design in the current source:

- English is the default and usually has no URL prefix.
- News and careers preserve Vietnamese language through `?lang=vi`.
- CMS content has explicit `/vi` and `/vi/[id]` routes.
- The generic `app/[id]` content route explicitly loads English content.

Do not normalize these conventions without changing all related navigation and route behavior together.

## 3. Shared layout and navigation

`app/layout.tsx` imports `assets/css/globals.css`, emits the document shell, includes the shared toast/loading/alert DOM elements, loads `/static/script.js`, and wraps route content in `components/layout.tsx`.

`components/layout.tsx`:

1. Loads active menu records via `getMenu()`.
2. Reads the current account via `getCurrentUser()`.
3. Chooses a language and rebuilds non-default menu paths when needed.
4. Creates the `PageHeader` and `Nav` elements.
5. Places them around route content through `ClientLayout`.

`lib/menu.ts` reads active rows from `categories` and transforms them with `toMenuItems` from `web-one`. This project does not build the website menu from the `modules` table.

`ClientLayout` hides the normal site navigation for paths ending in `/login`.

## 4. Database access

`lib/db.ts` creates a `pg.Pool`, wraps a pool in `PoolManager` from `postgres-kit`, and exposes a `DB` instance from `onecore`. Repositories receive this `DB` instance from their service factory.

The intended dependency direction is:

```mermaid
flowchart LR
    Route[App route] --> ServiceInterface[Service interface]
    ServiceInterface --> UseCase[Use-case implementation]
    UseCase --> RepositoryInterface[Repository interface]
    RepositoryInterface --> SqlRepository[SQL repository]
    SqlRepository --> DB[onecore DB]
```

A service factory in each domain's `index.ts` lazily creates the SQL repository and use case. Examples are `getArticleService()`, `getJobService()`, `getContactService()`, and `getContentService()`.

`SearchRepository` from `sql-core` is used for jobs and articles. `CRUDRepository` is used for contact creation. Content uses a small custom repository with a parameterized select.

## 5. Authentication

`app/login/page.tsx` reads `searchParams`, resolves the language resource, and renders the client `LoginForm`.

`LoginForm` uses React `useActionState` to submit to `loginAction`. The server action:

1. Converts `FormData` with `fromFormData` and `userModel`.
2. Validates with `validation-core` and the current resource map.
3. Calls `getAuthenticator()` from `lib/authentication.ts`.
4. On successful authentication, signs a JWT and stores it in an `httpOnly` cookie named `token`.
5. Returns a localized failure message for recognized authentication statuses.

`lib/account.ts` reads and verifies the `token` cookie and returns the account fields represented by the JWT payload. It returns `null` when the cookie is absent or invalid.

The current cookie options explicitly set `httpOnly` and `path`; the source does not explicitly set `secure`, `sameSite`, or a cookie `maxAge`. Review these options before changing or deploying authentication behavior.

## 6. Server/client boundaries

Current client-side modules include components such as:

- `components/client-layout.tsx`
- `components/client-nav.tsx`
- `components/client-link.tsx`
- `components/client-search.tsx`
- `components/form.tsx`
- `components/menu.tsx`
- `components/search-link.tsx`
- `components/toggle-menu.tsx`
- `components/toggle-search.tsx`
- `app/login/LoginForm.tsx`

Most data loading and route rendering happen on the server. Avoid converting an entire route to a Client Component just to add a small interaction; extract a client child component instead.

## 7. Global browser utilities and styling

`assets/css/globals.css` imports the project stylesheets and local Roboto/Material Icons definitions. Add reusable CSS in `assets/css/` and register it in `globals.css`.

`app/layout.tsx` loads `public/static/script.js`. The script expects document elements with IDs such as `sysAlert`, `sysYes`, and `sysNo`. `components/ui.ts` also manipulates shared DOM elements for alerts, loading indicators, and toast messages. Preserve these contracts when changing the root layout or shared UI behavior.

`components/client-script.ts` provides low-level DOM form validation, decoding, input normalization, and error placement. `components/form.tsx` and related input helpers build on those functions.

## 8. Runtime configuration

`config.ts` contains default database, logger, and token configuration. `lib/db.ts` reads `DB_URL` before the configured fallback. `lib/account.ts` and the login server action read `TOKEN_SECRET` before the configured fallback. `lib/logger.ts` merges the logger configuration with environment values.

The current `config.ts` fallback values must not be treated as deployment secrets. Use environment-specific secrets and database credentials.

## 9. Known architecture boundaries

- There are no `app/api` route handlers in the supplied archive.
- Contact and login are the only implemented submission/authentication flows found in route code; the generic `SubmitButton` component can call an external API URL, but it is not proof that a matching API route exists.
- `lib/content.ts` contains filesystem JSON/Markdown helpers, but no `data/` or `content/` directory is included in the supplied archive and these helpers have no imports in the current source.
- The header exposes several account links whose routes are not present in the archive. See `features-and-routes.md`.
