# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Development
pnpm start:dev           # Start with hot reload

# Build
pnpm build               # nest build → dist/

# Lint
pnpm lint                # Check
pnpm lint:fix            # Auto-fix

# Tests
pnpm test                # Run all tests (serial, -i)
pnpm test:watch          # Watch mode
pnpm test:cov            # With coverage report
pnpm jest -i <pattern>   # Run a single test file, e.g.: pnpm jest -i refund-with-iugu

# Database
pnpm prisma:dev          # Run migrations (dev)
pnpm prisma:deploy       # Run migrations (prod/staging)
pnpm prisma:generate     # Regenerate Prisma client after schema changes
pnpm prisma:seed         # Seed database
pnpm prisma:studio       # Open Prisma Studio

# Docker
pnpm docker:up           # Start DB + API containers
```

## Architecture

This is a NestJS payment gateway backend following **Clean Architecture** with three layers:

```
src/
├── domain/          # Business rules — no framework dependencies
│   ├── adapters/    # Interfaces for external services (cryptography, logging, email, etc.)
│   ├── constants/   # Domain enums and constants
│   ├── entities/    # Domain entities and value objects
│   ├── repositories/# Repository interfaces (abstract classes)
│   └── use-cases/   # Use case input/output types and interfaces
├── infra/           # Framework and I/O implementations
│   ├── config/      # App bootstrap (main.ts), Swagger, env
│   ├── controllers/ # REST controllers (HTTP layer)
│   ├── integrations/# Third-party HTTP clients (Iugu, Woovi, etc.)
│   ├── jobs/        # BullMQ workers and scheduled tasks
│   ├── mappers/     # Prisma ↔ domain entity mapping
│   ├── modules/     # NestJS DI modules (one per feature domain)
│   └── repositories/# Prisma repository implementations
├── use-cases/       # Use case implementations (business logic)
└── shared/          # Cross-cutting utilities and types
```

**Entry point:** `src/infra/config/main.ts` (configured via `nest-cli.json`)

### Key architectural patterns

- **Domain interfaces → Infra implementations:** Repositories are defined as abstract classes in `@domain/repositories/` and implemented in `@infra/repositories/prisma/`. Use cases import only domain abstractions.
- **Use cases are plain classes** decorated with `@Injectable()`. Each use case lives in its own folder with an `index.ts` and implements a domain interface (e.g. `implements RefundTransactionWithIuguUseCaseType`).
- **NestJS modules** wire everything together via DI. Each feature module (e.g. `PaymentModule`) imports repositories and use cases and exports what other modules need.
- **Transactions:** Use `TransactionAdapter` (injected) for DB transactions. The Prisma `tx` object is passed explicitly to repository methods.
- **Mappers between layers:** Always use mappers when transitioning between layers (infra ↔ domain). Prisma repository methods must always return domain entities/value objects, never raw Prisma models. Use `toDomain` mapper methods to convert Prisma results before returning, and `toPrismaCreate`/`toPrismaUpdate` methods to convert domain objects before persisting.

### Path aliases (tsconfig)

```
@domain/*  → src/domain/*
@infra/*   → src/infra/*
@use-cases/* → src/use-cases/*
@shared/*  → src/shared/*
@test/*    → test/*
```

### Shared utilities (`@shared`)

Modules under `src/shared/` are cross-cutting helpers and should stay framework- and infra-agnostic:

- **No DI wiring**: no `@Injectable()`, `@Inject()`, NestJS module imports, or constructor injection of DI tokens. Pure classes and functions only.
- **No side-effect imports**: no `@sentry/*`, ioredis, `PrismaClient`, BullMQ, or other I/O clients. Side effects belong in `@infra/`; pass them in as callbacks, hooks, or adapter parameters chosen at the wiring layer.
- **Shape-recognition imports of framework error classes are fine** — e.g. `instanceof HttpException` in an error-utility to classify a caught error. The class is needed at runtime for the prototype check (it's not a type-only import), but importing just the error class doesn't drag the framework's lifecycle in. Do not import `@Injectable`, modules, pipes, or runtime helpers from these packages.
- **Match design rigor to scope**: when a new `@shared` module is added with reusability as the explicit goal (a breaker, a retry helper, a generic guard), design it as a deep module up front — simple interface, hidden state, hook-based observability — rather than retrofitting later.

### Testing

- Tests live alongside source files as `*.spec.ts`
- Stubs for all repositories and adapters are in `test/stubs/`
- Builders (factories) for mock entities, value objects, and use-case outputs/configuration shapes live in `test/builders/`. Always use them — never inline an `as Foo` literal or a one-off `buildXxx` helper inside a spec. If a builder is missing, add one as `test/builders/<kebab-name>.ts` following the existing `createMock<Name>(override?: Partial<T>): T` pattern with faker defaults.
- Coverage is collected only from `src/use-cases/**/*.ts` with 80% threshold
- **Every new or modified use case must have tests covering all scenarios** — happy path and every guard/error branch
- Tests must assert the **full execution path**, not just the final result: verify each intermediate call (`toHaveBeenCalledWith`), the order of operations, and that calls that should not happen did not (`not.toHaveBeenCalled`)
- Always validate the **complete use case output** — you may also assert individual properties, but the full output must always be validated

### Prisma schema

- New models must be added **before the first `enum`** declaration
- Enums always go at the end of `schema.prisma`
- After schema changes: run `pnpm prisma:generate` first to validate and generate types, then `pnpm prisma:dev --name <migration_name>` to create and apply the migration

### Use case types

- Every use case type declaration must define both **Input** and **Output** (as `type` or `interface`)
- If the use case has no input, use `type [Name]UseCaseInput = void`

### Swagger documentation

- Every controller route must have a **Swagger response decorator** (e.g. `@FindAllFeatureFlagsResponses`)
- Decorators live in `src/infra/config/swagger/<feature>/<action>.ts`
- Use `applyDecorators` with `ApiOkResponse` and an `example` built from test builders

### DTO validation

- For every **string** field in a DTO, use `@IsSafeString()` (from `@infra/commons/decorators/is-safe-string`) — **not** `@IsString()` — to block XSS payloads. This was audited across all existing DTOs; new DTOs must follow.
- Exception: skip `@IsSafeString` when another validator already constrains the value's shape (`@IsEnum`, `@IsUUID`, `@IsEmail`, `@IsUrl`, `@IsDateString`, custom format validators, etc.). In those cases the validator already rejects unsafe input.
- Every **mandatory** field (no `?` modifier, no `@IsOptional()`) must carry `@IsNotEmpty()` in addition to its type validator — class-validator's type checks alone accept `""`, `null`, and `undefined` in some cases.

### Commit conventions

- **Format:** `TASK-ID: description` (description always in English)
- **TASK-ID** is derived from the current branch name. Branches follow the pattern `PROJECT_INITIALS-IssueNumber-issue-title` (e.g. `bfy-1238-criar-api-para-criação-de-produto-digital`)
- Extract the task ID as the first two segments: `bfy-1238`
- Example commit: `bfy-1238: Add PrismaProductImageMapper for domain mapping`
- **NEVER push** to remote — the user handles all pushes
- Only commit when **explicitly asked** by the user, or when a **skill requires it** as part of its workflow
- **NEVER** add `Co-Authored-By` trailers to commits
- **Atomic commits:** when committing a feature or refactor, break it into the smallest logical commits that each pass lint and tests independently. Avoid lumping many unrelated changes into a single commit. Stage specific files — never use `git add .` or `git add -A`

## PR

- When asked to submmit a PR, it means you must do the WHOLE process: git add . -> git commit (MUST FOLLOW THE CONVENTION MENTIONED ABOVE) -> git push to the current branch.
- Then you must create the PR description following the pull_request_template.md, the PR TITLE MUST BE IN PORTUGUESE PT-BR AND SO THE DESCRIPTION.

### Evidence (media in the PR)

- Only add images/media **when opening the PR** (not at any other time).
- **Always ask the user whether they want to attach evidence — both images AND videos** (e.g. screenshots, screen recordings, demo `.mp4`/`.mov`). Make it explicit that videos are supported too, not just images.
- **Ask the user for the absolute path** of the image/video file (e.g. `/home/user/screenshots/evidence.png` or `/home/user/videos/demo.mp4`), then upload that file. Do NOT read the binary into context — just use the path to upload (this matters especially for videos, which are too large to load).
- **Option 1: Release assets (best for videos).** Upload the file as a release asset and use the stable URL returned:

```bash
# create a "media" release (once); ignore the error if it already exists
gh release create media-assets --title "Media" --notes "PR assets" || true

# upload the file using the ABSOLUTE PATH the user provided
gh release upload media-assets "/home/user/screenshots/evidence.png" --clobber

# fetch the stable download URL of the uploaded asset (this is the command that returns the URL)
gh release view media-assets --json assets \
  --jq '.assets[] | select(.name=="evidence.png") | .url'
```

The command above prints the stable URL, e.g.:
`https://github.com/OWNER/REPO/releases/download/media-assets/evidence.png`

Use that URL in the PR body. Images render with `![](url)`. For videos, paste the **raw URL** (not `![](url)`) — GitHub renders an inline player in the PR markdown when the URL ends with a video extension (`.mp4`, `.mov`, etc.). Release assets support large files (up to 2 GB), so this is the preferred path for videos.

### Code style

- **Double quotes** everywhere (enforced by ESLint)
- **Explicit return types** required on all functions
- **No `any`** — use proper types or `unknown`
- Prettier: 80 char width, semicolons, no trailing commas
- **Separate variable declarations from function calls** when it improves readability — avoid chaining assignments and calls inline when the intent is clearer split across lines
