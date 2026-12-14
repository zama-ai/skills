# Design, Cost, and Deployed Apps to Learn From

## Principles

- **Keep the critical path short.** Latency follows the longest chain of dependent FHE operations (see **zama-protocol** → `references/concepts.md`).
- **Avoid shared encrypted state.** One encrypted balance or total that every user touches links their transactions. Per-user or per-wallet state keeps them independent.
- **Pick cheap operations.** Shifts can replace multiplication and division by powers of two. Keep ranges and rounding correct.
- **Keep the economics intact.** Treat client-computed values as untrusted, and keep refunds, cancellation and settlement stages working after any optimization.

## Deployed examples

Read verified source on the block explorer the registry lists for the chain, such as Blockscout for Ethereum. The first two rows are fixed deployments that the registry does not track. Look up the others by name or type in the registry (**zama-protocol** → `references/addresses.md`). For a proxy, read its current implementation and linked libraries.

| Pattern | Contract | Start with |
|---------|----------|------------|
| Sealed bids paid in ERC-7984 | [AuctionToken](https://eth.blockscout.com/address/0x04a5b8C32f9c38092B008A4939f1F91D550C4345?tab=contract) | `submitEncryptedBid`, `_computeBidAllocation`: payment checks on transferred amounts, division by a public denominator |
| Per-user wallets created as clones | [WalletFactory](https://eth.blockscout.com/address/0xBf58EE954CaeeF84B44F30131421e606272E393F?tab=contract) | `WalletFactory`, `AuctionWallet.initialize`: partitioned custody, configuring FHE in a clone |
| Swap with escrow and fees | Registry entry `CONFIDENTIAL_SWAP` (Ethereum) | `IntentLifecycleLib`, `EscrowLib`, `FeeLib.takeFee`: partitioned escrow, a fee computed with a shift, and why a shift of 64 needs its own case |
| Batched deposits with an aggregate reveal | Registry entries of type `vault_batcher` (Ethereum) | `VaultBatcherConfidential`, OpenZeppelin `BatcherConfidential`: `_join`, `dispatchBatchCallback`, `_claim`, proof checks and rounding. Small batches expose individual amounts |
| Upgradeable ERC-20 wrapper with a proven unwrap | Registry entries of type `confidential_wrapper` (Ethereum), such as Confidential USDT | `__ConfidentialWrapper_init`: FHE configured in a proxy's initializer through `__ZamaMultiChainConfig_init`. `_unwrap`, `finalizeUnwrap`: burn, mark the burned amount publicly decryptable, then check the proof before paying `cleartext * rate()` |
| One encrypted input split across several contracts | Registry entry of type `vault_batcher_router` (Ethereum) | `join`, `_verifyAllocation`, `_joinThroughBatcher`: one proof for several amounts, each verified as the caller's own input, then `FHE.allowTransient` and a one-block operator grant before passing the handle on with an empty proof. Its comments explain why it refuses `fromExternal`'s empty-proof path for user input |

Verified source is not an audit. Read the callers and callees of any function you adapt, and check the installed API before reusing code.
