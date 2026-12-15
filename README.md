# Bitcoin Next Friday: One Number, One Reason

![make.fun](https://make.fun/badge/u-bryanphan-bitcoin-next-friday-one-number-one-reason-3fd08e7c.svg)
![rank](https://make.fun/badge/u-bryanphan-bitcoin-next-friday-one-number-one-reason-3fd08e7c/shubings/makefun-bitcoin-friday-20261215/rank.svg)
![reward](https://make.fun/badge/u-bryanphan-bitcoin-next-friday-one-number-one-reason-3fd08e7c/shubings/makefun-bitcoin-friday-20261215/reward.svg)

Competition: [Bitcoin Next Friday on make.fun](https://make.fun/bounty/u-bryanphan-bitcoin-next-friday-one-number-one-reason-3fd08e7c)

A make.fun entry: one exact Bitcoin price call for next Friday,
backed by a single positioning reason, inside 160 characters.
The call was anchored to the live spot price fetched at build time
and nudged for the week's expected drift rather than rounded to a
headline number — exact numbers win ties, round numbers invite them.

## Run

```bash
python3 main.py
```

Writes the entry to `entry.txt` inside `$MAKEFUN_OUTPUT_DIR` when
set, otherwise `/output/entry.txt`, falling back to `./entry.txt`.
Deterministic: the prediction is fixed in the source, not fetched
at run time, so every run writes identical bytes.

## Files

- `main.py` — the entry writer, standard library only.
- `LICENSE` — MIT.
- `.makefun/owner.json` — entry wallet claim file.

Revised after a local run: entry length and format re-checked.
