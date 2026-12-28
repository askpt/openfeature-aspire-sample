---
applyTo: ".github/workflows/**"
---

# GitHub Actions Guidelines

## Purpose

Rules for workflows, in particular the `CI Gate` job that is meant to be the only required check.

## Security

- Pin each `uses:` to a full 40-character commit SHA, with the version in a trailing comment.
- Keep `permissions` at `contents: read` unless the job needs more, and explain why it does.
- Do not put untrusted values, such as pull request titles, directly in `run:` scripts. Pass them through `env:`.

```yaml
# Avoid
- uses: dorny/paths-filter@v4

# Prefer
- uses: dorny/paths-filter@ceb8a2b8f2d89434be7ff52d3de7ec3738c5cc9d # v4.0.3
```

## CI Gate (`ci.yml`)

- Add each new job to `ci-gate.needs`. Otherwise a pull request can merge while that job fails.
- Add a job to `ALLOWED_SKIPS` only if it is skipped by design.
- Do not add a workflow-level `paths:` filter. A skipped workflow leaves the required check pending forever.
- Add each new `src/Garage.*` directory to the `changes` filters. Otherwise CI never builds it.
