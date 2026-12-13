# Development conventions

## 1. TypeScript and formatting

- Use TypeScript for application code (`.ts` and `.tsx`).
- Use 2 spaces for indentation.
- Use double quotes for strings.
- Omit semicolons.
- Keep trailing commas in multiline structures.
- The configured Prettier print width is 160 characters.
- Use camelCase for TypeScript variables, functions, and object properties.
- Use PascalCase for React components, classes, and interfaces/types where appropriate.
- Use kebab-case filenames for shared component files (`back-button.tsx`, `client-layout.tsx`); service files use the domain name (`article.ts`, `repository.ts`, `service.ts`).

## 2. Import aliases

The `tsconfig.json` path aliases are:

| Alias | Target |
| --- | --- |
| `@assets/*` | `assets/*` |
| `@components/*` | `components/*` |
| `@service` | `service/index` (no `service/index.ts` is present in this archive) |
| `@service/*` | `service/*` |
| `@resources` | `resources/index` |
| `@lib/*` | `lib/*` |

Prefer these aliases for cross-directory imports, as existing route files do. Use relative imports within the same feature folder.

## 3. Domain service folder pattern

The current service folders use this shape:

```text
service/<domain>/
  <domain>.ts       Domain interfaces, repository/service contracts, Attributes model
  repository.ts     SQL repository implementation
  service.ts        Use-case implementation
  index.ts          Lazy factory and public exports
```

`service/article/` and `service/job/` provide searchable entities. `service/contact/` provides create/submit behavior. `service/content/` uses a custom single-record repository.

### Service factory example (pattern)

```ts
import { db } from "@lib/db"
import { SomeService } from "./some"
import { SqlSomeRepository } from "./repository"
import { SomeUseCase } from "./service"
export * from "./some"

let service: SomeService | undefined
export function getSomeService(): SomeService {
  if (!service) {
    const repository = new SqlSomeRepository(db)
    service = new SomeUseCase(repository)
  }
  return service
}
```

Adapt the interface and class names to the entity. Do not add a new service module if the feature is only a small presentation concern.

## 4. Domain model and Attributes

Place the public entity shape, filter shape, repository/service contracts, and mapping metadata together. Current examples import `Attributes`, `Filter`, `SearchResult`, and `TimeRange` from `onecore`.

Use camelCase in the TypeScript interface and use `column` to map database names that differ:

```ts
export const exampleModel: Attributes = {
  id: {
    key: true,
    length: 40,
    required: true,
  },
  createdAt: {
    column: "created_at",
    type: "datetime",
    noupdate: true,
  },
}
```

Use model metadata for validation and repository mapping only where the repository actually consumes it. Confirm that model lengths/types match the DDL; existing historical mismatches are called out in `database.md`.

## 5. Repository conventions

### Search repositories

The job and article repositories extend `SearchRepository`. Their constructors pass the database, table name, model, and query builder to the base class:

```ts
export class SqlExampleRepository extends SearchRepository<Example, ExampleFilter> implements ExampleRepository {
  constructor(db: DB) {
    super(db, "examples", exampleModel, buildQuery)
  }
}
```

Keep the query builder separate and return a `Statement`:

```ts
export function buildQuery(filter: ExampleFilter): Statement {
  const where: string[] = []
  const params = []
  let i = 1

  if (filter.q) {
    where.push(`name ilike ${param(i++)}`)
    params.push(`%${filter.q}%`)
  }

  let query = "select * from examples"
  if (where.length > 0) {
    query += ` where ${where.join(" and ")}`
  }
  const orderBy = buildSort(filter.sort, exampleModel)
  if (orderBy) {
    query += ` order by ${orderBy}`
  }
  return { query, params }
}
```

The example illustrates the project's placeholder-building style. Add only filters required by the feature and ensure the selected columns and sort metadata support the query.

### CRUD repositories

`SqlContactRepository` extends `CRUDRepository<Contact, string>` and passes the DB instance, table, and model to `super()`. Use this when the base repository already provides the required operation.

### Custom repositories

`SqlContentRepository` demonstrates a small custom repository. Use `this.db.param(index)` and pass values as an array:

```ts
const query = `select id, lang, body from contents where id = ${this.db.param(1)} and lang = ${this.db.param(2)}`
const rows = await this.db.query<Content>(query, [id, lang])
```

Never interpolate untrusted values directly into SQL.

## 6. Use-case conventions

The current use cases receive a repository through their constructor and implement the service interface. Keep data access in the repository. Add business rules in the use case when a rule spans persistence or is not simply a query.

Examples:

- `ContactUseCase.submit()` creates the ID/timestamp before repository insertion.
- `ContentUseCase.load()` retries with English when a requested localized record is absent.
- `ArticleUseCase` and `JobUseCase` currently delegate directly to their repositories.

## 7. Route conventions

- Keep route code in `app/` and name dynamic segments meaningfully (`[slug]`, `[id]`).
- In this Next.js version, use Promise types for route `params` and `searchParams` and await them.
- Resolve language using `getLang(searchParams)` when the route follows the query-language convention.
- Resolve text using `getResource(lang)` and date formats using `getDateFormat(lang)`.
- Parse list filters with `buildFilter<DomainFilter>(query, defaultLimit, dateFields)` from `web-one`.
- Apply route defaults explicitly (the existing list pages default sort to `-publishedAt`).
- Call the domain service, then render the result.
- Handle expected not-found results with the shared `Error` component. Follow existing error logging conventions for unexpected failures.

## 8. Forms and validation

- Use `fromFormData<T>(formData, model)` for form conversion.
- Validate server-side with `validate<T>(object, model, resource)`.
- Put validation constraints and resource keys in an `Attributes` model.
- Use `formatText()` to populate message placeholders.
- Client-side validation is for usability only; the server action must validate again.
- Contact form demonstrates a page-local server action. Login demonstrates a separate `"use server"` action module and React `useActionState` client form.

## 9. Localization

- Common resources belong in `resources/en.ts` and `resources/vi.ts`.
- Authentication resources belong in `resources/authentication/en.ts` and `resources/authentication/vi.ts`.
- Add matching keys for both languages when adding visible text.
- Use `getResource()` rather than embedding user-facing messages in a route when a resource key is appropriate.
- `getLangSearch()` returns an empty suffix for English and `?lang=<language>` for non-default languages.

## 10. Shared components and styles

- Prefer existing form/search/navigation components when their behavior fits.
- Components that use browser APIs, event handlers, hooks, or direct DOM manipulation must be client components.
- Many controls rely on class names and element IDs. Inspect the related CSS and JS before changing those names.
- Add global style imports to `assets/css/globals.css`.
- Use existing layout classes and CSS naming conventions rather than introducing a new CSS system.

## 11. Error and security handling

- SQL errors should be handled at the route/service boundary as the existing list/detail routes do.
- Do not expose raw exception detail to end users.
- Avoid logging form payloads or personally identifying data. The current contact route contains debug logging that should not be used as a pattern.
- Database HTML is currently rendered directly on CMS/article/job pages. Confirm trust boundaries and sanitize HTML before adding any new direct HTML rendering.
- Use environment secrets and parameterized SQL.
