# soker

Built with TypeScript, soker looks over dates and spans of time to score month handling, and returns a status value you can rely on.

soker: TypeScript scorer for month arithmetic in time data


## Documentation

- [How to operate it](./USAGE.md) - invocation, switches, status values
- [Design rationale](./DESIGN.md) - boundaries and report shape
- [Answers](./FAQ.md) - on month scoring
- [What changed](./CHANGELOG.md) - notes for every version
- [Demo files](./EXAMPLES.md) - inputs next to output
- [Downloads](../../releases) along with a [wiki](../../wiki)

## Why it exists

Background. Time zone abbreviations like CST are ambiguous across regions. On top of that, epoch timestamps can be seconds, milliseconds or microseconds.

## Day to day use

```sh
npx soker events.time
```

Calling it from a program:

```ts
import { run as score } from "./index";

process.exitCode = score(["--write", "events.time"]);
```

Status 0 means nothing wrong, 1 means issues were reported, 4 means the file could not be read.

## Problems detected

- One month after the last day of January could reasonably be several dates.
- Leap seconds exist in UTC but most systems ignore them.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- The IANA time zone database changes several times a year.

## Installation

```sh
npm install github:gomyx/soker
```

It is one module using nothing beyond what Node ships. Any release from 20 upward is fine.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Current limits

Malformed timestamps are flagged, not repaired.

## Helping out

A patch accompanied by a sample case is simple to accept.

## Time handling facts

An abbreviation alone cannot identify an offset, CST being the usual example. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Zone data goes stale quickly because governments keep altering rules.

## Example report

```
soker [repair] timestamp #1: time zone abbreviations like CST are ambiguous across region
soker [pass] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
soker [pass] timestamp #3: adding a month to January 31 has no single right answer
soker [repair] timestamp #4: leap seconds exist in UTC but most systems ignore them
soker [pass] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
soker [note] timestamp #6: the IANA time zone database changes several times a year
soker [pass] timestamp #7: time zone abbreviations like CST are ambiguous across region
soker [repair] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
```

## Quality

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Decisions

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
