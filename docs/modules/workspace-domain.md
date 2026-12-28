# Module: Workspace Domain

A workspace represents one business. User identity and business ownership are separate concepts: Better Auth owns authentication mechanics, while BDT Booking owns workspace membership and authorization.

## Current responsibilities

- Validate workspace name, category, timezone and currency inputs.
- Generate a URL-safe workspace slug.
- Persist workspace records.
- Persist owner membership separately from the workspace record.
- Retrieve a user's primary workspace or a specific workspace by slug.
- Restrict workspace lookup to records associated with the authenticated user.

## Current constraints

- Workspace names must contain 2–80 characters.
- Categories must match the supported category set.
- Currency values must be three-letter uppercase ISO-style codes.
- A user/workspace membership pair is unique.
- Workspace slugs are unique.

## Current limitations

Milestone 002 provides workspace creation and membership foundations. It does not yet implement staff invitations, role-management workflows, workspace switching in the full product navigation, or a complete tenant-isolation integration-test suite.

The current creation action does not implement idempotent duplicate-submission handling. Do not assume that retrying a successful submission will return the existing workspace. This behaviour must be designed and tested before relying on it in production.

## Persistence boundary

Workspace SQL is kept inside the workspace repository. UI components and domain validation should not issue SQL directly. SQLite is the current local-development adapter; PostgreSQL is required before Beta.
