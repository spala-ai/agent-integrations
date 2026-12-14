---
name: spala-step-script
version: 1.4.30
description: "Step Script grammar reference: resource blocks, directives, compact and native STEP forms, syntax limits, and the whole-app loop. Use when writing or repairing Step Script for models, endpoints, flows, tasks, triggers, agents, or channels."
---

# Spala Step Script Grammar

Compact reference for the Step Script surface. The compiler's own error messages
enumerate supported forms and always win over this document. When unsure, run
`step_script_validate` / `step_script_to_json` and follow the error text.
`step_script_validate` checks compiler syntax and conversion only; it does not
prove publish readiness. Use `builder_preview_step_script` for publish-candidate
validation before applying.

Preview/apply responses default to compact on every MCP profile: validation,
blockers, repairs, fingerprints, generated typed-plan Step Script, and write
outcomes remain authoritative, while duplicate validation aliases, candidate
state, echoed itemsToPublish, and converted-preview bodies are omitted. Every
preview/apply response that ran validation carries a per-resource `report`
(`resources[]` with `kind`, `identity`, `status`, and the `blockers`
attributed to that resource, plus `totals` and `validationSummary`); read it
before the raw validation payload. `status` is `applied` or `published`
(written by this call), `held_back` (dropped by partial apply), `blocked` (a
blocker names it), `draft` (previewed only: a dry run writes nothing),
`not_written` (a write that did not reach its save), or `unknown` (a durable
write this call could not confirm; inspect its `operationId`). A
`PUBLISH_REPAIR_REQUIRED` review is not a blocker: the resources it names
stay `applied` (saved as a reviewed draft, publish skipped) or `draft` in a
preview, with `repairs[]` naming the deterministic repairs that touched them,
and `validationSummary` keeps that code with a `nextAction`. The one
exception is a repaired candidate the MCP could not save as a reviewed draft
(it did not select the submitted resources, or carried no draft receipt):
nothing is written, the resources it names are `blocked` by that code, a
partial apply lists it under `partialApply.unattributable`, and the
`nextAction` says to refresh the project and preview again. Compact
responses omit the top-level `blockingIssues` copy of
`publishCandidateValidation.errors`; read `report` and the validation
errors, or request `responseMode: "full"` for the copy. A resumed
operation readback carries no `report`. A compact response that had to be cut
sets `truncated: true` with a `truncationHint` that says which next call is
safe: the write completed, so read the operation back and never resend the
script; the write is unconfirmed or failed, so inspect the same operation
with `builder_get_write_operation` first; or nothing was written (a blocked
preview or a write blocked before its save), so preview the same script with
`responseMode: "full"`. Request
`includePreview: true` only when the converted resource bodies are needed for
review.

For supported CRUD, owner-scoped CRUD, status-transition, and parent-child
endpoints, prefer the deterministic typed-plan path documented by
`spala-endpoint-workflow`; its compiler emits reviewable Step Script and uses
the same candidate validation/apply boundary. Use this grammar for everything
outside that deliberately narrow operation set.

When editing an existing resource, call
`builder_get_step_script_history({ resourceType, id })` first. Use its
`recommended.source`. Saved authored revisions whose version does not match the
current canonical resource are marked `reference-only-stale-source`; do not
apply them without reconciling against current state. If no matching authored
revision exists, the recommendation is generated from current canonical JSON.
Inspect `redacted` before reusing authored source. A recommendation containing
`[REDACTED]` placeholders is not directly re-applicable: repair the script and
move credentials to environment variables. Provenance redaction is defense in
depth and must never be treated as secret storage.

## Connected application operations

Use native `Connection Call` steps for operations granted by another Spala
application. Discover the connection and stable operation IDs with
`project_connections_list` and `project_connections_describe` first. The step
stores connectionId, operationId, action invoke/status, executionMode sync/async,
inputMappings, optional caller-owned invocationId for invoke, required
invocationId for status, and assignTo. Reuse the same ID and input after a lost
response; an unknown outcome does not authorize a fresh effect. Names never
select a remote operation. Use builder logic-step tools for shapes compact
syntax cannot express; do not replace the step with HTTP or Custom Code. Follow
spala-developer's references/project-sharing.md for approval and release.

## Native vector search

Use `Vector` fields for embeddings and native `Similarity Search` with the
required owner/tenant filters. Do not store search embeddings in JSON arrays
or compute cosine similarity in Custom Code. Keep dimensions and embedding
model consistent. If pgvector is missing, request operator setup; do not
fallback to JSON. Migrating existing JSON embeddings requires approval.

## Document Shape

A script is a sequence of resource blocks. Each block is a header line,
directives, then step lines:

```
MODEL invoices
FIELD amount number required
FIELD status Enum(draft,sent,paid)

ENDPOINT POST /api/invoices
AUTH true
INPUT amount number required
CREATE invoices AS invoice SET amount=inputs.amount, status='draft'
RETURN invoice
```

Blocks: `MODEL`, `ENDPOINT`, `FLOW`, `TASK`, `TRIGGER`, `CHANNEL`, `AGENT`.

## Functions: FLOW and CALL

A `FLOW` block is the reusable function of a project. Declare its inputs with
`INPUT` lines and end with `RETURN`. Call it from any endpoint, task or other
flow with the compact `CALL` command:

```text
FLOW "Require Workspace Member"
INPUT workspaceId String required
INPUT userId String required
FIND_ONE members WHERE workspace_id == inputs.workspaceId AND user_id == inputs.userId AS member
GUARD member EXISTS ELSE THROW 403 "Not a member of this workspace."
RETURN member
---
ENDPOINT GET /api/workspaces/:workspaceId/reports
AUTH true
CALL "Require Workspace Member" WITH {"workspaceId":"inputs.workspaceId","userId":"auth.userId"} AS member
FIND_MANY reports WHERE workspace_id == inputs.workspaceId AS reports
RETURN reports
```

Form: `CALL "Flow name" [WITH {"flowInput":"expression"}] [AS variable]`.

`WITH` takes one JSON object that maps each flow input to an expression. `AS`
stores the flow's return value. Both parts are optional. The long form is
`STEP "Function Call" AS member SET calledFlowId="Require Workspace Member", inputMappings={...}`;
both compile to the same step.

A flow input missing from `WITH` receives its declared default, otherwise
`null`. The call returns the value of the flow's `RETURN`.

`executionMode` is an optional property of the step: `"sync"` (the default)
waits for the flow, and an error in the flow fails the calling step.
`"async"` starts the flow and continues at once: no value is assigned to the
`AS` variable, and an error in the flow is logged and never reaches the
caller. The step itself fails with 429 only when too much background work is
already in flight. A database function accepts `"sync"` only. `CALL` has no
mode word, so write the long form for an async call:

```text
STEP "Function Call" SET calledFlowId="Record Audit", inputMappings={"action":"'orders.summary'","userId":"auth.userId"}, executionMode="async"
```

Put logic used by more than one resource (access guards, audit rows, webhook
delivery, signing) in a flow. Do not repeat the same steps in many endpoints
and do not generate them with an external script.

Author the whole app as ONE document: every `MODEL` block first, then the
`ENDPOINT` blocks, then flows, tasks, triggers, channels, and agents. One
document lets the compiler report every failing block in a single parse and
lets apply validate the resources together, so cross-resource references
resolve on the first round instead of across many single-resource calls.

## Directives

- ENDPOINT: method and path live on the header line —
  `ENDPOINT GET|POST|PUT|PATCH|DELETE /path`. Body directives: `AUTH true` /
  `PUBLIC`, `NAME endpointName`, `INPUT name [location] type required|optional`, `RESPONSE`,
  `RESPONSE_MODE json|http|stream`.
  Endpoint names are single identifiers, for example `NAME SalesSupportFollowUp`
  or `ENDPOINT POST /api/follow-up PUBLIC NAME SalesSupportFollowUp`.
  Spaces and quoted display names are unsupported; do not write
  `NAME Sales Support follow-up` or `NAME "Sales Support follow-up"`.
  Inputs default to required when the modifier is omitted; write `optional`
  explicitly for partial updates. CRUD shorthand:
  `OPERATION list|get|create|update|delete` paired with `MODEL table_name`.
- TASK: `SCHEDULE "0 9 * * *"` (cron, validated) or
  `SCHEDULE {"frequency":1,"frequencyUnit":"minutes"}`, `ACTIVE`, `RUN_ASYNC`.
- TRIGGER: `ON model_name`, `EVENTS`, `WHEN`, `ENABLED`.
- CHANNEL / AGENT: `TYPE`, `MESSAGE`, `REQUIRED_ENV`, `ENABLED`.

Use `project_get_runtime_limits` to confirm the serving runtime advertises the
requested endpoint response mode. `json` is the default: `status` and `headers`
inside the returned data do not set HTTP transport fields. `http` returns
`{status, headers, contentType, body}`; `stream` returns an upstream request
`{url, method, headers, body, timeoutMs}` after authorization and usage checks.
The provider must be asked to stream in its request body. Ordinary External API
Call steps buffer their response. Keep credentials in environment references,
and follow `spala-endpoint-workflow` for limits and cancellation behavior.

## MODEL Fields

`FIELD name type [modifiers]`

- Types: text, number, boolean, date, datetime, timestamp, json, uuid, id, email, password,
  vector, storage, geography, table reference, `Enum(value1,value2)`.
- Modifiers: required, optional, primary, primaryKey, auto, secret, invisible, hidden,
  unique, `ref=model_name`. Unknown types/modifiers throw and list valid options.
- When regenerating a model, declared enum values may come from `enumValues`,
  `enum`, or `options`; the formatter quotes each value to retain punctuation,
  escaping, spaces, and order. Inspect the converted model before applying.
- A legacy time-only field in an imported template can be modeled as `Text` with
  an optional `String` input. This stores the supplied value; it does not add
  HH:mm validation or a native time-only field type.

A scalar field name ending in `_id` remains scalar. Names are advisory and do
not create a relationship, parent lookup, or database foreign key. Declare an
actual relationship explicitly, for example:

```text
FIELD archive_id Table Reference required ref=archives
```

Use a scalar `UUID`, `ID`, or `text` field when the value is intentionally an
external identifier, future record identifier, or correlation key.

Before drafting a database read, write, filter, join, or cross-model value
flow, inspect `project_get_builder_context.schema.models` and use each model's
reported `primaryKey` and field types. A new Step Script model receives a
numeric auto-increment `ID` by default; do not assume UUID because a field ends
in `_id`. When a create result's `id` is written into another project model,
make the destination an explicit `Table Reference` or an intentionally scalar
field with the exact compatible type.

## Scoped Membership Semantics

A model's `RESOURCE_SEMANTICS` JSON may include an explicit scoped delegation:

```text
RESOURCE_SEMANTICS {"delegatedMemberships":[{"roles":["Support"],"organizationIdEnv":"SUPPORT_ORGANIZATION_ID"}]}
```

Merge this with the model's intended ownership/read/write semantics rather than
replacing them. Each delegation accepts only nonempty `roles` and an
`organizationIdEnv` environment-key name, not a request expression. The key
names an operator-configured organization; the declaration does not authorize
`auth.role`, import database RLS, or create a membership.

Before delegated access, use an unconditional native `Find Many` of active
memberships for `auth.userId` and the exact declared `env` organization, with an
INNER join through the role reference and an allowed role-name predicate. Use
AND predicates and actual `Table Reference` relationships. Require a nonempty
result before the protected step. Aggregates, conditional guards, reassigned
results, and helper names do not substitute for this proof. Keep target scope
validation separate. Check compiler and candidate-preview support on the
connected server and retain ordinary tenant guards for undelegated access.

## Data Commands (canonical forms)

```
CREATE model_name AS variable SET field=value, other_field=value
UPDATE model_name WHERE field == value SET field=value AS variable [ALLOW_MISSING]
DELETE model_name WHERE field == value
FIND_ONE model_name WHERE field == value AS variable
FIND_MANY model_name WHERE [IF_PRESENT inputs.field: ]field == value AS variable [ORDER_BY field] [LIMIT n] [OFFSET n]
COUNT model_name [WHERE field == value] AS variable          # number of matching rows
FIND model_name WHERE ... AS variable          # Find One
STEP "Find or Create" AS variable SET model=model_name, where=..., create=...
BULK_CREATE / CREATE_MANY model_name ...
CALL "Flow name" [WITH {"flowInput":"expression"}] [AS variable]          # call a FLOW (reusable function)
START CALL "Flow name" [WITH {"flowInput":"expression"}] AS handle          # run in parallel
AWAIT handle [, handle2] [AS results]          # collect started calls
WAIT 4s          # pause (max 10 s per step, 25 s per run)
REPEAT_UNTIL var.status.state == "done" EVERY 4s MAX 5 [AS attempt] ... END_REPEAT_UNTIL
IDEMPOTENCY_KEY [HEADER Idempotency-Key] [TTL 24h]          # endpoint header line
```

Plain `FIND_ONE` and `FIND_MANY` omit invisible fields. Append
`INCLUDE_INVISIBLE` only when internal logic intentionally needs one, such as a
manual password verification lookup, and never return the raw secret-bearing
record. Prefer `AUTH_LOGIN` for normal login flows.

`COUNT` assigns a number, not rows: it compiles to a count aggregation plus a
`SET` that unwraps the single result, so no records are fetched. Do not
`FIND_MANY` and `LENGTH(...)` for a total. `variable = COUNT model_name WHERE ...`
is accepted as the same command.

```
COUNT listings WHERE owner_id == auth.userId AND status == "active" AS active_count
RETURN { count: vars.active_count }
```

A trailing `WHEN <condition>` on a compact data command inserts a 403
Precondition before the step.

For counters, balances, inventory, capacity, and quotas, use the typed atomic
form instead of read-then-write arithmetic:

```
TRANSACTION
  UPDATE events WHERE booked < COLUMN capacity SET booked = booked + 1 AS updated ALLOW_MISSING
  REQUIRE updated EXISTS ELSE THROW 409 "Capacity exhausted"
  CREATE bookings AS booking SET event_id=inputs.event_id, user_id=auth.userId
END_TRANSACTION
```

To run steps once per list item, use the loop block. The item (and the optional
position) are ordinary variables inside the block:

```
FOR_EACH inputs.members AS member INDEX position
  CREATE memberships AS row SET team_id=inputs.team_id, email=var.member.email, sort=var.position
END_FOR_EACH
```

The list must be an array at run time. Blocks nest, and each closes with its
own `END_` line.

To check an external service again until it is ready, use the polling block
instead of Custom Code waits. It runs the block, checks the condition, waits
`EVERY`, and stops with REPEAT_UNTIL_EXHAUSTED (HTTP 504) after `MAX` attempts
(1 to 20). `WAIT` pauses on its own. One wait is capped at 10 s and all waits in a
run at 25 s by default:

```
REPEAT_UNTIL var.status.state == "done" EVERY 4s MAX 5 AS attempt
  HTTP GET "https://api.example.com/jobs/{var.jobId}" AS status
END_REPEAT_UNTIL
WAIT 500ms
```

To run independent flows at the same time, start them and collect them. Each
started flow gets its own copy of its inputs, so it cannot change this
resource's variables. At most 8 run at once, not inside `TRANSACTION`, and
publishing rejects a `START` that no `AWAIT` collects. `AWAIT` waits for all of
them, then fails with the first error:

```
START CALL "Check license" WITH {"key":"inputs.key"} AS license
START CALL "Fetch price" WITH {"sku":"inputs.sku"} AS price
AWAIT license, price AS results
```

Work that takes longer than a request (minutes or hours, or waiting for a
person or a webhook) must not be held open with waits. Save a job record,
answer at once, finish in the background, and let the client read the record:

```
ENDPOINT POST /api/reports
CREATE report_jobs AS job SET owner_id=auth.userId, status="queued"
STEP "Function Call" SET calledFlowId="Build report", executionMode="async", inputMappings={"jobId":"vars.job.id"}
RETURN { "jobId": vars.job.id, "status": "queued" }
```

The background flow updates `report_jobs` (`running`, `done` with the result, or
`failed` with the error), and `GET /api/reports/:id` reads it for the owner. Use
a webhook trigger to finish the job when an outside service calls back.

Concurrency: prefer one guarded atomic `UPDATE` (above). When logic needs the
current row first, lock it inside a transaction so a concurrent request waits:
`FIND_ONE accounts WHERE id == inputs.id AS account FOR_UPDATE`. A lock outside
`TRANSACTION` is rejected. Publishing warns when an update is computed from an
unlocked read of the same table. For retried or double-submitted writes, add
`IDEMPOTENCY_KEY` under the `ENDPOINT` line: a repeated `Idempotency-Key` header
gets the stored successful response (hosted runtimes; exports refuse it for now).

`COLUMN field` compares two columns in the same row. `field = field + amount`
and `field = field - amount` compile to one guarded SQL update. The transaction
makes dependent writes commit together or roll back together.

## Owner-Scoped Variants

`OWNER_FIND_MANY`, `OWNER_FIND_ONE`, `OWNER_CREATE`, `OWNER_UPDATE`,
`OWNER_DELETE` — same shapes as above, but the owner filter/assignment is added
automatically from the authenticated user. Prefer these for user-owned data.

## Auth Macros

```
AUTH_SIGNUP model_name EMAIL inputs.email PASSWORD inputs.password [NAME inputs.name] AS result
AUTH_LOGIN model_name EMAIL inputs.email PASSWORD inputs.password AS result
AUTH_LOGIN model_name AS result USER vars.user WHEN vars.passwordOk == true
AUTH_ME [model_name] AS currentUser
```

`AUTH_LOGIN ... USER` without `WHEN` requires the immediately preceding
`VERIFY_PASSWORD` to assign the default `passwordOk` result.

## Guards and Preconditions

```
GUARD vars.record EXISTS ELSE THROW 404 "Not found"
GUARD vars.record NOT_EXISTS ELSE RETURN vars.record
GUARD vars.record EXISTS ELSE SET x = fallback
GUARD expr IS [NOT] NULL ELSE THROW 400 "..."
IF vars.record EXISTS ELSE THROW 404 "Not found"      # single-line only
REQUIRE vars.record [ELSE THROW code "message"]
REQUIRE left == right [MESSAGE "message"]
REQUIRE vars.list CONTAINS value
```

For ordinary membership/role checks, load the record with
`FIND_ONE ... AS variable` first, then `REQUIRE` it. Explicit scoped delegation
uses the joined `Find Many` and nonempty precondition described above instead.

For public machine credentials, declare the trusted record provenance on the
verifying read. This supplements the credential comparison; it does not replace
it:

```text
FIND_ONE devices WHERE api_key_hash == input.api_key_hash AS device ACCESS_PROOF api_key TENANT_FIELD id
REQUIRE vars.device EXISTS ELSE THROW 401 "Invalid device credential"
```

Supported proof kinds are `api_key`, `token`, `webhook_tenant`, and `external`.
Use `TENANT_FIELD` when the trusted record identifies the tenant used by later
tenant-scoped reads or writes.

## Other Commands

`SET var = expr` · `ENV NAME AS variable` · `HTTP` (external call) · `SQL` (read-only,
single SELECT) · `HMAC` · `HASH_PASSWORD` / `VERIFY_PASSWORD` ·
`GENERATE_TOKEN` · `JSON_PARSE` / `JSON_STRINGIFY` · `BROADCAST` (channel
event) · `EMBED` (embedding) · `LOG` · `THROW code "msg"` /
`CONTROLLED_ERROR code "msg"` · `RETURN expr` ·
`ADDON "Exact Step Name" AS var SET input=value` (pass-through to any engine
step type) · `STEP "Get User Context" AS ctx` · `STEP "Authorize Tenant Role"`.

`now` and `now()` both mean the current timestamp. Arithmetic in forms such as
`now() + 900000` or `now - 60000` is applied to epoch milliseconds before the
result is converted to an ISO timestamp.

## Step and filter catalogue

`project_get_builder_context({ responseMode: "full" })` returns the catalogue
generated from the engine's registries at `contract.candidateGrammar.content`:
every native step with its line form and its `required:` and `optional:`
inputs, the `WHERE` operators, and every value filter with its arguments. Read
it once instead of probing step names. Set any listed input with
`STEP "Type" AS variable SET input=value`.

A value filter transforms a value and stores the result in a variable:

```text
FIND_MANY orders AS orders
FILTER orders WITH array:filter(predicate=item.status == "paid") AS paid
FILTER paid WITH array:map(value=item.total) AS totals
FILTER totals WITH array:reduce(value=acc + item, initialValue=0) AS revenue
RETURN { revenue: vars.revenue, paid: vars.paid.length }
```

Form: `FILTER source WITH filter:type(arg=value, ...) AS variable`. A bare
source name means `vars.name`. Seven array filters evaluate one argument once
per element and bind names inside that argument only; the catalogue shows them
in brackets after the argument:

- `array:map(value)`: `item`, `index`
- `array:filter`, `array:find`, `array:findIndex`, `array:some`,
  `array:every` (`predicate`): `item`, `index`
- `array:reduce(value, initialValue)`: `acc`, `item`, `index` inside `value`

`item` is the element, `index` its zero-based position, `acc` the running
result that starts at `initialValue`. `vars`, `inputs` and `auth` stay
readable inside the argument.

Installed addon steps are not in this catalogue: `addons_get` returns their
inputs, result variable and output contract as `stepContracts`.

## Compact syntax limits

The engine supports more step types than the compact commands name. For native
steps with registered inputs, generic `STEP "Type" ... SET key=value` can carry
typed JSON, including nested branches and value chains. Use
`builder_get_logic_steps` + `builder_patch_logic_steps` when a native structure
cannot be represented or reviewed reliably in Step Script. Compact commands do
not directly name:

- Loops other than `FOR_EACH`: While, Loop, Break, Continue.
- Multi-step If/Else bodies, Switch, Try/Catch, Transaction.
- Run Task, Run Agent. (Function Call has the compact `CALL` command, above.)
- Similarity Search, Geo Nearby/Within, file steps, crypto steps (Sign with raw
  Ed25519 keys, Encrypt/Decrypt with aes-256-gcm, Verify TOTP: use generic `STEP`).

For generic native steps, put expressions in declared executable slots. The
compiler normalizes Step Script aliases through branch/case conditions, nested
filter groups, joined filters, child steps, and value chains; application JSON
and Custom Code remain literal. Review the converted JSON to confirm the exact
native step metadata and model/field references. When regenerating declared
models, generic step joins and `accessProof.modelId` use model names that the
compiler resolves to the freshly declared IDs, including in child steps.

Do not fake unsupported behavior with Custom Code when a native engine step
exists — use `ADDON "Step Name"` pass-through or the builder JSON tools.

## Native joins and aggregates

For related-model filtering and simple summaries, use a native `Find Many`
step with explicit typed properties rather than SQL or Custom Code:

```text
STEP "Find Many" AS rows SET modelId="orders", joins=[...], groupBy=["status"], aggregations=[{"function":"count","field":"*","alias":"count"}]
```

For a response with fixed numeric totals (for example `count`, `open`, `closed`),
use one compact `COUNT model_name WHERE ... AS variable` per total, or separate
filtered count aggregations without `groupBy` and return an object containing
each result's `[0].count`. Keep owner/tenant filters on **every**
aggregate. This also returns zero for absent statuses. Grouped rows alone do not
satisfy a named-object response contract. `SET` assigns a variable, not an object
property; do not emit `SET response.count = ...`.

For joins, use typed model and field references expected by the builder JSON
shape. Supported aggregation functions are `count`, `sum`, `avg`, `min`, and
`max`. Joined reads crossing an authenticated boundary should project only
the primary model's fields.

## Secure Data-Access Contract

Prefer native database steps. Custom Code must not access the database: do not
use `db`, positional `arguments` to reach an adapter, `findMany`, `findOne`,
`directSQL`, or raw `query` calls.

Use native `Find Many` joins for related-model filtering and supported related
fields, then shape results with value-chain filters. Use `Find Many`
`groupBy`/`aggregations` and native filters for simple aggregates before
reaching for SQL. In generic Step Script, represent this as
`STEP "Find Many" AS rows SET modelId="orders", joins=[...], groupBy=["status"], aggregations=[{"function":"count","field":"*","alias":"count"}]`.

SQL Query is a restricted escape hatch. Use it only for a single-model,
authenticated read and include `resultModelId` and `resultScope: "auth_user"`.
Pass `auth.userId` as the authenticated parameter, use a top-level AND equality
against the model owner field such as `model.user_id = $1`, and project only
columns from the declared result model. Unscoped queries, OR predicates,
CROSS/comma joins, subqueries, and joined-table output are rejected by publish
validation. Prefer `FIND_ONE`/`FIND_MANY` whenever they can express the query.

## Gotchas

- Optional query filters: a missing optional input compared with `==` becomes
  SQL `IS NULL` and returns empty rows. Declare the input `optional` (Step Script
  auto-attaches `skipIf` on plain-input compact Find Many/Count filters,
  including nested branches; value chains with transformations retain their
  authored behavior) or write `IF_PRESENT inputs.status: status == inputs.status`.
  Generic native `STEP` read filters preserve their authored JSON and receive no
  synthetic `skipIf`; include one explicitly if omission should skip that filter.
  Do not use `skipIf` on Update/Delete filters — omitting a condition widens
  mutations.
- Generic native `Find or Create` lookup identity may use a deterministic
  literal, context reference, deterministic value chain, or `String()` around a
  deterministic reference. Nondeterministic calls remain invalid.
- Paginated non-aggregate, non-distinct `FIND_MANY` without `ORDER_BY` defaults
  to primary-key ASC. Aggregate and distinct projections need a compatible
  explicit order when ordering matters. Concurrent writes can still shift
  `LIMIT`/`OFFSET` pages.
- `STEP "Send Email"` currently compiles to a **Log step — no email is sent**.
  Never use it to satisfy an email requirement; use a mail addon step and
  declare `REQUIRED_ENV`.
- `GUIND` is accepted as a typo alias of `GUARD`; write `GUARD`.
- Cron strings in `SCHEDULE` are validated; invalid expressions throw.
- Compiler errors name the supported form — copy that form exactly.

## Whole-App Loop

1. Author the whole app as one Step Script document: all `MODEL` blocks
   first, then endpoints and the other blocks. Do not split it into one call
   per resource.
2. `step_script_to_json` with `applySafeRepairs=true`,
   `includeRepairedScript=true` — read the repaired script diff. A parse
   error names every failing block in one message (`[block i] KIND header:
   message` per line; `step_script_validate` returns the same list as
   `failures[]`); fix them all before continuing.
3. `builder_preview_step_script` once on the whole document — read `report`
   and fix only the resources it marks `blocked`.
4. `builder_apply_step_script` with `apply=true`, `validate=true`,
   `publish=true`, and `partial=true`. Resources whose blockers can be
   attributed to them are held back; everything else is saved and published
   in that call. Read `report.resources[]` and `partialApply.heldBack[]`
   (each with `kind`, `identity`, `codes`, `reasons`).
5. Fix only the held-back blocks and resend only those with `upsert=true`
   (the default) and the same flags. Repeat until `report.totals` shows
   nothing `held_back` or `blocked`. If `partialApply.reason` is
   `unattributable_blocker`, `all_held_back`, or `max_rounds_reached`,
   nothing was written and `heldBack` may be empty: fix the blockers the
   report names and resend. `repair_review_required` means the reviewed draft was
   saved and publish was skipped (`repairReviewRequired=true`); continue with
   `builder_continue_write_operation`.
6. Use `publish=false` only when an intentional draft is required.

Custom Code is literal JavaScript: encode `code` as a JSON string in generic
`STEP "Custom Code" ... SET code=...`; do not rewrite JS as Step Script.
Web Crypto (`crypto.subtle`, `crypto.randomUUID`, `crypto.getRandomValues`) is
available in the sandbox. Use it instead of hand-written cryptography.

### Named request headers

Declare a header alias with `INPUT apiKey String header HEADER_NAME X-API-Key required`.
The input is read from that HTTP header only, not query/body fallbacks. Published
preflight includes declared header names. This does not authenticate the key:
compare it against trusted credentials before granting access.

### Bearer token from a machine caller

Some callers can only send `Authorization: Bearer <token>` (SCIM provisioning from
Okta or Entra, partner servers). Declare
`INPUT scimToken String header BEARER_TOKEN required` on an `AUTH false` or
`PUBLIC` endpoint. The input receives the token alone. The raw `Authorization`
and `Cookie` headers stay hidden from steps and expressions, and a signed-in
endpoint (`AUTH true`) rejects this declaration. The platform does not check the
token: hash it and compare it with a stored hash before any read or write, and
return 401 when it does not match.
