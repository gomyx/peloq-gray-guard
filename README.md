# peloq-gray-guard

Small Python command for gray guard across color values, written so the output can be committed and diffed.

peloq-gray-guard - gray guard for color values, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about gray guard
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/peloq-gray-guard/releases) and [wiki](https://github.com/gomyx/peloq-gray-guard/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/peloq-gray-guard
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m peloq-gray-guard sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: alpha may be written as 0-1 or as a percentage, while hex colors come in 3, 4, 6 and 8 digit forms.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- WCAG contrast uses relative luminance, not perceived lightness.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
peloq-gray-guard [repair] color #1: alpha may be written as 0-1 or as a percentage
peloq-gray-guard [note] color #2: hex colors come in 3, 4, 6 and 8 digit forms
peloq-gray-guard [pass] color #3: sRGB values are gamma-encoded, so averaging them darkens the
peloq-gray-guard [note] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
peloq-gray-guard [repair] color #5: WCAG contrast uses relative luminance, not perceived lightne
peloq-gray-guard [pass] color #6: named CSS colors differ slightly from X11 names with the sam
peloq-gray-guard [repair] color #7: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
