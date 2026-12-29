# herat

Need list stats for Markdown files without pulling in a framework? herat does that one job in plain TypeScript.

herat: compact md utility for list stats (typescript)


## Links

- [Releases](https://github.com/fehoz/herat/releases) and [wiki](https://github.com/fehoz/herat/wiki)

## Usage

```sh
npx herat input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, fenced code blocks can use backticks or tildes, and the fence length matters. Second, CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Install

```sh
npm install github:fehoz/herat
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Trailing double spaces create hard line breaks that editors often strip.
- Setext headings (underlined with === or ---) are easy to miss with a regex.
- HTML blocks inside Markdown switch the parser into a different mode.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N files |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed file; it reports what it cannot handle.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Fenced code blocks can use backticks or tildes, and the fence length matters. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Trailing double spaces create hard line breaks that editors often strip. Setext headings (underlined with === or ---) are easy to miss with a regex. HTML blocks inside Markdown switch the parser into a different mode. Heading anchors differ between renderers when titles contain punctuation or emoji.

## Example report

```
herat: file 1: ok - fenced code blocks can use backticks or tildes, and the fenc
herat: file 2: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
herat: file 3: fix - trailing double spaces create hard line breaks that editors 
herat: file 4: ok - setext headings (underlined with === or ---) are easy to mis
herat: file 5: warn - HTML blocks inside Markdown switch the parser into a differe
herat: file 6: fix - heading anchors differ between renderers when titles contain
herat: file 7: fix - fenced code blocks can use backticks or tildes, and the fenc
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
