# Specialized Domains (Web3)

Hardhat smart contract development with ethers.js/Mocha and viem toolboxes.

Focused on EVM smart contract workflows, testing, and deployment using Hardhat 3 with both ethers.js and viem toolboxes.

## Skills (3)

| Skill | Description |
| :--- | :--- |
| [`hardhat`](./hardhat/SKILL.md) | Use when working with Hardhat 3 projects — writing or modifying Solidity tests, TypeScript tests, or any code touching hardhat.config.ts, the `hardhat` import, or `network.create()`. Covers test-layer choice, forge-std... |
| [`hardhat-toolbox-mocha-ethers`](./hardhat-toolbox-mocha-ethers/SKILL.md) | Use alongside the `hardhat` skill when the project depends on `@nomicfoundation/hardhat-toolbox-mocha-ethers`. Covers the ethers helpers exposed on `network.create()`, contract interaction (`ethers.deployContract`... |
| [`hardhat-toolbox-viem`](./hardhat-toolbox-viem/SKILL.md) | Use alongside the `hardhat` skill when the project depends on `@nomicfoundation/hardhat-toolbox-viem`. Covers the viem clients exposed on `network.create()`, contract interaction (`viem.deployContract`, `read`, `write`... |

## Quick Install

Copy any skill directory into your agent's skills folder:

```bash
cp -r specialized-domains/<skill-name> ~/.gemini/config/skills/
```

For workspace-local usage, copy into `.agents/skills/` inside the target repository.

See the [root README](../README.md) for the full curated index and attribution.
