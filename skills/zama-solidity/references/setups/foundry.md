# Foundry

Use `@fhevm/forge`, the FHEVM companion to `forge-std`: tests inherit `TestFhevm` instead of `Test`. Its README is the reference for the version you install: run `npm view @fhevm/forge@<version> readme`, or open `node_modules/@fhevm/forge/README.md`. It covers dependencies, remappings, execution modes and fork limits.

The older `forge-fhevm` library and its `fhevm-foundry-template` have a different API. Docs pages that import from `forge-fhevm` describe that older library. Do not mix the two.

Pin `@fhevm/solidity` to the protocol version, such as `@fhevm/solidity@^0.14`, because its npm `latest` tag can point to an older release.

Add `fs_permissions` only for files the setup actually writes. `via_ir` is not an FHEVM requirement.
