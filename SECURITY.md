# Security Policy

## Current security posture

BDT Booking is under active development. The current milestone is a development foundation, not a production-ready service. Do not use it to store real customer or business data.

Implemented security-related controls include:

- Better Auth handles password authentication and session mechanics.
- Protected dashboard routes retrieve and validate the session on the server.
- Workspace access is queried using the authenticated user ID and workspace membership.
- Workspace input is validated on the server before persistence.
- Workspace creation writes the workspace and owner membership in a database transaction.
- SQLite foreign-key enforcement is enabled for local development.
- Real environment files, local database files and common private-key files are excluded through Git ignore rules.

These controls do not constitute a complete production security review.

## Known pre-Beta work

Before a public Beta, the project requires further design, implementation and verification, including:

- PostgreSQL migration, deployment configuration, backups and restore testing.
- Email verification and password-reset delivery.
- Review of session lifetime, revocation and device-management behaviour.
- Rate limiting and abuse protection for authentication and other sensitive endpoints.
- Security-focused integration tests, including tenant-isolation and authorization-negative cases.
- Dependency and supply-chain review.
- Production logging, monitoring and incident-response procedures.
- A review of privacy, data retention and applicable legal obligations.

Multi-factor authentication and passkeys should be evaluated as part of the authentication hardening milestone.

## Reporting a vulnerability

Please do not publish exploitable vulnerability details in a public issue.

Use GitHub's private vulnerability reporting feature if it is enabled for this repository. Otherwise, contact the maintainer privately through GitHub with a concise description, affected component, reproduction steps and potential impact.

Please allow reasonable time for investigation and remediation before public disclosure.

## Scope

This policy covers the code and configuration maintained in this repository. It does not imply that a deployed production service or customer-data environment currently exists.
