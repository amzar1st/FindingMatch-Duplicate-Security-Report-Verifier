# Studio deployment and smoke test

Target: stable hosted [GenLayer Studio](https://studio.genlayer.com/) (Studionet).
Use its built-in test account; do not connect an external wallet or share private keys.

1. In Contracts, add a new file or import `contracts/finding_match.py` in the editor.
2. Open Run and Debug. Supply constructor parameter `program`: `FindingMatch Synthetic Demo`.
3. Deploy with the active Studio account. Inspect transaction status and execution outcome: only a successful finalized deployment is evidence of deployment.
4. Run `get_program()` and confirm program, policy and counters are correct.
5. Call `register_report` twice with the first two fixture records in `examples/reports.json`.
6. Call `compare_reports(1, 1, 2, 1)`. Read `get_finding(1)` and `get_pair_status(1, 2)`. Expect DUPLICATE_FINDING if all three axes reach consensus; actual model responses may differ. Do not claim success without inspecting execution.
7. Register the third fixture and compare reports 1 and 3 (revision 1). Expect UNIQUE_FINDING on all DISTINCT axes.
8. Dispute the latest result for reports 1/2 with an approved redacted reason; read status. Append changed evidence to report 2 using `revise_report(2, 1, ...)`, then compare `(1, 1, 2, 2)`. Check that the original finding remains readable and the new one references it.
9. Save the successful transaction hash, actual deployed contract address, chain ID, exact Git commit SHA and Explorer contract URL. Do not fabricate a receipt or substitute a transaction link for a required contract link.

The demo uses synthetic descriptions only. The example commitment values are SHA-256 digests of the fixture descriptions, not private report authentication.

## Deployment record

**Attempted 2026-12-18:** the exact published source was imported into hosted Studio using its active built-in account (no external wallet). Studionet showed zero validators and disabled deployment; switching to Clarke testnet showed a built-in account with test GEN, but Studio reported `Could not load contract schema.` The Studio API returned HTTP 429 during the attempt. A reload did not resolve schema loading. No deployment transaction was submitted. No contract address, receipt, or Explorer URL is available yet.

Source reviewed/imported: [`c5172afafa466a24bae4abcda4e751d6b67b3c50`](https://github.com/amzar1st/FindingMatch-Duplicate-Security-Report-Verifier/commit/c5172afafa466a24bae4abcda4e751d6b67b3c50). Local compilation and 16 mock-runtime tests passed before publication. Retry deployment when the Studio RPC and schema service are operational; use normal full-consensus mode.
