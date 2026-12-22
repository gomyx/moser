# moser: TLS merge tool

moser is a small Python merge tool for TLS certificates: it reads each certificate, reports what it finds, and exits with a clear status code.

## Install

```sh
pip install git+https://github.com/gomyx/moser
```

No runtime dependencies. Needs Python 3.10 or newer.

## Usage

```sh
python -m moser sample.txt
python -m moser --json sample.txt > report.jsonl
```

From code:

```python
from main import run

code = run(["--json", "sample.txt"])
raise SystemExit(code)
```

## Options

| Option | Effect |
|---|---|
| `--json` | print findings as one JSON object per line |
| `--color auto|always|never` | control colored output |
| `--include GLOB` | only check paths matching GLOB |
| `--max N` | stop after N findings |
| `--quiet` | print nothing and only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--sort` | sort findings by location before printing |

## Exit codes

- 0: every certificate passed
- 2: at least one finding was reported
- 3: the input could not be read

## Why

The tool exists because the subject CN is ignored by modern clients when a SAN extension is present. A related trap is that public certificate lifetimes are capped and keep getting shorter.

## Edge cases it handles

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Wildcards cover exactly one label, not sub-subdomains.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

## Example report

```
moser: sample.txt:361: warn - the subject CN is ignored by modern clients wh
moser: sample.txt:236: ok - public certificate lifetimes are capped and keep getting shorter
moser: sample.txt:122: warn - intermediate certificates must be sent by
moser: sample.txt:71: warn - wildcards cover exactly one label, not sub-subdomains
moser: sample.txt:165: warn - clock skew on a client makes a fresh certificate look not-yet-valid
moser: sample.txt:387: warn - PEM bundles can hold certificates in any order, but servers expec
moser: 6 certificates checked, 3 need attention
```

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input print the same report.

**How do I silence one finding?**
Add it to a baseline file and pass `--baseline`; the rest of the report is unchanged.

**What about very large inputs?**
It streams one certificate at a time where the format allows, so memory stays roughly flat.


## Limitations

It checks structure, not meaning; a well-formed certificate can still be wrong for your use.

## Notes

PEM bundles can hold certificates in any order, but servers expect leaf first, so moser treats that case explicitly. Clock skew on a client makes a fresh certificate look not-yet-valid; the report says which rule fired.

## Changelog

- 0.1.0: first public version.
- 0.1.0: initial version.

## Output format

Each finding is one line: the tool name, `path:line`, a status (ok, warn, fix, error) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Testing

Fixtures are tiny on purpose: one certificate per file, named after the problem it shows. A failing fixture prints a diff of expected and actual output.

## Design choices

Findings are sorted so output is stable. Paths in the report are relative to the working directory. The parser never guesses silently; it reports ambiguity.

## Common mistakes

- PEM bundles can hold certificates in any order, but servers expect leaf first; moser flags it as `error`.

## When not to use it

If you need to rewrite TLS certificates in bulk, use a full parser library; moser only reports and makes small, safe fixes.
