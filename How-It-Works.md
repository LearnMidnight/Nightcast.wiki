# How it works

This page explains Nightcast without the maths. For the full construction, see [SPEC.md](https://github.com/LearnMidnight/nightcast/blob/main/docs/SPEC.md) (v1) and [THRESHOLD.md](https://github.com/LearnMidnight/nightcast/blob/main/docs/THRESHOLD.md) (the threshold network).

## The problem

Randomness on a blockchain is hard. If a contract's random number comes from something a user or a block producer can see or influence, someone can game it. A lottery, a game or a giveaway needs a value that:

1. **nobody can choose,**
2. **nobody can know before it is published,** and
3. **anyone can check afterwards.**

## Nightcast v1: one oracle with a proof

It works like Chainlink VRF. You request randomness, an oracle answers, and the answer comes with a proof. On Midnight, the proof is the transaction itself.

```
requester ──request(tag, seed, deadline)──▶ Nightcast contract ◀──fulfil(id) + ZK proof── oracle
                                                    │
                                            value stored on chain
```

- **The oracle can't choose.** One key and one request give exactly one output. The network checks the proof and refuses any other answer.
- **The key stays secret.** The proof shows the answer came from the oracle's key without revealing the key.
- **Silence costs something.** Every request has a deadline and holds some of the oracle's collateral. If the oracle misses the deadline, the requester gets the fee and the collateral back.
- **The limit:** whoever holds the one key can work out answers before anyone else, and can refuse to answer. The threshold network removes that.

## The threshold network: no single key holder

```mermaid
flowchart LR
    R([Requester]) -- "request + fee" --> C{{Threshold contract}}
    C --> M1[Member 1]
    C --> M2[Member 2]
    C --> M3[Member 3]
    C --> M4[Member 4]
    C --> M5[Member 5]
    M1 -- "share, proved" --> F[combine any 3]
    M2 -- "share, proved" --> F
    M3 -- "share, proved" --> F
    F --> V([one random value])
```

1. **A committee shares one key that nobody holds.** Each epoch, the contract seats a committee of up to 7 operators. The members run a key ceremony, and each member proves its part as it posts it, so a bad part can't be posted. At the end, each member holds a share of a key that no one has in full.
2. **Each member answers with its share.** The contract checks every share against that member's public share key, so a wrong or copied share is refused.
3. **Any *t* shares make the same value.** Whichever *t* members answer, and in whatever order, the combined value is the same. Nobody gets a better value by answering or by staying silent.
4. **Operators are paid, and the silent are fined.** Members that answer in time share the fee. If too few answer, the request is void: the fee goes back to the requester and the silent members lose some bond. A void request still has its one value, so silence never buys a second roll.

### Who the operators are

- **Independent operators** are backed by a **Cardano stake pool**, which signs for them. The contract checks that signature itself. This makes it hard for one person to hold many seats.
- **House operators** are the project's own. They fill the seats that independents can't yet, and everyone can see which seats are the house's.

**Stated plainly:** with fewer than three independent operators, the house can reach the threshold on its own. From three independents on, every value needs at least one of them.

## Rules for apps that use Nightcast

- **Commit before you ask.** Close ticket sales, bets or entries *before* you request the value.
- **Never ask twice for the same draw.** One draw gets one request. A second request would be a second roll.

## Turning one value into results

One Nightcast answer can become a winner, several winners, a shuffled order, dice rolls, weighted prizes or lottery numbers. `@nightcast/sdk` does this, and anyone can repeat the steps from public data to check the result. See [Getting started](Getting-Started).
