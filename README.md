# rw-results-pub

Trajectories of CLI agents (Codex, Claude Code, Antigravity CLI) on 84 simulated robot tasks from 20 benchmarks.
Each episode has a 3-hour limit and each (group, task) slot is scored once (pass@1). Attempts cut short by
platform failures were re-run; only the attempt that decided each slot's outcome is kept here.

Results as of 2026-11-25:

| group | tasks | success | fail | pass@1 |
|---|---|---|---|---|
| `gpt-6.2-astra__codex` | 84 | 26 | 58 | 31.0% (26/84) |

[`slots.csv`](slots.csv) lists every slot: outcome, final reason, deciding attempt, number of attempts,
source run, trajectory folder, and whether the episode has a video.

## Layout

```
runs/<group>/<task>/
  result.json, config.json, trial.log    trial record (exception.txt when the trial raised)
  verifier/                              reward.txt, episode-summary.json, test-stdout.txt
  episode/env-service.jsonl.gz           environment side: tool calls, results, turn start/end
  agent/rw/agent-runtime-summary.json    usage, turns, end state, duration
  agent/rw/cli-agent/
    agent.stream.jsonl.gz                the CLI's event stream: reasoning, tool calls, tool results, retries
    requests.jsonl.gz                    one line per model request: status, latency, tokens, errors
    request-NNNN.skeleton.json           full structure of sampled requests (1, 2, 3, 50, 100, ...)
    bridge.jsonl.gz, agent.stderr.log
```

## Notes

- Camera images sent to the model are replaced by `<image sha256=… bytes=…>` (digest and size of the original).
  Other long base64 data becomes `<base64 sha256=… chars=…>` and encrypted reasoning becomes
  `<encrypted sha256=… chars=…>`. Everything else is kept as recorded.
- Local paths, host names, request IDs and sandbox names are replaced by placeholders such as `<repo>/`,
  `<harbor>/`, `AgentBox`, `<redacted>` and `<pod>`.
- BEHAVIOR-1K: no group finished any of its 10 tasks within 3 hours. The official scorer writes results only
  when an episode ends, so these slots count as failures.
- Episode videos are not included yet.
