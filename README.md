# BDT Booking

A multi-workspace business operations and appointment platform for service-based businesses.

BDT Booking is being developed as a modular SaaS product. The current repository establishes the application foundation and the first persistent identity-to-workspace journey. Booking operations are not yet implemented.

## Project status

**Current implementation: Milestone 002 — Identity & Workspace**

Implemented in the current codebase:

- Email/password account registration, sign-in and sign-out.
- Persistent authentication sessions with Better Auth.
- Server-side session checks for protected dashboard routes.
- Business workspace onboarding with validated name, category, timezone and currency.
- Persistent workspace and owner-membership records.
- Workspace-aware dashboard routing and multi-session account-switching foundations.
- Shared UI primitives, semantic light/dark theme tokens and responsive application shell.
- Automated repository verification through GitHub Actions.

The dashboard's bookings, activity feed, metrics and schedule are illustrative UI data. They are not connected to a booking or analytics backend.

Not yet implemented: live appointment scheduling, availability management, customer records, service/catalogue management, staff operations, notifications, payments and production analytics.

## Architecture

The repository is a pnpm workspace monorepo:

```text
bdt-booking/
├── apps/
│   └── web/             # Next.js application and product features
├── packages/
│   └── ui/              # Shared presentation primitives
├── docs/
│   ├── adr/             # Architecture decision records
│   ├── architecture/    # System boundaries and structure
│   ├── milestones/      # Milestone scope and acceptance
│   ├── modules/         # Module responsibilities
│   └── standards/       # Engineering standards
└── tests/               # Repository and domain tests
```

The web application owns product composition. Feature modules own product capabilities and persistence access. The shared UI package remains independent of business-domain features. The project intentionally uses a modular monolith rather than introducing distributed services before they are justified.

See [Architecture Overview](docs/architecture/overview.md) and the [Architecture Decision Records](docs/adr/).

## Technology

| Area                | Technology            |
| ------------------- | --------------------- |
| Application         | Next.js 16, React 19  |
| Language            | TypeScript 6          |
| Styling             | Tailwind CSS 4        |
| Package management  | pnpm 11               |
| Authentication      | Better Auth           |
| Local development database | Node.js built-in SQLite |
| Beta database target | PostgreSQL            |

SQLite is currently a local-development adapter for the phone-first development workflow. PostgreSQL migration and production database operations are required before Beta. See [ADR 0005](docs/adr/0005-local-sqlite-production-postgres.md).

## Requirements

- Node.js 24
- pnpm 11 (the repository pins pnpm 11.20.0)

## Local development

1. Install dependencies from the repository root:

   ```bash
   pnpm install
   ```

2. Create the application environment file:

   ```bash
   cp .env.example apps/web/.env.local
   ```

3. Generate a development authentication secret:

   ```bash
   openssl rand -base64 32
   ```

   Set the generated value as `BETTER_AUTH_SECRET` in `apps/web/.env.local`. Keep this file local and never commit real secrets.

4. Prepare the local authentication and application database schemas:

   ```bash
   pnpm --filter @bdt/booking-web db:setup
   ```

5. Run the repository verification pipeline:

   ```bash
   pnpm verify
   ```

6. Start the development server:

   ```bash
   pnpm dev
   ```

Open [http://localhost:3000](http://localhost:3000).

## Quality checks

`pnpm verify` runs:

- Prettier formatting checks
- ESLint
- TypeScript type checking
- Foundation and workspace-domain tests
- A production Next.js build

GitHub Actions runs the same verification command for pushes to `main` and pull requests.

## Engineering documentation

- [Coding standards](docs/standards/coding-standards.md)
- [Testing strategy](docs/testing/testing-strategy.md)
- [Repository structure](docs/architecture/repository-structure.md)
- [Security policy](SECURITY.md)
- [Changelog](CHANGELOG.md)

## Roadmap

The next product milestones should build on the identity and workspace foundation:

1. Define the service catalogue and staff/resource domain.
2. Design availability and booking lifecycle rules.
3. Implement customer-facing booking and business-side appointment management.
4. Add notifications and operational workflows.
5. Complete PostgreSQL migration and Beta security hardening.

Scope and sequencing remain subject to milestone review. This repository describes an actively developed foundation, not a production-ready booking service.
