### rule_31: documentation explains useful contracts or rationale

**Applies when:** Reviewing the clarity, relevance, or duplication of documentation and comments.

**Question:** Does the explanation give readers useful information beyond the signature or
self-explanatory code? Rustdoc explains purpose, caller contracts, and relationships between
APIs; source comments explain intent, hidden invariants, constraints, and non-obvious rationale.
Keep each explanation in the location appropriate to the reader's task.

**A finding must show:** The concrete ambiguity, unnecessary restatement, misplaced explanation,
or duplicated fact and its reading or maintenance cost. Quote the affected prose and propose a
clearer faithful alternative, removal, or consolidation that preserves the useful information.
Use the project's documentation-ownership guidance when proposing a different location.

**Do not flag:** Necessary safety, ownership, lifetime, or invariant detail because it is long.
Preserve useful test phase comments, accurate cross-references (including test references), and
examples that clarify usage. Do not impose word or length bans. Signatures already communicate
many parameter and return types; exhaustive parameter, return, and error sections are unnecessary.
Document errors when they change caller behavior or recovery and are part of the intended public
contract, rather than listing propagated implementation errors. Examples are useful when they
teach usage or invariants, not mandatory for every API. A type or module explanation may discuss
several APIs without belonging in the guide. False claims use rule_30; missing usable caller
contracts use rule_32. Do not duplicate a finding about the same defect.

**Example input (illustrative):** An ordinary local counter increments with `count += 1;`.
There is no hidden constraint or invariant to explain at that statement.

**Incorrect:** Add `// Increment count by one.` immediately above the statement; the comment
only repeats the operation.

**Correct:** Omit that comment and let `count += 1;` express the increment. Retain a comment if
it explains a non-obvious reason for counting at that point.

**Basis:** Kernel's
[doc comments](https://github.com/delta-io/delta-kernel-rs/blob/main/AGENTS.md#doc-comments),
[code comments](https://github.com/delta-io/delta-kernel-rs/blob/main/AGENTS.md#code-comments),
[shared conventions](https://github.com/delta-io/delta-kernel-rs/blob/main/AGENTS.md#shared-conventions),
and [documentation ownership](https://github.com/delta-io/delta-kernel-rs/blob/main/AGENTS.md#documentation-ownership).
