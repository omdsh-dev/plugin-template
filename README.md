# DeepSeek Harness Plugin Template

English | [中文](README.zh.md)

A standalone ESM Cordis plugin for DeepSeek Harness. The host-only sample builds
without a DSH checkout. Use the DSH, Node.js, and pnpm versions in
[the manifest](package.json).

## Try the sample

From the repository root:

```sh
pnpm install --frozen-lockfile
pnpm test
pnpm run build
```

To install and activate a tarball in an isolated DSH profile, follow
[profile composition](.agents/skills/dsh-plugin-compose/SKILL.md).

## Create your plugin

1. Use this template to create a repository and keep its bundled skills.
2. Follow [scaffold](.agents/skills/dsh-plugin-scaffold/SKILL.md) to replace the
   sample identity and match your target host.
3. Add behavior and tests using the [source layout](src/LAYOUT.md) and
   [test layout](tests/LAYOUT.md). Follow the
   [plugin contracts](docs/dsh-plugin-contracts.md) for package metadata,
   Loader, display, lifecycle, and client integration.

Start with
[dsh-plugin-development](.agents/skills/dsh-plugin-development/SKILL.md) to
choose the right stages. For dependency or DSH host patches, see
[patches](patches/LAYOUT.md).

## Distribution

Read [release readiness](.agents/skills/dsh-plugin-release/SKILL.md) before
distributing the package. A plain `main` push runs checks only;
[test and release builds can publish](.agents/skills/dsh-plugin-release/SKILL.md#npm-trusted-publishing).
