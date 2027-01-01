# Contributing to OCR Gateway

Start with [AGENTS.md](AGENTS.md), [architecture](docs/architecture.md) and the [provider matrix](PROVIDERS.md). Use a synthetic document and report the input type, provider, requested feature, expected location and actual result. Remove credentials, uploads and local key stores.

1. Keep the TypeScript contract in [src/types.ts](src/types.ts), Python TypedDicts and OpenAPI consistent. For provider changes, link to the relevant official capability documentation. Preserve enabled-provider and key-scope checks on every route.
2. Keep upstream secrets in trusted processes. Browser code uses the HTTP client. Preserve provider-specific results and distinguish inferred descriptions from extracted text. Never invent locations, confidence or verified facts.
3. For docs, check references and `git diff --check`. For the explorer, compare each selected range with the normalized text and inspect chunk boundaries. For SDK changes, describe the specific package-content and compatibility checks needed under [AGENTS.md](AGENTS.md). Respect its restrictions on local execution, backend tests and paid providers.
4. In your pull request, include the checked revision, evidence, remaining limitations and any affected public interfaces. Preserve existing receipts, failures, release assets and closed qualification scopes.

The repository uses [MIT](LICENSE). See [SECURITY.md](SECURITY.md) for deployment boundaries.
