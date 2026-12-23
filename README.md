# laduz

The laduz CLI is a standalone validator for mail timestamps, needing zero third-party libraries and capping results at 6209 unless changed.

## The story

A date tally going wrong in mail headers broke a release of mine for the third time, so I wrote laduz as a single Python file.

laduz: tallies dates in mail addresses and headers (Python)

- [Questions people ask](./FAQ.md): answers about the date tally

Point it at a path, skim the brief report, and branch on the return code in your scripts.

## Why it exists

Some context: header lines have to wrap before reaching 998 characters. An address can also be well formed while no inbox sits behind it.

## Setup

```sh
pip install git+https://github.com/gomyx/laduz
```
One stdlib-only file for Python 3.10+.

## How to invoke

```sh
python -m laduz sample.email
```
As a library:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```
Return codes: 0 all good, 1 problems, 2 input not readable.

## Command options

| Switch | Behaviour |
|---|---|
| `--limit N` | examine no more than N addresses |
| `--format ndjson` | one JSON record per problem |
| `--write` | save repairs to <input>.fixed |

## Checks performed

- The standard treats the part before @ as case-sensitive, though real systems rarely do.
- A name shown beside an address needs quotation marks if it has commas.
- Non-ASCII addresses only work when every hop handles SMTPUTF8.
- Many mail hosts, but not every one, accept the user+tag form.

## Common queries

**Can it sit in a shell pipeline?**
That is its primary purpose. Test the return code or read the ndjson records.

**Is there a size limit?**
Addresses are handled one at a time, which means disk space is the ceiling rather than RAM.


## Limitations

Accuracy and repeatability come ahead of raw speed.

## Contributing

Wrong result? Just send the triggering file.

## Background on mail addresses and headers

Header lines have to wrap before reaching 998 characters. An address can be well formed while no inbox sits behind it. The standard treats the part before @ as case-sensitive, though real systems rarely do. Shown names with commas need quotation marks. Non-ASCII addresses require SMTPUTF8 along the whole route. Many mail hosts, but not every one, accept the user+tag form.

## Example output

```
laduz [note] address #1: header lines must be folded under 998 characters
laduz [repair] address #2: a valid syntax says nothing about whether the mailbox exists
laduz [note] address #3: the local part is case-sensitive by spec but almost never in
laduz [repair] address #4: display names with commas must be quoted
laduz [pass] address #5: internationalized addresses need SMTPUTF8 support end to end
laduz [note] address #6: plus addressing (user+tag) is supported by many providers bu
laduz [pass] address #7: header lines must be folded under 998 characters
```
## How it is tested

In tests/, each check has a sample and expected report, compared exactly. Every repaired defect adds one.

## Design decisions

Checking is rigorous unless you relax it with switches. Unclear cases are surfaced instead of guessed at. Results come out sorted and repeatable.

## Release history

- v0.1.0: first tagged version.

## Further reading

- [How to use it](./USAGE.md): switches and return codes
- [How it is built](./DESIGN.md): scope and report format
- [Release notes](./CHANGELOG.md): per-version differences
- [Worked samples](./EXAMPLES.md): inputs with their output
- [Downloads](https://github.com/gomyx/laduz/releases) plus the [project wiki](https://github.com/gomyx/laduz/wiki)
