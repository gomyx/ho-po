# qovuw

qovuw validates media types for magic trace and reports problems in a stable, sortable format.

Magic trace checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/ho-po/releases) and [wiki](https://github.com/gomyx/ho-po/wiki)

## The problem

Edge cases drive this project. Example one: application/octet-stream is the safe default for unknown binary data. Example two: parameters like charset are part of the media type and change its meaning.

## Setup

```sh
npm install github:gomyx/ho-po
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx qovuw sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N types |

## Checks

- File extensions map to types differently across operating systems.
- Browsers sniff content and may ignore a declared type unless nosniff is set.
- Type and subtype are case-insensitive, parameter values may not be.
- Multipart boundaries must not appear inside any part body.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads types incrementally, so memory use stays low.

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

No automatic repair of broken types; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Application/octet-stream is the safe default for unknown binary data. Parameters like charset are part of the media type and change its meaning. File extensions map to types differently across operating systems. Browsers sniff content and may ignore a declared type unless nosniff is set. Type and subtype are case-insensitive, parameter values may not be. Multipart boundaries must not appear inside any part body.

## Example run

```
[OK] qovuw type=1 application/octet-stream is the safe default for unknown bin
[WARN] qovuw type=2 parameters like charset are part of the media type and chang
[WARN] qovuw type=3 file extensions map to types differently across operating sy
[OK] qovuw type=4 browsers sniff content and may ignore a declared type unless
[WARN] qovuw type=5 type and subtype are case-insensitive, parameter values may 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
