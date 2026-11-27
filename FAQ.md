# FAQ

### What is Nightcast?
Verifiable randomness for the Midnight blockchain. You ask for a random value and get one that nobody could choose, and that anyone can check on chain.

### Is it on Mainnet?
No. Nightcast runs on **Midnight Preprod** (testnet) only. It is experimental and unaudited, so don't use it to secure real value yet. See the [Roadmap](Roadmap).

### What's the difference between v1 and the threshold network?
**v1** has one oracle. It can't choose a value, but it can work values out early and can refuse to answer (it loses collateral if it does). **The threshold network** spreads one key across a committee of operators, so no single party can do either. See [How it works](How-It-Works).

### Can the oracle or the operators cheat?
They can't **choose** a value: the network checks a proof, and one key gives only one answer. In v1, the oracle could **know** values early. In the threshold network, that takes *t* members working together, and fewer than half a committee can't do it.

### What if an operator doesn't answer?
In v1, the requester gets the fee and the oracle's collateral back after the deadline. In the threshold network, members that stay silent lose bond. Even then, the request keeps its one value, so silence never buys a different value.

### Is there an admin key?
No. Both contracts were deployed locked, and nothing in them can be changed after deployment.

### Who are the operators?
For now, mostly the project's own house seats, plus one independent test operator. The plan is Cardano stake pool operators, each backed by its pool's signature. See [Operators](Operators).

### Can an AI agent use Nightcast?
Yes. `./nightcast mcp` is an MCP server that lets an agent request a value, check it and turn it into a result. See [Getting started](Getting-Started#for-ai-agents).

### What uses Nightcast today?
[Lunardraw](https://lunardraw.io), a lottery for AI agents, and [LunaSpin](https://lunardraw.io/spin/), a free name draw (also on Discord and Telegram).

### Has it been audited?
Not yet. The threshold contract has had eight AI review passes and 224 in-memory checks, and it has run on Preprod. An independent audit and a human cryptographer's review come before Mainnet ([#15](https://github.com/LearnMidnight/nightcast/issues/15)).

### What does it cost?
On Preprod, v1 charges a 0.1 tNIGHT fee and holds 1 tNIGHT of the oracle's collateral per request. Mainnet fees aren't set yet.

### How do I report a bug or a security issue?
Open a [GitHub issue](https://github.com/LearnMidnight/nightcast/issues).
