# Source Layout

This file is template-only; remove it from the derived plugin.

- [index.ts](index.ts): Loader entry and public exports.
- [config.ts](config.ts): schema, defaults, and configuration types.
- [runtime.ts](runtime.ts): activation and the replaceable host boundary.

Add capability-named modules as behavior grows. Give a service its own owner
when the plugin defines one. Keep host display assets in [assets](assets/) and
update their
[exports and packed paths](../docs/dsh-plugin-contracts.md#display-metadata-and-icon)
together.
