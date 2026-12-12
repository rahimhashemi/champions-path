# Contributing

Bug reports, reproducibility improvements and focused model changes are welcome. Open an issue before substantial changes to the forecasting model or data contracts.

## Development

Use Python 3.11 or newer in a virtual environment:

```sh
python -m pip install -e ".[dev]"
python -m pytest -q
```

For model changes, reproduce `champions-path backtest` and report baseline comparisons, input provenance, seed and validation scope. Do not tune against the held-out validation season. Do not fabricate missing data or commit credentials.

## Pull requests

Keep changes focused, add regression tests, update relevant documentation and explain assumptions and limitations. Report the commands actually run and any failures. Changes to historical data must include provenance and redistribution rights.

See the [README](README.md) for the architecture and known limitations.
