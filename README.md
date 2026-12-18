# FindingMatch

A standalone GenLayer Intelligent Contract for evidence-grounded comparison of potentially duplicate bug bounty reports. One deployment represents one bug bounty program. No frontend, external wallet integration, tokens or reward transfers are required.

## Why GenLayer?

Duplicate reports may describe the same defect using different terminology. FindingMatch asks GenLayer validators to independently compare the **affected component/trust boundary**, **documented root cause/remediation locus**, and **security behavior/observable effect**.

The contract invokes the LLM with a JSON schema boundary and canonicalizes the three labels before `gl.eq_principle.strict_eq`. Each validator independently reproduces the semantic vector; exact agreement on every axis is necessary for the write to succeed. The contract derives the final outcome deterministically, never trusting a model-generated verdict or free-form reasoning. Invalid outputs and disagreement cannot create a finding.

| Agreed axes | Deterministic outcome |
| --- | --- |
| All SAME | DUPLICATE_FINDING |
| All DISTINCT | UNIQUE_FINDING |
| Known mixture of SAME/DISTINCT | RELATED_BUT_DISTINCT |
| Any UNKNOWN | INSUFFICIENT_EVIDENCE |

These are conservative **pairwise documented-evidence** classifications, not a proof of exploitability or global uniqueness. FindingMatch does not determine payment eligibility, ownership, severity or whether a security issue is real.

## Workflow

1. Deploy [contracts/finding_match.py](contracts/finding_match.py) with a program name. The deploying account is the maintainer.
2. Register a report with three redacted fields and a SHA-256 commitment to privately retained evidence. The transaction assigns a monotonic report ID, caller and timestamp.
3. A reporter or maintainer requests comparison of two explicitly selected current revisions. They may be supplied in either order; the contract canonicalizes the pair.
4. Consensus stores the finding, axis vector, exact redacted source fields, content commitments, revision IDs, policy, reviewer and transaction time. Earlier registration ID is deterministic, but is not automatically entitled to a reward.
5. Either reporter may challenge the latest finding once per address. A reporter can append a changed evidence revision and request a comparison using both current versions. Earlier findings, disputes and evidence versions are preserved.
6. Read pair status to identify unreviewed, reviewed, disputed or stale assessments before using an outcome.

## Contract interface

Writes:
- `register_report(component, root_cause, behavior, evidence_sha256) -> u64`
- `revise_report(report_id, expected_revision, component, root_cause, behavior, evidence_sha256) -> u64`
- `compare_reports(first_id, first_revision, second_id, second_revision) -> u64`
- `dispute_finding(finding_id, reason)`

Reads (all return canonical JSON strings except absent dispute, which returns an empty string):
- `get_program()`
- `get_report(report_id)`
- `get_revision(report_id, revision)`
- `get_finding(finding_id)`
- `get_pair_status(first_id, second_id)`
- `get_dispute(finding_id, disputant)`

Reports and findings are numbered starting at 1. Revisions start at 1. Clients may enumerate consecutive IDs via the counters from `get_program()`. Reports are permissionless; only the original reporter may revise, and only either reporter or the program maintainer may compare. Each immutable pair of versions is reviewed at most once; a dispute does not overwrite the finding or force consensus on unchanged inputs. The pair status changes to NEW_EVIDENCE_PENDING after an edit until a new comparison is recorded. Superseded assessments remain readable.

## Privacy and limitations

**Only submit synthetic, public or approved redacted evidence.** On-chain content, calldata, model inputs and submissions may be visible permanently. Never submit exploit payloads, private vulnerability reports, credentials, personal information, secrets or live targets. A hash is a commitment, not encryption; use a private random nonce and canonical evidence package, then retain both privately. The contract validates commitment formatting and hashes the public submission; it does not access, authenticate or verify the concealed evidence. Priority measures registration order, not when a vulnerability was discovered, or whether later revisions prove it.

Text fields are limited to 1,200 characters. Submitted strings are untrusted data; prompt isolation and independent consensus mitigate but cannot eliminate prompt-injection or model errors. Strict vector agreement may sacrifice liveness for consistency; disagreements may require better redacted evidence. No global deduplication, program admission control, arbitration authority or bounty payout is implemented. A production program should enforce its intake and disclosure rules externally.

## Testing

```sh
python -m py_compile contracts/finding_match.py
python -m unittest discover -s tests -v
```

The 16 local unit tests include all 27 label combinations, invalid schemas, independent validator disagreement, authorization, replay/reversed order, stale revisions, timestamp/checksum fields, immutable snapshots and dispute/resubmission. Tests use a mock runtime to verify logic, not live GenVM execution or actual model accuracy. GitHub Actions runs the same checks.

## Verified Studionet deployment (Portal evidence)

[Explorer contract](https://explorer-studio.genlayer.com/address/0xe7590Fd60FD0E33722047dd287f9bE6692f06324) · [Deployment transaction](https://explorer-studio.genlayer.com/tx/0x05dec12e13e57f32c7f249f15e3640d8bb8d78afa1c3ad4bbd8c9364aa97d792). The same GenVM v0.4 source reached FINALIZED, GenVM SUCCESS and Accepted consensus in Normal mode with five initial validators on December 18, 2026. This is a hosted Studio simulator deployment, separate from Clarke. Live semantic comparison is not yet verified.

## Verified Clarke testnet deployment

[Explorer contract](https://scan.clarke.genlayer.com/address/0xb1b762035164e6f22c3b88Adc1dFE780CE03e155) · [Deployment transaction](https://scan.clarke.genlayer.com/tx/0x28ede2f046b48c6116cdaa1918adb128e74b65cda5096dcf72122a2ba4747a60). Deployment reached ACCEPTED, and a live initial-state read succeeded on December 18, 2026. Finality and live semantic comparison have not yet been verified. The contract uses the GenVM v0.4 runner.

## Deploy in GenLayer Studio

See [deployment and smoke test](docs/STUDIO.md) for the built-in Studio account workflow and [synthetic report fixtures](examples/reports.json). No external browser wallet is needed.

References:
- [GenLayer Equivalence Principle](https://docs.genlayer.com/developers/intelligent-contracts/equivalence-principle)
- [GenLayer storage](https://docs.genlayer.com/developers/intelligent-contracts/features/storage)
- [GenLayer Studio](https://docs.genlayer.com/developers/intelligent-contracts/tools/genlayer-studio)

License: MIT.
