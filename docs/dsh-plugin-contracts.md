# Standalone DSH Plugin Contracts

These rules apply to the DSH release pinned in the
[template manifest](../package.json).

## Repository boundary

Build and test with repository files and installed public packages. Keep source
and configuration inputs self-contained; do not use a sibling checkout or
`link:` or `file:` dependencies. DSH consumes the built package.

## Plugin forms

- **Function:** named ESM exports `name`, `inject`, `Config`, `apply`. Loader
  unwraps `exports.default ?? exports`; a default would discard the namespace.
- **Service:** default-export the `Service` subclass instead of a
  function-plugin namespace.

Declare required services in `inject`. Read optional services through
`ctx.get(name)`, or attach and detach with scoped injection. Use a serializable
`@deepseek-ai/schemastery` schema for deployment choices: `Config` is the value,
`PluginConfig` the public type.

Use the chosen npm name verbatim, scoped or unscoped. The Cordis row ID is a
separate identity.

## Manifest and compatibility

- Align `engines.node`, tooling, and CI with the selected DSH release. On
  retargeting, check published peers, public imports, Loader/Web contracts, and
  regenerate the lockfile.
- `engines.dsh` is a SemVer range matched with prereleases included. DSH checks
  it before importing the plugin; if absent it checks all `@deepseek-ai/dsh` and
  `@deepseek-ai/dsh-*` peers against the runtime version. Package-manager peer
  checks still apply. Claim only verified host and peer combinations.
- Use the `dsh.manifestVersion` in the template. Set `dsh.bundle.patch` for
  [profile composition](#bundle-composition) and `dsh.client` for a
  [browser face](#browser-client-contract).

## Version compatibility and exemptions

An incompatible install is refused; startup skips the bundle or disables the
row. Use the diagnostic to fix the unmet version requirement.

For a separate exemption test, first obtain the user's explicit acceptance of
crash and data-loss risk. The profile records the exact package and runtime pair
in `compatibility.json`. Plugin Manager or the CLI can grant and revoke it:

```sh
dsh plugin --profile "<profile>" allow-version "<package@version>" --dsh-version "<runtime>" --accept-risk
dsh plugin --profile "<profile>" revoke-version "<package@version>" --dsh-version "<runtime>"
```

An exemption proves nothing about compatibility and does not authorize build
scripts.

## Dependencies

- **Host runtime API:** peer (including Cordis and Schemastery); mark optional
  peers explicitly and add dev copies for local checks.
- **Plugin-owned runtime library:** dependency.
- **Build/test or type-only input:** dev dependency; keep packages named in
  shipped declarations resolvable by consumers.

Add only actual inputs. Use published vendor versions matching DSH and review
the exact release-age exclusions against the lockfile. Use public exports; use
the [client skill](../.agents/skills/dsh-plugin-client/SKILL.md) for browser
module-table dependencies rather than bundling another host runtime.

## Display metadata and icon

Plugin Manager and Settings can read display assets without activation. Export
`./locale/en.json` with nonempty `meta.title` and `meta.description`. Put the
other locales beside the resolved English file and ship all physical assets in
`files`.

For a bare package row, export `./package.json` for fallback name, description,
and manifest `icon`. A declared manifest icon takes precedence over `./icon`,
even if invalid. For a subpath row, export `<subpath>/locale/*.json` and
`<subpath>/icon`; there is no subpath manifest fallback. Use a relative icon
path that resolves inside its owning package after symlink resolution. Ship SVG,
PNG, JPEG, or WebP up to 256 KiB. A bad icon can retain valid text; a bad
manifest or locale can yield only a diagnostic. Check title, description, and
icon in the consuming profile.

## Scalable repository structure

Keep the Loader entry, schema, runtime, and tests in explicit owners. Split by
capability as needed; keep browser entries distinct. If a dependency or
host-source correction is necessary, follow the template’s `patches/LAYOUT.md`.

## Lifecycle ownership

Use the host’s owning registry, not a parallel registry or a global singleton.
Own listeners, registrations, timers, watchers, processes, and callbacks in the
plugin fiber (`ctx.effect`, `ctx.on`, or the registry disposer). Cancel or drain
in-flight work on disposal and test quiescence. Publish state and events after
the operation succeeds. A waterfall listener delegates with `next()`; document
and test any takeover. Reference credentials by secret or environment-variable
name, never by value in defaults, patches, logs, diagnostics, tests, or
snapshots.

## Bundle composition

- Ship the package-relative paths in `dsh.bundle.patch`. One path or an ordered
  list forms one layer. Use `dsh.bundle.platforms` only to restrict Node host
  platforms.
- Order is `dsh.profile.bundles`, profile patch, home patch, then `--patch`
  files in argv order (available as `ProfileContext.overlayPaths`); the launcher
  may append policy. An ID override replaces the whole `config`, including child
  rows for groups. Restate retained fields and check unmatched targets.
- The first bundle to insert a name and declare it in `dependencies` or
  `optionalDependencies` binds that name (including subpaths) to its package
  copy, even for same-name profile rows. Peer/dev-only and undeclared packages
  do not bind; imports within a plugin keep normal resolution. To override a
  bound row, disable it and insert an explicit path row.
- Use a YAML 1.2 core list (`[]` if empty), string names for additions, stable
  string IDs, and a `config` list for `group: true`. Keep metadata literal;
  `!!js` is accepted in config values and the `disabled` gate. If composing in
  code, use `applyEntryPatches(...).data` and clone inputs when generated IDs
  must not be written back.

## Browser client contract

Declare `dsh.client.platform: web` and export the built ModuleLoader artifact at
`./client`. Discovery needs a live Host row named by the bare package, even when
only the browser has behavior. Use the
[client skill](../.agents/skills/dsh-plugin-client/SKILL.md) for providers,
module requests, builds, and Web checks; use
[i18n](../.agents/skills/dsh-plugin-i18n/SKILL.md) for UI copy, not package
display assets.

Register resources in `apply`, not the lazy factory. When the Host owns the
config schema, leave the Client without its own `Config` and type the synced
input as `SyncedConfig` (possibly empty).

## Evidence

Exercise the real Loader, schema/defaults, observable behavior, and disposal.
For product-visible behavior, also boot the real consumer and snapshot stable
output with keyless fixtures. Select conditional profile, client, and artifact
checks with the [test skill](../.agents/skills/dsh-plugin-test/SKILL.md);
hand-mounted tests and a config dump are not activation evidence.

## Build and distribution

Run from the package root using the versions in its manifest:

```sh
pnpm install --frozen-lockfile
pnpm run fmt:check
pnpm run lint
pnpm test
pnpm run build
pnpm pack --dry-run --json
```

Lint is the type-aware gate. Check the pack list against `main`, `types`,
`exports`, and `files`, including declared patch, display, and browser assets.
Reject secrets, unintended generated files, and bundled Host runtimes. Import
public Host runtime entries under plain Node; verify `./client` with the
ModuleLoader and target Web profile.

In a derived repository, scan identity owners for template placeholders, stale
paths, and credentials; skip generic skill examples and generated output. In a
Git checkout, run `git diff --check` and inspect `git status --short --branch`.
Report exact failures or environment limits without weakening the gate.

Create the archive with `pnpm pack --pack-destination "<artifact-dir>"` after
the build. Use
[release readiness](../.agents/skills/dsh-plugin-release/SKILL.md) for the
clean-consumer check. npm and tarball installs take prebuilt files; a Git source
install needs a self-contained `prepare` build and explicit consumer approval
for its build scripts.
