# Changelog

## 0.2.0 (2026-12-13)
- No default gateway address: `LOCAL_AI_GATEWAY_URL` is required, and `status` reports it.
- `scripts/install.sh`: idempotent install, `local-llm` on the PATH, checks python3, tells the person how to store the key (never asks for it, never prints it), `--uninstall`.
- Wrapper follows symlinks so it works from `~/.local/bin`.
- `vision` answers briefly unless `--detailed`.
- Site-specific admin notes and measurements removed; generic `reference/gateway.md` added.
- `SKILL.md` shortened to what a model does not already know.

## 0.1.0 (2026-12-13)
- First version: `local-llm` CLI (status, ask, vision, classify, extract, summarize).
