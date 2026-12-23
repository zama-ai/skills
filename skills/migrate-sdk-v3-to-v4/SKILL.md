---
name: migrate-sdk-v3-to-v4
description: Migrate or upgrade an application from @zama-fhe/sdk, @zama-fhe/react-sdk, or the Go/Rust daemon clients v3.x to v4.x. Runs the @zama-fhe/sdk-migration-v4 codemod, upgrades dependencies to v4, resolves semantic breaking changes, and audits silent runtime traps. Use when upgrading or migrating a Zama SDK integration to v4.
license: BSD-3-Clause-Clear
---

# Migrate Zama SDK from v3 to v4

Use this workflow whenever upgrading a repository from `@zama-fhe/sdk`, `@zama-fhe/react-sdk`, or the Go/Rust daemon clients v3.x to v4.x.

## Source of truth

- **Migration guide:** read `node_modules/@zama-fhe/sdk/MIGRATION.md` once v4 is installed (offline, version-matched), or fetch [Migrate from v3 to v4](https://docs.zama.org/protocol/sdk/beta/migration/migrate-v3-to-v4.md) beforehand.
- **Exact TypeScript signatures:** read the installed v4 `.d.ts` declarations under `node_modules/@zama-fhe/` and rely on `tsc --noEmit` errors.
- **Behavioral guides and examples:** use the Zama Docs MCP server if connected, or `https://raw.githubusercontent.com/zama-ai/sdk/v<version>/llms.txt`.

Do not rely on prior knowledge of the Zama SDK or fall back to the deprecated `@zama-fhe/relayer-sdk` (`createInstance` / `initSDK`).

## Scope rules

- **Behavior-preserving only.** Do not refactor unrelated code, change app logic, or adopt optional new v4 features (`WILDCARD_PERMIT`, `invalidateDecryptionSignatures`, typed `type` decryption, or relayer `cache` TTLs) during the upgrade pass.
- **Keep mechanical and semantic changes separable.** Run the codemod first so its diff can be reviewed or committed independently from manual semantic fixes.

## Migration workflow

1. **Audit and plan.** List every file importing `@zama-fhe/sdk`, `@zama-fhe/react-sdk`, `github.com/zama-ai/sdk/clients/go/v3`, or `zama_sdk` (`Cargo.toml` / `.rs` files), plus Node.js runtime configs (`.nvmrc`, `engines.node`, Dockerfiles, CI workflows). Map each file to the applicable migration steps.
2. **Run the deterministic codemod first (TypeScript/TSX).** On a clean git tree, run:

   ```bash
   npx codemod @zama-fhe/sdk-migration-v4
   ```

   This applies deterministic mechanical rewrites (`DecryptPublicValuesResult`, removing `tokenAddress` from `useWrapperDiscovery` / updating `wrapperDiscoveryQueryOptions`, `zamaQueryKeys.wrapperDiscovery.all`, `{ proof: false }` removal, registry lookup method renames) and inserts `// TODO(zama-v4): ...` comments at call sites requiring a semantic decision (including `NoCiphertextError` so callers explicitly add `statusCode === 400`).
3. **Bump packages to v4 immediately and run the type checker.** Upgrade `@zama-fhe/sdk` and `@zama-fhe/react-sdk` to `^4` (and `zama_sdk` to `4` in `Cargo.toml` / Go module path to `/v4` in `go.mod`, if present) so v4 `.d.ts` declarations and `node_modules/@zama-fhe/sdk/MIGRATION.md` are installed locally, then run `tsc --noEmit` (or `go test ./...` / `cargo check`) to collect the exact remaining compile errors.
4. **Resolve every `TODO(zama-v4)` marker and compiler error, then remove the markers.**
   - **`decryptPublicValues` / `useDecryptPublicValues`:** if the caller reads `decryptionProof` or `abiEncodedClearValues`, switch to `decryptPublicValuesWithProof` / `useDecryptPublicValuesWithProof`; otherwise read `result[handle]` directly instead of `result.clearValues[handle]`.
   - **`batchDecryptBalancesAs` / `useBatchDecryptBalancesAs`:** destructure `{ results, errors }`, remove `onError`, apply any fallback (such as `0n`) yourself for tokens in `errors`, and check `errors.size > 0` (not only all-failed).
   - **Registry lookups:** `getConfidentialToken`, `getUnderlyingToken`, `useConfidentialTokenAddress`, `useTokenAddress`, and their query options now return `Address | null` directly (revoked pairs return `null`). Remove `[isValid, address]` tuple destructuring and `.isValid` checks.
   - **`wrapperDiscoveryQueryOptions`:** pass a `ZamaSDK` instance instead of `WrappersRegistry`, and keep both `erc20Address` and `registryAddress` (without either the query stays disabled).
   - **Removed registry enumeration APIs:** migrate `getTokenPairs*`, `useTokenPairs*`, `tokenPairs*QueryOptions`, and `DefaultRegistryAddresses` to `listPairs` / `useListPairs` / `listPairsQueryOptions` (or chain preset `registryAddress`).
   - **`getConfidentialTokenAddressContract` / `readConfidentialTokenAddressContract`:** now decode upgraded registries only (throwing `ConfigurationError` on a pre-upgrade match); switch to `WrappersRegistry.getConfidentialToken` if both registry versions must be supported.
5. **Apply non-codemod changes.**
   - Upgrade Node.js to 26+ across runtime configs, CI, and containers.
   - Add required `protocolConfigContractAddress` and `tokenListUrl` (URL or `undefined`) to custom `FheChain` definitions (and `ProtocolConfigContractAddress` / `protocol_config_contract_address` in Go/Rust).
   - If the app inspects EIP-712 permit typed data (offline signing), update for V2 permits (`durationSeconds`, `allowedContracts`, `userAddress`, `UserDecryptRequestVerification`, and `delegatorAddress` alongside `eip712`).
   - For Go/Rust clients: bump Go module path to `/v4`, update `DecryptPublicValues` callers needing proofs to `DecryptPublicValuesWithProof` / `decrypt_public_values_with_proof`, and upgrade client and daemon image together.
6. **Verify.** Run the type checker, test suite, and the migration guide's leftover-symbol `rg` sweep (confirming zero `TODO(zama-v4)` comments remain). Flag any infrastructure/runtime items (Node 26 deploy images, v0.14 Hoodi contracts, offline EIP-712 signers) in the final summary.

## Silent runtime traps (TypeScript will not catch these)

Always audit these explicitly even after `tsc --noEmit` passes:

- **Failed batch tokens no longer reject.** `Token.batchBalancesOf` and `useConfidentialBalances` previously rejected when every token failed; `Token.batchDecryptBalancesAs` and `useBatchDecryptBalancesAs` previously rejected when any token failed (unless `onError` was passed). All four now resolve with per-token errors in `errors`. Audit every caller's `catch` or `isError` branch so it checks `errors` (`errors.size > 0` for delegated calls).
- **`listPairs` has no on-chain fallback.** It reads only the chain's token list. Built-in presets for `mainnet`, `sepolia`, and `bscTestnet` are already wired to `registry.zama.org`; if the app sets a Content Security Policy, allow `https://registry.zama.org` in `connect-src` (replacing `https://raw.githubusercontent.com` from 3.10). Chains without a published list (`polygon`, `hoodi`, `hardhat`, `polygonAmoy`, or custom chains / custom `registryAddresses` without `tokenListUrl` / `tokenListUrls`) throw `ConfigurationError`, and fetch failures throw `TokenListReadFailedError`.
- **`hoodi` and `hardhat` presets target protocol v0.14.** Old Hoodi wrapper tokens will not work with the v4 preset, and Hardhat requires a matching v0.14 local stack.
- **New permits are V2 only.** All built-in hosted presets are already on protocol v0.14, but custom or outdated local chains not yet on v0.14 throw `UnifiedPermitNotSupportedError` before any wallet prompt.
- **`NoCiphertextError` replacement.** If a caller matched `NoCiphertextError` specifically for HTTP 400, check `err instanceof RelayerRequestFailedError && err.statusCode === 400` rather than catching every `RelayerRequestFailedError`.
