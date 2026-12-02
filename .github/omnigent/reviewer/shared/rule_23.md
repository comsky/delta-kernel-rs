### rule_23: public API commitments are justified

**Applies when:** Reviewing new or widened public APIs, including public representation details.

**Question:** Does the public surface serve a supported consumer need without making an
unnecessary compatibility or representation commitment? Could a narrower operation or visibility
preserve that use while keeping implementation knowledge private?

**A finding must show:** The exposed item or detail, the unnecessary dependency it creates for
consumers or maintainers, and a narrower alternative that preserves supported use. Consider
external OSS consumers; repository-local caller absence is insufficient evidence.

**Do not flag:** Public visibility needed by external connectors, an intentional interoperability
API exposing a backend type, or a deliberate breaking change solely because it changes a public
contract. Establish the unnecessary design cost rather than treating every public item as a defect.

**Example input (illustrative):** Connectors need to evaluate expressions, but do not need access
to an evaluator's mutable internal instruction buffer.

**Incorrect:** Expose the buffer as a public field to enable evaluation. Callers can then depend
on its layout and mutate execution state, making internal evaluator changes affect the public API.

**Correct:** Expose an evaluation operation and keep the instruction buffer private. Connectors
can evaluate expressions without depending on that representation.

**Basis:** Existing [API commitment criteria](https://github.com/delta-io/delta-kernel-rs/blob/38da4d787eff262261317647ea3efb5bacc64b93/.github/omnigent/reviewer/agents/architecture-reviewer/REVIEW.md#your-mission)
and Kernel's connector-provided [`ExpressionEvaluator` API](https://docs.rs/delta_kernel/latest/delta_kernel/trait.ExpressionEvaluator.html).
