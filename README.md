# MONOLITH (MNL)

> A monolith is only impressive until you ask how it got moved.

Three unrelated primitives must agree before a block agrees: an elliptic-curve signature, a lattice
signature, and a hash-based one-time signature. A single-signature path does not exist in the code.

| | |
|---|---|
| Supply cap | 9,000,000 |
| Premine | 90,000 (1.00%) |
| Genesis subsidy | 49.500 |
| Halving | every 90,000 blocks (~46.9 days) |
| Target block time | 45s |
| Initial difficulty | 2^21 |
| Transactions per block | 32 |
| WOTS+ leaves per wallet | 16 |
| Keystore | Argon2id (256 MiB) + AES-256-GCM |
| Address | 43 chars, prefix MNL, hashes all three public keys |

**Why the locks do not collapse into one.** An address hashes all three public keys at once, so swapping the
algorithm behind any lock never moves the address system. Balances sit in an accounts table with nonces, so
an old transaction cannot be replayed.

**How it fails.**

| Scenario | Consequence |
|---|---|
| secp256k1 broken | Lock one falls, two remain |
| module-LWE solved | Lock two falls, the hash signature remains |
| Second-preimage resistance broken | The ledger loses its notary. This is the real end |
| Randomness or keystore compromise | Keys from that source die retroactively |

**What this is not.** A local ledger experiment published for reading. Not listed, not for sale, no
fundraising, no investment advice, no claim of return. Keystore, key documents and chain databases stay
local; full whitepapers in two languages ship with the project.
