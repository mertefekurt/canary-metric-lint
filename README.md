# canary-metric-lint

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check canary-metric-lint`. This repository is archived.

Check canary rollout plans for metric, threshold, and rollback gaps.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `missing-metric` | high | Canary metric is missing | Choose a user-impact metric |
| `missing-threshold` | medium | Canary threshold is unclear | Define stop or rollback threshold |
| `unknown-rollback` | low | Rollback is unclear | Link rollback command or runbook |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/canary-metric-lint.git
cd canary-metric-lint
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
canary metric missing threshold none rollback unknown
```

```bash
canary-metric-lint examples/sample.txt
```

```text
# canary-metric-lint report

risk level: **high**
score: `9`
records scanned: `1`

## Findings

- **high** `missing-metric` in `line:1`: canary metric is missing
  - recommendation: choose a user-impact metric
- **medium** `missing-threshold` in `line:1`: canary threshold is unclear
  - recommendation: define stop or rollback threshold
- **low** `unknown-rollback` in `line:1`: rollback is unclear
  - recommendation: link rollback command or runbook
```

A record that passes every check looks like this:

```text
canary metric error_rate threshold 2% rollback documented
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/canary_metric_lint/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
