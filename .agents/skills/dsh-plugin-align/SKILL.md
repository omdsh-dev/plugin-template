---
name: dsh-plugin-align
description: Align an existing DSH or Cordis plugin repo to template tooling without changing behavior.
---

# Align an Existing Plugin with the Template Toolchain

1. **Audit first.** For an existing non-template repo, confirm the target Git
   root, branch, and dirty paths before editing. Read its contributor notes,
   README, and reviewed local template contract and configs. If references are
   absent, copy approved portable contracts and skills into the target or ask
   for an approved source; apply the
   [repository boundary](../../../docs/dsh-plugin-contracts.md#repository-boundary).
   Keep every existing edit. If unrelated work is present, ask for a clean
   checkpoint or an explicitly authorized isolated checkout. Do not scaffold
   over the target or perform Git writes without direct authorization.
2. **Record the baseline.** Inventory package name/version, plugin ID and form,
   public exports, distribution policy and consumers; map the actual config,
   runtime, tests, display, and browser owners. Record required/optional
   services, provider order, compatibility and exemptions, effective profile
   rows and config, build/pack outputs, and generated or tracked files. Run the
   target's existing checks before migrating; record the commands, results or
   exact failures, and observable product behavior.
3. **Migrate only mechanics.** Use the approved template manifest, workspace,
   TypeScript, lint, test, build, ignore, and CI configs as the defaults. Adapt
   entrypoints, test globs, and tool configs to existing owners. Fix type errors
   at the migration boundary, not by weakening strict or type-aware checks;
   document only narrow exceptions for real third-party contracts. Maintain
   workspace peer, release-age, and native build approval policies. After
   dependency edits, regenerate with
   `pnpm install --lockfile-only --no-frozen-lockfile`; confirm every manifest
   dependency resolves, and keep one lockfile unless repository policy says
   otherwise. Ignore generated outputs. If output is tracked, prove the build
   recreates it before requesting approval to untrack it without deleting local
   files. Put fake packages in neutral fixtures with their own `package.json`,
   not tracked `node_modules/`.
4. **Reconcile contracts at existing boundaries.** Apply
   [plugin forms](../../../docs/dsh-plugin-contracts.md#plugin-forms),
   [compatibility](../../../docs/dsh-plugin-contracts.md#manifest-and-compatibility),
   [dependencies](../../../docs/dsh-plugin-contracts.md#dependencies),
   [lifecycle](../../../docs/dsh-plugin-contracts.md#lifecycle-ownership),
   [bundle composition](../../../docs/dsh-plugin-contracts.md#bundle-composition),
   [display](../../../docs/dsh-plugin-contracts.md#display-metadata-and-icon),
   and
   [browser discovery](../../../docs/dsh-plugin-contracts.md#browser-client-contract)
   as applicable. Preserve public identity, form, config/default semantics,
   runtime policy, events, and visible output; leave Host source and patch
   targets alone. Escalate behavior changes, including schema/runtime
   mismatches, instead of folding them into alignment. Treat missing required
   display assets as a release gap. Update tests and docs where a command,
   owner, export, or bundle contract changes.
5. **Verify the migration.** Apply the
   [evidence contract](../../../docs/dsh-plugin-contracts.md#evidence) and
   [build and distribution checks](../../../docs/dsh-plugin-contracts.md#build-and-distribution).
   Add only missing boundary evidence; use
   [compose](../dsh-plugin-compose/SKILL.md) for profile activation and
   [client](../dsh-plugin-client/SKILL.md) for Web artifacts.

**Handoff:** Report the identity and owners, toolchain/manifest changes,
comparison of before/after behavior and artifacts, exact check results, Git
state, and unresolved gaps. Alignment is complete when the mechanics satisfy the
contract and evidence shows existing consumers still see the same product
behavior.
