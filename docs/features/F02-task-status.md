# F02 — Check what happened to a task

## 1. Purpose & Scope

Answers the question a caller has the moment [F01](./F01-dispatch-task.md) hands back a `taskId`:
**is it still going, and how did it end?** Reads the Task Record; if the task is not in a terminal
status, refreshes it against the Cloud Run Executions API, persists the refreshed status, and
returns it.

This is what makes the `taskId` worth holding onto, and it is the reason this service keeps state
at all. Without it, "what happened to that run?" has no answer outside the GCP console, and no
answer at all once Cloud Run's execution retention window closes.

Covers concept §3.2, and user stories US-02 and US-05.

**Out of scope**:
- **Listing tasks.** `GET /agents/{agentId}/tasks` is what a UI needs first, and v1 does not have it. Called out honestly rather than pretended away: the UI caller is not fully served by v1.
- **Cancelling a run.** No `DELETE /tasks/{taskId}` in v1. The escape hatch for a looping agent is `gcloud` or the console.
- **Telling "the agent gave up" from "the infrastructure failed."** The `20`-vs-`30` distinction is the most valuable thing this endpoint could report and v1 cannot report it — see the business logic below and OQ-01/OQ-14.
- **Logs, traces and streaming progress.** Gated on the agent, not on us: the trace file is uploaded only after the agent subprocess exits, so a trace endpoint would 404 for the entire 5–30 minutes anyone actually wants it, then return a wall of raw stdout.
- **Reading the agent's `RunResult` / `task-output.json`.** It does not exist on the agent side yet. When it does, this endpoint gains `prUrl`, `tokenUsage` and the rest — that is the real plan, and Cloud Run's execution state is the stopgap.
- **Pushed status updates via Eventarc/Pub-Sub.** Pull for v1 (OQ-02).
- **Returning GCP resource names.** The execution name stays internal.

## 2. Key Endpoints

**Summary of Endpoints:**

| Endpoint Type | Method | URL Path | Description |
|---|---|---|---|
| API | GET | `/tasks/{taskId}` | Returns the current status of one dispatched task, refreshing it from Cloud Run when non-terminal |

*(Effective path: `/dispatcher/tasks/{taskId}`.)*

### Endpoint: GET /tasks/{taskId}

**Description:**
Returns the task's record as the caller's view of it: what was asked, what agent got it, where it
stands, and when it started and ended. If the stored status is non-terminal, the endpoint first
refreshes it from the Cloud Run Executions API and persists the result, so the answer is current
rather than last-known.

Response, `200`:

```json
{
  "taskId": "5f3c1e7a-…",
  "agentId": "agent-coder",
  "status": "succeeded",
  "exitCode": 0,
  "payload": { "repoURL": "…", "issueURL": "…", "baseBranch": "main" },
  "createdAt": "2026-09-06T10:00:00Z",
  "endedAt": "2026-09-06T10:12:41Z"
}
```

Errors:

| Code | When |
|---|---|
| `404` | No task carries that id. Honest and cheap; the Dispatcher does not go looking in GCS for tasks it never dispatched (OQ-08). |
| `500` | The record could not be read. |

Note the path carries **no `agentId`** — that works only because the Task Record indexes it. It is
the single thing the Mongo index buys that GCS alone could not: `gs://…/{bucketPrefix}/{taskId}/…`
cannot be located from a bare `taskId`.

**Expected Use Case:**
A human polls it after dispatching with curl, to decide whether to keep waiting. A script polls it
to know when to move on. A Gale UI reads it to render a task's state, and later — once listing
exists — to render a list of them. It is the second half of US-02: an id is only worth having if
something will answer questions about it.

## 4. Business Logic

**The read sequence:**

1. **Find the Task Record by `taskId`.** Not found ⇒ `404`.
2. **If the stored status is terminal** (`succeeded`, `failed`, `cancelled`, `failed_to_start`), return it as stored. No Cloud Run call.
3. **If the status is non-terminal and the record carries an execution name**, read that execution from the Cloud Run Executions API and derive the current status from it.
4. **If the derived status differs from the stored one**, persist it — along with `updatedAt`, and `endedAt` when a terminal status is observed for the first time — before returning.
5. **If the status is non-terminal and the execution name is `null`**, there is nothing to refresh against; return the stored status. This is the OQ-07 wart below.

**Rules and invariants:**

- **Status is a stored field, never a value computed inside the read path.** The refresh writes it; the response reads it. This is what allows a Pub/Sub or Eventarc handler to become the writer later (OQ-02) without rewriting the read path.
- **The refresh is best-effort.** A failing Cloud Run call must not turn a perfectly good record into a `500`: return the last known status rather than nothing. The status is stale, not wrong.
- **Terminal statuses are never re-derived.** Once terminal, the record is the answer — which also means the task survives Cloud Run's bounded execution retention. Once an execution ages out, the record is the only trace left.
- **`endedAt` is written once**, when a terminal status is first observed, and never moved afterwards.
- **The execution name never appears in the response.** It is stored solely so the execution stays reachable.
- **`exitCode` is `null` unless it is cheaply readable.** See the fidelity note below; `null` means "not known", never "zero".
- **The payload is returned from the record, not fetched from GCS.** The two copies are immutable and cannot drift; GCS remains the audit copy.

**Deriving a status from an execution** *(concept §3.2 and OQ-01, partly verified 2026-09-06:
the Execution resource exposes `runningCount` / `succeededCount` / `failedCount` /
`cancelledCount` and `conditions`, and no per-task exit code)*:

| Observed | Status |
|---|---|
| The execution reports a succeeded task | `succeeded` |
| The execution reports a failed task, with no retries left | `failed` |
| The execution reports a cancelled task, or is in a cancelled state | `cancelled` |
| The execution reports a running task and nothing terminal | `running` |
| The execution cannot be read, or reports nothing conclusive | leave the stored status untouched |

**The exact field-to-status mapping must be confirmed against Google's Cloud Run Admin API v2
reference during implementation, not asserted from this table.** The table states the intent; the
counts-and-conditions semantics (a partly-failed execution with retries still pending, in
particular) are the detail to verify.

**What this endpoint can honestly say — and what it cannot.** The agent's exit code taxonomy
separates outcomes that demand opposite responses: `20` (the agent could not solve it — do not
retry) versus `30` (infrastructure failed — do retry). That distinction is the most valuable thing
this endpoint could return, and **v1 cannot return it**: the execution resource carries no
per-attempt exit code. So v1 commits only to `running` / `succeeded` / `failed` / `cancelled`
derived from execution state, plus an `exitCode` populated *if* it turns out to be cheaply readable
and `null` otherwise. And even once the agent writes its result file, the distinction may stay
blurred — `agent-coder` #5 moved branch, commit, push and PR into the agent turn, so a rejected
push is liable to surface as an agent failure (OQ-14). This caps what this endpoint can ever
promise, and it is not this service's decision to fix.

## 5. Technical Decisions

| # | Decision | Rationale |
|---|---|---|
| 1 | Refresh on read (pull), not pushed state changes | Pushed updates via Eventarc/Pub-Sub are the better design *the day a UI lists fifty tasks and triggers fifty Cloud Run calls*. They are not the better design today. The door is open — the event-handler convention and the Pub/Sub dependency already exist (OQ-02). |
| 2 | `status` is stored, not computed | The one design constraint the pull-now/push-later choice imposes: swapping to push must not mean rewriting the read path. |
| 3 | Terminal statuses short-circuit the Cloud Run call | Saves an API call per read, and makes the record authoritative after Cloud Run's retention window closes. |
| 4 | A failed refresh degrades to the stored status rather than to an error | A stale answer is far more useful than no answer, and the caller cannot act on a `500` here. |
| 5 | The execution is looked up by the name captured at dispatch, never searched for | `jobs.run` accepts no label or caller-chosen name and the executions listing offers no filter, so there is no alternative. The job's `latestCreatedExecution` is a single reference per job and is wrong the moment two tasks are dispatched close together — a debugging aid, not a substitute. |
| 6 | Unknown `taskId` is a plain `404`; GCS is not consulted (OQ-08) | Checking GCS would find tasks dispatched outside this service, which arguably should not exist. |
| 7 | `exitCode` is in the response shape from day one even though it will usually be `null` | The field's meaning is fixed now, so adding fidelity later (the agent's result file) is not a breaking change to the contract. |

## 6. Success Criteria

| # | Criterion | Notes |
|---|---|---|
| 1 | `GET /dispatcher/tasks/{taskId}` for a just-dispatched task returns `200` with `status` reflecting the live execution | US-05 |
| 2 | A task whose execution has finished successfully reports `succeeded`, with `endedAt` set | |
| 3 | A task whose execution failed reports `failed`, with `endedAt` set | Conflates "agent gave up" with "clone failed" — known and accepted (OQ-01) |
| 4 | The refreshed status is **persisted**: a second read of a finished task returns the same result without calling Cloud Run again | Proves status is stored, not computed |
| 5 | The response never contains the execution name or any other GCP resource name | |
| 6 | The response carries the payload exactly as it was posted | US-07, without a GCS read |
| 7 | An unknown `taskId` returns `404` | |
| 8 | A Cloud Run API failure during refresh still returns `200` with the last known status | |
| 9 | A task left in `failed_to_start` returns that status and triggers no Cloud Run call | |

## 7. Open Questions

| # | Question | Notes |
|---|---|---|
| 1 | (OQ-01) Can a run's **exit code** be read from Cloud Run at all? | Partly answered: the Execution resource exposes only the four counts and its conditions — no per-attempt exit code. Still to check: whether the executions *tasks* sub-resource carries an attempt result with an exit code. If it does not, `exitCode` stays `null` until the agent writes its result file. **This must be checked against Google's primary API reference before the response model is fixed.** |
| 2 | (OQ-07) How is a record stuck in `starting` with no execution name ever resolved? | Nothing distinguishes it from a task whose execution simply has not been observed running yet, and with no execution name there is no handle to check. Options: a staleness rule (`starting` and older than N minutes ⇒ `failed_to_start`), or leave it and let it be visibly wrong. **Unresolved — pick one during implementation.** |
| 3 | (OQ-02) When does the refresh move from pull to pushed events? | When a UI listing makes the N+1 hurt. Nothing to build now; the stored-status decision is what keeps the option cheap. |
| 4 | (OQ-14) Will `20` (agent failed) ever be distinguishable from `30` (infra failed)? | With git operations inside the agent turn, probably not without a post-condition check on the agent side. Caps what this endpoint can promise even after the agent's result file exists. Not this service's decision. |
| 5 | Should a partly-failed execution with retries still pending report `running` or `failed`? | Depends on the counts semantics in criterion OQ-01's verification. Reporting `failed` early and then having it "un-fail" would break the terminal-is-final invariant, so the safe default is `running` until the execution itself is done. |
