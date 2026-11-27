# Operators

The threshold network is run by **operators**: each holds one seat's share of a committee's key and answers requests with it. Operators earn a share of every request fee they answer in time.

> The threshold network is on Preprod for measurement, and the operator package isn't published yet. This page describes how operating will work. To say you're interested, open an [issue](https://github.com/LearnMidnight/nightcast/issues).

## Who can be an operator

An **independent operator** is one that a listed **Cardano stake pool** has signed for. The pool's cold key signs a message naming the contract and the operator (`linkPool`), and the contract checks that signature itself. Each pool backs one operator at a time.

**Which pools qualify.** A pool must produce blocks on Cardano, have minted blocks, have been registered for at least six months, and run a Midnight block producer. Midnight's block production isn't open to stake pools yet, so the list will be built in two steps. The first real deployment uses the Cardano half of the rule, and the one after it adds the Midnight requirement.

**House operators** are the project's own four seats. Their keys are fixed in the contract, so everyone can see which seats they are, and they only fill the seats that independents can't.

## What an operator does

1. **Registers** with a bond, counted in slots, with a minimum to register.
2. **Takes a seat** when the contract seats a committee. Seats go in turn round a ring, in the pool list's order. Nobody chooses who sits, and nothing is random.
3. **Deals** in the key ceremony, proving each part as it posts it.
4. **Answers requests** with its share while its committee serves.
5. **Claims** its share of the fees.

## Money

- **Fees:** whoever finalises a request earns a small bounty. The rest of the fee is shared equally by every seat that answered before the deadline.
- **Bond:** anyone can top up an operator's bond. A seat can't withdraw while its committee is in a ceremony or serving.
- **Penalties:** missing a request that goes void, or not finishing the key ceremony, costs bond. Penalties stay locked in the contract and are paid to nobody, so nobody gains from another operator's failure.
- **Stand-downs:** an operator is stood down if it misses too often, if its bond falls below the minimum, or if its pool revokes it.

The project takes nothing from the network and holds none of its money.

## Committee sizes

The contract sizes each committee from who is active: 1 of 1, 3 of 4, 3 of 5, 4 of 6 or 4 of 7. Fewer than half of a committee's seats can neither work out a value nor stop one. The full table is in [THRESHOLD.md › Committee sizes](https://github.com/LearnMidnight/nightcast/blob/main/docs/THRESHOLD.md#committee-sizes).

## Coming next

- **`@nightcast/operator`**, an npm package and Docker image for running a seat
- **A keeper** anyone can run, to finalise and settle requests
- **The real pool list**, then the first independent stake pool operators on Preprod

See the [Roadmap](Roadmap).
