# Notareum SDK

Official SDK ecosystem for the [Notareum Protocol](https://notareum.com) -- decentralized resource verification on-chain.

## Language SDKs

| SDK | Package | Status |
|---|---|---|
| [notareum-ts-sdk](./notareum-ts-sdk/) | `@notareum/sdk` (npm) | Active |
| notareum-py-sdk | `notareum` (PyPI) | Coming soon |
| notareum-rs-sdk | `notareum` (crates.io) | Coming soon |

## Quick Start (TypeScript)

```typescript
import { Notareum } from "@notareum/sdk";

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
  }
});

// Create and sign a .nota file
const nota = await ntm.nota
  .create({ type: "address", chainId: 1, chainName: "ethereum", identifier: "0x..." })
  .sign(signer);

console.log(nota.serialize());

// Register a resource on-chain
await ntm.registry.registerResource(0, 1n, "0x...", "0x" + "00".repeat(32));

// Request verification
await ntm.verification.request(resourceId, 0); // 0 = BASIC

// Stake as a validator
await ntm.staking.stake(10_000n * 10n ** 18n);

// Lock NOTA for governance voting power
await ntm.governance.lock(1_000n * 10n ** 18n, 365n * 24n * 3600n);
```

See [notareum-ts-sdk/](./notareum-ts-sdk/) for full documentation.

## Architecture

Each language SDK is a standalone repository maintained under the [notareum](https://github.com/notareum) GitHub org. This umbrella repository links them as git submodules for cross-language browsing and coordinated releases.

## License

BUSL-1.1. See individual SDK repositories for details.
