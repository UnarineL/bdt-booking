# Milestone 002: Identity & Workspace

- Status: Implemented; Founder environment validation pending
- Version: 0.2.0
- Original milestone date: 2026-08-07

## Objective

Deliver the first persistent product journey from user identity to a business workspace.

## Implemented scope

- Email/password sign-up, sign-in and sign-out through Better Auth.
- Persistent authentication sessions.
- Server-side session retrieval and protected dashboard routing.
- First-business workspace onboarding.
- Server-side workspace input validation.
- Workspace and owner-membership persistence.
- Workspace-aware dashboard lookup.
- Multi-session account-switching foundations.
- Workspace domain tests and architecture documentation.

## Explicitly outside this milestone

- Appointment creation and lifecycle management.
- Real availability and calendar synchronisation.
- Customer and service management.
- Staff invitations and role-management workflows.
- Notifications and payments.
- Production analytics.

Dashboard metrics, schedule entries and activity events are illustrative UI data and are not backed by operational booking records.

## Acceptance and validation

The repository records a successful GitHub Actions verification run for the milestone merge. The original pull request also records a successful production build and manual account/workspace-isolation review.

The Founder environment should still perform a fresh install and validation against the current checkout:

```bash
pnpm install
pnpm --filter @bdt/booking-web db:setup
pnpm verify
pnpm dev
```

Complete the account → onboarding → workspace → protected dashboard → sign-out → sign-in journey before treating the milestone as Founder-accepted.

## Follow-up items

- Add idempotent handling for duplicate workspace-creation submissions.
- Add automated authorization and tenant-isolation integration tests.
- Review multi-workspace navigation and membership lifecycle.
- Complete PostgreSQL migration and production authentication hardening before Beta.
