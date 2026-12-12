---
name: spala-data-modeler
version: 1.4.28
description: "Design or review customer app backend models, fields, relationships, resource semantics, product database switching, and schema contracts through Spala MCP."
---

# Spala Data Modeler

Use this skill when a Spala app backend needs model/schema work: tables,
fields, relationships, ownership columns, resource semantics, imported product
database tables, or schema repairs.

## Native vector search

Use `Vector` fields for embeddings and native `Similarity Search` with the
required owner/tenant filters. Do not store search embeddings in JSON arrays
or compute cosine similarity in Custom Code. Keep dimensions and embedding
model consistent. If pgvector is missing, request operator setup; do not
fallback to JSON. Migrating existing JSON embeddings requires approval.

## Start

1. Call `spala_start({ workPhase: "data" })`.
2. Run its mandatory inspections, including the builder context, existing
   models, graph when advertised, and resource semantics requirements, before
   changing schema. The guided profile uses compact project state instead of a
   separate graph call; switch to the full profile only when detailed impact
   traversal is necessary.
3. If switching or introspecting product databases, inspect the product DB
   contract from builder context and current project state first.

## Modeling Rules

- Model product nouns directly. Avoid generic `items`, `records`, or `data`
  models unless the product domain really needs them.
- Use stable field names in Step Script. Do not invent UUIDs or persisted field
  ids.
- Prefer explicit enum/status fields over free text when the workflow has known
  states.
- Add ownership or tenant fields at model-design time when access will be
  scoped.
- Mark secret fields as invisible/internal resource semantics before endpoints
  can return them.
- Keep auth password fields out of product responses and filters. If the work
  changes from data modeling into auth implementation, call
  `spala_start({ workPhase: "auth" })` and follow the newly returned focused
  route.
- Avoid duplicate models that represent the same business object with slightly
  different names.
- Before installing a feature package into an existing app, inspect
  `addons_adaptation_schema` and preview explicit existing-table bindings or
  missing-table creation. Do not weaken an existing access policy to make a
  package fit. Unsupported mappings need a reviewed manual design; adapted
  resources are detached from managed upgrades. Preview/apply saves drafts,
  not a data migration.
- Do not remove or rename existing fields without checking endpoint, flow, task,
  trigger, agent, channel, and frontend usage through `project_get_graph`.

## Relationships

- Inspect `project_get_builder_context.schema.models` before designing a
  relationship and use the reported primary-key and field types. New Step
  Script models default to numeric auto-increment IDs unless UUID is declared
  explicitly.
- Declare project-model relationships as explicit `Table Reference` fields
  with a target model. An `*_id` scalar remains an unrelated scalar and must
  not be assumed to be UUID or numeric from its name.
- Use references only when the product needs a real relationship.
- Keep parent/child lifecycle behavior explicit: deletion policy, nested reads,
  and child creation paths.
- For multi-tenant data, every child model that can leak tenant data needs a
  tenant proof path either directly or through a parent relationship.
- Do not trust user-supplied parent ids without verifying access to that parent.
- A declared `ACCESS_PROOF` does not authenticate a request by itself. It must
  accompany a real credential comparison, missing-record guard, and downstream
  owner or tenant binding.

## Product Database Work

- If a managed Spala DB is selected, project creation should initialize required
  tables, folders, config, and migrations so the app works immediately.
- If a custom DB is connected, never drop or overwrite existing user tables
  unless the user explicitly approves it.
- Before connecting or cloning a custom product target, verify it is separate
  from the editor database. Same-named databases require authoritative distinct
  PostgreSQL system identifiers; otherwise fail closed until the target is
  configured as a clearly separate database.
- Treat production database access as inspection and runtime data access only.
  Author schema changes in mutable staging and apply them through the explicit
  reviewed production schema-promotion or release-migration path.
- Imported existing tables should become draft models with clear metadata and
  resource semantics.
- For deletion/archive behavior, distinguish Spala-managed resources from
  custom user-owned databases; only Spala-managed DBs should be deleted by
  platform cleanup.

## Validation Path

1. Use Step Script `MODEL` blocks for schema changes.
2. Run `step_script_to_json` with `applySafeRepairs=true`.
3. Run `builder_preview_step_script`.
4. After preview passes, call `builder_apply_step_script` with `apply=true`,
   `validate=true`, and `publish=true` so the reviewed model candidate and its
   dependency closure share one publish operation.
5. Run `project_validate` and `project_get_graph`. Use `project_publish` only
   for already-saved drafts, with the exact returned `resourceIds`.

Treat stale field references, broken relationship paths, duplicate model
meaning, secret response exposure, and unscoped tenant relationships as
blockers.

## Connected applications

Use typed Connection Call inputs/outputs for another application's approved
operations. A remote ID is a scalar contract value, not a local Table Reference,
SQL join, foreign key or cross-project transaction. Keep source authorization and
data ownership in the source app. Do not query protected `_sharing_*` authority
tables or request their database/signing credentials.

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
