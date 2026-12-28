---
applyTo: "src/Garage.AppHost/flags/**,src/Garage.ChatService/prompts/**,src/**/*.{cs,go,py,ts,tsx}"
---

# Feature Flag Guidelines

## Purpose

Flags are the point of this sample. Most flag mistakes fail silently by returning the code default, so check code and `src/Garage.AppHost/flags/flagd.json` against each other.

## Keys and Types

- Every key evaluated in code must exist in `flagd.json` with exactly the same spelling.
- Every new key in `flagd.json` must be evaluated somewhere, unless the pull request says it is for demos only.
- Use kebab-case for keys.
- Match the variant type to the SDK method: boolean, string or integer. A mismatch returns the code default.

```csharp
// "winners-count" has integer variants in flagd.json

// Avoid: type mismatch, always returns the default
await client.GetStringValueAsync("winners-count", "10");

// Prefer
await client.GetIntegerValueAsync("winners-count", 10);
```

## Defaults and Targeting

- Choose a code default that is safe when flagd is unreachable, normally the "off" behavior. Question a new `true` default for an `enable-*` flag that is off in `flagd.json`.
- Targeting rules use `userId`. Any client that relies on them must set `userId` in its evaluation context.

## Linked Files

- Each key listed in the `enable-preview-mode` variants must exist. Add new flags that users can toggle at runtime to that list.
- Each `prompt-file` variant needs a matching `src/Garage.ChatService/prompts/<variant>.prompt.yml`, and each prompt file needs a variant.
- Prompt files need `name`, `description`, `model`, `modelParameters`, and `messages` with system and user turns.
- `Garage.FeatureFlags` rewrites `flagd.json`. If the file's structure or targeting operators change, update that service and its tests.
- Add new flags to the list in `.github/copilot-instructions.md`.
