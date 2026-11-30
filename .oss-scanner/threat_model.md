# Threat model: ZKsync OS server

## What this project does and where untrusted input enters

zksync-os-server is the sequencer and node for ZKsync OS chains. One binary (`node/bin`) runs in three roles:

- **Main node** (one per chain, or a Raft cluster of consensus nodes with one leader). It takes L2 transactions from
  JSON-RPC and L1->L2 transactions from L1, orders them into blocks, executes the blocks with ZKsync OS
  (`lib/multivm`, `lib/sequencer`), and serves them. Its batcher (`node/bin/src/batcher`,
  `node/bin/src/prover_input_generator`, `node/bin/src/prover_api`, `lib/l1_sender`) groups blocks into batches, hands
  them to provers, and commits, proves and executes them on L1.
- **External node (EN)**, run by Matter Labs or by third parties. It downloads blocks from the main node over devp2p
  (the `zks` subprotocol), re-executes them, serves its own JSON-RPC and forwards submitted transactions to the main
  node. An EN configured as a verifier also signs batches it has reproduced (2FA, the `zks_2fa` subprotocol).
- **Consensus node**: a main-node candidate that takes part in Raft (`lib/raft`) over the same devp2p network.

ZKsync OS (the VM, in matter-labs/zksync-os) runs twice over the same transactions: once in the sequencer's forward
run, and once to generate the prover input that the proof attests to. The forward run does not check EOA signatures
(`BasicBootloaderForwardSimulationConfig`); it relies on the signer that this server recovered. The proving run does
check them.

Untrusted input:

- **JSON-RPC** (port 3050), open to anyone on the main node and on every EN: `eth_` (including
  `eth_sendRawTransaction`, `eth_call`, `eth_estimateGas`, `eth_simulateV1`, filters, logs and subscriptions),
  `debug_` (including JS tracers, which run caller-supplied JavaScript in `boa_engine`), `ots_`, `txpool_`, `zks_`
  (including `zks_getProof`), `unstable_`, `net_` and `web3_`. Limits, rate limits and the method filter
  (`lib/rpc/src/config.rs`, `limits.rs`, `rate_limit_middleware.rs`, `method_filter_middleware.rs`) are part of what
  is reviewed.
- **L2 transactions**: any signed transaction, its encoding and signature, and the contracts it deploys and calls.
- **L1->L2 transactions**: anyone on L1 can request one (deposits and arbitrary calls through `Bridgehub` and
  `Mailbox`). The L1 contracts that emit the events are trusted; the contents of a priority transaction are not.
- **devp2p** (port 3060). The main node accepts connections from any peer: anyone can run an EN, negotiate `zks/5`,
  request replays, and attempt the `zks_2fa` verifier handshake. Every message is decoded from attacker-supplied bytes
  (`lib/network/src/wire`, `protocol/`, `twofa/`, `raft/`).
- **2FA verifier results** (`VerifyBatchResult`): a verifier is trusted for nothing beyond its own signature.

Not untrusted (see the trust assumptions): the L1 RPC endpoint, the node's configuration, the operator's keys, the
main node as seen by its ENs, and callers of the prover API.

## Trust assumptions

- **ZKsync OS, the proof system and the L1 contracts are out of scope.** Assume the VM executes as written, that a
  proof that verifies attests to the proving run, and that the L1 contracts (matter-labs/era-contracts, scanned
  separately) behave as written. What this server feeds them is in scope: the block context, the encoding of each
  transaction, which priority, upgrade and interop-root transactions it includes and in what order, the batch data and
  public input it commits to (`lib/batch_types`), and the calldata it sends to L1.
- **The sequencer and the proving run must agree.** A block that the sequencer seals, serves and replicates to ENs
  must produce the same result in the proving run. Any input from an untrusted party that makes them disagree (most
  directly, a transaction whose recovered signer is not the one its signature proves) is a finding.
- **The operator is trusted**: its configuration, its L1 RPC endpoint, its signing keys (`lib/operator_signer`: local
  keys, GCP KMS or Azure Key Vault), and the services it configures (the external price API, the policy service, the
  replay archive's storage and KMS key). Misconfiguration is out of scope.
- **ENs trust the main node** for the blocks they replay. An EN must only apply replays from the peers it is
  configured to trust: ENs run with `trusted_nodes_only`, and their boot nodes are the trusted set. A main node must
  not trust any EN beyond what that EN has proven: its devp2p identity, and, for a 2FA verifier, its signature.
- **Consensus members** (the peer IDs in `consensus_peer_ids`, derived from each node's `network_secret_key`) are
  trusted. A peer that is not a member must have no influence on elections, log replication or which blocks become
  canonical.
- **2FA verifiers are independent parties.** The main node counts a signature only from an allowed signer
  (`batch_verification_accepted_signers`, or the settlement layer's `MultisigCommitter` validator set), only for the
  batch and request it was asked about, and at most once per signer. A verifier EN signs a batch only if it matches
  what the EN itself replayed.
- **The prover API** (port 3124) has no authentication and is meant to be reachable only by the operator's provers.
  Anyone who reaches it can pick jobs and submit proofs. A submitted FRI proof must still be verified before it is
  used (`node/bin/src/prover_api/fri_proof_verifier.rs`).
- **The Prometheus (3312) and status (3071) ports** are operator-only.
- **Development setups**: dummy or fake proofs, fake provers, the rich accounts and keys in `local-chains/`, and
  `run_local.sh` are never used on mainnet. Findings that need them are out of scope.

## Components that matter most / least

Highest priority:

- `lib/rpc` and `lib/rpc_api`: transaction submission and signer recovery (`tx_handler.rs`), the forwarder on ENs
  (`tx_forwarder.rs`), `eth_call`/`eth_estimateGas`/`eth_simulateV1` (`eth_call_handler.rs`, `sandbox.rs`,
  `simulate.rs`), tracing and the JS tracer (`debug_impl.rs`, `js_tracer/`), filters and log queries
  (`eth_filter/`), subscriptions (`eth_pubsub_impl.rs`), `zks_getProof` and log proofs, and the limits that bound
  all of these.
- `lib/mempool`, `lib/tx_validators` (deployment filter, policy client) and the signer blacklist: which L2
  transactions are admitted and in what order they reach the sequencer.
- `lib/sequencer`, `lib/multivm`, `lib/types` and `node/bin/src/command_source.rs`: block context, transaction
  encoding for ZKsync OS, block sealing, and the replay of blocks on ENs and after a restart.
- `lib/l1_watcher` and `lib/priority_tree`: turning L1 events into priority, upgrade and interop-root
  transactions, gapless and in order, and handling batch reverts.
- `lib/network`: the `zks` replay protocol on both sides, the `zks_2fa` handshake and dispatch, the Raft transport,
  connection limits, and every wire decoder (`wire/`).
- `lib/batch_verification`: signature collection on the main node and the verifier on ENs.
- `lib/raft`: membership, elections and the replicated log.
- The batcher and settlement path: `node/bin/src/batcher`, `prover_input_generator`, `prover_api` (job management
  and FRI proof verification), `lib/batch_types` (batch commitments and public input), `lib/l1_sender` (commit,
  prove and execute transactions, `upgrade_gatekeeper.rs`), `lib/gas_adjuster`.
- `lib/storage`, `lib/state_full_diffs`, `lib/merkle_tree`, `lib/rocksdb`: state, preimages and the Merkle tree
  that `zks_getProof` answers from.
- `lib/replay_archive`: block replays archived to GCS, S3 or a file system, encrypted with age to a GCP KMS RSA-OAEP
  key (`kms.rs`, `age_encrypted.rs`), and recovery from that archive.

Lower priority: `lib/external_price_api`, `lib/base_token_adjuster`, `lib/revm_consistency_checker` (a diagnostic
re-execution with revm), `lib/backpressure`, `lib/observability`, `lib/status`, `lib/metadata`,
`lib/internal_config`.

Out of scope: `integration-tests/`, `integration-tests-macros/`, `tools/`, `loadbase/`, `local-chains/`, `docs/`,
`.github/`, `run_local.sh`, `grafana_dashboard.json`, and code behind the `prover-tests` and `gpu-prover-tests`
features.

## How to exercise it

- Every test binary is already built in the debug profile (with `CARGO_PROFILE_DEV_DEBUG=line-tables-only`, set in
  the image). `CARGO_NET_OFFLINE=true` and `FOUNDRY_OFFLINE=true` are set; every crate, the older ZKsync OS app
  binaries (`lib/multivm/apps/`) and solc are already downloaded.
- Unit tests, as CLAUDE.md runs them: `cargo nextest run --workspace --exclude zksync_os_integration_tests`, or one
  crate with `-p <crate>` (for example `-p zksync_os_network`).
- Integration tests: `cargo nextest run -p zksync_os_integration_tests --profile no-pig -E 'test(~<name>)'`. Each
  test starts its own anvil L1 from `local-chains/<version>/l1-state.json` and its own node or nodes, with dummy
  proofs; `--profile no-pig` turns off prover input generation, which is slow in debug builds. The fixture is
  `Tester` in `integration-tests/src/lib.rs`, used through `#[test_multisetup(...)]`; tests are grouped in
  `integration-tests/tests/{rpc,node,protocol,upgrade}`. A proof of concept is most useful as an integration test
  built on `Tester`, or as a unit test in the affected crate.
- The scan has 2 CPUs. Run one test or one test file at a time: interop, consensus and external-node tests start
  several nodes, and nextest reserves 3 to 6 threads for each of them.
- After editing a library crate, the rebuild takes a few minutes, most of it linking the test binary.
- Prover tests (`--features prover-tests`) download prover binaries and a CRS and need a GPU or long CPU time; they
  cannot run here.

## How we rate severity

- Critical: code execution on a node, or reading its files or keys, from JSON-RPC, devp2p or L1 data; getting an
  operator, EN or 2FA key to sign data the node did not intend to sign; getting a transaction into a sealed block on
  behalf of an account the attacker does not control; a forged or altered priority transaction (a deposit credited
  to the wrong account or with the wrong amount) in a sealed block; a non-member deciding which blocks a consensus
  cluster makes canonical; an EN applying replays from a peer it does not trust; the main node counting a 2FA
  approval that no allowed signer gave for that batch.
- High: crashing or halting the main node (which halts the chain) from JSON-RPC or devp2p; a transaction or priority
  transaction from an untrusted party that makes the sequencer and the proving run disagree, or otherwise produces a
  batch that cannot be proven or committed; skipping, reordering or duplicating priority or upgrade transactions; a
  2FA verifier signing a batch it did not reproduce; a main node committing without the signatures it requires;
  unbounded memory, disk or CPU growth from untrusted input, despite the configured limits; archived replays written
  unencrypted when encryption is configured.
- Medium: crashing or stalling an EN; RPC results that are wrong in a way users act on (balances, receipts, logs,
  `zks_getProof`, gas estimates that make transactions fail); censoring or evicting other users' transactions from
  the mempool; fee parameters for a block that untrusted input can push outside the configured bounds; anything that
  needs access to the prover API.
- Low: slow responses that stay within the configured limits; wrong metrics, logs and status output; issues that need
  the operator to misconfigure the node.

## How we would like reports and patches

- One root cause per report. State which role is attacked (main node, EN, consensus node, 2FA verifier) and what the
  attacker needs (an RPC client, an L1 account, a devp2p peer, a prover API client).
- Where the code can be exercised here, include a reproducer that runs offline with the commands above; name its
  file and test.
- Keep patches minimal and run `cargo fmt --all`. Do not change released wire formats: registered `zks/N` and
  `zks_2fa/N` versions and `lib/network/src/wire/replays/v*.rs` are immutable; a change goes into a new version. Keep
  the RocksDB layout and existing configuration keys compatible, since nodes upgrade in place.

## Anything to leave alone

- Bugs in ZKsync OS, the provers or the L1 contracts themselves (report how this server misuses them).
- The power of the trusted roles above, and their misconfiguration.
- Volumetric DoS, and load that stays within the configured limits and rate limits.
- SNARK proofs are not verified before they are submitted to L1 (`todo` in `snark_job_manager.rs`); L1 rejects an
  invalid one, and only the prover API's callers can submit them.
- Dependency advisories that `cargo audit` (`deny.toml`, `.github/workflows/cargo-audit.yml`) already reports.
- Style, performance and refactoring suggestions.
