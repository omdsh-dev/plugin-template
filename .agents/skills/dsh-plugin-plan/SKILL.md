---
name: dsh-plugin-plan
description: Plan a standalone DSH plugin's behavior, dependencies, and profile before coding.
---

# Plan a Standalone DSH Plugin

1. **Scope.** Read the contributor notes and README (the template's for a new
   repo). Confirm the observable outcome, repository location, exact npm name,
   Cordis plugin ID, consumer/profile, and distribution channel (or defer the
   channel explicitly). Ask once for missing decisions; leave public defaults,
   security policy, and credential sources explicit. Stay in planning unless
   implementation is requested.
2. **Form and dependencies.** Choose a
   [plugin form](../../../docs/dsh-plugin-contracts.md#plugin-forms) and name
   the package's roles (service, bundle, UI adapter, tool, command). For a new
   capability, identify the service definition, provider, and consumers across
   the package graph; keep generic APIs independent of one UI or transport. For
   each [dependency](../../../docs/dsh-plugin-contracts.md#dependencies), record
   the public package/export, required or optional access, manifest placement,
   local type resolution, provider row and installation order where applicable,
   and test provider or substitute. If a required declaration is absent, stop
   until an approved public dependency or local contract supplies it (see the
   [repository boundary](../../../docs/dsh-plugin-contracts.md#repository-boundary)).
3. **Configuration and ownership.** For each field, record its type, validation,
   required status or evidence-backed default, and earliest failure point.
   Identify the schema, runtime, and test owners. Map each registration or async
   operation to its fiber, cleanup, and disposal assertion using the
   [lifecycle contract](../../../docs/dsh-plugin-contracts.md#lifecycle-ownership).
   Name the durable session event for model-visible facts. For tools, choose
   native model-direct or PTC program binding, per-Agent availability, and the
   render intent and locations to document in the README.
4. **Consumer.** Record the target DSH/Node and host peers with the supported
   `engines.dsh` range. Plan composition evidence for each claimed combination;
   [exemptions](../../../docs/dsh-plugin-contracts.md#version-compatibility-and-exemptions)
   do not count. Apply
   [compatibility](../../../docs/dsh-plugin-contracts.md#manifest-and-compatibility)
   and
   [bundle composition](../../../docs/dsh-plugin-contracts.md#bundle-composition):
   name the base profile and rows/config to insert or override, or explicitly
   plan no bundle and name the actual consumer. Record any planned dependency or
   Host corrections using the
   [patch process](../../../docs/dsh-plugin-contracts.md#scalable-repository-structure).
   For installable bundles, choose the
   [display](../../../docs/dsh-plugin-contracts.md#display-metadata-and-icon)
   title, description, and icon source/license. For a
   [browser face](../../../docs/dsh-plugin-contracts.md#browser-client-contract),
   record discovery and factory dependencies, any boot barrier, exact host
   module requests, and the ModuleLoader artifact check.
5. **Evidence.** Map each behavior, compatibility claim, and distribution
   channel to the smallest check and fixture that can prove it. Use the
   [evidence contract](../../../docs/dsh-plugin-contracts.md#evidence) and the
   [test skill](../dsh-plugin-test/SKILL.md) to select conditional tiers; use a
   real external provider only when a fake cannot prove the behavior.

**Handoff:** Record these decisions and the evidence matrix in task state per
the [workflow](../dsh-plugin-development/SKILL.md). List only alternatives that
affect implementation. Move on when every planned behavior has an owner and a
check and no open decision blocks the next stage.
