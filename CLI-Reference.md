# CLI Reference

Two subcommands: `record` (call an endpoint, save the raw stream, diagnose it) and `analyze` (diagnose a saved capture offline).

## Exit codes

| Code | Meaning |
|---|---|
| `0` | The stream is healthy |
| `1` | Problems were found in the stream (a successful diagnosis) |
| `2` | Usage or request error (bad arguments, unreadable file, failed request) |

The CLI never prints a traceback; errors are one line on stderr.

## `record`

```bash
agent-stream-doctor record --base-url <url> --model <name> [options]
```

| Flag | Required | Notes |
|---|---|---|
| `--base-url` | yes | Full URL of the `/chat/completions` endpoint |
| `--model` | yes | Model name to request |
| `--message` | no | A single user message to send |
| `--messages-file` | no | JSON file with a full `messages` array (alternative to `--message`) |
| `--api-key` | no | Bearer <redacted>; or set the `OPENAI_API_KEY` environment variable |
| `--timeout` | no | Seconds, must be positive (default `300`) |
| `--out` | no | Where to save the raw SSE text (default `stream.txt`) |
| `--save-report` | no | Also write the JSON report to this path |
| `--json` | no | Machine-readable report output |

The raw response bytes are saved verbatim, so non-ASCII streams (for example Persian text) are captured byte-for-byte even when the server sends no charset.

## `analyze`

```bash
agent-stream-doctor analyze <file> [--json]
```

| Argument | Notes |
|---|---|
| `file` | Raw SSE text captured from a stream |
| `--json` | Machine-readable report output |

Captures containing invalid UTF-8 bytes are read with replacement characters and diagnosed, not refused.

## Library use

```python
from agent_stream_doctor import diagnose

with open("stream.txt", encoding="utf-8") as f:
    report = diagnose(f.read())

if not report.healthy:
    for finding in report.findings:
        print(f"[{finding.severity.value}] {finding.check_id}: {finding.message}")
```
