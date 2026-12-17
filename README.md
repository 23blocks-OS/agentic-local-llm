# agentic-local-llm

Claude Code skill and small CLI for using a local AI model, through an OpenAI-style gateway, for cheap, private, simple jobs: `local-llm status | ask | vision | classify | extract | summarize | tools | report`.

- **Install:** `scripts/install.sh` (copies the skill to `~/.claude/skills/agentic-local-llm`, links `local-llm` into `~/.local/bin`). `scripts/install.sh --uninstall` removes it. Safe to run twice.
- **Configure:** set `LOCAL_AI_GATEWAY_URL` to your gateway, store the key with `aim-secret set LOCAL_AI_GATEWAY_KEY`. Then `local-llm status`.
- **What the gateway must offer:** [reference/gateway.md](reference/gateway.md).
- **What works:** all seven commands against live gateways (a 50-case test on three setups) and a fake one in the tests; exit codes for no address, no key, bad key, too long input, busy, unreachable; installs on Python 3.8 to 3.14, twice, from paths with spaces, with `bash` or `sh`.
- **Usage report:** every call adds a line (no prompt, answer or key) to a log on the machine; `local-llm report` shows who used the local model, for what, how often, how many answers were unusable, and an optional paid-cost estimate. Agents label calls with `--task` and `--replaces`. The same report reads a gateway's own log to cover every agent in one place. Details in SKILL.md.
- **Tests:** `python3 -m unittest discover -s tests` (stdlib only, no network needed).
- **What doesn't:** the CLI does not stream. A small local model forces a label unless you include `other`, and any model may skip a tool call.
- **Next:** a harder test set (long inputs, noisy text, multi-step tools).

MIT license.
