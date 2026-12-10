# Notareum SDK

Official SDK ecosystem for the [Notareum Protocol](https://notareum.com) — decentralized resource verification on-chain.

## Language SDKs

| SDK | Package | Language | Version | Protocol |
|---|---|---|---|---|
| [notareum-ts-sdk](./notareum-ts-sdk/) | `@notareum/sdk` (npm) | TypeScript | 2.0.0 | v1.1 |
| [notareum-py-sdk](./notareum-py-sdk/) | `notareum` (PyPI) | Python ≥ 3.10 | 0.1.0 | v1.0 |
| [notareum-rs-sdk](./notareum-rs-sdk/) | `notareum` (crates.io) | Rust | 0.1.0 | v1.0 |

The SDKs are not at the same protocol version. The TypeScript SDK implements protocol v1.1. The Python and Rust SDKs still implement v1.0.

The two versions do not interoperate:

- **v1.0.** A `.nota` file is a JSON document. The issuer signs it with EIP-191 and registers the resource with `register()`. Verification is requested by `resourceId`.
- **v1.1.** A `.nota` file is a binary container that exists only once its content has been minted through the registry. The issuer signs the content as EIP-712 typed data, and the digest is the file's `notaId`. Verification is requested by `notaId`.

A v1.0 parser cannot read a v1.1 file, and a v1.0 document is not a valid v1.1 file. The TypeScript SDK can import a v1.0 document as a draft and mint it.

Every SDK exposes the same six client modules, with the calls of the protocol version it implements:

- `nota`: `.nota` files. Compose, sign, mint, read and verify in v1.1. Build, sign, parse and validate in v1.0.
- `registry`: the on-chain registry. Minting and file records in v1.1. Resource registration in v1.0.
- `verification`: verification requests and validator attestations.
- `staking`: validator stake and unstake.
- `governance`: veNOTA locks and voting power.
- `fee`: protocol fee queries.

## Quick Start

### TypeScript (protocol v1.1)

```ts
import { writeFile } from "node:fs/promises";
import { Notareum, VerificationLevel } from "@notareum/sdk";

const ntm = Notareum({
  provider,   // ethers v6 Provider
  signer,     // ethers v6 Signer (optional, needed for write ops)
  contracts: {
    notaToken: "0x...",
    veNota: "0x...",
    validatorStaking: "0x...",
    notaRegistry: "0x...",
    verificationEngine: "0x...",
    slashingManager: "0x...",
    feeManager: "0x...",
    accessManager: "0x...",
  },
});

// A .nota file is created by minting it: compose, preflight, sign, mint, write.
const minted = await ntm.nota.create({
  type: "address",
  chainName: "ethereum",
  chainId: 1,
  identifier: "0x...",
  name: "Treasury",
});
await writeFile(minted.fileName, minted.file);

// Read a file someone sent you and see what the registry says about it.
const { standing } = await ntm.nota.verify(bytes);

await ntm.verification.requestVerification(minted.notaId, VerificationLevel.BASIC);
await ntm.staking.stake(10_000n * 10n ** 18n);
await ntm.governance.createLock(1_000n * 10n ** 18n, 365n * 24n * 3600n);
```

See [notareum-ts-sdk/](./notareum-ts-sdk/) for full documentation, including the mint flow step by step and migrating from 1.x.

### Python (protocol v1.0)

```python
from notareum import Notareum
from notareum.core import VerificationLevel

ntm = Notareum(
    provider=w3,           # web3.py Web3 instance
    account=account,       # eth_account LocalAccount (for write ops)
    contracts={
        "nota_token": "0x...",
        "ve_nota": "0x...",
        "validator_staking": "0x...",
        "nota_registry": "0x...",
        "verification_engine": "0x...",
        "slashing_manager": "0x...",
        "fee_manager": "0x...",
        "access_manager": "0x...",
    },
)

nota = ntm.nota.create(
    type="address", chain_id=1, chain_name="ethereum", identifier="0x..."
).sign(private_key)

ntm.registry.register_resource(0, 1, "0x...", b"\x00" * 32)
ntm.verification.request_verification(resource_id, VerificationLevel.BASIC)
ntm.staking.stake(10_000 * 10**18)
ntm.governance.lock(1_000 * 10**18, 365 * 24 * 3600)
```

See [notareum-py-sdk/](./notareum-py-sdk/) for full documentation.

### Rust (protocol v1.0)

```rust
use std::sync::Arc;

use ethers::providers::{Http, Provider};
use ethers::signers::LocalWallet;
use ethers::types::U256;
use notareum::core::verification::VerificationLevel;
use notareum::{ClientConfig, ContractAddresses, Notareum};

let provider = Arc::new(Provider::<Http>::try_from(rpc_url)?);
let signer: LocalWallet = private_key.parse()?;

let ntm = Notareum::new(ClientConfig {
    provider,
    signer: Some(signer), // None for read-only use
    contracts: ContractAddresses {
        nota_token: "0x...".into(),
        ve_nota: "0x...".into(),
        validator_staking: "0x...".into(),
        nota_registry: "0x...".into(),
        verification_engine: "0x...".into(),
        slashing_manager: "0x...".into(),
        fee_manager: "0x...".into(),
        access_manager: "0x...".into(),
    },
})?;

// proof_hash and resource_id are 32-byte hex strings.
ntm.registry.register_resource(0, 1, "0x...", proof_hash, "").await?;
ntm.verification.request_verification(resource_id, VerificationLevel::Basic).await?;
ntm.staking.stake(U256::from(10_000u64) * U256::exp10(18)).await?;
```

See [notareum-rs-sdk/](./notareum-rs-sdk/) for full documentation.

## Architecture

Each language SDK is a standalone repository maintained under the [notareum](https://github.com/notareum) GitHub org. This umbrella repository links them as git submodules for cross-language browsing and coordinated releases.

Shared design principles across SDKs:

- **Parity.** Every SDK implements the same client modules (`nota`, `registry`, `verification`, `staking`, `governance`, `fee`). Method names follow the protocol version each SDK implements.
- **ABI-driven.** Contract bindings come from the ABIs bundled with each SDK, which match the contracts of its protocol version.
- **Deterministic `.nota` files.** Within a protocol version, hashing, signing and serialization are meant to produce the same bytes in every language. Files do not cross versions: the Python and Rust SDKs read and write v1.0 documents, and the TypeScript SDK reads and writes v1.1 files.

## License

MIT. See individual SDK repositories for details.
