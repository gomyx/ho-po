# qubeb

This repository holds qubeb, a dependency-free Python helper that makes null fix on CSV files predictable.

qubeb: compact csv utility for null fix (python)


## Links

- [Releases](https://github.com/gomyx/ho-po/releases) and [wiki](https://github.com/gomyx/ho-po/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: empty trailing columns change the field count per row, and Excel adds a BOM and may use semicolons in some locales.

## Usage

```sh
python -m qubeb input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Mixed line endings appear when files are concatenated.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Header names often differ only in case, spaces or punctuation.

## Install

```sh
pip install git+https://github.com/gomyx/ho-po
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N rows |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Empty trailing columns change the field count per row. Excel adds a BOM and may use semicolons in some locales. Mixed line endings appear when files are concatenated. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Header names often differ only in case, spaces or punctuation. RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Example report

```
qubeb: row 1: ok - empty trailing columns change the field count per row
qubeb: row 2: ok - Excel adds a BOM and may use semicolons in some locales
qubeb: row 3: warn - mixed line endings appear when files are concatenated
qubeb: row 4: fix - numeric-looking IDs lose leading zeros when opened in spread
qubeb: row 5: ok - header names often differ only in case, spaces or punctuatio
qubeb: row 6: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

qubeb only handles null fix for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
