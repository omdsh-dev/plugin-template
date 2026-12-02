---
name: dsh-plugin-i18n
description: Localize DSH Web copy with typed dictionaries, reactive slots, or language packs.
---

# Localize a DSH Plugin Client

Use [dsh-plugin-client](../dsh-plugin-client/SKILL.md) for browser wiring, build
and delivery. Plugin Manager titles and descriptions are
[Host display metadata](../../../docs/dsh-plugin-contracts.md#display-metadata-and-icon),
not client dictionaries.

## Steps

1. Inventory visible and accessible copy: labels, tooltips, placeholders,
   status/errors and formatters. Translate presentation, not user input, model
   output, identifiers, protocol fields or failure codes.
2. Give each feature one stable namespace and each namespace/locale pair one
   owner (duplicates are errors). Use `common` keys for shared vocabulary only.
   Define
   [matching `zh`/`en` dictionaries](#define-the-namespace-and-dictionaries)
   (`BuiltInLocaleId`); check the target catalog and verify fallback where there
   is no translation.
3. [Wire the locale seat](#register-and-render-the-copy). Follow the
   [language-pack branch](#add-a-separate-language-pack-only-when-needed) for
   separately owned languages or translations.
4. [Verify](#prove-copy-fallback-and-cleanup) in the intended profile; report
   the namespace, tested locales, commands run and unverified paths.

## Define the namespace and dictionaries

Companion to the
[Settings example](../dsh-plugin-client/SKILL.md#register-one-settings-section):
`zh` defines the key union; constrain each complete dictionary to it and augment
the public slots `/client` path. Keep keys flat and semantic; pass placeholder
values with `t('items.count', { count })`.

```ts
// src/client/locales.ts
import type {} from '@deepseek-ai/dsh-client-ui-slots/client'

export const FEATURE_NS = 'vendor.feature'

const zh = {
  nav: '功能',
  loading: '正在加载设置…',
  unavailable: '设置不可用',
} satisfies Record<string, string>

type FeatureKey = keyof typeof zh

const en = {
  nav: 'Feature',
  loading: 'Loading settings…',
  unavailable: 'Settings unavailable',
} satisfies Record<FeatureKey, string>

export const locales = { zh, en }

declare module '@deepseek-ai/dsh-client-ui-slots/client' {
  interface LocaleNamespaceMap {
    'vendor.feature': FeatureKey
  }
}
```

## Register and render the copy

Type-import `@deepseek-ai/dsh-client-locale/client` for the Context
augmentation; name `locale` in Cordis `inject` and confirm the
[provider](../dsh-plugin-client/SKILL.md#wire-the-package-and-its-providers).
Register in `apply` with
`ctx.effect(() => ctx.locale.register(FEATURE_NS, locales))`; the typed overload
checks complete dictionaries and returns an idempotent disposer.

Set `locale: FEATURE_NS` on the slot and use its `t` via
`PropsLocale<typeof FEATURE_NS>` from `@deepseek-ai/dsh-client-ui-slots/client`.
The renderer tracks locale revisions, even when dictionaries change without a
language switch. Bind registry-label thunks with `ctx.locale.bind(FEATURE_NS)`
in `apply`; the owning surface must observe revisions. Pass localized
labels/callbacks to ordinary children rather than hand-bound component
translators or a second subscription.

Lookup follows the selected language's fallback chain in the requested
namespace, then in `common`, then returns the key. Use that fallback rather than
literal text or locale branches in components.

## Add a separate language pack only when needed

Use `addLanguage` only for a new selectable language: ASCII BCP 47-style tag,
label and an existing fallback whose chain reaches `en`. Catalog definitions and
translations are separate. Dictionaries may arrive before the feature or
language definition, so a pack needs no feature runtime dependency; for an
existing selectable language register only its dictionary.

```ts
// src/client/index.ts of an Italian language-pack plugin
import type { Context } from '@deepseek-ai/cordis'
import type {} from '@deepseek-ai/dsh-client-locale/client'

export const name = 'italian-language-pack'
export const inject = ['locale']

export function apply(ctx: Context): void {
  ctx.effect(() => ctx.locale.addLanguage({
    id: 'it', label: 'Italiano', fallback: 'en',
  }), 'it: language')
  ctx.effect(() => ctx.locale.register('vendor.feature', 'it', {
    nav: 'Funzionalità',
  }), 'it: vendor.feature dictionary')
}
```

The single-language overload accepts partial, untyped dictionaries. Type-import
a public key union and constrain the dictionary to
`Partial<Record<Key, string>>` when available; otherwise exercise its keys in
composition. Coordinate ownership with the feature's extra dictionaries.

## Prove copy, fallback, and cleanup

- **Changed copy:** Typecheck key parity and translator calls. Render `zh` and
  `en`, including accessibility names and parameterized values as used.
- **Locale seat:** Switch languages and add/remove dictionaries in a real
  mounted slot; assert the copy updates without remounting.
- **Pack:** Exercise absent/late feature, missing-key fallback, duplicates and
  language removal. Removing the selected language should use the available
  browser/default fallback; its saved preference works when the definition
  returns.
- **Disposal and delivery:** Unload the registering fiber; only its entries
  should disappear and another owner should be able to claim the pair. Follow
  the
  [client artifact checks](../dsh-plugin-client/SKILL.md#build-and-verify-the-standalone-artifact).
  Inlined dictionary source need not ship unless public.

Update user docs and rendered-output fixtures when behavior changes; check
rendered copy, not translation maps or render counts.
