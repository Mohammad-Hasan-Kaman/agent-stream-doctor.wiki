# Checks

`agent-stream-doctor` runs 12 checks over a captured stream. Every finding has a severity and a short explanation of why it happens and what to do about it.

| Check | Severity | Meaning |
|---|---|---|
| `empty-stream` | error | Server closed without sending any data |
| `reasoning-only-response` | error | Reasoning content arrived, final answer never did |
| `empty-content-stream` | error | Stream ended normally but every content delta was empty |
| `missing-finish-reason` | error | No chunk ever terminated the choice properly |
| `inconsistent-finish-reason` | warning | Multiple distinct finish_reasons — merged/replayed streams |
| `malformed-sse-line` | error | Lines that do not follow the SSE format |
| `invalid-json-payload` | error | `data:` payloads that are not valid JSON |
| `data-after-done` | warning | Chunks sent after the `[DONE]` sentinel |
| `stream-ended-without-done` | warning | Stream ended without `[DONE]` — some clients hang forever |
| `incomplete-tool-call` | error | Tool-call deltas arrived but never finished |
| `unparseable-tool-arguments` | error | Concatenated arguments are not valid JSON |
| `role-not-announced` | info | No `delta.role` — harmless for most clients |

Notes:

- Reasoning content is recognised across common vendor shapes: `delta.reasoning_content`, `delta.reasoning`, and `delta.thinking`.
- Content delivered as a list of parts is counted, and payloads that are valid JSON but not objects are flagged rather than silently ignored.
- The parser is deliberately tolerant: malformed input becomes findings, never exceptions. Deeply nested payloads, non-string `finish_reason` values and similar edge cases are reported, not crashed on.
- A completed tool call is a healthy outcome — it does not trigger `empty-content-stream`.
