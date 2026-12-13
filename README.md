# agentic-local-llm

Claude Code skill and small CLI for using a local AI model, through an OpenAI-style gateway, for cheap, private, simple jobs: `local-llm status | ask | vision | classify | extract | summarize`.

- **Install:** `scripts/install.sh` (copies the skill to `~/.claude/skills/agentic-local-llm`, links `local-llm` into `~/.local/bin`). `scripts/install.sh --uninstall` removes it. Safe to run twice.
- **Configure:** set `LOCAL_AI_GATEWAY_URL` to your gateway, store the key with `aim-secret set LOCAL_AI_GATEWAY_KEY`. Then `local-llm status`.
- **What the gateway must offer:** [reference/gateway.md](reference/gateway.md).
- **What works:** all six commands against a live gateway; exit codes for no address, no key, bad key, too long input, busy, unreachable.
- **What doesn't:** the CLI does not stream, and there is no automated test suite yet. A small local model forces a label unless you include `other`.
- **Next:** unit tests with a fake gateway.

MIT license.
