# rng-chain

A small **sandbox** blockchain where blocks are solved ("mined") by random number
generators. Everything runs locally in plain Python 3 (standard library only).
The coins are pretend **SIM** coins held by named accounts. There are no real
keys, wallets, networks or cryptocurrency.

## How mining works, in plain English

To add a block, each miner keeps pulling random numbers from its own random
number generator. After every draw, the miner mixes that number with the block's
header (its position, time, the previous block's hash, its transactions, the
difficulty and the miner's name) and runs the mix through SHA-256. If the result,
read as a big number, is below the difficulty target, that draw "solves" the
block. The winning number is stored in the block.

Several miners take turns drawing, one draw each. The first miner to draw a
winner gets the block and a reward of 50 SIM. Because SHA-256 output is
effectively random, each draw has about a 1-in-difficulty chance of winning, so a
block takes about `difficulty` draws on average, no matter how good or "clever"
the generator is. A miner cannot pick a winning number; it can only keep drawing.

The difficulty is the expected number of draws per block. Every 4 blocks (by
default) the chain compares the average draws actually used with the target
average and adjusts: too few draws means blocks are coming too easily, so the
difficulty goes up; too many means it goes down. Each adjustment is capped at 4x.

## Checking blocks

Anyone can re-check a block using only what is stored in it: rebuild the header,
mix in the stored winning number and the stored miner name, hash, and confirm the
result is below the target. Full validation also checks that:

- each block's stored hash matches its contents, and its `prev_hash` matches the
  previous block's hash, so changing anything anywhere breaks the chain;
- each block's difficulty is the one the retarget rules say it should be;
- transactions are well formed (positive whole amounts, no self-sends), and no
  account spends more than it has, including two spends in the same block or a
  second spend after the money is already gone.

The miner's name is part of what gets hashed, so a winning number found by one
miner almost never works under another name (a lucky hit is possible with chance
about 1/difficulty). Note that names are not backed by signatures, so this binds
the number to a name, not to a person.

## Random number sources

| Source | Class | Reproducible? |
| --- | --- | --- |
| Python `random.Random(seed)` | `SeededSource` | yes, same seed gives the same chain |
| `secrets` (OS cryptographic RNG) | `SecretsSource` | no |
| `os.urandom` | `OsUrandomSource` | no |
| Weak generator with a 16-bit seed | `WeakSource` | yes, and guessable |

All of them mine valid blocks at about the same draws-per-block rate. The
difference is predictability, not speed.

## The weak RNG lesson (educational)

If a miner uses a generator with a tiny seed space, anyone can try all 65,536
possible seeds and keep the one that reproduces the winning numbers and draw
counts recorded in public blocks. With the seed, every future draw is known, so
the attacker can predict the next block's winning number and draw count before
the miner announces it. The demo does exactly this. The same search finds nothing
for a miner using `secrets`. Lesson: a predictable generator does not make mining
faster, but it makes the miner's behaviour predictable, which is unsafe if
anything secret or race-sensitive depends on it.

This attack assumes the weak miner mines alone, so the stored draw count is its
own draw count.

## Usage

```bash
cd rng-chain
python3 -m rng_chain demo          # scripted demo with PASS/FAIL checks
python3 -m pytest -q               # or: python3 -m unittest discover -s tests
```

The demo mines 12 blocks with four competing miners, prints each block's winner,
winning number, draws and difficulty, shows balances, runs tamper, forgery,
double-spend and retarget checks, compares RNG sources, and runs the weak-seed
attack. It ends with a count such as `Checks: 25/25 passed -> PASS`.

Small example:

```python
from rng_chain import Blockchain, Miner, SeededSource, SecretsSource

chain = Blockchain()
miners = [Miner("a", SeededSource(1)), Miner("b", SecretsSource())]
chain.add_transaction("alice", "bob", 25)
block = chain.mine(miners)
print(block.miner, block.random_number, block.draws)
print(chain.validate())
```

## Files

- `rng_chain/block.py` - blocks, transactions, hashing
- `rng_chain/chain.py` - chain, mining, validation, balances, retargeting
- `rng_chain/miners.py` - RNG sources and miners
- `rng_chain/attack.py` - RNG comparison and the weak-seed attack
- `rng_chain/demo.py` - the scripted demo
- `tests/` - unit tests

## Limits

- One process simulates all miners taking turns; it is not a real network and has
  no forks or consensus between machines.
- Accounts are just names. There are no signatures, so nothing proves who sent a
  transaction.
- Timestamps are a fixed logical clock so seeded runs are reproducible.
- Toy difficulty only; this is a teaching model, not a secure currency.

## License

MIT. Copyright (c) 2026 Joshua Almeida.
