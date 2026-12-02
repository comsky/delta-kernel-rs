### rule_27: material changed behavior has appropriate coverage

**Applies when:** Reviewing coverage of new or changed behavior, including its relevant success,
error and boundary cases.

**Question:** Do existing or added tests exercise the material contracts affected by the change
at a level that can detect a violation? Consider direct tests and coverage through callers before
declaring a gap. Unit tests exercise internals and may use public APIs for setup; integration
tests exercise public APIs end-to-end. Choose the level that can expose the risk.

**A finding must show:** The changed behavior and its contract, a concrete failure that existing
direct and indirect tests would miss, and a proposed test whose setup, action and assertion can
detect it. Explain why the selected test level and scenario exercise that risk.

**Do not flag:** A helper adequately covered through tested callers, or the absence of both unit
and integration tests for one behavior. Trivial getters, Display/Debug formatting and mechanical
changes do not automatically need dedicated tests. Do not demand 100% coverage or every cloud,
feature or table-state combination; identify a material risk relevant to the change.

**Example input (illustrative):** A change supports loading a snapshot from a checkpoint after
earlier JSON commits have been deleted. Its tests retain all JSON commits and only exercise a
complete JSON replay.

**Incorrect:** Treat those tests as sufficient: they still pass if checkpoint loading is broken
because the JSON history supplies the state.

**Correct:** Add a public-API test that loads the snapshot with the required checkpoint present
and the earlier JSON commits absent, then checks the expected version, schema and live files.
This exercises the checkpoint-dependent behavior without requiring a separate test for each helper.

**Basis:** Project [testing guidance](https://github.com/delta-io/delta-kernel-rs/blob/main/AGENTS.md#testing) and
[test setup guidance](https://github.com/delta-io/delta-kernel-rs/blob/main/AGENTS/testing.md); the Test coverage reviewer's coverage
discovery and scenario-selection process.
