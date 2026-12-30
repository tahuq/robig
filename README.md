# cizeb

cizeb checks checksums and digests for merkle audit problems and prints a short, stable report you can diff in CI.

cizeb: compact hash utility for merkle audit (typescript)


## Links

- [Releases](https://github.com/tahuq/robig/releases) and [wiki](https://github.com/tahuq/robig/wiki)

## Why

Two details cause most bugs here. First, hex digests may be upper or lower case for the same value. Second, truncated digests are common in UIs but weaker.

## Usage

```sh
npx cizeb input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- The same file hashed in text mode on Windows can differ.
- SRI strings prefix the algorithm name, which plain digests lack.
- Line-ending conversion changes the hash of a text file.

## Install

```sh
npm install github:tahuq/robig
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N digests |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Hex digests may be upper or lower case for the same value. Truncated digests are common in UIs but weaker. The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack. Line-ending conversion changes the hash of a text file. Base64 and base64url encodings differ in two characters and padding.

## Example report

```
cizeb: digest 1: warn - hex digests may be upper or lower case for the same value
cizeb: digest 2: ok - truncated digests are common in UIs but weaker
cizeb: digest 3: warn - the same file hashed in text mode on Windows can differ
cizeb: digest 4: fix - SRI strings prefix the algorithm name, which plain digests l
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

cizeb only handles merkle audit for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest digest that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
