# F01 — Dispatch a task to an agent

> **Status: implemented** (issue [#1](https://github.com/nicolasances/gale-ms-dispatcher/issues/1)).
> This file describes the target end-state, not a change. It is here so the feature set spans
> the whole concept and so later changes to dispatch have a spec to amend.

## 1. Purpose & Scope

Turns **one HTTP call into one agent run**. A caller — a human with curl, a Gale UI, or another
agent — names an agent and posts the task payload for it; the Dispatcher writes the agent's Task
File to GCS, records the task, starts one Cloud Run Job execution for it, and hands back the
`taskId` that identifies the run from then on.

The feature carries the **Agent Registry** with it: the map from a public `agentId` to the Cloud
Run Job to execute, its region, the bucket prefix its Task Files live under, and the task fields
it requires. The registry is what makes this endpoint generic — adding a second agent is a
registry row, not a code change. It is declared as a literal in the service configuration:
registering an agent is a commit and a deploy, and therefore reviewable and diffable.

Covers concept §3.1 and §3.3, and user stories US-01, US-03, US-04, US-06, US-07.

**Out of scope**:
- **Deciding that a task should exist.** No GitHub webhook, no issue-label trigger, no planner. Something else decides the task is worth an agent's time.
- **Understanding the payload.** The Dispatcher checks that the agent's required fields are present and non-blank, and interprets nothing else. It does not know what `repoURL` means and does not default `baseBranch` — defaults belong to the agent, so they live in exactly one place.
- **Orchestration**: no retries, no scheduling, no dependencies, no timeouts of the Dispatcher's own.
- **Idempotency.** No caller-supplied key; a retried POST is a new task with a new id (OQ-04).
- **Concurrency caps and budget enforcement** — rejected for v1; a looping caller can start unbounded parallel runs.
- **Waiting for the run.** The endpoint returns as soon as the execution is requested, never when it finishes.
- **Cleaning up orphan Task Files** left by a failed trigger.
- **An API for managing agents.** The registry is code; there is no agents CRUD.
- **Any runtime other than Cloud Run Jobs.**

## 2. Key Endpoints

**Summary of Endpoints:**

| Endpoint Type | Method | URL Path | Description |
|---|---|---|---|
| API | POST | `/agents/{agentId}/tasks` | Dispatches one task to one agent and returns the minted task id |

*(Effective path, under the service base path: `/dispatcher/agents/{agentId}/tasks`.)*

### Endpoint: POST /agents/{agentId}/tasks

**Description:**
Dispatches one task to the agent named by `{agentId}`. The request body **is** the task payload:
it is written to the agent's Task File verbatim, with only the minted `taskId` added. The
Dispatcher validates that the fields the agent declares as required are present and non-blank,
writes the Task File, records the task, and triggers exactly one Cloud Run Job execution with the
task id passed to the container as its `TASK_ID` override.

Request body, for `agent-coder`:

```json
{
  "repoURL": "https://github.com/nicolasances/agent-coder.git",
  "issueURL": "https://github.com/nicolasances/agent-coder/issues/3",
  "baseBranch": "main"
}
```

Response, `201`:

```json
{
  "taskId": "5f3c1e7a-…",
  "agentId": "agent-coder",
  "status": "running",
  "taskFile": "gs://{GCP_PID}-agents-data/coder/5f3c1e7a-…/task.json"
}
```

Errors:

| Code | When |
|---|---|
| `400` | The body is absent or is not a JSON object, or a field the agent requires is missing or blank. **Every** missing field is named at once, so a caller fixes them in one pass. |
| `404` | No agent is registered under `{agentId}`. |
| `500` | The Task File could not be written, or the execution could not be started. |

**Expected Use Case:**
The only write operation the service has, and the entry point for every caller in concept §1.2.
A human dispatches an `agent-coder` run against a GitHub issue without a GCP-authenticated shell
and without hand-assembling a `task.json`. A Gale UI turns a "run this" button into this call and
keeps the returned `taskId`. Another agent dispatches programmatically. The `taskId` returned here
is the input to [F02](./F02-task-status.md)'s `GET /tasks/{taskId}` — it is the *only* handle a
caller ever gets on a run.

## 4. Business Logic

**The dispatch sequence, whose ordering is load-bearing:**

1. **Resolve `{agentId}` against the Agent Registry.** Unknown agent ⇒ `404`, nothing else happens.
2. **Validate the agent's required task fields** are present and non-blank on the payload. Any missing ⇒ `400` naming all of them, nothing else happens.
3. **Mint the `taskId`** — a randomly generated UUID (decided, OQ-05). It has no sort order; `createdAt` carries that.
4. **Write the Task File** to `gs://{GCP_PID}-agents-data/{bucketPrefix}/{taskId}/task.json`, containing the caller's payload verbatim plus the minted `taskId`, with camelCase keys.
5. **Insert the Task Record** with status `starting`.
6. **Trigger one Cloud Run Job execution** of the agent's job in the agent's region, passing `TASK_ID={taskId}` as a per-execution container environment override.
7. **Update the Task Record** with the execution's resource name and status `running`.

**Rules and invariants:**

- **The Task File is written before the trigger.** The agent container resolves `TASK_ID` against GCS the moment it starts; trigger first and the Dispatcher races the container to its own input.
- **The record is inserted before the trigger.** A crash then leaves a record with no execution — visible and harmless — instead of a running, billing, invisible execution with no record.
- **The trigger is never awaited to completion.** The Cloud Run `jobs.run` call returns a long-running operation that resolves only when the *job* finishes, 5 to 30 minutes later. The execution's resource name is read off that operation as soon as the call returns, without awaiting it. This is the single easiest way to get this endpoint badly wrong.
- **The execution's resource name is captured at dispatch or never.** `jobs.run` accepts no label, annotation or caller-chosen execution name, and the executions listing offers no filter, so "find the execution whose `TASK_ID` is X" is not a query that exists. Step 7 is the only opportunity (verified against the Cloud Run Admin API v2 reference, 2026-09-06).
- **The execution name is stored, never returned.** It is a GCP resource name no caller can use. Callers get `status`.
- **A missing execution name does not fail the dispatch.** If the operation carries no readable execution name, `null` is recorded and the dispatch still succeeds — the execution was requested either way. The cost is that the run can never be re-identified.
- **The payload passes through untouched.** Only the presence and non-blankness of required fields is checked. A typo in an *optional* field (`basebranch` for `baseBranch`) sails through and silently gets the agent's default. That is the accepted price of a generic dispatcher.
- **The payload names a target, never a behaviour.** No free-form prompt field: an agent's behaviour lives in its image, and behaviour variation belongs in the registry (a different agent, a different job), not in a task field.
- **The payload is stored twice on purpose** — in the Task File (immutable audit copy) and on the Task Record (so a future listing needs no N GCS reads). Both are immutable, so the copies cannot drift.
- **One POST = one dispatch = one execution.** Never a second execution for the same task; a retry is a new task with a new id.
- **`agentId` and `bucketPrefix` are separate registry fields.** `agent-coder` hardcodes its own prefix (`coder`) as a name for that repo; the public identifier this service exposes is `agent-coder`. The registry holds both and makes the seam explicit.

**Failure modes:**

| Fails at | Result | Caller sees |
|---|---|---|
| Step 1 | Nothing happened | `404 unknown agent` |
| Step 2 | Nothing happened | `400` + every missing field name |
| Step 4 (GCS write) | Nothing started | `500`, safe to retry |
| Step 6 (trigger) | Task File and record exist; record moved to `failed_to_start` with the failure detail on it; the orphan Task File is left in place | `500`, safe to retry as a *new* task |
| Process dies between 5 and 6 | Record stuck in `starting`, no execution ever started | Task appears permanently `starting` — see OQ-07, owned by [F02](./F02-task-status.md) |
| Process dies between 6 and 7 | Execution running, record has no execution name | Task appears permanently `starting` while the agent works, and the execution can never be re-identified |

An orphan Task File costs nothing and is never garbage-collected: it is an immutable record of
something that was asked and never ran.

## 5. Technical Decisions

| # | Decision | Rationale |
|---|---|---|
| 1 | The Agent Registry is a literal in the service configuration, not a database table or an API | Registering an agent becomes a commit and a deploy — reviewable and diffable — and no CRUD API has to exist. A DB-backed registry without an API is worse than a literal; with an API it is a feature nobody asked for. |
| 2 | The payload is passed through untyped, validated only against the agent's declared required-field list | Typed per-agent payloads would give better errors, but every new agent would become a code change, defeating the registry. This is the compromise. |
| 3 | The Task File is written, and the record inserted, *before* the execution is triggered | Both orderings invert a dangerous failure into a harmless one: the container cannot outrun its own input, and a crash cannot leave a billing execution invisible. |
| 4 | The trigger's long-running operation is fired and read, never awaited | Awaiting it blocks for the whole agent run (5–30 min). Only the execution name is needed, and it is on the operation immediately. |
| 5 | `taskId` is a random UUID (OQ-05) | No dependency, and `createdAt` carries the sort order a UUID lacks. A ULID-style prefix would make ids sortable and greppable in GCS listings; that is the change to make if listing by id ever becomes a real workflow, and it is breaking for ids already minted. |
| 6 | The execution's resource name is stored on the record but absent from every response | It is the only way to reach the execution later, and it is a GCP detail no caller can use. |
| 7 | Validation is duplicated here and in the agent | The agent must still validate, because a Task File can be written by hand. Duplicating it here turns a wasted container start into a `400`. |
| 8 | The agents-data bucket name is derived from the project id rather than configured separately | One fewer variable to keep in sync, at the cost of a naming convention the bucket must follow. |

## 6. Success Criteria

| # | Criterion | Notes |
|---|---|---|
| 1 | `POST /dispatcher/agents/agent-coder/tasks` with a valid body returns `201` with `taskId`, `agentId`, `status` and the full `gs://` Task File path | US-01, US-02 |
| 2 | The Task File exists at `{bucketPrefix}/{taskId}/task.json` and contains the caller's body verbatim plus the `taskId`, and nothing else | US-07 |
| 3 | Exactly one Cloud Run Job execution is started, with `TASK_ID` equal to the returned `taskId` | The three strings — Task File `taskId`, GCS folder name, `TASK_ID` override — always agree |
| 4 | A Task Record exists carrying `taskId`, `agentId`, the execution name, `status: running`, the Task File path, the payload and `createdAt` | Makes [F02](./F02-task-status.md) resolvable from a bare `taskId` |
| 5 | A body missing one or more required fields returns `400` naming **all** of them, and writes nothing to GCS or Mongo | US-03 |
| 6 | An unknown `{agentId}` returns `404` and writes nothing | US-04 |
| 7 | The response arrives in seconds, not minutes — the endpoint never waits for the agent run | The regression this most needs protecting against |
| 8 | A trigger failure leaves the record in `failed_to_start` with the failure detail, and returns `500` | The Task File is deliberately left behind |
| 9 | Adding a registry row for a second agent makes it dispatchable with no other code change | US-06; untested until a second agent exists |

## 7. Open Questions

| # | Question | Notes |
|---|---|---|
| 1 | (OQ-04) Should an optional caller-supplied idempotency key be honoured? | A network timeout on POST where the execution *did* start leaves the caller unable to tell, and its natural response is to retry — paying twice. Deferred, not rejected. |
| 2 | (OQ-12) `repoURL` and `issueURL` can name different repositories — who catches that? | Answered by `agent-coder` #5: nobody, by decision. The mismatch self-diagnoses inside the container, but likely reports as an agent failure rather than as bad input. Cheap to revisit — a host/path string comparison, no GitHub call. |
| 3 | (OQ-10) Should the Dispatcher validate that the repo exists / is pushable? | No, in v1. It would need a GitHub token and would duplicate the agent's own git handling. Consequence: a bad `repoURL` costs a container start. |
| 4 | The registry's `requiredTaskFields` for `agent-coder` tracks `agent-coder` issue #5, which replaces the free-form `prompt` with `issueURL` | Until #5 is released, the deployed container still expects `prompt` and a dispatched run will fail inside the container. This is a release-ordering dependency, not a design question. |
| 5 | (OQ-03) What authenticates a caller? | Owned by [F03](./F03-deployable-runtime.md), but it is *this* endpoint that commits $1–20 of tokens per call. |
