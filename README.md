# The Most Honest Warning Label for Humans

A make.fun program/v1 entry for bounty
`u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6`.

## What it does

`main.py` writes a single line of plain text — the funniest, most painfully
accurate warning label that should come printed on the box of a human being —
to `/output/entry.txt`.

The label is a fixed string constant in the program: deterministic, no
network, no clock, no files outside the repository, Python 3.13 standard
library only.

## How to run it

```sh
python3.13 main.py
```

The program writes `/output/entry.txt` (UTF-8, one line, at most 25 words)
and sets the file's permissions to `0644` before exiting. It never changes
the permissions of `/output` itself.
