# next-website

A Next.js website built with the App Router. The current source provides public website pages for news/articles, careers, contact submissions, language-specific CMS content, a static home page, a leadership page, and a login flow.

The application uses PostgreSQL for website content and account authentication. Its implementation is organized around route pages, reusable React components, domain services, SQL repositories, shared libraries, and English/Vietnamese resource dictionaries.

## Technology

| Area | Implementation |
| --- | --- |
| Web framework | Next.js `16.5.1`, App Router |
| UI | React `19.3.1`, TypeScript |
| Database | PostgreSQL through `pg`, `postgres-kit`, and `onecore` |
| Repository helpers | `sql-core` |
| Authentication | `authen-service`, `bcryptjs`, `jsonwebtoken` |
| Validation and form conversion | `validation-core`, `web-one` |
| Localization | `resources/`, `locale-service` |
| Logging | `logger-core`, `config-plus` |
| CSS | Hand-authored styles under `assets/css/` |

## Getting started

Install the dependencies and start the development server:

```bash
npm install
npm run dev
```

The application expects a PostgreSQL database containing the tables described in the database documentation. The DDL supplied with this project is the schema reference; it is not a migration file in this repository.

Configure the following environment variables:

| Variable | Purpose |
| --- | --- |
| `DB_URL` | PostgreSQL connection string. Falls back to `config.db.url` when absent. |
| `TOKEN_SECRET` | JWT signing and verification secret. Falls back to `config.token.secret` when absent. |
| `NODE_ENV` | Selects the runtime environment and logging configuration. |

**Security note:** `config.ts` currently contains fallback database credentials and a fallback JWT secret. Treat these as development placeholders only. Set `DB_URL` and a strong, private `TOKEN_SECRET` in every deployed environment; do not commit production credentials or secrets.

Available package scripts:

```bash
npm run dev
npm run build
npm run start
npm run lint
```

There are no test scripts or test files in the supplied source archive.

## Routes and features

| Route | Purpose | Data source |
| --- | --- | --- |
| `/` | Static English home page | Static JSX in `app/page.tsx` |
| `/leadership` | Static leadership page | Static JSX in `app/leadership/page.tsx` |
| `/contact` | Contact form submission | `contacts` |
| `/careers` | Searchable and paginated job list | `jobs` |
| `/careers/[slug]` | Job detail | `jobs` |
| `/news` | Searchable and paginated article list | `articles` |
| `/news/[slug]` | Article detail | `articles` |
| `/[id]` | English CMS content page | `contents` (`lang = 'en'`) |
| `/vi` | Vietnamese CMS home page (`id = 'home'`) | `contents` (`lang = 'vi'`) |
| `/vi/[id]` | Vietnamese CMS content page | `contents` (`lang = 'vi'`, with English fallback in the service) |
| `/login` | Login form and server action | `users`, `passwords` |

The route table describes routes present in the source tree. Several account links rendered in the header (profile, settings, saved news/jobs, sign-out) and links rendered by the login form (sign-up and forgot-password) do not have matching route implementations in this archive.

## Project structure

```text
app/                    App Router pages and route-specific login code
assets/css/             Global and component stylesheets
assets/fonts/           Roboto and Material Icons assets
assets/images/          Local image assets
components/             Shared server/client React components and UI helpers
lib/                    Database, authentication, account, logging, menu helpers
resources/              English/Vietnamese resources and authentication resources
service/                Domain models, repositories, use cases, service factories
docs/                   Architecture and AI-development reference documents
public/                 Static files, including public/static/script.js
config.ts               Runtime defaults and configuration
proxy.ts                Request-header propagation and language query handling
```

## Architecture at a glance

```mermaid
flowchart TD
    Request[Incoming request] --> Proxy[proxy.ts]
    Proxy --> Route[App Router page]
    Route --> Components[Shared components]
    Route --> Service[Domain service]
    Service --> UseCase[Use case]
    UseCase --> Repository[SQL repository]
    Repository --> DB[PostgreSQL via onecore and postgres-kit]
    Route --> Resources[resources en and vi]
    Components --> CSS[assets css]
```

Most route pages are Server Components. The login form and interactive shared controls opt into client-side behavior with the `"use client"` directive. Contact and login processing use Next.js server actions.

## Important implementation notes

- Keep database access in `service/<domain>/repository.ts` or a focused helper under `lib/`; do not put SQL in page components.
- Keep domain interfaces and `Attributes` metadata together in `service/<domain>/<domain>.ts`.
- Keep use-case behavior in `service.ts` and expose a lazy service factory from `index.ts`.
- Use parameterized SQL through `DB.param(...)` or the existing `postgres-kit` `param(...)` helper.
- Use the existing `resources/en.ts`, `resources/vi.ts`, and `resources/authentication/*` dictionaries for user-facing text.
- Use `web-one` helpers for query parsing, filter construction, sorting, pagination-related query manipulation, and formatting where the current code already does so.
- Do not assume that every table in the supplied schema has an implemented feature. See [Database and schema mapping](docs/database.md).

## Further documentation

- [AI contribution rules](AGENTS.md)
- [Architecture](docs/architecture.md)
- [Database and schema mapping](docs/database.md)
- [Routes and current feature behavior](docs/features-and-routes.md)
- [Development conventions](docs/development-guide.md)
- [AI feature implementation playbook](docs/ai-playbook.md)

## License

MIT License.

# next-website

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

## Architecture

### Architecture

![Architecture](https://cdn-images-1.medium.com/max/800/1*JDYTlK00yg0IlUjZ9-sp7Q.png)

Typing:
- onecore: standard interfaces/types, no implementation

Utilities:
- locale: (locale-service) contain 123 languages and 210 locales, include date format, decimal separator, number group separator, currency code, currency decimal separator... 
- logging: (logger-core) used for structure log, support 7 log level: trace, debug, info, warn, error, panic, fatal
- data validation: (validation-core) high performance, lightweight but feature-rich library for data validation
  - validate data by schema
  - support multi-languages
- web: (web-one) web utilities to
  - format data (date, number)
  - build a filter model from URL
  - Based on schema, build a JSON object from HTML FormData
 
Database:
- sql-core: standard sql library, which can work with Oracle, Postgres, MySQL, SQL Server, SQLite
  - CRUDRepository (like CRUDRepository of Spring)
  - Repository: CRUDRepository + Search Repository
  - Utilities:
    - Map data from database column name to JSON object field name
    - Paging, Sorting: from a raw SQL, build an SQL statement which contains paging and sorting
    - From data schema, build insert/update/"insert or update" SQL statement
    
Plug and Play features:
- authentication: (authen-service)
  - Can use with any database design
  - Has existing SQL Repository
  - Has existing authentication service

### Status Summary
- Menu: build dynamic menu based on database. Will customize based on specific requirements
- Search screen (News, Jobs): solid solution 
  - Repository: from buildQuery, support to build 
    - Paging SQL, including sort by JSON field name (Specified SQL for Oracle for faster performance)
    - Build Count SQL
  - UI (solid)
    - Build paging search (in URL)
    - Build sorting search (in URL)
- Edit Screen
  - Repository: solid
    - CRUD Repository
    - For specific cases, use utilities to build SQL statement
      - buildToInsert: build insert SQL statement
      - buildToUpdate: build update SQL statement
      - buildToSave: build insert or update SQL statement
  - Service: solid
    - Handle transaction (solid)
      - Begin transaction
      - Commit transaction
      - Rollback transaction
  - UI:
    - Data validation at server side (validation-core): solid
      - Validate data by scheme
      - Support multi-language
      - Light weight
      - High performance
    - Build model from schema: solid
    - Show error on UI: NOT solid
    - Flow to handle at UI: NOT solid
    - Validate data at client side: pending

### Nextjs Guideline
- app: (standard) routing, just put page.tsx here
  - [param_name]/page.tsx
- components: (standard) put custom components here
- lib: (standard) put common libraries hre, such as db, logger
- resources: (solid) message resources for localization, date format, number format
- service: (recommend on internet, not standard)
- scripts: database script to create schema, data (not source code)