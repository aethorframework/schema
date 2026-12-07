## [Unreleased]

## service v1.0.0

### Added

- `service/v1.json`: the service manifest (`aethor.yml`), `apiVersion: aethorframework.org/v1`, `kind: Service`. Required: `metadata.name` and `spec.runtime` (`rails`). Optional, with defaults: `spec.build` (`dockerfile`, `workdir`), `spec.http` (`port`, `health`), `spec.api.openapi`, `spec.database.engine` (`postgresql` or `none`) and `spec.requires`.
- Valid and invalid examples, and `bin/validate`, which CI runs on every push and pull request.
