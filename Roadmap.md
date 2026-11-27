# Roadmap

Nightcast goes from one oracle to a network that no single party controls, and only then to Mainnet.

| | Stage | Status |
|---|---|---|
| ✅ | **Nightcast v1 on Preprod:** one oracle, VRF proofs checked by the network, request fees and oracle bonds | Live since 9 Nov 2026 |
| ✅ | **SDK, MCP server and first apps:** `@nightcast/sdk` on npm, the MCP server for AI agents, LunaSpin and Lunardraw built on it | Done |
| 🔄 | **1. Threshold network on Preprod:** every call with real proofs, committee handovers, void requests, fines and stand-downs | Now. All 18 calls proved by 26 Nov 2026; longer runs continue. |
| ⏳ | **2. The operator package:** `@nightcast/operator` on npm and Docker, so a stake pool operator can run a seat, plus a keeper anyone can run | Next |
| ⏳ | **3. The real pool list:** a list of real Cardano stake pools in place of the test keys, and the first independent stake pool operators on Preprod | Planned |
| ⏳ | **4. An independent security audit** and a human cryptographer's review of the threshold design ([#15](https://github.com/LearnMidnight/nightcast/issues/15)) | Planned |
| ⏳ | **5. Mainnet:** deployed locked ([#16](https://github.com/LearnMidnight/nightcast/issues/16)), and Lunardraw moved to the threshold network | After the audit |

## Why this order

- **No real value before an audit.** The contracts have passed in-memory checks, Preprod runs and eight AI review passes. A human review is still needed before anything secures real money.
- **Independents before trust.** With fewer than three independent operators, the house can reach the threshold on its own, so the network has v1's trust. From three independents on, every value needs at least one of them. That is why real stake pool operators come before Mainnet.
- **A shared standard.** The longer-term aim is a registry of bonded operators, such as Cardano stake pool operators, that other Midnight projects can use too.

## Want to help?

- **Stake pool operators:** see [Operators](Operators) and open an issue to say you're interested.
- **Cryptographers and auditors:** [#15](https://github.com/LearnMidnight/nightcast/issues/15) is the place to start.
- **Developers:** build on v1 today with [Getting started](Getting-Started).
