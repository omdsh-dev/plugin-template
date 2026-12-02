---
name: dsh-plugin-scaffold
description: Scaffold a new standalone DSH plugin repository and verify its template baseline.
---

# Scaffold a Plugin Repository

1. **Confirm the copy.** Require the
   [planning handoff](../dsh-plugin-plan/SKILL.md) and select the template
   source. Default to the active root only if its manifest and README identify
   this template. Verify that the target is outside the template and Host
   checkouts and is absent or empty. For a non-empty target, ask whether to
   audit or merge instead. Confirm package description and license. Validate the
   exact npm name and stable lowercase kebab-case Cordis plugin and row IDs
   using [plugin identity](../../../docs/dsh-plugin-contracts.md#plugin-forms).
2. **Copy only what the plan uses.** Start with source-controlled template
   files; leave out Git metadata, generated output, installed dependencies,
   stores, and temporary files. Exclude the template-only `src/LAYOUT.md` from
   the target. Keep the portable `.agents/skills/dsh-plugin-*` files, not
   absolute symlinks. Keep only planned source, tests, display, and optional
   faces and fixtures. Use the
   [patch process](../../../docs/dsh-plugin-contracts.md#scalable-repository-structure):
   include only target-owned patches and the support they need; prune patch-only
   files, guidance, and manifest scripts otherwise.
3. **Replace sample identity.** Update the manifest (including distribution
   metadata), actual Loader/config/runtime/build/test owners, bundle and display
   resources, both READMEs, contributor notes, and license. Apply the
   [manifest](../../../docs/dsh-plugin-contracts.md#manifest-and-compatibility),
   [dependency](../../../docs/dsh-plugin-contracts.md#dependencies),
   [display](../../../docs/dsh-plugin-contracts.md#display-metadata-and-icon),
   and [bundle](../../../docs/dsh-plugin-contracts.md#bundle-composition)
   contracts; for a planned browser face, apply the
   [client contract](../../../docs/dsh-plugin-contracts.md#browser-client-contract).
   Keep template toolchain pins unless the compatibility decision changes.
   Adjust compiler, lint, test, and build configs and docs together when owners
   change. Preserve configured declaration, wrapping, and generated-asset gates
   before packing.
4. **Prove the baseline before product changes.** Generate the lockfile after
   identity and dependency edits. Verify that generated output is ignored.
   Initialize Git only if a new Git repository was requested or approved; get
   separate authority for other Git writes. Run the target's
   [build and distribution checks](../../../docs/dsh-plugin-contracts.md#build-and-distribution),
   including the identity scan and pack inspection.

**Handoff:** Give the target and verified identity, lockfile and artifact state,
exact baseline results, and any external blocker. A baseline not proven before
product changes is unverified, not a completed scaffold.
