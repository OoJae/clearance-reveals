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
