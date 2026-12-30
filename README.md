# lufum

lufum checks SQL statements for view map problems and prints a short, stable report you can diff in CI.

lufum: compact sql utility for view map (python)


## Links

- [Releases](https://github.com/gomyx/relun/releases) and [wiki](https://github.com/gomyx/relun/wiki)

## Why

Two details cause most bugs here. First, string literals may contain semicolons. Second, a trailing semicolon is optional in some clients and required in others.

## Usage

```sh
python -m lufum input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- NULL comparisons need IS NULL, not =.
- Keywords are case-insensitive but identifiers may not be.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- Comments can hide parts of a statement from naive splitters.

## Install

```sh
pip install git+https://github.com/gomyx/relun
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N statements |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

String literals may contain semicolons. A trailing semicolon is optional in some clients and required in others. NULL comparisons need IS NULL, not =. Keywords are case-insensitive but identifiers may not be. Identifier quoting differs between dialects (double quotes, backticks, brackets). Comments can hide parts of a statement from naive splitters.

## Example report

```
lufum: statement 1: fix - string literals may contain semicolons
lufum: statement 2: fix - a trailing semicolon is optional in some clients and require
lufum: statement 3: ok - NULL comparisons need IS NULL, not =
lufum: statement 4: warn - keywords are case-insensitive but identifiers may not be
lufum: statement 5: warn - identifier quoting differs between dialects (double quotes, 
lufum: statement 6: warn - comments can hide parts of a statement from naive splitters
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

lufum only handles view map for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
