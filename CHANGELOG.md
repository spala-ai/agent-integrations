# Changelog

## 1.3.10

- Sync canonical skills 1.4.30: the Step Script skill documents `WAIT`, the
  `REPEAT_UNTIL ... EVERY ... MAX` polling block, parallel flow calls with
  `START CALL` and `AWAIT`, endpoint `IDEMPOTENCY_KEY`, `FOR_UPDATE` row locks
  inside transactions and the background job pattern for long work; crypto steps
  (Sign with raw Ed25519 keys, aes-256-gcm Encrypt/Decrypt, Verify TOTP) are
  listed as generic `STEP` blocks; the developer skill states that an addon
  upgrade keeps removed component types removed.

## 1.3.9

- Sync canonical skills 1.4.29: the Step Script skill points to the step and filter catalogue
  (optional inputs and the `item`, `index`, `acc` names inside array filters) and documents
  sync and async flow calls; the developer skill covers addon step inputs and outputs and
  states that an addon upgrade keeps removed component types removed.

## 1.3.8

- Sync canonical skills 1.4.28: Step Script has a compact `CALL "Flow name" WITH {...} AS result`
  command, and the Step Script skill explains that a `FLOW` block is a reusable function for
  logic shared by several endpoints.

## 1.3.7

- Directory copy: the skills and README no longer ask Claude or the user to add,
  register or reconnect any MCP server other than the declared
  `https://mcp.spala.ai/mcp`. Missing tools are reported to the user instead.
- Shorten the exported project-sharing note to the operator boundary.

## 1.3.6

- Sync canonical skills 1.4.27: builder failure details (failing step and reason),
  the 50 ms expression limit, `project_run_unsaved`, current etags after writes and
  publish, and a "Which tool for which job" guide.
- Bundle the `spala-change-review` skill, which the other skills already refer to.

## 1.3.5

- Prepare the Claude plugin for the Anthropic directory: listing icon, privacy
  policy link, display name, license and repository fields in `plugin.json`.
- Open the README with what the plugin contains and what it runs, sends and
  fetches.

## 1.3.4

- Sync canonical skills 1.4.18 with native Vector fields and Similarity Search guidance.

## 1.3.2

- Define the Claude Code readiness sequence for plugin registration, reload,
  browser OAuth through `/mcp`, and the first `spala_start` call.
- Prevent application scaffolding while the public or project MCP is not ready.

## 1.3.1

- Keep reviewed bundled skills as the trusted execution baseline.
- Treat project MCP skill versions as review advisories and MCP-provided hashes
  as transfer-integrity checks rather than publisher authentication.
- Record verifiable canonical source provenance in the skill release lock.

## 1.3.0

- Added recursive skill-package synchronization and a deterministic lock for
  bundled skills, metadata, references, scripts, and assets.
- Added release guards requiring skill and integration version bumps when
  packaged guidance changes.
- Kept local bundled skills as the reliable installation baseline and focused
  project MCP skill retrieval as the optional runtime freshness path.

## 1.2.0

- Unified Claude Code, OpenAI/Codex, Gemini CLI, Cursor, and VS Code Copilot
  integrations around one reviewed skill set.
- Configured only the public Spala MCP for authentication, project discovery,
  and project handoff.
- Added manifest-alignment, generated-asset, and public-package security checks.
- Preserved Claude Code's established `spala-marketplace` identifier while
  consolidating the Claude-only plugin into this multi-client repository.
- Unified the Codex plugin at the repository root so every client consumes the
  same skills and MCP definition without generated copies.
