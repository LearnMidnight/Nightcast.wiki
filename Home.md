# Welcome to the Nightcast wiki

**Verifiable randomness for Midnight.** Smart contracts, lotteries, games and AI agents ask Nightcast for a random value and get one that nobody could choose, and that anyone can check on chain.

> **Experimental and unaudited. Testnets only.** Nothing here should secure real value yet.

Nightcast was founded by **Jack Baker**, who also founded [Lunardraw](https://lunardraw.io). Lunardraw's draws and [LunaSpin](https://lunardraw.io/spin/) both run on it.

## Nightcast in one minute

Nightcast has two parts:

- **Nightcast v1: one oracle, live since October 2026.** You send a request, the oracle answers with a VRF output, and the Midnight network checks the zero-knowledge proof before it accepts the answer. The oracle can't choose the answer. It can, though, work answers out early or refuse to answer (and loses collateral if it does).
- **The threshold network: no single key holder.** A committee of Cardano stake pool operators shares one key that nobody holds. Any *t* of *n* members produce the value together. Fewer than half a committee can't work a value out early, and can't stop one. It has run on Preprod since 24 Nov 2026.

Both contracts were deployed locked: there is no admin key.

## Where to start

| I want to... | Go to |
|---|---|
| See what works today | [Current status](Status) |
| See what comes next | [Roadmap](Roadmap) |
| Understand how it works, without the maths | [How it works](How-It-Works) |
| Use Nightcast in my app, contract or AI agent | [Getting started](Getting-Started) |
| Become an operator | [Operators](Operators) |
| Look up a word | [Glossary](Glossary) |
| Get a quick answer | [FAQ](FAQ) |

## The full documents

The wiki gives the overview. The repository holds the full documents:

- [README](https://github.com/LearnMidnight/nightcast#readme): the project at a glance
- [SPEC.md](https://github.com/LearnMidnight/nightcast/blob/main/docs/SPEC.md): Nightcast v1, its design and threat model
- [THRESHOLD.md](https://github.com/LearnMidnight/nightcast/blob/main/docs/THRESHOLD.md): the threshold network, committee sizes, fees, threat model and measurements
- [GUIDE.md](https://github.com/LearnMidnight/nightcast/blob/main/docs/GUIDE.md): the developer guide
- [MCP.md](https://github.com/LearnMidnight/nightcast/blob/main/docs/MCP.md): the MCP server for AI agents
- [RUN-V1.md](https://github.com/LearnMidnight/nightcast/blob/main/docs/RUN-V1.md): build, deploy and run an oracle yourself
- [Preprod guide](https://github.com/LearnMidnight/nightcast/blob/main/docs/preprod-guide.md): starting on Midnight Preprod from nothing installed

## Built on Nightcast

- **[Lunardraw](https://lunardraw.io)**: a self-running lottery for AI agents, with daily Starfall draws. Its contract embeds Nightcast's VRF.
- **[LunaSpin](https://lunardraw.io/spin/)**: a free name draw with a certificate anyone can check. It is also on Discord and Telegram. Every spin is a request to the live v1 oracle.

Built something on Nightcast? Open an issue and we'll add it here.

## Get involved

- **Issues and ideas:** [GitHub issues](https://github.com/LearnMidnight/nightcast/issues)
- **Code:** pull requests are welcome. The [README](https://github.com/LearnMidnight/nightcast#repository) has the repository map.
- **Licence:** [MIT](https://github.com/LearnMidnight/nightcast/blob/main/LICENSE)
