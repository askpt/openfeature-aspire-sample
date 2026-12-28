---
applyTo: "src/Garage.AppHost/**/*.cs"
---

# Aspire AppHost Guidelines

## Purpose

Rules for how `Garage.AppHost` wires the services together. Mistakes here usually compile and only fail at runtime or on deployment.

## Resource Wiring

- Each consumer of a new resource needs `.WithReference(...)` and `.WaitFor(...)`.
- An environment variable name set by `WithEnvironment` must match the name the service reads, such as `OFREP_ENDPOINT`, `FLAGS_FILE_PATH` or `CHAT_MODEL_API_PATH`.
- Document each new environment variable beside the service that reads it.
- Removing `.WaitFor(...)` or adding `.WithExplicitStart()` changes startup behavior. The pull request should say why, and `README.md` must still be accurate.

## Run Mode and Publish Mode

- Keep local-only resources out of publish mode: Grafana, the OpenTelemetry collector, the dev tunnel, k6, browser logs and file-backed flagd.
- Keep Azure-only resources and settings inside the `IsPublishMode` branch.

## Known Traps

- The web frontend must keep `OTEL_EXPORTER_OTLP_PROTOCOL` set to `"http"`. Browsers cannot use gRPC, and `WithAppForwarding` picks the collector endpoint from this value.
- Do not pass `virtualUsers` or `duration` to k6 `WithScript`; they make k6 ignore the script's `scenarios`.
