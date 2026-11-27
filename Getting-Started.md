# Getting started

Nightcast runs on **Midnight Preprod** (testnet). You'll need tNIGHT and DUST to pay for requests. If you're new to Midnight, the [Preprod guide](https://github.com/LearnMidnight/nightcast/blob/main/docs/preprod-guide.md) starts from nothing installed.

## For app developers

Install the packages:

```bash
npm install @nightcast/sdk @nightcast/contract
```

Turn one Nightcast answer into results:

```ts
import { pickMany } from '@nightcast/sdk';

const winners = pickMany(output, names, 3); // three fair winners from one Nightcast answer
```

One answer gives picks, shuffles, dice, weighted prizes and lottery numbers.

- **Full guide:** [GUIDE.md](https://github.com/LearnMidnight/nightcast/blob/main/docs/GUIDE.md), covering making a request, reading and checking an answer, and testing without a network.
- **Worked example:** a fair raffle using only the published packages, in [examples/raffle](https://github.com/LearnMidnight/nightcast/tree/main/examples/raffle).

## For Compact contract developers

An on-chain consumer can **embed** Nightcast's VRF check in its own contract rather than call Nightcast, which is what Lunardraw does. See [SPEC §5.1](https://github.com/LearnMidnight/nightcast/blob/main/docs/SPEC.md#51-on-chain-consumers-embed-dont-call-decision-22-oct-2026). `NightcastWords.compact` expands one answer into many words in-circuit; see [GUIDE › Randomness inside your own contract](https://github.com/LearnMidnight/nightcast/blob/main/docs/GUIDE.md#randomness-inside-your-own-contract).

## For AI agents

`./nightcast mcp` is an MCP server with tools to:

- fingerprint a list (so the entries can't be changed after the draw),
- request a random value,
- check a request, and
- turn the answer into a result (a winner, an order, dice...).

It runs over **stdio** for an AI app on your own computer, or over **HTTP** for agents anywhere. See [MCP.md](https://github.com/LearnMidnight/nightcast/blob/main/docs/MCP.md).

## Run it yourself

Build from source, deploy, run an oracle and check a result end to end: [RUN-V1.md](https://github.com/LearnMidnight/nightcast/blob/main/docs/RUN-V1.md).

Check the live deployment against its published record:

```bash
./nightcast verify --network preprod
```

## Before you ship

- **Commit before you ask:** close entries before you request the value.
- **One draw, one request:** never request again because you didn't like a value.
- **Testnets only:** Nightcast is unaudited. Don't secure real value with it yet.
