## [Unreleased]

## service v1.3.0

### Added

- `service/v1.json`: `spec.build.file`, the development image (default `Dockerfile.dev`), in place of `spec.build.dockerfile`.
- `service/v1.json`: `spec.build.target`, the stage of a multi-stage image to build, so one `Dockerfile` can serve development and production.

### Deprecated

- `spec.build.dockerfile`, whose key named a container tool. It is still valid, so that a manifest of v1.2 stays valid; an orchestrator reads it for one more minor release of its own and `aethor migrate` renames it.

### Compatibility

Every manifest that is valid under v1.2 is valid under v1.3. A manifest that uses `spec.build.file` is rejected by the v1.2 schema, which does not know the key; tools that read it warn on unknown keys instead of failing, as `README.md` asks.

## service v1.2.0

### Added

- `service/v1.json`: `metadata.displayName`, how people name the service (1 to 80 characters), for portals and the API reference page. An orchestrator may let the workspace override it.
- A valid example that uses it (`service/examples/full.yml`) and two invalid ones (`service/examples/invalid/display-name-too-long.yml`, `display-name-empty.yml`).

### Compatibility

Every manifest that is valid under v1.1 is valid under v1.2: the only addition is an optional field. A manifest that uses `metadata.displayName` is rejected by the v1.1 schema, which does not know the key; tools that read it warn on unknown keys instead of failing, as `README.md` asks.

## service v1.1.0

### Added

- `service/v1.json`: `spec.api.versions`, the API versions a service serves. Each entry has a `name` (a major version: `v1`, `v2`...) and the `openapi` path of the document of that version. The list needs at least one entry, and the schema rejects a name that is not a major version, a missing or relative `openapi`, and unknown keys.
- Valid and invalid examples for it (`service/examples/full.yml`, and four in `service/examples/invalid/`).

### Changed

- `spec.api.openapi` keeps its meaning and, with several versions, names the document of the current one, the newest. A reader of v1.0 ignores `versions` and still finds a document there.

### Compatibility

Every manifest that is valid under v1.0 is valid under v1.1: the only addition is an optional field. A manifest that uses `spec.api.versions` is rejected by the v1.0 schema, which does not know the key; tools that read it warn on unknown keys instead of failing, as `README.md` asks.

## service v1.0.0

### Added

- `service/v1.json`: the service manifest (`aethor.yml`), `apiVersion: aethorframework.org/v1`, `kind: Service`. Required: `metadata.name` and `spec.runtime` (`rails`). Optional, with defaults: `spec.build` (`dockerfile`, `workdir`), `spec.http` (`port`, `health`), `spec.api.openapi`, `spec.database.engine` (`postgresql` or `none`) and `spec.requires`.
- Valid and invalid examples, and `bin/validate`, which CI runs on every push and pull request.
