# laduz

With a default limit of 6209 findings, laduz is a single-purpose Python program with no dependencies: point it at a path, read the short report, and use the exit status in scripts.



## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/laduz/releases) and [wiki](https://github.com/gomyx/laduz/wiki)

## Motivation

Background. Header lines must be folded under 998 characters. On top of that, a valid syntax says nothing about whether the mailbox exists.


## Overview

I wrote laduz after the third time date count in email addresses and headers broke a release; it is one Python file.

laduz - date count for email addresses and headers, in Python

- [FAQ](./FAQ.md): common questions about date count

## Getting it

```sh
pip install git+https://github.com/gomyx/laduz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m laduz sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.
- Internationalized addresses need SMTPUTF8 support end to end.
- Plus addressing (user+tag) is supported by many providers but not all.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
laduz [note] address #1: header lines must be folded under 998 characters
laduz [repair] address #2: a valid syntax says nothing about whether the mailbox exists
laduz [note] address #3: the local part is case-sensitive by spec but almost never in
laduz [repair] address #4: display names with commas must be quoted
laduz [pass] address #5: internationalized addresses need SMTPUTF8 support end to end
laduz [note] address #6: plus addressing (user+tag) is supported by many providers bu
laduz [pass] address #7: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
