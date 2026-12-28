---
applyTo: "Directory.Packages.props,global.json,**/*.csproj,**/package.json,**/pnpm-lock.yaml,**/pyproject.toml,**/uv.lock,**/go.mod,**/go.sum,**/*Dockerfile,.github/dependabot.yml"
---

# Dependency Guidelines

## Purpose

Rules for dependency changes, most of which come from Dependabot. The question is whether the app still builds, passes its tests and behaves the same.

## Manifests and Lockfiles

- A manifest and its lockfile must change together: `package.json` with `pnpm-lock.yaml`, `pyproject.toml` with `uv.lock`, and `go.mod` with `go.sum`.
- NuGet versions belong only in `Directory.Packages.props`. A `PackageReference` in a `.csproj` must not have a `Version`.

## Versions That Move Together

- `Aspire.*` packages. `CommunityToolkit.Aspire.*` has its own versions but must support the Aspire version in use.
- `react`, `react-dom`, `@types/react` and `@types/react-dom`.
- OpenTelemetry packages for npm and Python. Each has a stable and an experimental version line, and updating only one can break telemetry at runtime while the build still passes.
- The `go` version in `go.mod` must not be newer than the `golang:` image in `flags-api.Dockerfile`.

## Major Updates

- Check whether this repository uses any API that the new version removes or changes, and point to the affected code.
- Ask for a manual run when the risk only shows at runtime, such as with OpenTelemetry, Aspire hosting or OpenFeature providers.

## Dependabot Groups

- Suggest a group in `.github/dependabot.yml` for a package that clearly belongs with an existing one.
