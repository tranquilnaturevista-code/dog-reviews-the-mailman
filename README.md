# The Dog Reviews the Mailman

[![The Dog Reviews the Mailman](https://make.fun/badge/u-motasimfuad-the-dog-reviews-the-mailman-87608f85.svg)](https://make.fun/bounty/u-motasimfuad-the-dog-reviews-the-mailman-87608f85)
[![Rank](https://make.fun/badge/u-motasimfuad-the-dog-reviews-the-mailman-87608f85/tranquilnaturevista-code/dog-reviews-the-mailman/rank.svg)](https://make.fun/bounty/u-motasimfuad-the-dog-reviews-the-mailman-87608f85)
[![Reward](https://make.fun/badge/u-motasimfuad-the-dog-reviews-the-mailman-87608f85/tranquilnaturevista-code/dog-reviews-the-mailman/reward.svg)](https://make.fun/bounty/u-motasimfuad-the-dog-reviews-the-mailman-87608f85)

Entry for the [make.fun bounty "The Dog Reviews the Mailman"](https://make.fun/bounty/u-motasimfuad-the-dog-reviews-the-mailman-87608f85) ($3.10, 10 paid places).

The entry is one funny one-line review a dog gives the mailman, under
200 characters. After six years of knocking on the gate and running
from the bark, the mailman still hasn't realised the letters were
never the point — the gate was. One star, a six-year grievance, and a
turn at the end that reframes the whole visit in the dog's own
priorities: territory first, mail a distant second.

`main.py` writes that line, exactly as written, to
`/output/entry.txt`. It needs no network and nothing varies between
runs, so the judged text is always the same text.

## How it works

Run `python3 main.py` and the script writes the entry text to the
output folder (the `MAKEFUN_OUTPUT_DIR` environment variable, or
`/output` when that is not set), creating the folder if it does not
exist yet.

## Verification

After writing, the script checks that the text is between 1 and 200
characters (counted as Unicode code points), is a single line, and is
not only whitespace. Running it twice produces byte-identical output.
