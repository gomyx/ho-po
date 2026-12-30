# qozib

qozib handles round stats for measured quantities with no configuration and no third-party packages.

qozib - round stats for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ho-po/releases) and [wiki](https://github.com/gomyx/ho-po/wiki)

## Running it

```sh
npx qozib sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. KB means 1000 bytes and KiB means 1024, and tools mix them freely. On top of that, dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:gomyx/ho-po
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Floating-point rounding makes repeated unit conversion drift.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Questions

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
qozib [note] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
qozib [repair] quantity #2: dimensionless ratios still need a stated base to compare
qozib [note] quantity #3: the abbreviation m can mean metre or minute depending on con
qozib [note] quantity #4: floating-point rounding makes repeated unit conversion drift
qozib [repair] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
qozib [repair] quantity #6: US customary and imperial gallons differ by about 20 percent
qozib [repair] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
