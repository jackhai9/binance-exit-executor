---
name: verify
description: End-to-end verification checklist for binance-exit-executor changes (pyright type check, pytest suite, risk/stop/ws targeted tests, and diff/secret hygiene). Run before claiming any edit ready.
---

# binance-exit-executor End-to-End Verification

Run from `/Users/lizhenhai/Projects/binance-exit-executor`:

## 1. Static Type Check

```bash
uv run pyright src/
```

## 2. Unit & Integration Tests

Run targeted suites while iterating, then run the full suite:

```bash
uv run pytest -q
```

Targeted entrypoints by area:
- Execution engine: `uv run pytest tests/test_execution.py -q`
- Exchange adapter: `uv run pytest tests/test_exchange.py -q`
- Risk & protective stop: `uv run pytest tests/test_risk_manager.py tests/test_protective_stop.py -q`
- WebSocket streams: `uv run pytest tests/test_ws_market.py tests/test_ws_user_data.py -q`
- Configuration: `uv run pytest tests/test_config.py -q`

## 3. Diff & Live Safety Gate

```bash
git diff --check
git status --short
```

- Confirm no `.env`, credentials, or generated `logs/` files are staged.
- For release tags, also verify `docs/release.md` gates pass.
