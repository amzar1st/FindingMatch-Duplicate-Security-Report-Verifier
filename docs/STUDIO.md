# Studio deployment and smoke test

## Verified Studionet deployment (Portal evidence)

- Network: hosted GenLayer Studio / Studionet, chain ID 61999 (simulator; not Clarke testnet or mainnet).
- Contract: [0xe7590Fd60FD0E33722047dd287f9bE6692f06324](https://explorer-studio.genlayer.com/address/0xe7590Fd60FD0E33722047dd287f9bE6692f06324)
- Transaction: [0x05dec12e13e57f32c7f249f15e3640d8bb8d78afa1c3ad4bbd8c9364aa97d792](https://explorer-studio.genlayer.com/tx/0x05dec12e13e57f32c7f249f15e3640d8bb8d78afa1c3ad4bbd8c9364aa97d792)
- Created December 18, 2026, 09:16:26 Asia/Colombo; finalized 09:16:59.
- Receipt: **FINALIZED**, GenVM **SUCCESS**, consensus **Accepted**, Normal mode, five initial validators.
- Constructor: `FindingMatch Synthetic Demo`; same v0.4 source snapshot [82a9ecb023589e62fc14bbddb7848cb6189c9df4](https://github.com/amzar1st/FindingMatch-Duplicate-Security-Report-Verifier/tree/82a9ecb023589e62fc14bbddb7848cb6189c9df4).
- Deployment source SHA-256: `87953d369a7589ff48a0080e7494fb418d334bd2a64f1e009935de67bca1d9ba`.
- Deployed using Studio's built-in account without external wallet; Explorer contract page and execution receipt verified.
- This is a separate deployment to provide a genuine legacy-format Explorer link after the Portal rejected the Clarke domain. Live semantic comparison and full dispute lifecycle remain unverified.

## Verified deployment — Clarke testnet

- Network: GenLayer Clarke testnet (chain ID 4221)
- Deployment transaction: [0x28ede2f046b48c6116cdaa1918adb128e74b65cda5096dcf72122a2ba4747a60](https://scan.clarke.genlayer.com/tx/0x28ede2f046b48c6116cdaa1918adb128e74b65cda5096dcf72122a2ba4747a60)
- Explorer contract: [0xb1b762035164e6f22c3b88Adc1dFE780CE03e155](https://scan.clarke.genlayer.com/address/0xb1b762035164e6f22c3b88Adc1dFE780CE03e155)
- Creation observed: Dec 18, 2026, 09:05:48 (Asia/Colombo)
- Status observed: DECIDED / ACCEPTED; finalization was not yet verified.
- Source and unit tests: [82a9ecb023589e62fc14bbddb7848cb6189c9df4](https://github.com/amzar1st/FindingMatch-Duplicate-Security-Report-Verifier/tree/82a9ecb023589e62fc14bbddb7848cb6189c9df4)
- Exact deployed source SHA-256: `87953d369a7589ff48a0080e7494fb418d334bd2a64f1e009935de67bca1d9ba`
- Constructor program: `FindingMatch Synthetic Demo`
- Deployed through Studio's active built-in test account (no external wallet).
- Explorer recognized the address as a CONTRACT, with the corresponding accepted deployment transaction.
- A live `get_program()` read in Accepted state returned program `FindingMatch Synthetic Demo`, policy `finding-match/v1`, report_count 0, and finding_count 0.
- Python compilation and 16 local mock-runtime tests passed on the migrated source. Live comparison consensus and full dispute lifecycle have not yet been exercised.

The legacy runner was rejected by Clarke's schema endpoint (`invalid_contract runner malformed`). The GenVM v0.4 migration uses the documented runner hash, `gl.contract.Contract`, `genlayer.types` and `genlayer.storage` imports, and plain integer values for annotated sized types. The migrated schema loaded and deployment was accepted. The earlier Studionet attempt was also blocked by unavailable validators and HTTP 429.

## Reproduce

1. In [GenLayer Studio](https://studio.genlayer.com/), select Clarke testnet and use the built-in test account; no external wallet or private key is required.
2. Import `contracts/finding_match.py` from the source snapshot linked above.
3. Open Run and Debug, set the constructor argument to `FindingMatch Synthetic Demo`, and deploy.
4. Inspect the resulting execution and verify the contract address on Explorer.
5. Call `get_program()` to check initial state.
6. Register synthetic fixtures from `examples/reports.json`; compare both current versions with `compare_reports(1, 1, 2, 1)`. Results depend on actual model consensus.
7. Use `get_finding(1)` and `get_pair_status(1, 2)` to inspect the evidence vector, version snapshots and outcome.
8. Test dispute and resubmission with changed redacted evidence; compare updated revisions and confirm immutable prior history.

Only use synthetic, public or approved redacted descriptions. The fixture commitments are hashes of synthetic descriptions, not authenticated private evidence. Deployment alone is not a demonstration of live semantic classification.
