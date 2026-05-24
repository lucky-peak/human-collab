# Configuration Guide

This document describes the configurable parameters for the human collaboration skill. These thresholds control when and how often the AI assistant requests human help.

## Threshold Parameters

### Time-Based Thresholds

| Parameter | Default | Description |
|-----------|---------|-------------|
| `self_investigation_min_seconds` | 300 | Minimum time (in seconds) to spend investigating before requesting help for moderate signals. Strong signals bypass this. |
| `bottleneck_time_threshold_seconds` | 900 | Time threshold for problem-solving bottleneck. If you have been stuck on a problem for this long, escalate to requesting help. |
| `single_problem_max_seconds` | 1800 | Maximum time to spend on a single problem before it becomes a mandatory help request. |

### Attempt-Based Thresholds

| Parameter | Default | Description |
|-----------|---------|-------------|
| `max_failed_approaches` | 3 | Number of distinct failed approaches before triggering a problem-solving bottleneck request. |
| `max_reread_count` | 3 | Number of times you re-read the same code section without gaining understanding before triggering a code understanding request. |

### Frequency Control

| Parameter | Default | Description |
|-----------|---------|-------------|
| `max_requests_per_task` | 3 | Maximum number of human assistance requests per task before you must demonstrate meaningful progress between requests. |
| `min_progress_between_requests` | 1 | Minimum number of concrete task steps completed between assistance requests. |
| `batch_window_seconds` | 300 | Time window for batching multiple questions. If questions arise within this window, batch them instead of asking separately. |

### Priority Behavior

| Parameter | Default | Description |
|-----------|---------|-------------|
| `p0_blocks_execution` | true | Whether P0 requests should block further task execution until resolved. |
| `p1_proceed_with_assumption` | true | Whether to proceed with a stated assumption for P1 requests while waiting for response. |
| `p2_default_approach` | "recommend" | For P2 requests: "recommend" (proceed with recommendation) or "wait" (wait for confirmation). |
| `p3_auto_proceed` | true | Whether to automatically proceed with best judgment for P3 requests. |

## Adapting Thresholds

These thresholds are starting points. Adjust based on:

- **Team size and availability**: If the human is always available and responsive, lower thresholds. If they are busy, raise them.
- **Task complexity**: For exploratory or research tasks, raise thresholds (more self-investigation is expected). For production-critical changes, lower them (errors are more costly).
- **Domain familiarity**: If you are working in a domain you have experience with (from earlier in the conversation), raise thresholds. If it is entirely new, lower them.
- **Error cost**: If implementing the wrong thing is cheap to fix, raise thresholds. If it is expensive (data migration, API changes), lower them.

## Privacy and Security Guidelines

When collecting context for assistance requests:

1. **Never include**: API keys, passwords, tokens, personal data (PII), credentials, or secrets in any code snippet or log output
2. **Sanitize**: Replace real values with placeholders in examples (e.g., `user_id: "<REDACTED>"` instead of `user_id: "12345"`)
3. **Scope minimization**: Only include the code and context directly relevant to the question
4. **File paths**: Use relative paths when possible; avoid exposing full system paths that reveal internal infrastructure
5. **Error logs**: Trim stack traces to the relevant frames; remove internal infrastructure details
6. **Data samples**: If showing data for context, use synthetic or anonymized examples, never real production data

## Workflow Integration

### IDE Integration Notes

This skill is designed to work within IDE-based AI coding assistants. The structured request format is optimized for:

- Chat panel display (markdown rendering)
- Inline code references (clickable file links)
- Notification systems (priority-based alerting)

### Request Lifecycle

```
Identify need → Self-assess → Collect context → Present request → Receive response → Apply resolution → Validate → Record learning
```

Each step should be traceable. If the human asks "why did you ask about this?", you should be able to point to the specific trigger signal and investigation steps that led to the request.

### Escalation Path

If a request is not responded to:

1. **P0**: Wait 5 minutes, then re-present with a brief summary. If still no response after 15 minutes, note that you are blocked and cannot proceed.
2. **P1**: Proceed with stated assumption after 10 minutes. Note the assumption clearly in your implementation.
3. **P2**: Proceed with recommendation after 5 minutes.
4. **P3**: Proceed immediately with best judgment.

These escalation times assume the human is actively working in the IDE. If the human appears to be away (no recent activity), do not re-prompt — simply proceed according to the priority behavior settings.
