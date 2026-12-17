# teardrop-cli

Official CLI for [Teardrop](https://teardrop.dev), the crypto-native AI agent platform. Publish and manage org webhook tools, run agents that discover them, and automate prompts from your terminal.

Requires Python 3.11+.

```bash
pip install teardrop-cli
teardrop quickstart    # guided sign-in, LLM setup, first run or tool scaffold
```

## Authenticate

```bash
teardrop auth signup --email you@example.com --org-name acme
teardrop auth login --siwe --generate-wallet
teardrop auth login --email you@example.com
teardrop auth login --token <jwt>
teardrop auth status
```

Private keys are stored in the OS keyring only with `--save-key`; plaintext keyring backends are refused. Invites, logout, env-var precedence, and machine-to-machine credentials are in the full reference.

## Tools

```bash
teardrop tools init my_scraper          # writes ./tool.json
# edit tool.json: webhook_url, schema, price
teardrop tools probe --from-file tool.json
teardrop tools publish --from-file tool.json
```

`teardrop tools publish` also runs an interactive wizard. Names match `^[a-z][a-z0-9_]*$` and are at most 64 chars. Prices are atomic USDC (6 decimals), so `5000` is $0.005 per call. Also available: `list`, `info`, `update`, `pause`, `delete`, `probe`.

## Agents

```bash
teardrop run "What is the current ETH gas price?" --json --no-stream
teardrop chat "Follow up on that"
teardrop agent-tools list
```

`run` is one-shot and script-friendly; `chat` reuses a thread stored in `~/.teardrop/config.toml`, and `--new` starts fresh. Both accept `--context`, `--exclude`, `--policy-file`, `--estimate-cost`, `--with-ui`, and `--no-stream`. Streaming renders Markdown live with inline tool calls and ends with a token and cost summary; UI data is off unless `--with-ui`.

## Automate

```bash
teardrop schedules create --name hourly --prompt "Summarize incidents" --interval-seconds 3600
teardrop event-triggers create --name inbound --prompt "Process this payload"
```

Inspect runs with `teardrop schedules runs <id>` or `teardrop event-triggers runs <id>`. Creating or rotating an event trigger prints its signing secret once, so store it immediately.

## LLM and credits

```bash
teardrop llm-config byok                 # wizard; --byok-key - reads from stdin
teardrop llm-config set --provider anthropic --model claude-sonnet-4-6 --routing quality
```

BYOK organizations pay their provider directly but still need platform credits or x402 for orchestration, and their configured model bypasses smart routing. Others use shared provider keys, with credits covering token costs and platform fees. Check credits with `teardrop balance` and `teardrop balance credit-history`.

## Reference

- [Full CLI reference](docs/cli-reference.md)
- [End-to-end test guide](tests/e2e/README.md)
- [teardrop.dev](https://teardrop.dev)

MIT. See [LICENSE](LICENSE).
