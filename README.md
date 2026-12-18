# xubun-tab-scan-tool

xubun-tab-scan-tool checks text strings for tab scan problems and prints a short, stable report you can diff in CI.

xubun-tab-scan-tool: compact text utility for tab scan (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about tab scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/xubun-tab-scan-tool/releases) and [wiki](https://github.com/fehoz/xubun-tab-scan-tool/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/xubun-tab-scan-tool
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m xubun-tab-scan-tool input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N strings |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Why

The tool exists because whitespace includes more than space and tab in Unicode. A related trap is that grapheme clusters, not code points, are what users see as characters.

## Edge cases it handles

- The longest common subsequence is quadratic in time without pruning.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Case folding is not the same as lowercasing for some scripts.

## FAQ

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Whitespace includes more than space and tab in Unicode. Grapheme clusters, not code points, are what users see as characters. The longest common subsequence is quadratic in time without pruning. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Case folding is not the same as lowercasing for some scripts. A similarity ratio needs a stated denominator to be comparable.

## Example report

```
xubun-tab-scan-tool: string 1: ok - whitespace includes more than space and tab in Unicode
xubun-tab-scan-tool: string 2: ok - grapheme clusters, not code points, are what users see as ch
xubun-tab-scan-tool: string 3: warn - the longest common subsequence is quadratic in time without 
xubun-tab-scan-tool: string 4: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
xubun-tab-scan-tool: string 5: ok - case folding is not the same as lowercasing for some scripts
xubun-tab-scan-tool: string 6: ok - a similarity ratio needs a stated denominator to be comparab
xubun-tab-scan-tool: string 7: fix - whitespace includes more than space and tab in Unicode
xubun-tab-scan-tool: string 8: fix - grapheme clusters, not code points, are what users see as ch
xubun-tab-scan-tool: string 9: fix - the longest common subsequence is quadratic in time without 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
