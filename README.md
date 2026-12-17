# biwux

Lint-style software trace checks for image metadata, implemented in Python with zero dependencies.

Software trace checks for image metadata (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about software trace
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/biwux/releases) and [wiki](https://github.com/tahuq/biwux/wiki)

## The problem

What goes wrong in practice: resizing tools often drop metadata silently; and separately, metadata can leak location and device details when images are shared.

## Setup

```sh
pip install git+https://github.com/tahuq/biwux
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m biwux sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N tags |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |

## Checks

- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- EXIF date-times have no time zone unless the offset tags are present.
- EXIF orientation means stored pixels may be rotated relative to display.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads tags incrementally, so memory use stays low.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Resizing tools often drop metadata silently. Metadata can leak location and device details when images are shared. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF date-times have no time zone unless the offset tags are present. EXIF orientation means stored pixels may be rotated relative to display. XMP and IPTC can hold conflicting values for the same field.

## Example run

```
[WARN] biwux tag=1 resizing tools often drop metadata silently
[FIXABLE] biwux tag=2 metadata can leak location and device details when images ar
[WARN] biwux tag=3 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] biwux tag=4 EXIF date-times have no time zone unless the offset tags are
[WARN] biwux tag=5 EXIF orientation means stored pixels may be rotated relative
[OK] biwux tag=6 XMP and IPTC can hold conflicting values for the same field
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
