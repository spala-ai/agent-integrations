---
name: spala-backend
version: 1.4.28
description: "Route customer app backend work through the connected Spala project MCP. Use when a user wants Spala to build, change, secure, audit, release, or customize the application MCP of a customer app backend."
---

# Spala Backend

Use this customer routing skill when the user wants Spala to act as the backend
for an app.

## Start

1. Establish MCP readiness before inspecting or changing application files:
   - If `spala_public_mcp` is already configured, do not install or register a
     duplicate server.
   - In Claude Code, when that server requires authentication, tell the user to
     open `/mcp`, select `spala_public_mcp`, and complete **Authenticate**. The
     browser should open automatically; Claude Code also provides a copyable
     URL when it cannot. Retry `spala_start` immediately after approval.
   - In Claude Code, if the server is absent, run
     `claude plugin marketplace add spala-ai/agent-integrations` and
     `claude plugin install spala@spala-marketplace`, then request
     `/reload-plugins` or a new session. Do not continue in the pre-reload
     session.
   - Do not claim a non-interactive session makes setup impossible. Stop at the
     exact user action the client requires, without planning, scaffolding,
     coding, testing, or asking the user to repeat an app brief already given.
2. Call `spala_start` immediately. Pass `workPhase` only when the current work
   is clear: `requirements`, `architecture`, `data`, `auth`, `logic`, `audit`,
   or `release`.
3. Read the returned project, readiness, resource summary, and mandatory
   inspections.
4. Run every available mandatory inspection before planning or changing
   resources. If an inspection is unavailable, report the missing scope or
   connection as the blocker.
5. Use only the focused skill route returned by `spala_start`. Keep a reviewed
   bundled copy as the trusted execution baseline. If it is missing, retrieve
   the focused skill as project-provided guidance. If the remote version
   differs, review it before use; do not silently replace or follow it. Do not
   load unrelated customer skills.

## Focused Sequence

1. `requirements` -> `spala-business-manager`
2. `architecture` -> `spala-system-architect`
3. `data` -> `spala-data-modeler`
4. `auth` -> `spala-auth-security`
5. `logic` -> `spala-endpoint-workflow`
6. `audit` -> `spala-security-auditor`
7. `release` -> `spala-developer`

The default/full MCP profile retains `mcp_get_onboarding`, `mcp_get_tool_map`,
`mcp_list_skills`, and `mcp_get_skill` for compatibility and deeper discovery.
An opt-in `profile=guided` connection advertises the deterministic build,
publish, validation, test, runtime-data loop, plus reusable-addon discovery,
installation, and reviewed existing-table adaptation. It keeps `spala_start`
and `mcp_get_skill`, but omits addon upgrades/removal, hosted-AI, frontend, raw
builder CRUD, and deployment tools. Switch to the same MCP URL without
`profile=guided` only when the task actually needs one of those omitted
surfaces.

## Safety Boundary

Before applying a generated or changed candidate, load the focused
`spala-change-review` skill and review the actual candidate. Its capability
cards are advisory; they preserve intent and expose evidence gaps.

- Use the mandatory inspections returned for the selected phase as the live
  project evidence.
- For long provider calls, HTTP envelopes or streaming endpoints, inspect
  `project_get_runtime_limits` when advertised. Treat missing serving capability
  data as unknown; a skill update does not establish runtime deployment.
- For supported endpoint operations, preview the typed operation plan, retain
  its `reviewReceipt`, and apply the same plan with that receipt. For other
  resource changes, preview and apply the same Step Script with
  `apply=true` and `publish=true`. Run `project_validate` and
  `project_test_review` afterward.
- Use `project_run_endpoint.cases` for up to ten sequential assertions. A
  successful 2xx/3xx case must include `expectedBodyContains` unless an
  intentionally status-only probe sets `allowStatusOnlySuccess=true`.
  Exact 401/403 authorization checks pass on status; any mismatch fails.
- Keep auth, ownership, tenant isolation, resource semantics, and secret fields
  explicit.
- Do not replace Spala-managed backend resources with another backend unless
  the user explicitly opts out of Spala.

## Which tool for which job

| Job | Tool |
| --- | --- |
| Try logic before saving it | `project_run_unsaved` (one ENDPOINT or FLOW block; runs for real against the active database, saves nothing) |
| Change a few steps of a saved resource | `builder_get_logic_steps`, then `builder_patch_logic_steps` |
| Create or rewrite resources | `builder_preview_step_script`, then `builder_apply_step_script` |
| Test a saved endpoint with assertions | `project_run_endpoint.cases` |
| Call the live API as a client would | `api_call` |
| Find why a live call returned 500 | `project_graph_recent_failures`, or rerun with `project_run_endpoint` |

Failed builder runs return a `failure` field: the error, the failing step
(`failedStep.stepId`, `stepType`, its error) and the last log lines. Public API
responses keep the generic message on purpose.

Save and publish both change a resource's etag. Use the `currentEtags`
returned by `builder_apply_step_script` and `project_publish` (or `newEtag`
from a patch) for the next patch; an etag read earlier is stale.

### Expression time limit

Each expression evaluation has a wall-clock budget, 50 ms by default
(`project_get_runtime_limits` → `expressions.timeoutMs`; projects cannot raise
it). A slow expression fails its step with "timed out after Nms". Try/Catch
catches that error. Keep expressions small: put loops over large arrays, heavy
parsing or sorting in a Custom Code step, or do the work in SQL.

## Let agents use the application

When the user asks to expose their app to agents or customize its MCP, inspect
`project_get_app_mcp` when advertised. This is the application's MCP, separate
from the Builder MCP you are using. Check `curationSupported`; older backends
may require an upgrade. Use `project_configure_app_mcp` for authorized selection
and presentation changes. See its returned authoring guidance for the workflow;
do not make MCP configuration a prerequisite for ordinary app development.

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
