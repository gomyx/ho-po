# ponak

ponak is a Python utility that inspects TLS certificates for hostname scan issues and returns a precise exit code.

ponak - hostname scan for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/ho-po/releases) and [wiki](https://github.com/gomyx/ho-po/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ho-po
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m ponak sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: the subject CN is ignored by modern clients when a SAN extension is present, while public certificate lifetimes are capped and keep getting shorter.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Questions

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
ponak [note] certificate #1: the subject CN is ignored by modern clients when a SAN exten
ponak [pass] certificate #2: public certificate lifetimes are capped and keep getting sho
ponak [repair] certificate #3: wildcards cover exactly one label, not sub-subdomains
ponak [note] certificate #4: intermediate certificates must be sent by the server; client
ponak [note] certificate #5: PEM bundles can hold certificates in any order, but servers 
ponak [pass] certificate #6: clock skew on a client makes a fresh certificate look not-ye
ponak [repair] certificate #7: the subject CN is ignored by modern clients when a SAN exten
ponak [repair] certificate #8: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
