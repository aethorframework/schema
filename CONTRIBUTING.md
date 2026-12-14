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

### Releasing a schema version

A change reaches the URL when it merges to `main`. A release marks that state with a tag and a GitHub Release, so a tool can pin it (`service-v1.0.0`, `service-v1.1.0`). The **Release** workflow (`.github/workflows/release.yml`) does it when `main` receives a version that has no tag yet: merging the pull request that adds the version is the release, with no manual tag.

1. In the pull request that changes the schema, move the notes under `## [Unreleased]` into a `## service vX.Y.Z` section of `CHANGELOG.md`, and leave `## [Unreleased]` empty above it. A minor version only adds optional fields or values (see [Changing a schema](#changing-a-schema)).
2. Check it: `bundle exec bin/validate`, `bin/changelog check`, and that every manifest valid under the previous version is valid under the new one. CI runs the first two on the pull request.
3. Merge it. The push to `main` deploys the schema (the `Cache-Control` of `/service/*` is one hour, so an editor may keep the previous schema for up to that long), and the workflow creates the tag `service-vX.Y.Z` on the merge commit and publishes the GitHub Release, titled `service vX.Y.Z`, with its `CHANGELOG.md` section as notes.

`bin/changelog tags` lists the tag of the newest section of each schema, and `bin/changelog notes TAG` prints the notes of one. If the workflow fails after the merge, fix the cause and run **Release** again from the Actions tab: it releases every version that still has no tag, and skips the rest.

The tag is created by the workflow through the GitHub API, so it is not signed with a personal key. The `releases` ruleset forbids deleting or moving a tag `service-v*.*.*`, so a published version cannot be changed.

## Reporting security issues

Do not open a public issue for a vulnerability. Write to <dev@aethorframework.org> with the details and we will respond privately.
