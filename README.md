# Aethor schemas

JSON Schemas for the files that Aethor tools exchange. Each schema is the single source of truth for its file: [aethorify](https://github.com/aethorframework/aethorify) writes them, Aethor orchestrators read them, and editors use them to validate and complete what you type.

| Schema | File it describes | `apiVersion` | URL |
|---|---|---|---|
| [`service/v1.json`](service/v1.json) | `aethor.yml`, the manifest of one service | `aethorframework.org/v1` | `https://schema.aethorframework.org/service/v1.json` |

## The service manifest

`aethor.yml` sits at the root of a service repository and tells an orchestrator what the service is and what it needs. It declares only what can differ between services; everything that depends on where the service runs (database name and URL, network, domain, credentials) belongs to the orchestrator.

```yaml
# yaml-language-server: $schema=https://schema.aethorframework.org/service/v1.json
apiVersion: aethorframework.org/v1
kind: Service
metadata:
  name: orders
spec:
  runtime: rails
```

| Field | Required | Default | Meaning |
|---|---|---|---|
| `metadata.name` | yes | | Service name: lowercase letters and digits, 2 to 32 characters, starting with a letter |
| `metadata.displayName` | no | | How people name the service, up to 80 characters. The workspace may override it |
| `metadata.description` | no | | Up to 280 characters |
| `spec.runtime` | yes | | What the service is built with: `rails` |
| `spec.build.file` | no | `Dockerfile.dev` | Development image, relative to the repository root. When omitted, an orchestrator may take the first of `Dockerfile.dev`, `Containerfile.dev`, `dev.dockerfile` and `dev.containerfile` the repository has |
| `spec.build.target` | no | | The stage of a multi-stage image to build; the last one when omitted |
| `spec.build.dockerfile` | no | | Deprecated: the name of `spec.build.file` before v1.3 |
| `spec.build.workdir` | no | `/rails` | Where the checkout is mounted in the container |
| `spec.http.port` | no | `3000` | Port the service listens on |
| `spec.http.health` | no | `/up` | Path that answers 200 when the service is up |
| `spec.api.openapi` | no | | Path of the service's OpenAPI document; with several API versions, the current (newest) one |
| `spec.api.versions` | no | | The API versions the service serves, a list of `name` (`v1`, `v2`...) and `openapi` (the path of that version's document) |
| `spec.database.engine` | no | `postgresql` | The database the service owns: `postgresql` or `none` |
| `spec.requires` | no | `[]` | Ecosystem capabilities the service needs, such as `redis` or `rabbitmq` |

See [`service/examples/full.yml`](service/examples/full.yml) for every field.

## Versioning

- `apiVersion` carries only the major version, and the schema URL follows it (`service/v1.json`).
- A minor version only adds optional fields or new values. The `v1.json` URL always serves the newest v1, and tags such as `service-v1.0.0` keep each published state.
- A breaking change is a new major (`aethorframework.org/v2`, `service/v2.json`).
- The schemas reject unknown keys, so typos are caught. Tools that read these files warn on unknown keys instead of failing, so a file written for a newer minor version still loads.

[CHANGELOG.md](CHANGELOG.md) records each version.

## Validating

```bash
bundle install
bin/validate
```

`bin/validate` checks each schema against the JSON Schema 2020-12 meta-schema, and checks that every example in `examples/` is valid and every one in `examples/invalid/` is rejected.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) first. Contributions need the [CLA](CLA.md), and everyone follows the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

Licensed under the [Apache License 2.0](LICENSE.txt). "Aethor", "Aethor Framework" and the Aethor logo are trademarks of Aethor Framework and are not covered by the license; see [NOTICE](NOTICE) and [TRADEMARKS.md](TRADEMARKS.md).
