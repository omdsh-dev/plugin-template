---
name: dsh-plugin-release
description: Verify DSH plugin delivery by tarball, Git, or npm; check clean consumers and Trusted Publishing without publishing.
---

# Prepare a Plugin for Distribution

Readiness is not permission to commit, change remotes, push, tag, create a
GitHub Release, dispatch publishing CI, authenticate to npm, or publish. Obtain
direct user authority for each action.

## Prove the chosen channel

1. **Audit identity and build.** Check that the selected package name and
   version match the artifact's identity. From a clean checkout on the supported
   Node/pnpm pair, follow
   [build and distribution](../../../docs/dsh-plugin-contracts.md#build-and-distribution)
   for source, build, and archive checks. If the repository uses patches, verify
   their clean-install inputs against the
   [patch layout](../../../patches/LAYOUT.md).
2. **Install in a clean consumer.** Prove a prebuilt channel with the actual
   tarball (local, GitHub Release, or to be published to npm), not the source
   checkout. For an already released npm version, use its exact registry spec or
   tarball URL. Resolve the manifest's runtime and type entries from the
   install; use [dsh-plugin-test](../dsh-plugin-test/SKILL.md) for entry
   evidence. Verify each claimed DSH/peer combination with its actual consumer.
   For profile bundles load [dsh-plugin-compose](../dsh-plugin-compose/SKILL.md)
   to prove real activation. If the consumer enforces peer dependencies, test
   missing and supplied peers; otherwise mark missing-peer rejection unproven.
   For Git source delivery, prove installation under the actual consumer's
   approved build policy and verify the same outputs; see the
   [Git source prerequisites](../../../docs/dsh-plugin-contracts.md#build-and-distribution).
3. **Check delivery docs and state.** Keep consumer prerequisites, install,
   build approval if applicable, activation, compatibility, configuration, and
   known failures in the README; keep publication setup here. Keep unexpected
   files out of delivery without disturbing unrelated changes.

## npm trusted publishing

Read [check.yml](../../../.github/workflows/check.yml),
[test-build.yml](../../../.github/workflows/test-build.yml),
[release-build.yml](../../../.github/workflows/release-build.yml), and
[npm-publish.yml](../../../.github/workflows/npm-publish.yml) for exact
behavior.

- **Confirm triggers and authority.** An ordinary `main` push runs checks only.
  A test-build dispatch packs `<base>-test.<run_id>.<run_attempt>` for npm's
  `test` dist-tag; reruns produce new versions. A release-build dispatch packs
  the manifest version; a pushed `v*.*.*` tag also triggers it and must equal
  `v<version>`. Both successful build paths invoke the public npm publisher,
  including test builds. Require explicit publication authority before either
  dispatch or pushing a release tag.
- **Check npm prerequisites.** Confirm public intent, the exact package name,
  `private` unset or false, and an unpublished target version; npm does not
  overwrite versions. Set `repository.url` to the exact-case public GitHub
  source URL for provenance. Have the owner bootstrap the package if absent and
  configure one Trusted Publisher for the exact GitHub owner/repo and
  `npm-publish.yml`. Check external setup explicitly or report it unverified.
  All four workflows belong on the default branch.
- **Verify artifact and provenance.** Only `npm-publish.yml` publishes, on
  successful `workflow_run`: the build's `plugin-packages` artifact supplies
  tarballs and a SHA256 manifest. The OIDC job verifies all listed digests
  before publishing with public access and provenance; the pipeline creates no
  GitHub Release. Provenance records the default-branch publisher's `GITHUB_SHA`
  and `GITHUB_REF`, not necessarily the packed ref. Record both;
  `SOURCE_COMMIT_SHA` is informational and cannot override provenance.

Report the proven channels, version, identity audit, compatibility and entry
checks, archive and clean-consumer results, docs/Git state, unverified
prerequisites, and publication actions not performed.
