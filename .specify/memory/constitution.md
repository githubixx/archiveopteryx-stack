# archiveopteryx-stack Constitution

## Core Principles

### I. Protect Mail Data

Initialization and reconciliation MUST be idempotent. Initialization MUST proceed only after
confirming that the database is empty. Uninstall MUST NOT delete mail, and runtime services
MUST NOT receive schema-owner credentials. Schema upgrades require explicit authorization and
a verified backup before execution. Recovery MUST be tested, and rollback limits documented.

### II. Enforce Least Privilege and Secure Transport

Containers MUST NOT run privileged. They MUST default to non-root users, read-only root
filesystems, and no added capabilities. An exception to one of these defaults requires a
documented need, the minimum permissions needed, review, and tests.

Managed services MUST receive credentials and private keys only through mounted files.
Secrets MUST NOT appear in logs, command arguments, environment variables, configuration
values, or version control.

Network database connections and client authentication MUST use authenticated encryption
with peer identity verification and no silent downgrade. On the database path, only a
protected local socket or an isolated loopback connection to a database proxy may omit TLS.

### III. Keep Upstream Intact and Designs Simple

Upstream Archiveopteryx MUST remain unmodified. Source revisions and build inputs MUST be
pinned, updates tested, and provenance recorded. Feature plans MUST choose the simplest
independently testable design and justify each new dependency and added complexity. Each
managed resource MUST have exactly one owner.

### IV. Build Composable Go Tools and Safe Services

Project-owned Go features MUST be standalone libraries with ports, adapters, and a use-case
layer. Each library MUST be exposed through a composable CLI with documented inputs and
outputs. CLIs MUST write results to stdout and diagnostics to stderr. Project-owned services
MUST emit structured logs without mail content.

### V. Test First and Version Public Contracts

Before changing behavior, write a test and confirm it fails for the intended reason. Then
implement the change, confirm the test passes, and refactor with tests passing. Test changed
contracts across real boundaries. Define research experiments and expected outcomes before
running them. Report failures and untested cases, and claim support only for verified behavior.

Each component MUST be versioned independently using SemVer. Breaking public contract changes
require a MINOR bump and migration notes before 1.0, and a MAJOR bump and migration guide from
1.0 onward. Update affected documentation and tests in the same change.

## Licensing and Redistribution

Original work MUST be licensed under GPL-3.0-or-later. SPDX metadata and REUSE checks are
required from the first change. Preserve third-party terms and verify redistribution rights
before publication.

## Release Gates

Only reviewed, immutable revisions may be released. Publication requires passing functional
and lifecycle tests on all affected supported targets, a software bill of materials, build
provenance, signed images and charts, and dependency and image scans. High or critical
findings block publication unless a maintainer approves a justified, documented exception
specific to the finding and the exception has not reached its recorded expiry date.

## Governance

Plans MUST identify applicable rules and how compliance will be verified. Implementation and
release reviews MUST check the evidence, including any explicitly permitted exceptions.
Failed mandatory checks block merge. Deviations not explicitly permitted here require a
maintainer-approved amendment that records the rationale, compatibility impact, and migration
steps before the deviation is allowed.

Version this constitution independently: MAJOR for incompatible changes or removals, MINOR
for new or expanded rules, and PATCH for clarifications that do not change requirements.
Preserve the original ratification date and record amendments with their date and version.

### Amendment Record

- 2026-12-28, v1.0.0: Initial constitution; no prior rules amended.

**Version**: 1.0.0 | **Ratified**: 2026-12-28 | **Last Amended**: 2026-12-28
