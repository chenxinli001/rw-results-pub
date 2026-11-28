# rw-results-pub

Trajectories of CLI agents (Codex, Claude Code, Antigravity CLI) on 84 simulated robot tasks from 20 benchmarks.
Each episode has a 3-hour limit and each (group, task) slot is scored once (pass@1). Attempts cut short by
platform failures were re-run; only the attempt that decided each slot's outcome is kept here.

Results as of 2026-11-25:

| group | tasks | success | fail | refused | unscored | pass@1 |
|---|---|---|---|---|---|---|
| `gpt-6.2-astra__codex` | 84 | 26 | 58 | 0 | 0 | 31.0% (26/84) |
| `fable-5.2-1m__claude-code` | 84 | 24 | 58 | 1 | 1 | 28.6% (24/84) |
| `gemini-4-neon__antigravity` | 84 | 23 | 61 | 0 | 0 | 27.4% (23/84) |
| `gemini-4-carbon__antigravity` | 84 | 21 | 63 | 0 | 0 | 25.0% (21/84) |
| `gemini-4-argon__antigravity` | 84 | 18 | 66 | 0 | 0 | 21.4% (18/84) |
| `gpt-6.2-sol__codex` | 84 | 18 | 66 | 0 | 0 | 21.4% (18/84) |
| `deepseek-v4.1-flash-1017__claude-code` | 84 | 3 | 81 | 0 | 0 | 3.6% (3/84) |
| `kimi-k3.1-pro__claude-code` | 84 | 2 | 82 | 0 | 0 | 2.4% (2/84) |
| `hy4__claude-code` | 84 | 1 | 83 | 0 | 0 | 1.2% (1/84) |
| `opus-5.5__claude-code` | 15 | 1 | 14 | 0 | 0 | 6.7% (1/15) |

`opus-5.5__claude-code` covers only the 15 RoboDojo tasks (1M-token context window).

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
  Other long base64 data becomes `<base64 sha256=… chars=…>`, encrypted reasoning becomes
  `<encrypted sha256=… chars=…>` and reasoning signatures become `<signature sha256=… chars=…>`.
- Local paths, host names, request IDs and sandbox names are replaced by placeholders such as `<repo>/`,
  `<harbor>/`, `AgentBox`, `<redacted>` and `<pod>`. A few infrastructure error messages are reworded, and one
  process listing printed by an agent is replaced by `<process list removed>`. Everything else is kept as recorded.
- BEHAVIOR-1K: no group finished any of its 10 tasks within 3 hours. The official scorer writes results only
  when an episode ends, so these slots count as failures.
- Episode videos (camera recordings of the deciding attempt) are too large for Git and are attached to the
  [Releases](../../releases) of this repository: one release per group (tag `videos-<group>`), files named
  `<task>__<file>.mp4`. [`videos.csv`](videos.csv) lists every video with its task, its place under `runs/`,
  download URL, size and SHA-256. Slots whose episode left no playable video have `has_video` = `no`.
