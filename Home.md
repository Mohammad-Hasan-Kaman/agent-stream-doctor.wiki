# agent-stream-doctor

**Diagnose why your LLM stream gave you nothing.**

`agent-stream-doctor` analyses raw OpenAI-compatible chat completion streams and tells you exactly what went wrong: empty streams, reasoning-only responses, missing `finish_reason`, malformed SSE, and truncated tool calls.

- **Current release:** [v0.2.2](https://github.com/Mohammad-Hasan-Kaman/agent-stream-doctor/releases/tag/v0.2.2)
- **Zero dependencies** — the core library is pure Python stdlib (3.9+). Only the `record` command needs `requests`, installed separately.
- **Offline-friendly** — capture a stream once, analyze it anywhere.
- **Script-friendly** — exit codes `0` (healthy), `1` (problems found), `2` (usage error), plus `--json` output for CI.

## Install

```bash
pip install git+https://github.com/Mohammad-Hasan-Kaman/agent-stream-doctor.git
```

Or from source:

```bash
git clone https://github.com/Mohammad-Hasan-Kaman/agent-stream-doctor.git
cd agent-stream-doctor
pip install -e .
```

## Quick start

Record a live stream and diagnose it:

```bash
export OPENAI_API_KEY=<redacted>

agent-stream-doctor record \
  --base-url https://api.openai.com/v1/chat/completions \
  --model gpt-4o-mini \
  --message "Hello!" \
  --out stream.txt
```

Or analyze a capture you already have:

```bash
agent-stream-doctor analyze stream.txt
```

## Wiki pages

- [[Checks]] — the 12 diagnostic checks, their severities and meanings
- [[CLI Reference]] — every `record` / `analyze` flag and the exit-code contract

## Why this exists

Failures like "the provider counted thousands of tokens but the response area stayed empty" are hard to debug because by the time you look, the response is gone. This tool captures the raw SSE text once and turns it into a precise diagnosis, so you can tell an upstream bug from your own client bug in seconds. Every finding ships with a short "why this happens / what to do" explanation.

The project is MIT-licensed. Contributions are welcome — see the repo's CONTRIBUTING.md.