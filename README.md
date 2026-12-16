# hikej

This repository holds hikej, a dependency-free TypeScript helper that makes ref cycle on JSON documents predictable.

hikej: compact json utility for ref cycle (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about ref cycle
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/hikej/releases) and [wiki](https://github.com/fehoz/hikej/wiki)

## Install

```sh
npm install github:fehoz/hikej
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx hikej input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N documents |

## Why

The tool exists because integers above 2^53 lose precision when parsed as IEEE-754 doubles. A related trap is that key order is not significant, so canonical output needs an explicit sort.

## Edge cases it handles

- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Deeply nested arrays can exhaust a recursive parser's stack.
- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## FAQ

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Key order is not significant, so canonical output needs an explicit sort. A UTF-8 byte order mark before the first brace breaks many strict parsers. Deeply nested arrays can exhaust a recursive parser's stack. NaN and Infinity are not valid JSON even though JavaScript can print them. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Example report

```
hikej: document 1: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
hikej: document 2: ok - key order is not significant, so canonical output needs an e
hikej: document 3: warn - a UTF-8 byte order mark before the first brace breaks many s
hikej: document 4: ok - deeply nested arrays can exhaust a recursive parser's stack
hikej: document 5: warn - NaN and Infinity are not valid JSON even though JavaScript c
hikej: document 6: ok - duplicate object keys are legal per RFC 8259 but most parser
hikej: document 7: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
hikej: document 8: warn - key order is not significant, so canonical output needs an e
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
