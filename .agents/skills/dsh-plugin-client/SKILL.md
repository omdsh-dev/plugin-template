---
name: dsh-plugin-client
description: "Build DSH Web clients: slots, Settings, and ModuleLoader artifacts."
---

# Build a DSH Plugin Client

## Steps

1. Resolve Host discovery and `SyncedConfig` via the
   [browser contract](../../../docs/dsh-plugin-contracts.md#browser-client-contract).
   Use the target release's public declarations and check the active profile
   against [manifest wiring and providers](#wire-the-package-and-its-providers).
2. Register a [slot component](#react-and-the-platform-module-table) or copy the
   [Settings example](#register-one-settings-section). Load
   [dsh-plugin-i18n](../dsh-plugin-i18n/SKILL.md) for visible copy. Keep
   registrations and watchers
   [fiber-owned](../../../docs/dsh-plugin-contracts.md#lifecycle-ownership).
3. [Build and verify](#build-and-verify-the-standalone-artifact) the packed
   browser artifact in the intended Web profile; report any unverified paths.

## Wire the package and its providers

Merge this manifest example. The `./client` export is a string or an object with
a string `default`; any `types` condition must point to an emitted declaration.
Keep the Host build and list the browser outputs in `files`.

```json
{
  "exports": { "./client": "./lib/client.js" },
  "dsh": {
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-ui-settings"
      ]
    }
  }
}
```

In the shipped profile, `@deepseek-ai/dsh-client-ui-renderer` provides `slots`,
`@deepseek-ai/dsh-client-locale` provides `locale`, and
`@deepseek-ai/dsh-client-ui-settings` provides `configForms` and
`settingsSchema`. `@deepseek-ai/dsh-client-ui-settings-general` declares
`settings.section`. Installed packages and type augmentations are not live
providers.

| Layer                           | Names and effect                                                                                                                                                                                                                   |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Client's Cordis `inject` export | Service names; gates `apply` on their availability.                                                                                                                                                                                |
| `dsh.client.inject`             | Bare client package names, for arrival and reload of present factories; does not install rows, provide services, or order `apply`.                                                                                                 |
| `dsh.client.external`           | Exact non-baseline requests left as module-table `require` calls; a matching row creates a module-graph edge. The upstream build also accepts bare `<pkg>` for `<pkg>/client`; the standalone script expects exact extra requests. |

Use services/slots and type-only contracts across feature plugins; reserve extra
runtime requests for shared APIs with real suppliers. `immediately` is stage-one
infrastructure factory registration, not service activation.

### React and the platform module table

- Match the host's React, React DOM and types; for TSX use `jsx: "react-jsx"`
  and DOM types. Reuse host React/Cordis. The
  [script's baseline](#build-and-verify-the-standalone-artifact) is implicit in
  the module table, not repeated in `external`: slots, primitives and dockkit
  are dynamic `immediately: true` rows (verify custom profiles); the rest are
  shell-seeded.
- Use public `<package>/client` exports for browser values, types and
  augmentations of slots, primitives and dockkit; bare Node imports address the
  Host face. Follow
  [dependency classification](../../../docs/dsh-plugin-contracts.md#dependencies)
  for Host peers and owned libraries. Browser/type-only build inputs usually
  belong in `devDependencies`; ensure dependencies named by shipped types
  resolve for clean consumers. Type-only imports need no module-table request.
- Register a function typed by the Slot/Factory; use
  `renderSlot`/`renderFactorySlot` for descendants. The renderer owns `root` and
  the React root; use `createRoot` for self-owned mounts or tests. React 19: use
  `React.JSX.Element`, initialize `useRef`, and read a typed `element.props.ref`
  for child anchors.
- For factories/HOCs, account for `display: contents` wrappers
  (`data-slot-factory`, mounted `data-slot-factory-children`,
  `data-slot-children`) in selectors/tests; measure real boxes. Use
  `inline: true` on a factory or local slot for a span root; a cross-package
  `className` may not reach the DOM.
- Use renderer seats as needed: `useDocumentPortal`/`useDocumentViewport`,
  `useMediaQuery`/`useMobile` (`uiResponsive`), and `useTheme` (`theme`).
  Declare and verify any needed service injections; use real or typed test hooks
  rather than a second subscription.
- For a slot declared elsewhere, `ctx.slots.inject(slot, setup)` waits for it,
  detaches on removal and reattaches on redeclaration. `slots.register` and
  `slots.inject` dispose with the caller; wrap separate watches such as
  `configForms.whileServed` in `ctx.effect`. Use `registerFactory` for reusable
  assemblies, not parent-owned extension positions.

## Register one Settings section

Use the
[dictionary companion](../dsh-plugin-i18n/SKILL.md#define-the-namespace-and-dictionaries)
and a Host-served `feature` namespace with a `message` field. Verify the served
entry ID independently of the Settings navigation ID. Hide optional UI when no
watched namespace is served. On the Plugins page, `settings.section`'s `close()`
returns to the invoking view. For General items use `settings.general.item`; for
replacements check the declared group slot and registration ID.

```ts
// src/client/index.ts
import type { Context } from '@deepseek-ai/cordis'
import type {} from '@deepseek-ai/dsh-client-locale/client'
import type {} from '@deepseek-ai/dsh-client-ui-renderer/client'
import type {} from '@deepseek-ai/dsh-client-ui-settings/client'
import { FEATURE_NS, locales } from './locales.ts'
import { SettingsSection, type FeatureSettings } from './SettingsSection.tsx'

export const name = 'feature'
export const inject = ['locale', 'slots', 'configForms']

export function apply(ctx: Context): void {
  const entryId = 'feature'
  const nav = ctx.locale.bind(FEATURE_NS)
  ctx.effect(() => ctx.locale.register(FEATURE_NS, locales), 'feature: dictionaries')

  const form = ctx.configForms.get<FeatureSettings>(entryId)
  const source = {
    getSnapshot: () => form.getSnapshot(),
    subscribe: (listener: () => void) => form.subscribe(listener),
  }
  ctx.effect(() => ctx.configForms.whileServed([entryId], () =>
    ctx.slots.inject('settings.section', () => ctx.slots.register({
      name: 'settings.section',
      id: 'feature',
      order: 20,
      label: () => nav('nav'),
      locale: FEATURE_NS,
      inject: () => ({ hooks: { featureForm: source } }),
    }, SettingsSection))), 'feature: settings visibility')
}
```

```tsx
// src/client/SettingsSection.tsx
import type { ConfigForm } from '@deepseek-ai/dsh-client-ui-settings/client'
import type { InjectFace, PropsLocale, PropsRuntime } from '@deepseek-ai/dsh-client-ui-slots/client'
import type { FEATURE_NS } from './locales.ts'

export interface FeatureSettings {
  message: string
}

type Face = {
  hooks: { featureForm: Pick<ConfigForm<FeatureSettings>, 'getSnapshot' | 'subscribe'> }
}

type Props = PropsRuntime<'settings.section'> & PropsLocale<typeof FEATURE_NS> & InjectFace<Face>

export function SettingsSection({ t, useFeatureForm }: Props) {
  const { status, value } = useFeatureForm()
  return (
    <section aria-label={t('nav')}>
      <p>{status === 'ready' ? value?.message : t(status)}</p>
    </section>
  )
}
```

### View state and writes

- Supply stable observables and snapshots in `inject().hooks`; closures preserve
  class method receivers. `InjectFace` types renderer-generated hooks such as
  `useFeatureForm`. Pass plain values/callbacks; components use renderer hooks
  rather than `ctx`, the module loader, or manual subscriptions (including
  `useSyncExternalStore`). Use a declared store's `useStore`/`actions` for
  shared state; keep drafts local.
- `configForms.get<T>(entryId)` shares accepted state and serialized writes
  across editors. Snapshot: `status`, `value`, `base`, `user`, `revision`,
  `writable`. `configForms.describe()` mirrors namespaces; inject
  `settingsSchema` for projected schema or draft validation.
- Validate in event handlers: `set` a field, `unset` to inherit, or
  `mutate(ops, expectedRevision)` for atomic, revision-fenced changes. `false`
  means refusal/skip; transport failures may reject. Preserve dirty drafts
  across accepted updates, handle save/reset/conflicts, and keep invalid or
  empty numeric input out of payloads.

## Build and verify the standalone artifact

The browser uses built `./client` even with a source-launched Host. Its script
calls `window.__ModuleLoader__.load({ id, factory })` with the exact npm package
name. The lazy factory receives host `require` and returns the export namespace;
lifecycle work stays in `apply`. Use a standalone build rather than the upstream
tsdown preset.

For a single JS/TSX entry, run this local `scripts/build-client.mjs` after the
Host build (which cleans `lib/`), with `esbuild` as a dev dependency. It rejects
unknown bare requests.

```js
import { build } from 'esbuild'
import { readFile, writeFile } from 'node:fs/promises'

const pkg = JSON.parse(await readFile('package.json', 'utf8'))
const baseline = new Set([
  'react', 'react/jsx-runtime', 'react-dom', 'react-dom/client', '@deepseek-ai/cordis',
  'zod', '@tanstack/react-virtual', '@deepseek-ai/dsh-client-store',
  '@deepseek-ai/dsh-client-ui-slots', '@deepseek-ai/dsh-client-ui-primitives',
  '@deepseek-ai/dsh-client-ui-dockkit',
])
const external = new Set(pkg.dsh.client.external ?? [])
const outfile = 'lib/client.js'
const { outputFiles } = await build({
  entryPoints: ['src/client/index.ts'],
  outfile,
  bundle: true,
  format: 'cjs',
  platform: 'browser',
  jsx: 'automatic',
  write: false,
  plugins: [{
    name: 'dsh-module-table',
    setup(builder) {
      builder.onResolve({ filter: /^[^./]/ }, ({ path, kind }) => {
        if (kind === 'entry-point') return
        if (baseline.has(path) || baseline.has(path.replace(/\/client$/, '')) || external.has(path)) {
          return { path, external: true }
        }
        return { errors: [{ text: 'No DSH module-table request for ' + path }] }
      })
    },
  }],
})
if (outputFiles.length !== 1) throw new Error('Expected one browser JavaScript artifact')
await writeFile(outfile,
  'window.__ModuleLoader__.load({ id: ' + JSON.stringify(pkg.name) + ', factory(require) {\n'
  + 'const module = { exports: {} }; const exports = module.exports;\n'
  + outputFiles[0].text + '\nreturn module.exports;\n} });\n')
```

For CSS/assets/chunks choose a compatible build and inspect those packed
outputs. Declare `meta.stylesheets` on the registration and resolve asset URLs
with `context.asset()`; verify the renderer installs, replaces and disposes the
styles.

1. Run `pnpm exec tsc --noEmit` with the client in the TypeScript project
   (esbuild does not typecheck) and the
   [package checks](../../../docs/dsh-plugin-contracts.md#build-and-distribution).
   Confirm packed exports and promised files, and test public declarations from
   a clean consumer.
2. Capture one registration with the exact ID using a `window.__ModuleLoader__`
   stub. Call the factory with an allow-listed host `require`, not Node
   resolution. Check planned exports (here `name`, `inject`, `apply`, no
   default), exact runtime requests and no registrations before `apply`.
3. Use [dsh-plugin-compose](../dsh-plugin-compose/SKILL.md) and
   [dsh-plugin-test](../dsh-plugin-test/SKILL.md) to prove the packed artifact
   in the target profile: visible registration, updates, refusal/drafts when
   applicable, and slot/provider/fiber disposal. For a running Web GUI, confirm
   it serves this artifact and refresh that URL.
