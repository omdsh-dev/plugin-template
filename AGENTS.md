# Plugin Template Contributor Notes

- Follow the [plugin workflow](.agents/skills/dsh-plugin-development/SKILL.md)
  to plan, scaffold, align, or ship a plugin. Read the relevant
  [contracts](docs/dsh-plugin-contracts.md) before changing its manifest,
  exports, lifecycle, display, or profile wiring.
- When retargeting the template, check published DSH releases including
  prereleases, not just npm’s `latest` tag. Pin the newest release, verify its
  public contracts, and sync the manifest, lockfile, vendor pins, CI, and
  affected skills. Document current usage, not migration history.
- Keep the sample host-only. Leave `private` unset; omit the `./invariant`
  export and `invariants` service dependency.
- Commit, push, tag, publish, or change remotes only with direct user authority.
