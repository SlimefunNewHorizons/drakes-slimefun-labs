# CI status (legacy archive)

Reviewed 2026-11-30.

- The README marks this monorepo as a legacy archive; addons are maintained in their own repositories.
- `ci-monorepo-121.yml` and `release-critical-addons.yml` are manually disabled; both last failed on an unresolvable `drakes-slimefun-labs:11-SNAPSHOT` parent POM. They were already disabled at this review and were left that way.
- A Dependabot security job also fails (`org.gradle:gradle-core` not found in the dependency snapshot). Alerts 333 and 334 are still open.

Org-wide overview: `docs/auditorias/CI_STATUS_ORG_20261130.md` in the private `ai-hub` repository.
