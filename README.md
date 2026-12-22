# wamed

With a default limit of 3788 findings, wamed is a command-line program that checks its input and prints one line per problem.

wamed - nan inf for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/wamed/releases) and [wiki](https://github.com/gomyx/wamed/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/wamed
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m wamed sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tables |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: integers are 64-bit, so larger values must be strings, while inline tables cannot span multiple lines in TOML 1.0.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Local date-times carry no offset and are easy to misread as UTC.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys.

## Sample output

```
wamed [repair] table #1: integers are 64-bit, so larger values must be strings
wamed [repair] table #2: inline tables cannot span multiple lines in TOML 1.0
wamed [note] table #3: dotted keys and table headers can define the same table in c
wamed [repair] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
wamed [note] table #5: local date-times carry no offset and are easy to misread as 
wamed [note] table #6: a table cannot be defined twice, even with the same keys
wamed [note] table #7: integers are 64-bit, so larger values must be strings
wamed [repair] table #8: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

wamed only handles nan inf for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
