---
name: dsh-plugin-test
description: Test DSH plugin behavior through the real Loader; select disposal, profile, snapshot, and Web artifact evidence by risk.
---

# Test a Standalone DSH Plugin

Use the [evidence contract](../../../docs/dsh-plugin-contracts.md#evidence) and
[test layout](../../../tests/LAYOUT.md). Map each promised behavior or failure
to the smallest test that reaches its real entry and observes its result. Keep
package tests runnable from this repository; lint, coverage, and agent reports
are not behavior evidence.

1. **Loader.** Pass the actual module through `Loader.prototype.unwrapExports`.
   Assert a function plugin has no default and returns the original namespace
   with the expected plugin ID, injections, schema, and callable apply; for a
   service assert the exact default class and its metadata. Check the
   [plugin form contract](../../../docs/dsh-plugin-contracts.md#plugin-forms).
2. **Behavior.** Assert defaults, supported explicit values, and promised
   rejections at the real schema or input boundary. Exercise untrusted inputs
   where they enter the plugin. Prefer returned values, state, events, or
   registered descriptors; assert logs only when logging is part of the
   contract.
3. **Disposal.** Mount with required services through `ctx.plugin()`; observe
   each contribution while the fiber is live and its removal through the owning
   API after disposal. Test optional-service attach/detach when applicable, and
   dispose async owners during an await to prove no work survives the promised
   quiescent point. See
   [lifecycle ownership](../../../docs/dsh-plugin-contracts.md#lifecycle-ownership).
4. **Real profile.** For product-visible behavior, load
   [dsh-plugin-compose](../dsh-plugin-compose/SKILL.md) and boot the packed
   plugin through the real Loader and application entry. Assert the intended
   package, effective config (including any relevant override), visible result,
   and observable teardown. Mock only external or nondeterministic dependencies.
   Hand-mounted `ctx.plugin()` calls cannot replace this evidence. For tools,
   assert access at the intended root and removal on disposal. At a PTC root,
   exercise the program binding; `ctx.tools.getAll()` lists model-direct tools,
   not bindings.
5. **Snapshots.** For stable user- or model-visible output, use a focused
   keyless fixture. Follow the
   [snapshot owner](../../../tests/snapshots/LAYOUT.md) for inventory and
   refresh, and review changes semantically. Keep fixtures portable and
   deterministic without erasing meaningful differences; use the repository's
   required demonstration channel for UI evidence.
6. **Artifacts.** For changed entry paths or shipped files, follow
   [build and distribution](../../../docs/dsh-plugin-contracts.md#build-and-distribution)
   for the Host import and archive checks. For Web, load
   [dsh-plugin-client](../dsh-plugin-client/SKILL.md); exercise the built
   `./client` factory through the target ModuleLoader or supported shim, not
   Node. Verify module resolution, slot registration and disposal, and
   dictionary fallback and removal when applicable. When peer declarations
   change, verify development provider resolution; route consumer installation
   evidence to [dsh-plugin-release](../dsh-plugin-release/SKILL.md).

Run focused tests while iterating and the package's complete test script before
claiming package-level success. If the configured Vitest forks cannot spawn,
`pnpm exec vitest run --pool=threads` is a diagnostic, not a replacement gate.
Report the assertion map, exact commands and results, snapshot and artifact
evidence, and unrun checks with their blockers.
