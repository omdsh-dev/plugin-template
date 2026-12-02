# Test Layout

[plugin.test.ts](plugin.test.ts) exercises Loader export shape, defaults, and
activation, then tears down the fiber. Share the real Cordis mount and
deterministic fake host boundary in [harness.ts](harness.ts) across feature
tests.

Follow the [test skill](../.agents/skills/dsh-plugin-test/SKILL.md) for required
evidence, including when to boot a real profile. For stable visible output, see
[snapshot fixtures](snapshots/LAYOUT.md).
