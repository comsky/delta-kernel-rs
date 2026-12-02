### rule_25: one concept has a coherent representation

**Applies when:** Reviewing a new representation or decision for a concept that already has an
owner in the crate.

**Question:** Does the change give the same concept competing representations or duplicate the
decision that defines it? Can the existing owner or an appropriate shared operation serve the
changed use without creating a second definition to keep consistent?

**A finding must show:** The shared concept, its existing and new representations or decisions,
their users, and a concrete reconciliation or maintenance cost. Show how reuse or a shared
operation preserves the actual contracts.

**Do not flag:** Similar names, fields, or syntax alone. Distinct concepts can need similar data,
and small independent helpers with different contracts can remain separate. Do not force reader
and writer feature requirements into one policy merely because both concern table features.

**Example input (illustrative):** A crate already owns a supported-feature representation and its
feature-name conversion. A new API needs that same supported-feature set.

**Incorrect:** Define a second enum and name conversion for the same set in the new API. Each
feature addition now requires updating and reconciling both definitions.

**Correct:** Reuse or extend the existing representation and conversion. Keep any API-specific
formatting in an adapter so the supported-feature definition has one owner.

**Basis:** [Former duplicated-concept criteria](https://github.com/delta-io/delta-kernel-rs/blob/38da4d787eff262261317647ea3efb5bacc64b93/.github/omnigent/reviewer/agents/architecture-reviewer/REVIEW.md#your-mission) (superseded by this rule).
