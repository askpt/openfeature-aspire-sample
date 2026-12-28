---
applyTo: "src/Garage.Web/**/*.{ts,tsx},src/Garage.Web/default.conf.template"
---

# React Frontend Guidelines

## Purpose

Rules for the React and Vite frontend. ESLint and `tsc` run in CI, so do not repeat their findings.

## Backend Calls

- Call backends through relative paths such as `/api/...`.
- Add each new path prefix to both `vite.config.ts` (development) and `default.conf.template` (nginx in the container), with equivalent rewrites. If one is missing, the call works in one environment and returns 404 in the other.
- Cancel `fetch` calls made on mount with an `AbortController`, as `Home.tsx` does.
- Store request errors in state instead of throwing during render.

## Feature Flags

- Use flag hooks only inside `<OpenFeatureProvider>`.
- Set the provider once, in `featureFlags.ts`.

## Configuration

- Define new `import.meta.env.VITE_*` keys in `vite.config.ts`, and check that they also work in the container build. Never hard-code endpoints.

## Security

- Render user and chatbot text as React text nodes, never with `dangerouslySetInnerHTML`.

## Performance

- Avoid sequential requests that could run in parallel, and effects that only compute values that could be derived during render.
