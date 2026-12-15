# Changelog

## Unreleased

- `@qorechain/qorex-wallet-mock` (proposed 0.1.1): `signAndBroadcast` and `signDirect` refuse what QoreX refuses from a website. The wallet-only list now matches QoreX (key management, authenticators and spending rules, abstract accounts, EVM and SVM windows, EVM delegation, KEM keys, PQC multisig, Solana transactions), and is checked inside authz `MsgExec` at any depth and as the message of a `GenericAuthorization` grant. Grants of `MsgGrant`, `MsgExec` and `MsgGrantAllowance` are refused, as are an `MsgExec` or `MsgGrant` that cannot be decoded. New exports: `flattenMessageTypeUrls`, `walletOnlyRefusal`, `ANY_MESSAGE_GRANT`, `FEE_ALLOWANCE_GRANT`.
- `@qorechain/qorex-wallet-mock` (proposed 0.1.1): `eth_sendTransaction` (planned profile) refuses a request whose `chainId` names another chain than the one the mock was configured with, before any approval, signature or request to the node.

## 0.1.0 - 2026-10-27

First release of `@qorechain/qorex-types`, `@qorechain/qorex-rainbowkit`, `@qorechain/qorex-interchain-kit`, `@qorechain/qorex-cosmos-kit`, `@qorechain/qorex-wallet-mock` and `@qorechain/qorex-synpress`, with integration guides, a demo dApp and chain registry entries.
