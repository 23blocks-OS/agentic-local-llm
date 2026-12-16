# Changelog

## 0.2.1 (2026-12-16)
- New `tools` command: the model proposes tool calls from your tool list; nothing is executed. `--require`, `--messages`.
- `extract` always returns strings copied as written (or null); the same output from any model (found in a 50-case test: one model returned `59.9` for `59.90`).
- `install.sh` re-runs itself under bash when started with `sh`.
- `--retries N` and `LOCAL_AI_MAX_WAIT`: more tries when the gateway is busy or rate limited.
- Tests: `python3 -m unittest discover -s tests` (fake gateway, 26 tests).
- Docs: tool calls are not guaranteed, rate-limit planning, thinking models in `reference/gateway.md`.

## 0.2.0 (2026-12-13)
- No default gateway address: `LOCAL_AI_GATEWAY_URL` is required, and `status` reports it.
- `scripts/install.sh`: idempotent install, `local-llm` on the PATH, checks python3, tells the person how to store the key (never asks for it, never prints it), `--uninstall`.
- Wrapper follows symlinks so it works from `~/.local/bin`.
- `vision` answers briefly unless `--detailed`.
- Site-specific admin notes and measurements removed; generic `reference/gateway.md` added.
- `SKILL.md` shortened to what a model does not already know.

## 0.1.0 (2026-12-13)
- First version: `local-llm` CLI (status, ask, vision, classify, extract, summarize).
