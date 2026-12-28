# Founder Review — Milestone 002

This checklist validates the identity and workspace foundation in a clean local environment.

## 1. Prepare the environment

From the repository root:

```bash
pnpm install
cp .env.example apps/web/.env.local
openssl rand -base64 32
```

Set the generated value as `BETTER_AUTH_SECRET` in `apps/web/.env.local`. Confirm that the local environment file is not staged for Git.

## 2. Prepare the database

```bash
pnpm --filter @bdt/booking-web db:setup
```

## 3. Run automated verification

```bash
pnpm verify
```

This includes formatting, linting, type checking, tests and a production build.

## 4. Run the application

```bash
pnpm dev
```

Open `http://localhost:3000` and review:

- [ ] Landing page renders on mobile and desktop.
- [ ] A new user can register and sign in.
- [ ] Workspace onboarding validates required fields.
- [ ] A business workspace can be created.
- [ ] The authenticated user reaches the protected dashboard.
- [ ] Refreshing the dashboard preserves the session and workspace.
- [ ] Sign-out returns the user to the sign-in flow.
- [ ] Signing in again restores access to the workspace.
- [ ] Light and dark themes remain readable.
- [ ] No illustrative dashboard metrics are mistaken for live business data.

## Acceptance

Record any failures and environment details before accepting the milestone. A passing CI run is useful evidence, but does not replace a fresh Founder environment and browser review.
