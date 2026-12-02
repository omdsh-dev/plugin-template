# Patches

Keep this directory in a derived plugin only when it needs a dependency or
host-source correction. A
[bundle patch](../docs/dsh-plugin-contracts.md#bundle-composition) composes
Loader rows; it does not edit host source.

## Dependency patches

Document the exact registry version and reason. Declare the tracked patch in
[pnpm-workspace.yaml](../pnpm-workspace.yaml):

```yaml
patchedDependencies:
  'package-name@1.2.3': patches/package-name@1.2.3.patch
```

Verify a clean install, build, and pack. Remove the patch once upstream fixes
it.

## DSH host patches

Keep only host code and tests the official plugin channel cannot provide:
launcher/bootstrap wiring, build hooks, compiled catalog entries, or rows in a
host-owned bundle. Use a host-owned bundle, not a profile-init template, for
wiring that must reach existing profiles. If a seam statically imports the
plugin, record that the host needs the package installed in its source
workspace; a separately installed profile bundle does not satisfy that import.

When porting, start from the full host diff outside the shipped plugin. Drop
docs, the plugin’s own bundle rows and install specs, workspace-generation or
policy changes needed only by the in-tree plugin, lockfile, and notices. Record
the pinned host snapshot and why each remaining seam is needed.

Create `patches/host-patch.config.json` with real refs and paths:

```json
{
  "baseline": "<baseline-sha>",
  "upstream": "<wiring-ref>",
  "out": "patches/plugin-host.patch",
  "exclude": ["<plugin-source-path>", "docs", "README.md", "AGENTS.md"],
  "revert": ["pnpm-lock.yaml"],
  "seams": []
}
```

`exclude` drops paths from the diff; `revert` resets whole files to the
baseline. For partial keeps, put exact `{ file, old, new }` replacements in
`seams`. The extractor resets seam files to baseline before applying those
edits; an outdated anchor fails extraction.

From the plugin root, regenerate using a checkout containing both refs, then
apply to the pinned DSH checkout:

```sh
node scripts/extract-patch.mjs --harness "<fork-checkout>"
bash scripts/patch.sh "<baseline-checkout>"
```

The [extractor](../scripts/extract-patch.mjs) checks forward and reverse
applicability; the [applier](../scripts/patch.sh) skips already-applied wiring.
Keep the diff out of the npm artifact and pnpm dependency patches. Install the
plugin separately through
[profile composition](../.agents/skills/dsh-plugin-compose/SKILL.md) and remove
the host patch once DSH supplies the wiring.
