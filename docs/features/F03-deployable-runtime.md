# F03 — A deployable, authenticated runtime

## 1. Purpose & Scope

The foundation feature: everything that has to be true of the *environment* before
[F01](./F01-dispatch-task.md) can start a single execution or [F02](./F02-task-status.md) can read
a single status. Today none of it is true — the infrastructure in this repo is still template
boilerplate, and the service account it describes cannot start a Cloud Run Job, cannot read
execution state, and has no database to write to. The dispatch code exists and is untestable
end-to-end because of it.

This feature makes the service **deployable and safe to expose**: the right permissions, the
storage and secrets it depends on, a working pipeline, and an answer to who is allowed to call it.

It carries no endpoint of its own on purpose — it is the runtime the other two features run on.
It is nonetheless the highest-priority feature in the set: without it, F01 fails on its first real
dispatch and F02 cannot be built.

Covers concept §6 (Constraints) and OQ-03.

**Out of scope**:
- **Creating or deploying the agents' Cloud Run Jobs.** Each agent's job is a long-lived resource deployed by that agent's own pipeline. The Dispatcher only ever executes it, and must never create or update it.
- **Provisioning the agents themselves**, their images, or their secrets.
- **A GKE / non-Cloud-Run runtime.** Building a runtime seam for one implementation is abstracting over nothing.
- **Concurrency caps, budget alerts and quotas.** Rejected for v1 (see F01), even though an unauthenticated, uncapped endpoint is exactly where they would live.
- **Database backups and a migration framework.** Acknowledged as a new cost of being stateful; not built here.
- **Multi-environment promotion.** Whatever environments the pipeline already targets, unchanged.

## 2. Key Endpoints

**Summary of Endpoints:**

| Endpoint Type | Method | URL Path | Description |
|---|---|---|---|
| — | — | — | None. This feature introduces no endpoint; it makes the other features' endpoints runnable. |

The one *externally visible* change it makes is that the deployed service stops accepting
unauthenticated calls — see the business logic below.

## 4. Business Logic

**Permissions the service's identity needs** (it currently has secret access, storage admin and
Pub/Sub publish, and nothing that can touch Cloud Run):

- **Start an execution of an agent's Cloud Run Job** — the `run.jobs.run` permission, on the agent's job (or its project). The predefined role that carries it must be confirmed against Google's IAM documentation rather than assumed; prefer the narrowest role, or a custom role holding only what is listed here.
- **Read execution state** — the permission behind reading a Cloud Run execution (`run.executions.get`), needed by F02's refresh.
- **Write and read objects under the agents-data bucket.** Object-level access on that one bucket, not project-wide storage administration.
- **Read the two Mongo secrets** from Secret Manager.
- **Nothing else.** In particular, no permission to create, update or delete a Cloud Run Job, and no permission over jobs outside the agents' project.

**Resources that must exist:**

- **The agents-data bucket**, named by convention as `{GCP_PID}-agents-data`. Shared across agents, one prefix per agent. Note the ownership question in the open questions below: `agent-coder` reads from it too.
- **A Mongo database and the `tasks` collection**, with a **unique index on `taskId`**. The uniqueness is what makes a task id an identity rather than a hint.
- **The two Mongo secrets** (user and password) under the names the service configuration already expects.

**Deployment:**

- The release pipeline must actually run — it is currently commented out end to end.
- **`--allow-unauthenticated` must not survive this feature.** An open endpoint where each POST commits $1–20 of tokens and 5–30 minutes of compute is a bad combination, and F01 has no concurrency cap to fall back on.
- **Resolve OQ-03 before the URL is shared with anything**: establish whether the framework's `UserContext` already authenticates callers. If it does, the fix is to drop the flag from the pipeline and the question closes. If it does not, an auth mechanism has to be chosen — and until one exists, the deployment stays private (no public invoker binding), reachable only by an identity that has been granted invoke rights.
- **The permission change must be verified against a real dispatch**, not against a plan: a dispatch that reaches step 6 and gets a permission error is the exact failure this feature exists to remove.

**Ordering:** permissions and Mongo before anything else — they are what F01 fails on today.
The auth decision gates *exposure*, not development, but it must land before the service URL is
handed to a UI or another agent.

## 5. Technical Decisions

| # | Decision | Rationale |
|---|---|---|
| 1 | The service identity gets the narrowest role that can run a job and read an execution, not a broad Cloud Run administrator role | The Dispatcher executes jobs and never manages them; the IAM grant should say so. Broad roles here would let a compromised endpoint redeploy an agent. |
| 2 | Storage access is scoped to the agents-data bucket, replacing the template's project-wide storage admin | Nothing about dispatching requires administering other buckets. |
| 3 | The agents-data bucket is named by convention from the project id, not configured separately | Matches the agent's own convention and removes a variable that could drift; the price is that the name is a convention the infrastructure must honour. |
| 4 | Unique index on `taskId` | The id is the caller's only handle and the container's `TASK_ID`; a duplicate would make both ambiguous. |
| 5 | The service is not exposed publicly until OQ-03 is answered | The cost of getting this wrong is money and unattended compute, not just data. |
| 6 | Being stateful is accepted, with its costs named | One collection buys F02 exactly as specified plus future listing, at the price of backups, an index and a migration path a pure GCS-plus-Cloud-Run design would not have needed. |

## 6. Success Criteria

| # | Criterion | Notes |
|---|---|---|
| 1 | A real dispatch against the deployed service starts a real Cloud Run Job execution — no permission error at the trigger step | The single thing that proves this feature done |
| 2 | The service can read the state of an execution it started | Unblocks F02 |
| 3 | The service reads and writes the `tasks` collection using the deployed secrets | |
| 4 | The `tasks` collection rejects a duplicate `taskId` | |
| 5 | Task Files land in the agents-data bucket under the agent's prefix, and the agent container reads them | Proves the prefix convention holds on both sides |
| 6 | The service identity **cannot** create, update or delete a Cloud Run Job | Negative test of the narrow grant |
| 7 | The deployed service rejects an unauthenticated call | OQ-03 resolved either way |
| 8 | The pipeline deploys the service from a commit with no manual step | |

## 7. Open Questions

| # | Question | Notes |
|---|---|---|
| 1 | (OQ-03) Does the framework's `UserContext` already authenticate callers, or does this need a mechanism of its own? | Needs confirming, not assuming. It decides whether this feature is a one-line pipeline change or a piece of design. **Blocking for exposure.** |
| 2 | Which predefined role carries `run.jobs.run` and `run.executions.get` without also granting job management, and is a custom role warranted? | To be checked against Google's IAM reference during implementation. Do not copy a role name from this document. |
| 3 | Who owns the agents-data bucket — this repo's infrastructure, or the agents'? | It is shared: `agent-coder` reads from it, this service writes to it. Declaring it in two places invites a conflict; declaring it in neither leaves a manual step. |
| 4 | Does the agent's job live in the same project as the Dispatcher? | The registry already carries a per-agent region, and the code composes the job's resource name from the ambient project id. A cross-project agent would need a project on the registry row and a cross-project grant. Fine today, worth knowing before a second agent. |
| 5 | Does the Mongo instance already exist, or is standing it up part of this feature? | Changes the size of this feature considerably. |
