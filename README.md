<p align="center">
  <a href="https://notareum.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/notareum/.github/main/assets/lockup_horizontal_dark.png" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/notareum/.github/main/assets/lockup_horizontal_light.png" />
      <img src="https://raw.githubusercontent.com/notareum/.github/main/assets/lockup_horizontal_light.png" alt="Notareum" width="320" />
    </picture>
  </a>
</p>

<h1 align="center">Notareum SDKs</h1>

<p align="center">
  One place to find the official SDKs for the Notareum Protocol.<br />
  Each SDK lives in its own repository and is linked here as a git submodule.
</p>

<p align="center">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT" /></a>
  <a href="https://www.npmjs.com/package/@notareum/sdk"><img src="https://img.shields.io/npm/v/@notareum/sdk.svg?label=%40notareum%2Fsdk" alt="npm version" /></a>
</p>

<p align="center">
  <a href="https://notareum.com">Website</a> ·
  <a href="https://docs.notareum.com">Docs</a> ·
  <a href="https://github.com/notareum/protocol">Protocol spec</a> ·
  <a href="https://github.com/notareum/contracts">Contracts</a>
</p>

---

## The SDKs

| SDK | Language | Install | Protocol |
| --- | --- | --- | --- |
| [`notareum-ts-sdk`](https://github.com/notareum/notareum-ts-sdk) | TypeScript, JavaScript | `npm install @notareum/sdk ethers` | v1.1 |
| [`notareum-py-sdk`](https://github.com/notareum/notareum-py-sdk) | Python 3.10+ | From source | v1.0 |
| [`notareum-rs-sdk`](https://github.com/notareum/notareum-rs-sdk) | Rust | From source | v1.0 |

**Which one should I use?** For anything new, the TypeScript SDK. It is the only one that implements protocol v1.1, in which a `.nota` file is a binary container created by minting it through the registry. The Python and Rust SDKs implement v1.0, where a `.nota` file is a signed JSON document, and have not been ported yet. The two versions are not compatible: v1.0 code cannot read v1.1 files or call the v1.1 contracts.

All three share one shape. A single `Notareum` object holds a sub-client per area of the protocol:

| Sub-client | Area |
| --- | --- |
| `nota` | `.nota` files |
| `registry` | The on-chain registry |
| `verification` | Verification requests and validator attestations |
| `staking` | Validator staking |
| `governance` | veNOTA locks and voting power |
| `fee` | Protocol fees |

## Getting the code

Clone with the submodules:

```bash
git clone --recurse-submodules https://github.com/notareum/sdk.git
```

If you already cloned without them:

```bash
git submodule update --init --recursive
```

Each submodule is pinned to a specific commit of its repository. To work on an SDK, clone that SDK's own repository. Use this one for browsing the three side by side.

## Quick start

### TypeScript (protocol v1.1)

```ts
import { Notareum, VerificationLevel } from "@notareum/sdk";

const ntm = Notareum({
  provider, // ethers v6 Provider
  signer,   // ethers v6 Signer, needed for writes
  contracts: {
    notaRegistry: "0x...",
    verificationEngine: "0x...",
    validatorStaking: "0x...",
    veNota: "0x...",
    notaToken: "0x...",
    feeManager: "0x...",
    slashingManager: "0x...",
    accessManager: "0x...",
  },
});

// Create a .nota file by minting it: compose, preflight, sign, mint, write.
const minted = await ntm.nota.create({
  type: "address",
  chainName: "ethereum",
  chainId: 1,
  identifier: await signer.getAddress(),
});

// Read a file and establish what may be said about it.
const { file, standing } = await ntm.nota.verify(bytes);

// Ask validators to attest to it.
await ntm.verification.requestVerification(minted.notaId, VerificationLevel.BASIC);
```

Full documentation: [notareum-ts-sdk](https://github.com/notareum/notareum-ts-sdk#readme).

### Python (protocol v1.0)

```python
from notareum import Notareum

ntm = Notareum(
    provider=w3,      # web3.py Web3 instance
    account=account,  # eth_account account, needed for writes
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
)
signed = nota.sign(private_key)
print(signed.serialize())
```

Full documentation: [notareum-py-sdk](https://github.com/notareum/notareum-py-sdk#readme).

### Rust (protocol v1.0)

```rust
use std::sync::Arc;
use ethers::providers::{Http, Provider};
use notareum::{ClientConfig, ContractAddresses, CreateNotaOptions, Notareum};

let ntm = Notareum::new(ClientConfig {
    provider: Arc::new(Provider::<Http>::try_from(rpc_url)?),
    signer: None, // read-only; pass Some(LocalWallet) for writes
    contracts: ContractAddresses {
        access_manager: "0x...".into(),
        nota_token: "0x...".into(),
        ve_nota: "0x...".into(),
        validator_staking: "0x...".into(),
        nota_registry: "0x...".into(),
        verification_engine: "0x...".into(),
        slashing_manager: "0x...".into(),
        fee_manager: "0x...".into(),
    },
})?;

let signed = ntm
    .nota
    .create(CreateNotaOptions::new("address", "ethereum", 1, "0x..."))?
    .sign(&private_key)?;
println!("{}", signed.serialize()?);
```

Full documentation: [notareum-rs-sdk](https://github.com/notareum/notareum-rs-sdk#readme).

## How the SDKs are built

- **ABI-driven.** Each SDK bundles the contract ABIs it calls, taken from the [contracts](https://github.com/notareum/contracts) build.
- **One reference for the format.** The v1.1 `.nota` format is implemented once, in [`core`](https://github.com/notareum/core), which reproduces the specification's example files byte for byte. The TypeScript SDK vendors that code.
- **The specification decides.** Where an SDK and the [protocol specification](https://github.com/notareum/protocol) disagree, the specification states the intent.

## Updating the submodule pins

After a release in one of the SDK repositories:

```bash
git submodule update --remote notareum-ts-sdk
git add notareum-ts-sdk
git commit -m "chore(ts-sdk): update the submodule to vX.Y.Z"
```

## License

[MIT](./LICENSE) © Notareum Labs. Each SDK carries its own `LICENSE` file.
