# clearance-reveals

Reveal mirror for the reference miners of [Clearance](https://github.com/OoJae/clearance-subnet), a
Bittensor subnet that forecasts Brazilian INPI trademark examiner decisions.

Every week a miner seals a forecast table for the whole pending queue and commits its Merkle root on
chain. After each weekly decision issue it publishes here only the leaves for items that were just
decided, with Merkle proofs back to that root. Validators fetch these files, check every proof against
the on-chain commitment, and score.

## Layout

```
<miner hotkey ss58>/reveals/<issue>.jsonl.gz
```

The miner's on-chain commitment names its mirror as
`https://raw.githubusercontent.com/OoJae/clearance-reveals/main/<miner hotkey ss58>`.

Each line is one revealed leaf:

| Field | Meaning |
|---|---|
| `p` | INPI process number |
| `w` | table week the leaf was drawn from (seeded by the issue's drand beacon) |
| `i` | leaf index in that week's table |
| `leaf` | the leaf bytes, hex (`CL1` format) |
| `path` | Merkle audit path to the committed root (RFC 6962) |

Files are written by `clearance.miner.run` and pushed by `clearance.miner.publish`. Anyone can
recompute the validator's scores from these files, the gazette and the chain with `clearance.verify`.

## Check a validator in one command

`rehearsal-2919/` holds everything needed to recheck one scored issue: the validator's archive, the miners'
reveals and a 1.5 MB gazette archive without names. It comes from a rehearsal on a private chain, with shifted
deadlines and decisions that were already public, so it is not a live result. From a copy of
[clearance-subnet](https://github.com/OoJae/clearance-subnet), with numpy, pandas and pyarrow installed:

```
python -m clearance.verify --url https://raw.githubusercontent.com/OoJae/clearance-reveals/main/rehearsal-2919
```

## Starter pack for miners

The [latest release](https://github.com/OoJae/clearance-reveals/releases/latest) holds the data a new miner needs,
about 112 MB. The [miner guide](https://github.com/OoJae/clearance-subnet/blob/main/docs/MINER.md) shows how to
use it. The data comes from INPI's public gazette and open data. It has mark names, classes, dates and citations,
and no applicants, agents or goods descriptions.
