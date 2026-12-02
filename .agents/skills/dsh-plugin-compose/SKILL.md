---
name: dsh-plugin-compose
description: Compose a packed DSH plugin in a profile; diagnose compatibility, effective rows, and activation.
---

# Compose a Plugin into a DSH Profile

1. **Choose the runtime.** Select an exact published DSH release using the
   target's
   [manifest compatibility](../../../docs/dsh-plugin-contracts.md#manifest-and-compatibility),
   including `engines.dsh`, and confirm its
   [peer set](../../../docs/dsh-plugin-contracts.md#dependencies). For the
   sample, use its pinned release, not a moving dist-tag. On incompatibility,
   record the requirement and unmet range; use the
   [compatibility and exemption procedure](../../../docs/dsh-plugin-contracts.md#version-compatibility-and-exemptions),
   not a manifest edit.
2. **Isolate the profile.** Set `DSH_HOME` to a temporary home for every DSH
   command, or use an explicitly approved development home and profile. Confirm
   `dsh --version` matches the selected runtime. Custom profiles start with
   `@deepseek-ai/dsh-base`; use the stack for the intended runner and add any
   missing required peers before install.
3. **Install the tarball.** Pack the verified build into a tarball using
   [build and distribution](../../../docs/dsh-plugin-contracts.md#build-and-distribution).
   Put `pnpm` on `PATH` and place `--profile` before forwarded package-manager
   arguments.

   ```sh
   dsh plugin --profile "<profile>" add "<absolute-path-to-tarball>"
   ```

   For a declared bundle, confirm it was added to `dsh.profile.bundles`. An
   installed package alone does not prove activation. Prefer a fresh profile for
   smoke tests. For an approved replacement, use Plugin Manager's supported
   update action when it reports `already-installed`, or run
   `dsh plugin --profile <profile> remove <package>` before adding the
   replacement.

4. **Compare rows.** Apply the
   [bundle contract](../../../docs/dsh-plugin-contracts.md#bundle-composition)
   to the bundle-only and effective dumps:

   ```sh
   dsh --profile <profile> --dump-default-config
   dsh --profile <profile> --dump-config
   ```

   Match source comments, layer order, inserted rows, and override configs to
   the plan. Check stderr for absent targets, competing bindings, or skipped
   bundles. The dumps show assembly, not Loader validation, module resolution,
   or mount.

5. **Boot, observe, and tear down.** Start the intended runner with the same
   home and profile. Confirm the real Loader chose the intended package copy and
   config, and observe a plugin-specific effect. In a UI, verify the
   [display](../../../docs/dsh-plugin-contracts.md#display-metadata-and-icon)
   title, description, and icon in Plugin Manager and Settings, in English and
   the requested locale when supplied. Collect evidence from long-lived runs and
   stop the managed runner cleanly; check teardown and runner exit. Remove the
   temporary home only when later evidence no longer needs it.

Report the runtime, home and profile, install spec, compatibility result,
effective rows, warnings, activation and display observations, teardown, and
exact commands. For behavior assertions, load
[dsh-plugin-test](../dsh-plugin-test/SKILL.md).
