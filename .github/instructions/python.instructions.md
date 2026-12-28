---
applyTo: "src/Garage.ChatService/**/*.py"
---

# Python Chat Service Guidelines

## Purpose

Rules for the FastAPI chat service. CI runs only `pytest`, so check formatting and type hints in review.

## Code Style

- Format with `black` at a line length of 100.
- Add type hints to new functions, and handle `Optional` values instead of using `# type: ignore`.

## Async

- Do not block inside `async def` endpoints: no synchronous OpenAI client, `requests` or `time.sleep`.
- Await calls on the shared `AsyncOpenAI` client.

## Error Handling

- Around model calls, catch the specific API errors you expect. A broad `except Exception` can report our own bugs as a successful fallback response.
- Record a caught model error on its span and set the span status to error.

```python
# Avoid
except Exception:
    return fallback

# Prefer
except openai.APIError as e:
    model_span.record_exception(e)
    model_span.set_status(Status(StatusCode.ERROR))
    return fallback
```

## Security

- User input may only fill the `{{message}}` placeholder of the user turn. Never put it in a system message or a prompt file name.
- Never log `CHAT_MODEL_KEY`, return it in an error, or add it to a span.
- Read new settings from environment variables that `Garage.AppHost/Program.cs` sets, with a documented default.

## Feature Flags and Telemetry

- Pass an evaluation context with `userId` to every flag evaluation.
- Name metrics in snake_case with a unit suffix where one applies, such as `chat_request_duration_seconds`.

## Testing

- New behavior needs a test in a `test_*.py` file. Mock the flag and model clients; tests must not use the network.
