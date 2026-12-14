# Hardhat

Use Hardhat 3 with `@fhevm/hardhat-plugin-v3`. Its README is the reference for the version you install: run `npm view @fhevm/hardhat-plugin-v3@<version> readme`, or open `node_modules/@fhevm/hardhat-plugin-v3/README.md`. It lists the peer dependencies, the `hardhat.config.ts` setup and the test helpers, including `decryptPublic*WithSignatures` for testing reveals. Install the peer versions the plugin declares (`npm view @fhevm/hardhat-plugin-v3@<version> peerDependencies`) rather than the version a README or example names. Example projects in other repositories can track a different release, so check their helper calls against this README.

`@fhevm/solidity` is not a peer dependency of the plugin, and its npm `latest` tag can point to an older release than the protocol runs. Run `npm view @fhevm/solidity dist-tags` and install the version that matches the protocol, such as `@fhevm/solidity@^0.14`.

When peer dependency ranges conflict (for example, the OpenZeppelin confidential contracts pinning a different `@fhevm/solidity`), add an explicit override instead of installing with `--legacy-peer-deps`, which also skips Hardhat's own peer packages:

```json
"overrides": {
  "@openzeppelin/confidential-contracts": { "@fhevm/solidity": "$@fhevm/solidity" }
}
```

Then compile and run the tests. Passing mock tests do not prove the combination is supported on a live network. Check the release notes.

`@fhevm/hardhat-plugin` for Hardhat 2 is the legacy path.
