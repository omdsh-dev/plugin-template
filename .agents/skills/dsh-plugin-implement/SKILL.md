---
name: dsh-plugin-implement
description: Implement planned behavior and lifecycle in a standalone DSH plugin.
---

# Implement a Standalone DSH Plugin

1. **Confirm the boundary.** Read the approved
   [plan](../dsh-plugin-plan/SKILL.md), target contributor notes and README, and
   actual source/config/test owners. Inspect the installed public declarations
   for each imported API. If a required contract is absent, stop at the
   [repository boundary](../../../docs/dsh-plugin-contracts.md#repository-boundary).
   Record the exact host-facing service and lifecycle contract in the README
   before wiring it. Return any unplanned public behavior or API change to
   planning.
2. **Implement the entry and schema.** Keep the agreed Loader, config, runtime,
   and service owners. Follow
   [plugin forms](../../../docs/dsh-plugin-contracts.md#plugin-forms) and
   [dependencies](../../../docs/dsh-plugin-contracts.md#dependencies). Import by
   package name across packages and with `.ts` extensions locally; add aliases
   or project references only for actual production imports. Resolve defaults
   once in their owner. Validate config, parser inputs, queued or durable/file
   data, model/tool JSON, and worker/process/wire inputs; trust typed
   same-process calls. Reject local misconfiguration at load and environmental
   unavailability at the earliest operation that knows. Fail clearly if a
   requested registration cannot run instead of silently skipping it or falling
   back to a less secure provider.
3. **Wire effects and events.** Capture and test real disposers under the
   [lifecycle contract](../../../docs/dsh-plugin-contracts.md#lifecycle-ownership).
   Contain extension callbacks under the owning service's rules. Use one
   controller or transaction per async operation unless ownership or settlement
   is independent. Extend Cordis types by declaration merging only for services
   or events the package defines. Persist model-visible facts in the owning
   session event before deriving prompts, history, replay, UI echoes, or query
   views. Pin stable model-visible text; test dynamic output in the assembled
   consumer.
   - **Service interception:** use `Service.metadata`,
     `[Service.resolveIntercept]()`, and `[Service.mergeIntercept](...values)`
     when needed. Test precedence through `ctx.intercept()`. Reserve
     `ctx[Context.root]` for actual root access, not injection.
   - **Tools:** check the installed `@deepseek-ai/dsh-tools` declarations. Use
     `ctx.tools.register(tool)` in the owning fiber. For per-Agent availability,
     register in a provider-owned `AgentToolRegistry` from
     `@deepseek-ai/dsh-tools/pipeline`, attach it via
     `ctx.tools.include(registry)`, and update `registry.set(agent, names)`.
     Execution policies inspect `exec.definition`: a PTC root's
     `ctx.tools.getAll()` lists model-direct tools, not program bindings. The
     profile selects the root. Cover render intent, locations, input schema, and
     visible output in the README and tests.
4. **Sync package surfaces.** Update the
   [manifest](../../../docs/dsh-plugin-contracts.md#manifest-and-compatibility),
   [display](../../../docs/dsh-plugin-contracts.md#display-metadata-and-icon),
   [bundle rows](../../../docs/dsh-plugin-contracts.md#bundle-composition), and
   [browser contract](../../../docs/dsh-plugin-contracts.md#browser-client-contract)
   as applicable. For a browser face load
   [client](../dsh-plugin-client/SKILL.md) and, for product copy,
   [i18n](../dsh-plugin-i18n/SKILL.md). Document public functions, classes,
   non-obvious types, fields, and events in JSDoc. Record prerequisites,
   config/defaults, behavior, errors, disposal, composition, display,
   verification, distribution, and durable limits in the README, plus
   model/token/cache effects where applicable. Remove obsolete template teaching
   text; if `src/LAYOUT.md` reached a derived plugin, remove it before exit.
5. **Prove the change.** Run focused tests as you build. Use the
   [evidence contract](../../../docs/dsh-plugin-contracts.md#evidence) for the
   real Loader, behavior, disposal, and risk-specific consumer tests; use the
   [shared checks](../../../docs/dsh-plugin-contracts.md#build-and-distribution)
   for changed package surfaces.

**Handoff:** Report actual service imports, config/contract and artifact
changes, registrations with their disposers, emitted events, and exact evidence.
Every planned behavior must have an observable test owner; no unapproved API or
config remains.
