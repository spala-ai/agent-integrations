---
name: spala-endpoint-workflow
version: 1.4.28
description: "Design, build, repair, validate, and publish customer app endpoints, flows, tasks, triggers, agents, channels, and runtime API behavior through Spala MCP."
---

# Spala Endpoint Workflow

Use this skill when a Spala app backend needs API or executable-resource work:
endpoints, flows, tasks, triggers, agents, channels, Step Script candidates,
publish, runtime smoke tests, or `project_test_review`.

## Start

1. Call `spala_start({ workPhase: "logic" })`.
2. Run its mandatory inspections. Before editing an existing executable
   resource, inspect `builder_get_step_script_history`; use matching authored
   provenance only after checking its `redacted` state, otherwise generate
   current Step Script with `builder_get_*({ mode: "step-script" })`.
3. If the work changes into an auth or security phase, call
   `spala_start({ workPhase: "auth" })` and follow the newly returned focused
   route instead of loading unrelated skills in parallel.

## Endpoint Rules

### Provider calls, limits, and streaming

Call `project_get_runtime_limits` before building long provider calls. Its
serving-derived contract reports effective operator limits and supported endpoint
response modes. Missing data means unknown deployment support; do not infer a
plan from editable project environment or assume newer source is deployed.

Runtime limits come from deployment-owned numeric environment settings, selected
by the control plane. They are not inferred from a plan name in runtime code.
The intended plan defaults are 30 seconds on Shared, 120 seconds on Isolated,
and 600 seconds on My Runtime; read the serving contract for actual values.
`streaming.maxDurationMs: null` means no total-duration cap, while the reported
idle timeout still applies. A configured total cap remains enforced even when
bytes are flowing. Read the serving contract again after a placement or operator
policy change. Plan switches must apply a new deployment policy; editing
tenant project environment cannot grant higher limits. Request-body upload, task, MCP client, and outer hosting
deadlines are separate. A task does not automatically extend an outbound call.

When `endpointResponseModes` reports support:

- Use `RESPONSE_MODE stream` and return an upstream request descriptor:
  `{url, method, headers, body, timeoutMs}`. Keep provider credentials in `env`.
  Run authentication, authorization, and usage checks before opening the stream.
  The provider's body is forwarded progressively; configure its streaming flag
  in `body`. The ordinary External API Call step still buffers its result.
- Use `RESPONSE_MODE http` with `{status, headers, contentType, body}` for HTML,
  deliberate HTTP statuses, and redirects (`status: 302`, `headers.Location`).
  Platform, CORS, cookie, and framing headers remain platform-owned.
- Default `json` mode returns application data. Fields named `status` or
  `headers` inside that data do not control HTTP behavior. `Return` returns a
  value; the endpoint response mode selects how that value is delivered.
- Generated SDK methods for `http` and `stream` return a raw `Response`.
  Check its status and consume `body` incrementally or call `text()` as needed.
  Cancel the reader when leaving the page. An error after streaming starts
  terminates the connection; do not treat partial output as completed output.
- A public execution failure can report `PROJECT_EGRESS_TIMEOUT` with 504 or
  `UPSTREAM_STREAM_FAILED` with 502. Buffered External API Call steps may instead
  expose a structured failure in workflow data (`status: 0` and `code`); handle
  that result explicitly. Do not infer timeout from an arbitrary 502 or elapsed
  time alone.

- Before a database read, write, filter, join, or cross-model value flow, read
  `project_get_builder_context.schema.models` and its compact relationship
  safety guidance. Request `responseMode: "full"` only when the complete
  `contract.relationshipSafety` detail is required. Use the reported primary-key/field types and explicit
  `Table Reference` fields; never guess an identifier type from an `*_id`
  name.
- Use native Spala steps and value-chain filters first.
- Use Find Many joins for related-model filters and supported related fields, then shape the result with value-chain filters. Use Find Many `groupBy`/`aggregations` and native filters for simple aggregates before SQL.
- Use Custom Code or direct SQL only when native steps cannot express the
  behavior.
- Inputs must match the request contract; path params, query params, and body
  fields should have clear names and types.
- When a body input is a bounded array/object, add the optional `schema` to its
  `InputDef` in the endpoint JSON (the Step Script grammar does not yet express
  nested schemas). The supported subset is `object`, `array`, `string`,
  `number`, and `boolean`; objects support `properties`, `required`, and
  `additionalProperties`, arrays support `items` and `maxItems`, strings
  support `maxLength`, and numbers support `integer`, `minimum`, and `maximum`.
  Unknown schema keywords or unbounded/deep schemas fail closed. For example,
  a checkout line input can be declared as:

  ```json
  {
    "name": "items",
    "location": "body",
    "type": "Array",
    "required": true,
    "schema": {
      "type": "array",
      "maxItems": 50,
      "items": {
        "type": "object",
        "required": ["menu_item_id", "quantity"],
        "additionalProperties": false,
        "properties": {
          "menu_item_id": { "type": "string", "maxLength": 100 },
          "quantity": { "type": "number", "integer": true, "minimum": 1, "maximum": 100 }
        }
      }
    }
  }
  ```

  Keep `type` aligned with the outer schema type and preserve JSON number/array
  values; do not coerce nested payloads into strings. After applying a schema,
  inspect the cloned endpoint state to confirm it survived template/apply and
  candidate-publish round trips, then exercise both valid and invalid requests.
- Protected endpoints must use `authRequired=true`.
- Create/update/delete endpoints must set or prove owner/tenant fields from
  authenticated context when the model is scoped, unless an intentionally
  anonymous insert is explicitly allowed by the model's public write policy.
  Keep private reads and updates/deletes scoped even when public inserts are
  allowed.
- Responses should return only fields needed by the frontend or API contract.
- Never return invisible/internal fields.

## Flows, Tasks, Triggers, Agents, Channels

Database-change channels on protected/owned models require authentication and a
row filter scoped to the subscriber (`record.owner_id == auth.userId`, using the
actual owner field). A nonempty filter alone is insufficient; each OR branch
must retain the scope. Hidden/private/password fields are excluded from change
payloads and history. Use the compiled release exporter for database channels;
the legacy single-file exporter cannot preserve that delivery contract.


- Use flows for reusable backend logic called by endpoints/tasks/triggers.
- Use tasks for scheduled automation or explicitly invoked task workflows.
  Distinguish synchronous completion from an async queued receipt; a receipt
  alone does not prove successful execution. Check the connected server and
  export target capability contract before relying on background execution.
- Supported automatic agent webhooks require persistent Node, the generated
  destination environment bindings and sender verification. Signature validity
  does not establish a product-user or tenant identity. Schedule, database-change
  and socket automatic agent activation, and Vercel agent webhooks, remain
  rejected even where ordinary task schedules or DB triggers are supported.
- Use triggers only for model-event automation that must run after data writes.
- Use agents/channels only when product behavior requires messaging, realtime,
  external events, or addon-backed automation.
- Resolve addon and environment requirements before enabling external behavior.
- Keep side effects idempotent when retries are possible.

## Build Loop

Before generating a routine feature, check `addons_list`/`addons_get` for a
matching tested package. Reuse its native endpoints when the behavior/access
contract fits. For existing tables, review adaptation schema and preview explicit
bindings before applying. Use `spala-change-review` on the exact adaptation
preview for bindings, access, existing-data preservation and detached-resource
lifecycle implications before `addons_adapt`; the result is detached drafts,
not an automatic publish or migration. Explain why a matching package is skipped.

Use `spala-change-review` after preview and before either apply path below,
including atomic publication. Review the actual candidate; repreview narrow fixes.

1. For one supported CRUD, owner-scoped CRUD, status-transition, or
   parent-child endpoint, create a version-1 typed plan and run
   `builder_preview_operation_plan`. If it passes, apply the identical plan
   with `builder_apply_operation_plan` and the returned `reviewReceipt`, then
   continue at step 7. If the
   compiler rejects the operation as unsupported, continue with Step Script.
2. Draft one complete Step Script document for the changed resources; for a
   new app, all `MODEL` blocks first, then the endpoints (grammar reference:
   `spala-step-script` skill).
3. Run `step_script_to_json` with `applySafeRepairs=true` and
   `includeRepairedScript=true`.
4. Run `builder_preview_step_script` once with the repaired script and read
   `report.resources[]`.
5. If preview returns blockers, repair only the named resource/step group.
6. Apply with `builder_apply_step_script` only after preview passes; use
   `publish=true` to save and publish the same reviewed candidate atomically
   and `partial=true` so resources with attributable blockers are held back
   while the rest is written. Fix only the `heldBack` blocks named in
   `report`/`partialApply` and resend them with `upsert=true`.
7. Run `project_validate`.
8. For resources not published in the apply step, publish with explicit `resourceIds`
   (per-resource selection keeps the repair diff small and avoids unrelated
   blockers).
9. If publish fails with `stale_publish_selection`, call `project_get_state`
   to refresh saved resource state, then retry `project_publish` with the same
   `resourceIds`. Do not call `project_apply_repairs` for a stale selection.
10. Mechanical repairs (`auto_fix_model_references`,
   `provision_auth_tokens_model`) are applied by publish itself and listed
   under `appliedRepairs`; they never need `project_apply_repairs`. If publish
   fails with `PUBLISH_REPAIR_REQUIRED` for any other repair: do not
   blind-retry and do not rewrite unrelated resources. Use `resourcesByRepair` to review the
   mutated subset, but do not derive apply scope from it. Call
   `project_apply_repairs` echoing the exact `repairCodes`, `resourceIds`, and
   `candidateFingerprint` returned by the failure; `resourceIds` is the full
   scope covered by the fingerprint. The tool resolves the current generation
   epoch itself. That saves the repaired drafts; review the diff, then publish
   the same selection again.
11. Run `project_test_review`.
12. Smoke relevant endpoints with `project_run_endpoint` or the app frontend —
    `status: synced` alone does not prove the route serves. For a related set,
    pass up to ten sequential `cases`, each with an exact `expectedStatus`.
    Successful 2xx/3xx cases also require `expectedBodyContains`, unless the
    case explicitly sets `allowStatusOnlySuccess=true`. Expected 401/403 checks
    pass on exact status; any mismatch, including an unexpected 500, fails.

## Typed Operation Plan v1

The plan is a JSON object. Common resource fields are `type: "endpoint"`,
`method`, `path`, plus optional `endpointId`, `description`, and
`authRequired`. Use only exact model and field names from builder context.

CRUD and owner-scoped CRUD:

```json
{"version":1,"kind":"crud-operation","operation":"get_owner","resource":{"type":"endpoint","method":"GET","path":"/api/notes/{id}"},"target":{"model":"notes"}}
```

`operation` is one of `list`, `list_owner`, `get`, `get_owner`, `create`,
`create_owner`, `update`, `update_owner`, `delete`, or `delete_owner`.
`target` accepts `model` and optional `idField`, `bodyFields`, `ownerField`, and
`ownerMode` (`none`, `explicit`, or `auto`).

Status transition:

```json
{"version":1,"kind":"status-transition-operation","resource":{"type":"endpoint","method":"POST","path":"/api/orders/{id}/status"},"target":{"model":"orders","stateField":"status","stateInputName":"status","ownerMode":"auto"}}
```

The target also accepts optional `idField`, `idInputName`, `stateValue`,
`ownerField`, and `actorScope` (`model`, `field`, optional `idField`,
`ownerField`, and `ownerMode`).

Parent-child operation:

```json
{"version":1,"kind":"parent-child-operation","operation":"list_children","resource":{"type":"endpoint","method":"GET","path":"/api/projects/{project_id}/tasks"},"parent":{"model":"projects","idInputName":"project_id","ownerMode":"auto"},"child":{"model":"tasks","parentField":"project_id"}}
```

`operation` is one of `list_children`, `create_child`, `get_child`,
`update_child`, or `delete_child`. `parent` accepts `model` plus optional
`idField`, `idInputName`, `ownerField`, and `ownerMode`. `child` accepts
`model`, `parentField`, and optional `idField`, `idInputName`, and `bodyFields`.
Compiler failure is a stop signal: use the reported exact name/type issue, or
fall back to Step Script for `UNSUPPORTED_INTENT` or
`UNSUPPORTED_OPERATION`.

## Repair Policy

- Review `POSSIBLE_HARDCODED_SECRET` as a nonblocking advisory about an
  explicitly authored literal, using its resource, step, and field location.
  Use runtime environment references for confidential values. The warning
  alone does not require a repair or prevent publish; other validation blockers
  still apply. Exports redact environment, database, and addon configuration
  fields. The final artifact check rejects detected stored credential values
  absent from authored executable content; values already present in executable
  source or its static literal AST remain exportable even if also stored in env.
- Use `builder_get_logic_steps` and `builder_patch_logic_steps` for small
  targeted repairs when validation names a specific step group.
- Do not rewrite the whole project for one endpoint issue.
- Do not make behavioral publish probes project-wide blockers for unrelated
  selected-resource publishes.
- Existing unrelated project issues should be reported separately from selected
  publish blockers.

## Done Criteria

For scheduled tasks that appear not to run, inspect `project_get_task_history`
before changing scheduling or adding an external timer. A recorded
`PROJECT_BACKGROUND_START_LIMIT_EXCEEDED` means the background-start allowance
was reached: show the recorded usage, limit and reset time, then suggest reviewing
the current plan for an upgrade or explicit allowance increase, reducing cadence,
or waiting for reset. Get owner approval before changing billing or resuming
side-effecting jobs. Do not bypass the allowance with synchronous calls or external
cron. `ENTITLEMENT_ADMISSION_UNAVAILABLE` is a platform admission failure, not
evidence that an upgrade is needed. Empty history is not proof of successful runs.

The endpoint/workflow change is done only when preview, apply, validation,
publish, and `project_test_review` all pass or when the remaining item is an
explicit user/product decision.

Saved environment settings take effect on the next HTTP endpoint execution;
secret rotation does not require publishing workflow changes. Verify without
returning or logging secret values. In-flight work may retain its earlier values.

## Application MCP business actions

When the app should expose business actions to agents, inspect the published
`project_get_app_mcp` catalogue and serving `curationSupported` flag. Reuse an
endpoint calling a flow for combined actions; preview, review and publish its
logic normally. Then authorized ManageSettings users can curate it with
`project_configure_app_mcp`: `includedEndpointIds` is a replacement fixed list
(`[]` hides all, `null` restores automatic; exclusions win), and `toolOverrides`
replaces entries `{endpointId, name?, description?}` (`[]` resets presentation).
Preserve unrelated entries. Names receive a stable suffix; refresh discovery and
use the returned names. Describe actual effects, prerequisites and retry safety.
Curation cannot change schemas or permissions and does not implement workflows.
It travels with newly rebuilt exports. Missing serving support needs an upgrade.

## Cross-project operations

When advertised, use native Connection Call with reviewed stable connection and
operation IDs. Follow `spala-developer`'s project-sharing reference: select each
environment explicitly, fetch the signed source manifest, then configure reviewed
local descriptors. Discovery/test does not persist contract updates. An async
receipt is not a completed result; poll the same invocation ID and never retry
unknown effects with a fresh ID. Human-user/RLS delegation and HTTP/stream sharing
are unsupported; do not replace their authorization with a machine bypass.

## Background project validation

`project_validate` starts background validation by default. Retain its `jobId` and
poll that same ID until the job completes. Admission or pending work is not a
validation pass: require a completed, nonstale result before using its verdict.
Pass `validationJobId` to `project_test_review` to reuse the result without
repeating validation. Source changes require a new run; failed, interrupted or
expired jobs do not resume execution. If the start response is lost, poll the
recovery ID instead of starting duplicate work. Use `background:false` only for
explicit synchronous compatibility with older runtimes. Existing validation
budgets and publish gates still apply.
