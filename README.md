# Shadow Audit: Popcorn Protocol

**Difficulty**: Advanced (7 days)
**Prerequisite**: [Yearn V2 Build Module](https://academy.zealynx.io/modules/yearn-v2)
**Original Contest**: [Code4rena 2023-01 Popcorn](https://code4rena.com/reports/2023-01-popcorn)
**Verified Findings**: 6 representative (3 High + 3 Medium) selected from a contest pool of 47 (12 H + 35 M)
**SLOC**: ~2,694

---

## Start Your Audit

1. Sign in at [academy.zealynx.io/shadow-arena/popcorn-protocol](https://academy.zealynx.io/shadow-arena/popcorn-protocol)
2. Click "Begin Audit" to start your 7-day individual timer
3. Review the source in this repo (see "Source Code" below)
4. Submit findings via the Academy UI as you discover them
5. When the timer expires, your submissions are scored against the verified findings

---

## What Is Popcorn Protocol?

Popcorn is a **multi-vault factory built on Yearn V2 patterns**. The core idea: a single factory contract deploys per-asset vaults on demand. Each vault uses an **adapter** (a strategy wrapper) to deploy capital into yield sources (Beefy, Compound, Yearn). A separate fee module handles management + performance + withdrawal fees.

Architecture, at a high level:

- **VaultController**: top-level entry point. Coordinates vault deployment + adapter wiring.
- **VaultsV1Factory + VaultsV1Registry**: clones vault contracts via the factory pattern. Maintains a registry of deployed vaults.
- **Vault**: ERC-4626 vault. Holds the asset and the adapter. Tracks fee state + high-water mark.
- **Adapter implementations**: Beefy, Compound, Yearn adapters. Each implements deposit/withdraw against the underlying yield source.
- **TemplateRegistry**: registry of approved adapter + strategy templates that the VaultController is supposed to consult before wiring an adapter.

This is a denser surface than a single Yearn V2 vault: the same defensive patterns (first-depositor protection, fee accounting, gain/loss reporting) need to hold across every cloned vault, every adapter, and every template registration path.

---

## Source Code

The contest source is included as a git submodule pointing to the original Code4rena contest repo:

```bash
git submodule update --init --recursive
```

In-scope contracts live under `source/src/`. Notable contracts:

- `vault/VaultController.sol` (vault factory + wiring)
- `vault/Vault.sol` (ERC-4626 vault)
- `vault/VaultsV1Factory.sol` + `VaultsV1Registry.sol` (clone factory + registry)
- `vault/adapter/` (Beefy, Compound, Yearn adapters)
- `vault/TemplateRegistry.sol`

See `source/README.md` for the official contest scope statement and excluded files.

---

## Mapping to the Yearn V2 Build Module

The 6 selected findings each map to a section of the [Yearn V2 Build module](https://academy.zealynx.io/modules/yearn-v2):

- **First-depositor inflation** in factory-cloned vaults (Section 5: Vault Deposit, virtual-offset defense)
- **Fee high-water-mark reset** on every user op (Section 16: Vault Fees, fee-as-share-mint)
- **VaultController accepts arbitrary staking contracts** without consulting the template registry (Section 9: Vault addStrategy)
- **Vault fee components** can sum above 100% (Section 16: Vault Fees)
- **Adapter underlyingBalance** not updated when the strategy compounds (Section 11: Vault report cycle)
- **`deposit` silently mints zero shares** for small or post-loss deposits (Section 4: Vault Share Math)

If you completed the Build module, the patterns are familiar. The factory + clone wrinkle is what distinguishes this from a single-vault audit.

---

## License

This repository is for educational use. The original source is licensed by Popcorn DAO under its own terms (see the submodule for details).
