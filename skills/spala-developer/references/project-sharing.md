# Cross-project operations

Use this workflow only when the connected runtime advertises the
`project_connections_*` tools. This source candidate and its focused tests do
not establish production deployment, an installed skill update, or complete
provider acceptance.

1. Select the consumer environment explicitly and call
   `project_connections_list({environmentId})`. If it is disabled, an authorized
   settings manager calls `project_connections_initialize({environmentId})`.
   List returns compact operation summaries, not full schemas. Use
   `project_connections_describe` for a selected locally pinned contract. Retain
   the public project/environment identity and Ed25519 public key. Never
   request, print or copy `SHARING_KEY`, the private signing key, store credentials
   or a product-user token.
2. Connect to the source with its own authorized Builder MCP session. Inspect the
   actual published function and its typed input/output contract. Publish a stable
   operation with exactly one `flowId` or `endpointId`, an optional source-authored
   description (up to 2000 characters), bounded schemas, supported
   `sync`/`async` modes and an explicit source-owned service integration policy.
   Endpoints additionally require `machineEnabled:true`; only the supported JSON
   endpoint subset is eligible. Human-authenticated, user-policy/RLS, internal,
   credential-header, file/webhook and HTTP/stream contracts fail closed. Do not
   remove their protections to make an operation eligible.
3. On the source, `project_connections_approve` binds the exact consumer project,
   environment, public key and selected operation IDs. Supply its reachable
   application URL as `peerUrl` for transfer revocation acknowledgements.
   Approval is directional; the consumer cannot grant itself source access.
4. On the consumer, `project_connections_configure` receives the reviewed public
   source descriptor, grant, operation IDs/contracts, exact source identity/key
   and application base URL including its mount. Keep the same logical connection
   ID across environments while configuring each destination independently. An
   authoritative environment map never falls back to another environment.
   `sourceUrlEnv` changes transport only; identity, environment, key and grant
   remain pinned. Saving an active connection verifies the reachable signed source
   identity, key, environment, grant and selected contracts before persistence;
   failed verification preserves the previous binding. Manual independent
   runtimes need no account-service URL.
5. `project_connections_test` and `project_connections_discover` fetch the current
   signed, permission-filtered manifest without invoking business effects.
   Discovery defaults to summaries; supply `operationId` to review one complete
   current source contract. They do not overwrite the consumer's stored contracts. Review differences, then
   explicitly configure the approved descriptors before using
   `project_connections_describe`; describe reads the locally stored contract.
6. Author a native `Connection Call` with stable `connectionId`, `operationId`,
   `action: "invoke"`, `executionMode: "sync"` or `"async"`, declared
   `inputMappings` and `assignTo`. An optional caller-owned `invocationId`
   expression lets a retry retain the original request identity and input.
   Use `builder_get_logic_steps` and
   `builder_patch_logic_steps` when compact syntax cannot express the shape.
   Names, URLs, local Function Call, generic HTTP, Custom Code and SQL do not
   select the remote operation.
7. The result is a receipt, with `output` only after `status:"succeeded"`.
   Async acceptance is queued work, not completion. Keep its invocation ID and
   poll `action:"status"` with an `invocationId` expression, or use
   `project_connections_status` with the exact connection, operation and invocation
   IDs. Reusing an ID with different input conflicts. A lost response or unknown
   outcome never authorizes retry with a fresh ID; external effects may already
   have completed. Restart interrupts running work as unknown rather than
   automatically replaying it.
8. Preview, save, validate and publish the exact changed resources. Test the
   business result, typed failures and denial cases. Reload and verify block/code
   representations preserve IDs and mappings. `contractHash` pins target, schemas,
   modes, service policy and scopes; changes require reviewed reconfiguration.
   Compatible new implementation calls capture a fresh exact `contentHash` while
   existing receipts retain their original accepted result. A stable contract
   hash does not prove unchanged business semantics; the source author is trusted.
   Names and descriptions are cosmetic, not authorization or evidence of effects.

Runtime commands supply protocol version 1 and active status when omitted. Grant
revision defaults to the previous revision plus one inside the authority lock;
an explicit stale revision conflicts. Do not add client-managed revision fields
or raw protocol credentials to ordinary setup calls.

The integration is a service principal, not the consumer's human user. Product
`auth.userId`/tenant identity is not forwarded. Source work uses a separate
transaction/context and the source's own data and authorization rules. Sharing
keys, grant authority and encrypted receipts live in a separate protected
PostgreSQL database, inaccessible to authored product SQL and worker contexts.

Use `project_connections_revoke(target:"grant")` on the source to withdraw
approval, or disconnect the consumer alias. Current authority is rechecked before
execution and releasing results; cancellation is best effort between steps.
Completed or already issued external effects are not rolled back. Optional
native account discovery/approval and organization-transfer workflows coordinate
runtime authority but do not replace it. Transfers revoke old grants, rotate
keys, disconnect every enabled environment and retain exact pending cleanup
receipts. Kept metadata waits for fresh explicit approval; it never reconnects
itself.

For export, explicitly select the destination environment. Inspect
`project-sharing.json`, `project-sharing-schema.sql`,
`deployment-configuration.json` and required environment names. Provision the
matching private `SHARING_KEY`, `SECRET_KEY` and `SHARING_DATABASE_URL` only at the
destination, apply the schema to that protected database and deny every product
role CONNECT/membership access. Even configured ZIP downloads omit sharing
signing/store authority. Also supply the destination's product PostgreSQL
settings (`DB_HOST`, `DB_USER`,
`DB_PASSWORD`, `DB_NAME`, with `DB_PORT` when needed), even if the consumer has
zero local models. The runtime verifies product-role separation from the
protected store before enabling sharing. Incoming grants and durable authority/receipts require
controlled operator provisioning or migration; they are not copied in the
archive. Missing local prerequisites leave sharing unavailable while unrelated
routes can still serve. Async execution requires the supported persistent worker
target and its normal task/HTTP limits. Older accepted standalone jobs bind their
exact build; replacing that artifact fails closed rather than executing a newer
implementation. Old-artifact retention and full upgrade/recovery acceptance remain
separate work.

## Exported Settings and project-sharing MCP

A compatible compiled export can expose destination-owned Settings at
`/api/__internal/project-sharing/settings` and a separate sharing-only MCP at
`/api/__internal/project-sharing/mcp`, relative to its application mount. The
operator supplies a strong, URL-safe `SPALA_SHARING_MANAGEMENT_TOKEN` (43–256
characters) in the launching process environment **before startup**. It is not
read from tenant or artifact dotenv, copied by configured downloads, listed as a
required app key, or made available to authored code/workers. Keep its value in
the destination's secure service/client configuration; never request or print it
through project MCP. Without the token, management is disabled. Product-user,
Builder, signed business and internal/control credentials do not replace it.

Use the same operator bearer in the sharing MCP client's secure connection
headers or unlock the exported Settings page. The page keeps the token in memory
until Lock Settings or close, with no cookies or persistent token storage. This
surface manages only sharing for the artifact's fixed project/environment. It
cannot author models/code or create a new signing identity. Re-publishing an
operation accepts only an already embedded ID, target and exact approved
contract; new code or contracts require a rebuilt artifact. Source-owned
cosmetic labels/descriptions may change. A compatible artifact refresh preserves
local connections, removals and revocations rather than importing old trust.

Local enabled/startup readiness does not prove a source is reachable. Test each
connection's signed manifest; authenticated sharing readiness additionally
reports bounded peer ready/unavailable/disconnected results without business
effects. Anonymous exported readiness reports local startup prerequisites only.
New management source/tests do not prove activation on an existing installation.

## Operator limits and recovery

`SPALA_SHARING_MAX_BYTES` and `SPALA_SHARING_RETENTION_MS` select operator policy:
defaults are 1048576 bytes (1 MiB) and 604800000 ms (seven days). Valid ranges are
1..16777216 bytes and 1..31536000000 ms. Hosted startup captures operator
process/runtime-root settings before project overlays; compiled runtimes capture
launching process settings before artifact dotenv. Project configuration cannot
raise them, and malformed explicit values fail startup. Existing task, IPC,
HTTP/client and provider ceilings still apply; a larger wire limit does not
raise smaller worker capability limits. Expiry withholds results and later
admissions clear expired payload/result bytes while preserving invocation IDs.

Hosted protected authority must carry the exact independently trusted current
credential-generation stamp. Restored old, missing or malformed stamps fail
closed; initialize does not adopt old grants. Preserve the trusted host floor and
bound lifecycle recovery evidence. Standalone installations retain their
separate destination key/artifact boundary; do not infer a hosted generation
migration from their management surface. Metadata-only correlation events do not
contain business inputs/results or prove an exhaustive durable audit pipeline.

Sharing provides no cross-project SQL join, foreign key, transaction, shared
credentials, reciprocal grant or exactly-once guarantee for external providers.
