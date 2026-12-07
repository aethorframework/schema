# Contributing to schema

Thanks for your interest in contributing. This document explains how to propose changes to the Aethor Framework schemas.

By participating you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Before you start

- Open an issue to discuss any change to a schema before writing it. Published schemas are a contract with every tool that reads them.
- Keep pull requests focused: one change, with examples and a note under `## [Unreleased]` in `CHANGELOG.md`.

## Changing a schema

- A published `vN.json` only gains optional fields, with defaults, within its major version. Anything that rejects a manifest that was valid before needs a new major version (`v2.json`).
- Add a valid example for every new field, and an invalid example (with a `# Invalid:` comment) for every new rule.
- Never change a schema's `$id`.

## Development setup

```bash
bundle install
bundle exec bin/validate
```

The Ruby version is pinned in `.ruby-version`. Pull requests must pass `bin/validate`, which checks every schema against the JSON Schema metaschema, accepts every valid example and rejects every invalid one.

## Licensing of contributions

This project is licensed under the [Apache License 2.0](LICENSE.txt), and Aethor Framework also develops separate commercial editions that build on it. To make that possible, every contributor agrees to the [Contributor License Agreement](CLA.md) (CLA) before a contribution is merged.

In short, the CLA means that:

- Your contribution becomes part of the project, and Aethor Framework may use, modify, sublicense and distribute it under any license terms, including commercial ones.
- You confirm that the work is yours, or that you have the right to submit it.
- You keep the right to use your own work for any purpose.
- You get credit in the commit history.

Read [CLA.md](CLA.md) for the exact terms. To accept it, comment this on your first pull request:

```
I have read the CLA and I agree to it
```

Contributions on behalf of a company need a corporate agreement: write to <dev@aethorframework.org> first.

## Trademarks

The Aethor names and logo are not covered by the code license. See [TRADEMARKS.md](TRADEMARKS.md) before naming a fork, package or product.

## Publishing (maintainers)

The schemas are served at <https://schema.aethorframework.org/> by a Cloudflare Worker (`wrangler.jsonc`). Every push to `main` runs `bin/build`, which publishes only the `*/v*.json` files, and deploys them.

## Reporting security issues

Do not open a public issue for a vulnerability. Write to <dev@aethorframework.org> with the details and we will respond privately.
