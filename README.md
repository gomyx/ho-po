# wupan

wupan is a TypeScript utility that inspects measured quantities for duration watch issues and returns a precise exit code.

wupan - duration watch for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ho-po/releases) and [wiki](https://github.com/gomyx/ho-po/wiki)

## Getting it

```sh
npm install github:gomyx/ho-po
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wupan sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: floating-point rounding makes repeated unit conversion drift, while Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Dimensionless ratios still need a stated base to compare.
- US customary and imperial gallons differ by about 20 percent.

## Questions

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
wupan [repair] quantity #1: floating-point rounding makes repeated unit conversion drift
wupan [note] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
wupan [repair] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
wupan [pass] quantity #4: dimensionless ratios still need a stated base to compare
wupan [repair] quantity #5: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

wupan only handles duration watch for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
