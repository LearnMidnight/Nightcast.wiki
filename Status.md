# Current status

*Last updated: 27 Nov 2026. Everything below runs on **Midnight Preprod**, a testnet.*

## At a glance

| | Status |
|---|---|
| **Nightcast v1** (one oracle) | 🟢 Live on Preprod since 9 Nov 2026, answering every day |
| **Threshold network** | 🟡 On Preprod since 24 Nov 2026, for measurement. All 18 of its contract calls have run with real proofs. |
| **`@nightcast/sdk`, `@nightcast/contract`** | 🟢 Published on npm (0.2.0 holds the v1 contract) |
| **MCP server for AI agents** | 🟢 Working (`./nightcast mcp`, stdio or HTTP) |
| **Security audit** | 🔴 Not yet. Eight AI review passes; no human cryptographer or auditor yet |
| **Mainnet** | 🔴 Not yet. See the [Roadmap](Roadmap) |

## Nightcast v1

| | |
|---|---|
| Contract | `eaae909ead81a20f6a8873aec8bdcd0c428424672771991550c483b044a73adb` |
| Deployed | 9 Nov 2026, locked, from `9e7203e` (Compact 0.31.1). It carried over the ledger 9 fork the same day. |
| Fee and collateral | 0.1 tNIGHT fee and 1 tNIGHT collateral a request |
| Used by | LunaSpin (website, Discord, Telegram) and Lunardraw's Starfall draws |
| Check it yourself | `./nightcast verify --network preprod` compares the live contract with [deployments/preprod.json](https://github.com/LearnMidnight/nightcast/blob/main/deployments/preprod.json) |

The earlier v0 contract (`f3083513…158e`) is retired. It is still on chain, but no oracle answers it.

## The threshold network

| | |
|---|---|
| Contract | `46d0489c7df03401e7b737f8e8bfa4e9535c55a8994dcf26f217da4e999b1ead` |
| Deployed | 24 Nov 2026, locked. It uses short epochs and **test pool keys**, and will be replaced. |
| Calls proved | **18 of 18** |
| Operators | 3 house operators and 1 independent active (house-1 stood down on 26 Nov) |

### Milestones

- **24 Nov 2026:** deployed on Preprod.
- **25 Nov 2026:** first committee (3 of 5: one independent, four house) seated, key ceremony done by all five, first random value `b353bce1…e5b5`. The five members that answered in time were paid, 0.08 tNIGHT each.
- **26 Nov 2026:**
  - First committee handover (epoch 2), with a fresh key.
  - First void request: only two of five answered. The fee went back to the requester and the three silent seats each lost one slot of bond. A late third answer still produced the request's one value, so staying silent bought nobody a different value.
  - Epoch 3. Operators topped up and withdrew bond, and two committees in a row recorded a recommended successor.
  - `standDown`: an operator below the minimum bond was stood down. That was the 18th and last call to run with real proofs.

### Next on Preprod

- Epoch 4: expected to be 3 of 4, the first committee sized with a house seat missing.
- Bring house-1 back.
- A seat stood down for missing too often.

## Known issues

- **[midnight-ledger#922](https://github.com/midnightntwrk/midnight-ledger/issues/922):** the heaviest threshold calls pass only because their work goes in the transaction's fallible part. This was reported to Midnight on 26 Nov 2026.
- **A new v1 deployment** needs the v1 contract compiled with Compact 0.36 first ([#58](https://github.com/LearnMidnight/nightcast/issues/58)). The live deployment keeps working.
- **Results are read off chain.** On-chain consumer callbacks have to wait until Midnight supports cross-contract calls.

For the full measurements (proof times, transaction sizes, fees), see [THRESHOLD.md › Measurements](https://github.com/LearnMidnight/nightcast/blob/main/docs/THRESHOLD.md#measurements).
