# zopon

zopon exists because vtimezone check on calendar files kept going wrong in our scripts.

Vtimezone check checks for calendar files (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/tahuq/zopon/releases)
- [Wiki](https://github.com/tahuq/zopon/wiki)

## Quick start

```sh
npx zopon sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: recurrence rules with time zones expand differently across DST changes. Example two: exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Setup

```sh
npm install github:tahuq/zopon
```

Zero dependencies; requires Node 20 or newer.

## Checks

- VTIMEZONE blocks can disagree with the current IANA rules.
- Lines longer than 75 octets must be folded.
- UID collisions make clients merge unrelated events.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N events |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |

## Not supported

No automatic repair of broken events; they are listed instead.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Recurrence rules with time zones expand differently across DST changes. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. VTIMEZONE blocks can disagree with the current IANA rules. Lines longer than 75 octets must be folded. UID collisions make clients merge unrelated events. All-day events use DATE values, not midnight date-times.

## Example run

```
[OK] zopon event=1 recurrence rules with time zones expand differently across D
[WARN] zopon event=2 exceptions to a recurrence are stored as separate RECURRENCE
[OK] zopon event=3 VTIMEZONE blocks can disagree with the current IANA rules
[WARN] zopon event=4 lines longer than 75 octets must be folded
[WARN] zopon event=5 UID collisions make clients merge unrelated events
[FIXABLE] zopon event=6 all-day events use DATE values, not midnight date-times
[WARN] zopon event=7 recurrence rules with time zones expand differently across D
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
