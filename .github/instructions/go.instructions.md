---
applyTo: "src/Garage.FeatureFlags/**/*.go"
---

# Go Feature Flags API Guidelines

## Purpose

Rules for the `net/http` service that reads and rewrites `flagd.json`.

## Error Handling

- Return or wrap errors with `fmt.Errorf("...: %w", err)`; do not discard them with `_`.
- Map errors to a status code in the handler, and log them once there.

## Flags File Access

- Read and write flags only through `readFlagsFile` and `writeFlagsFile`, while holding `fileMutex`.
- Keep the read and write of an update inside the same `Lock()`, so concurrent updates cannot overwrite each other.

```go
// Avoid: another update can run between the read and the write
fileMutex.RLock()
flags, err := readFlagsFile(ctx)
fileMutex.RUnlock()

// Prefer
fileMutex.Lock()
defer fileMutex.Unlock()
flags, err := readFlagsFile(ctx)
```

- Keep `fileBackend` (local) and `blobBackend` (Azure) consistent. No local run exercises `blobBackend`.

## Handlers and Telemetry

- Register new handlers on the shared `mux` so `otelhttp` covers them.
- Pass `r.Context()` to spans, flag evaluations and backend calls.
- Record failures with `span.RecordError` and `span.SetStatus(codes.Error, ...)`.

## Testing

- A behavior change needs a case in the matching `*_test.go`. Prefer table-driven tests, and use `httptest` for handlers.

## Documentation

- Give exported identifiers doc comments. Do not export what other packages do not need.
