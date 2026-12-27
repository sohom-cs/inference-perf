# Enhancement Proposal: Session Reports for Agentic Workloads

| Field | Value |
| :--- | :--- |
| **Status** | Provisional |
| **Tracking Issue** | [#1257](https://github.com/kubernetes-sigs/inference-perf/issues/1257). This is Phase 4 of the proposal in #1258 |
| **Affected Packages** | `inference_perf/datagen/replay/`, `inference_perf/apis/`, `inference_perf/reportgen/` |
| **Compatibility** | Additive. No existing report field changes its name, type or meaning |

## 1. Summary

An agent session is a chain of model calls with tool waits between them. The proposal for emerging workloads (#1258) adds profiles with waits of 10 to 60 seconds, because these waits decide whether a KV cache survives. The reports can't show that yet. This proposal adds the fields that a reader needs to explain an agent run from its files alone.

## 2. What a report can't answer today

| Question | Today | Proposed |
| :--- | :--- | :--- |
| Where did a session's time go? | `session_duration_sec` includes the tool waits | `session_time` (3.1) |
| Did the session wait as configured? | The replay sleeps each wait and logs it at debug level. A wait that `max_wait_ms` cuts looks like any other | `tool_waits` (3.1) |
| Is a turn slower after a long wait? | One TTFT distribution for all requests | `resumed_turns` (3.2) |
| How much cache survived the wait? | One hit rate per run and one per session | `cache_reuse_by_wait` (3.2) |
| Which cache tier served the tokens? | Only the total | #1313 |
| How many samples are behind a percentile? | Not reported | `count` (#1316) |
| Why did the stage stop? | `status` and the durations in `stage_metadata` | Stop reason and the condition's values (#1266) |
| How many sessions per second succeeded? | `sessions_per_second` counts failed sessions too | `sessions_succeeded_per_second` (3.3) |
| Do warmup sessions distort the numbers? | They count like all others | Warmup stages that the reports leave out (#1303) |

## 3. Design

### 3.1 Time and waits of a session

Three numbers per session add up to `duration_sec`:

- `inference_sec`: at least one request of the session is in flight. Parallel branches count once.
- `tool_wait_sec`: no request is in flight, and at least one event sleeps its wait.
- `client_sec`: the rest, for example a ready event that waits for a free worker. If it is large, the load generator was the bottleneck, not the server.

`session_time` in the session report has the distribution of each. Sessions cut short at the stage boundary are left out, as they are for `session_duration_sec`.

The replay already knows both inputs. `wait_for_predecessors_and_substitute` sleeps the wait, so the request can carry its length, and whether `max_wait_ms` cut it. `tool_waits` sums that up: `count`, `capped`, and the distribution in seconds.

### 3.2 Turns after a wait

`resumed_turns` groups the turns that have a predecessor by the wait before them: `<1s`, `1-5s`, `5-15s`, `15-60s` and `>=60s`. Each group has `requests` and the TTFT distribution.

`cache_reuse_by_wait` uses the same groups. It says how much of the previous turn, its prompt and its output, the server still had in its cache. The share of this turn's prompt would not do, because a long new tool result lowers it without any eviction.

The groups are fixed, because reports of two runs must be comparable.

### 3.3 Sessions that succeeded

`sessions_per_second` stays as it is. `sessions_succeeded_per_second` leaves failed sessions out, for profiles that isolate failing branches.

### 3.4 Example

One stage of 40 sessions, numbers made up:

```json
{
  "stage_metadata": {"stage_id": 1, "status": "COMPLETED", "stop_reason": "stop_condition"},
  "num_sessions": 40,
  "sessions_per_second": 0.31,
  "sessions_succeeded_per_second": 0.29,
  "session_duration_sec": {"count": 40, "mean": 96.0, "median": 91.2, "p90": 141.7},
  "session_time": {
    "inference_sec": {"count": 40, "mean": 38.4, "median": 36.0, "p90": 58.1},
    "tool_wait_sec": {"count": 40, "mean": 57.1, "median": 54.6, "p90": 88.0},
    "client_sec": {"count": 40, "mean": 0.5, "median": 0.2, "p90": 1.4}
  },
  "tool_waits": {"count": 312, "capped": 104, "seconds": {"mean": 7.3, "median": 4.1, "max": 15.0}},
  "resumed_turns": [
    {"wait": "1-5s", "requests": 208, "time_to_first_token": {"count": 208, "median": 0.31, "p90": 0.52}},
    {"wait": "15-60s", "requests": 104, "time_to_first_token": {"count": 104, "median": 1.94, "p90": 3.80}}
  ]
}
```

The reader sees that the server worked for 40% of the session time, that a third of the waits were cut at 15 s, and that the first token after a long wait takes about six times as long.

## 4. Later, with their own change

- **Attempts.** Once `attempts_per_session` exists (#1258, Phase 2): how long the last attempt of a group runs after the median one. A training step waits for that one.
- **Subagents.** One row per `request_session_id` in the per-session report, with the enclosing session.
- **Queue time in the engine.** vLLM can send its own queue time and TTFT with each response. With them a slow first token after a wait is either queueing or prefill.
- **Unique images per second.** It needs an identity for each image, which belongs to the multimodal part of Phase 2.

## 5. Benchmark Report

`results.session_performance` in BR0.2 stays as it is. Fields without a place in that schema stay in the native reports until its next version has one.

## 6. Testing

- Unit tests with a hand-made session: two parallel branches, one wait, one request that starts late. The three times must add up to the duration.
- An end-to-end run against a fake server with known latencies and waits.
- A run without sessions writes the same files as before.

## 7. Rollout

| Step | Content | Depends on |
| :--- | :--- | :--- |
| Open now | #1303, #1313, #1316, #1266 | nothing |
| 1 | `cache_reuse_by_wait` (written, with an end-to-end test) | nothing |
| 2 | Wait length on the request, `session_time`, `tool_waits` | nothing |
| 3 | `resumed_turns` | step 2 |
| 4 | `sessions_succeeded_per_second` | nothing |
| 5 | Attempts and subagents | Phase 2 of #1258 |

Each step is one small PR with its tests.

## 8. Alternatives considered

1. **Add up request latencies instead of merging intervals.** Parallel branches would count twice, and the parts would no longer add up to the duration.
2. **Compute the split from the per-request report afterwards.** That file has no waits, and it is off by default.
3. **Groups from the config.** Two reports could then not be compared without their configs.

## 9. Open questions

1. Should the subagents of a session count into its `inference_sec`? This proposal says yes, because the user waits for them.
2. Is `client_sec` worth its own number, or should a warning say when it is above a few percent?
