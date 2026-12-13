# Database and schema mapping

This document compares the supplied PostgreSQL DDL with SQL and domain models found in the source. The DDL was provided alongside the project; it is not stored as a migration in this repository.

## 1. Tables used by the current implementation

| Table | Source usage | Implementation |
| --- | --- | --- |
| `categories` | Active website navigation | `lib/menu.ts` |
| `users` | Login/authentication user fields | `lib/authentication.ts` |
| `passwords` | Password hash and authentication state | `lib/authentication.ts` |
| `contacts` | Contact form submissions | `service/contact/` |
| `jobs` | Career search and detail | `service/job/` |
| `contents` | Language-specific CMS pages | `service/content/` |
| `articles` | News list and article details | `service/article/` |

The source also references `saved_articles` in article repository SQL. **That table is not present in the supplied DDL.** Its columns are inferred by the existing query (`id`, `user_id`, `saved_at`), but its full schema, constraints, indexes, and intended lifecycle are unknown. Do not assume it exists in the target database until verified.

## 2. Supplied tables without an implementation in this source tree

These tables appear in the supplied DDL but have no direct SQL or service implementation in this project archive:

- `code_masters`
- `modules`
- `passcodes`
- `roles`
- `user_roles`
- `role_modules`
- `audit_logs`
- `histories`
- `notifications`
- `draft_articles`

They may belong to another application or to planned/omitted features. Do not build assumptions about their workflows from the schema alone.

## 3. Entity-by-entity details

### `categories`

`lib/menu.ts` executes a query equivalent to:

```sql
select id, name, path, resource_key as resource, icon, sequence, type, parent
from categories
where status = 'A'
```

The returned rows are typed as `Category` from `web-one` and converted with `toMenuItems`. The `modules` table is not used to build this site's navigation.

### `users` and `passwords`

`lib/authentication.ts` configures `authen-service` to read from `users` and `passwords`. The configured user/password mapping includes:

| Logical field | Database column |
| --- | --- |
| User ID | `users.user_id` |
| Username | `users.username` |
| Display name | `users.display_name` |
| User status | `users.status` |
| Maximum password age | `users.max_password_age` |
| Password hash | `passwords.password` |
| Last successful login | `passwords.success_time` |
| Last failed login | `passwords.fail_time` |
| Failed login count | `passwords.fail_count` |
| Lock expiry | `passwords.locked_until_time` |
| Password changed time | `passwords.changed_time` |

The configured query joins users and passwords by `user_id` and looks up by username. Authentication policy constants in `lib/authentication.ts` include a two-minute lock duration, five failed attempts, and the status mapping shown in source. There is a status-mapping point to verify: `authConfig.status` defines `disabled` as `6` and `suspended` as `5`, while `app/login/constants.ts` maps `9` to the disabled message and does not explicitly map `5` or `6`. Confirm the actual status values returned by the installed `authen-service` version before changing login messages. Preserve the existing auth-service integration unless a feature requires changing authentication behavior.

`app/login/actions.ts` creates a JWT account payload containing `id`, `username`, `displayName`, `language`, and `dateFormat` after successful authentication.

### `contacts`

The domain model is in `service/contact/contact.ts`. `contactModel` maps the camelCase `jobTitle` and `submittedAt` fields to `job_title` and `submitted_at`. `ContactUseCase.submit()` generates a 10-character `nanoid` ID and sets `submittedAt` to the current time before calling `CRUDRepository.create()`.

The contact page validates posted data server-side using `validation-core` and `contactModel`.

### `jobs`

The domain model is in `service/job/job.ts`. `SqlJobRepository` extends `SearchRepository<Job, JobFilter>` and targets the `jobs` table.

The current listing query builder supports:

- `skills` overlap using PostgreSQL array operator `&&`;
- `published_at` lower and upper bounds;
- case-insensitive title search using `ILIKE`;
- sorting through `buildSort(filter.sort, jobModel)`.

`load(slug)` selects a job by `slug`.

Important limits of the current code:

- Although `JobFilter` declares additional fields, `buildQuery()` currently does not apply filters for all of them. The implemented SQL filters are the four listed above.
- `status`, `expired_at`, location, company, and quantity are not filtered by the current builder/detail query.
- `Job` declares both `company` and `companyId`, while the supplied schema has a `company` column. The model/filter shape should be reconciled before using `companyId` in a new feature.
- The model has `location` length 120 while the DDL allows 1000 characters.
- `description` is `text` in the DDL; the model metadata sets a length of 9800.
- The detail query does not join a company record.

Do not add status/expiry filtering as an assumed bug fix without confirming the intended public-job rules.

### `contents`

The table has a composite primary key `(id, lang)`. `SqlContentRepository.load(id, lang)` selects only `id`, `lang`, and `body` using parameterized values.

`ContentUseCase.load()` tries the requested language first and falls back to English when the requested language record does not exist. Current CMS routes render only `content.body`.

The `Content` interface contains title, publication date, tags, and status, but the current repository query does not select those columns. `contentModel` exists but is not used by the repository implementation.

### `articles`

The domain model is in `service/article/article.ts`. `SqlArticleRepository` extends `SearchRepository<Article, ArticleFilter>`.

The public listing query supports:

- author filter;
- tags overlap (`tags && $n`);
- publication date range;
- status equality when a status is supplied;
- case-insensitive title/description search;
- sorting via `buildSort(filter.sort, articleModel)`.

The detail repository loads an article by `slug`. It also has optional user-specific joins to `saved_articles` when `userId` is provided. Current news route pages call `load(slug)` without a user ID.

Known model/schema issues to review before extending:

- The database `articles.id` is `varchar(80)`, while `articleModel.id.length` is 40.
- The database `articles.author_id` is `varchar(40)`, while `articleModel.authorId.length` is 400.
- `Article` has a `slug` property and SQL selects by it, but `articleModel` does not define slug metadata. Verify how the installed `sql-core` mapper handles selected fields that are absent from the model before extending list behavior.
- The model includes `savedAt`, but that column comes from the missing `saved_articles` join, not from the supplied `articles` table.
- The exported `Published = 'P'` constant exists, but current route code does not automatically apply it as a filter.
- Article detail content is rendered as HTML using `dangerouslySetInnerHTML`; the source does not show an HTML sanitization step.

### `draft_articles`

The supplied DDL contains a draft/publishing workflow shape, but the source contains no draft-article service, repository, or route. The current public news implementation reads from `articles` only.

## 4. Logical relationships

The DDL supplied with the project does not declare foreign-key constraints. The following are logical associations suggested by column names, not confirmed database constraints:

- `passwords.user_id` corresponds to `users.user_id`.
- `user_roles` associates users and roles.
- `role_modules` associates roles and modules.
- `modules.parent` and `categories.parent` are likely hierarchical self-references.
- `jobs.created_by`, `articles.author_id`, and audit/history/notification user columns appear to identify users.
- `contents` and the article tables are content records, but no declared FK joins them.

Verify the live database or migrations before relying on referential integrity.

## 5. Database coding rules

- Use `DB.param(index)` or the existing `postgres-kit` `param(index)` helper for placeholders.
- Pass values separately as a parameter array.
- Use camelCase in TypeScript and map database snake_case names with `Attributes.column` or an explicit query alias/mapping.
- Use `SearchRepository` for list/search behavior when it matches the desired feature; do not duplicate its pagination/count behavior without a reason.
- Use `CRUDRepository` for straightforward CRUD behavior when the existing helper supports the operation.
- Keep table/column naming aligned with the supplied DDL and verify all referenced tables exist in the deployed schema.
