# Features

The [concept](../concept.md), broken down into features for this microservice. Each feature is a
**vertical slice**: endpoint, delegate, business logic and persistence, delivered end to end.

| # | Feature | Delivers | State |
|---|---|---|---|
| [F01](./F01-dispatch-task.md) | Dispatch a task to an agent | `POST /agents/{agentId}/tasks` + the Agent Registry | ✅ Implemented (issue #1) |
| [F02](./F02-task-status.md) | Check what happened to a task | `GET /tasks/{taskId}` with refresh-on-read | ❌ Not started |
| [F03](./F03-deployable-runtime.md) | A deployable, authenticated runtime | Permissions, bucket, Mongo, pipeline, auth | ❌ Not started — **blocks F01 in production and blocks building F02** |

Suggested order: **F03 → F02**. F01's code exists but cannot succeed against a real project until
F03 lands, and F02 cannot be verified without it.

## Coverage check

**Concept §3 (Features):**

| Concept section | Owned by |
|---|---|
| §3.1 `POST /agents/{agentId}/tasks` | F01 |
| §3.2 `GET /tasks/{taskId}` | F02 |
| §3.3 The Agent Registry | F01 (it is what makes the dispatch endpoint generic; it is not independently valuable) |
| §6 Constraints — permissions, secrets, Mongo, pipeline, auth | F03 |

**User stories (concept §5):**

| # | Story | Covered by |
|---|---|---|
| US-01 | Start an agent run with one HTTP call | F01 (needs F03 to work for real) |
| US-02 | Get back an id I can hold onto | F01 mints it, F02 makes it answer questions |
| US-03 | Be told immediately that a required field is missing | F01 |
| US-04 | Be told immediately that an agent doesn't exist | F01 |
| US-05 | Know whether a run is still going or finished | F02 |
| US-06 | Add a new agent without changing dispatch code | F01 (the registry) |
| US-07 | See exactly what was asked of a past run | F01 writes the Task File; F02 returns the payload |
| US-08 | Distinguish "the agent failed" from "the infrastructure failed" | **Not covered** — deferred by the concept itself, gated on OQ-01 and on the agent's `RunResult`. F02 records why. |

**Deliberately not sliced into features** (concept §8, "Not Doing"): cancel, task→many-runs
history, concurrency caps and budget enforcement, typed per-agent payloads, `/logs` and `/trace`,
streaming progress, listing tasks, a GitHub webhook trigger, an agents CRUD API, a GKE runtime
seam, and retries. Concept §9 holds the ideas for later.
