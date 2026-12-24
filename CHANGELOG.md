# Changelog

## 0.1.1 - 2026-12-24

`@qorechain/qorex-types`, `@qorechain/qorex-rainbowkit`, `@qorechain/qorex-interchain-kit`, `@qorechain/qorex-cosmos-kit`, `@qorechain/qorex-wallet-mock` and `@qorechain/qorex-synpress`. Only the wallet mock changes behaviour; the other packages are released at the same version with no code change.

### Behaviour changes

- `@qorechain/qorex-wallet-mock`: `signAndBroadcast` and `signDirect` refuse what QoreX refuses from a website. The wallet-only list now matches QoreX (key management, authenticators and spending rules, abstract accounts, EVM and SVM windows, EVM delegation, KEM keys, PQC multisig, Solana transactions), and is checked inside authz `MsgExec` at any depth and as the message of a `GenericAuthorization` grant. Grants of `MsgGrant`, `MsgExec` and `MsgGrantAllowance` are refused, as are an `MsgExec` or `MsgGrant` that cannot be decoded. A test that sent one of these messages through the mock now gets the refusal QoreX gives. New exports: `flattenMessageTypeUrls`, `walletOnlyRefusal`, `ANY_MESSAGE_GRANT`, `FEE_ALLOWANCE_GRANT`.
- `@qorechain/qorex-wallet-mock`: `eth_sendTransaction` (the `planned` profile) refuses a request whose `chainId` names another chain than the one the mock was configured with, before any approval, signature or request to the node.
- `@qorechain/qorex-wallet-mock`: `eth_sendTransaction` (the `planned` profile) caps the padded gas estimate at the chain's per-transaction EVM limit (`tx_max_gas` from `/qorechain/pqc/v1/evm_limits`, 16,777,216 when not reported). From QoreChain v3.3.0 a larger gas limit is refused.

### Changed

- `@qorechain/qorex-wallet-mock` uses QoreSign 0.3.2 (was 0.1.0). The sign-bytes version is read from the network's protocol features first, a transaction signed over v2 is not signed again over v1, and an ML-DSA-87 key is checked with the same key rules as the network. Both public networks use v2, so sends are unchanged.
- Chain registry: mainnet at v3.3.0 (proposal 22, applied at height 4881500 on 22 December 2026), with the v3.2.6 to v3.3.0 upgrades added; testnet at v3.3.0 (applied at height 11529500, with the testnet-only follow-ups v3.3.0-diana-fix1 and v3.3.0-diana-fix2).

## 0.1.0 - 2026-10-27

First release of `@qorechain/qorex-types`, `@qorechain/qorex-rainbowkit`, `@qorechain/qorex-interchain-kit`, `@qorechain/qorex-cosmos-kit`, `@qorechain/qorex-wallet-mock` and `@qorechain/qorex-synpress`, with integration guides, a demo dApp and chain registry entries.
