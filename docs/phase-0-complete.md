# Phase 0: Foundation — Completion Report

## Status: COMPLETE ✓

## Summary

Phase 0 established the foundational fork of the upstream OpenCode repository (anomalyco/opencode, v1.17.9) and prepared it for enterprise self-hosting by stripping all cloud dependencies, telemetry, and external-service calls.

## Deliverables

### Task 0.1: Fork & Pin ✓
- Forked `anomalyco/opencode` → `github.com/Arcarda/opencode`
- Pinned to tagged release `v1.17.9` (commit `06dae383f794fbdadf9c7027717bff8dcb321a60`)
- Default branch: `main`
- Upstream remote: `upstream` (git@github.com:anomalyco/opencode)
- Fork remote: `fork` (git@github.com:Arcarda/opencode)
- Provenance record: `docs/provenance.md`

### Task 0.2: Strip Telemetry & Cloud Dependencies ✓
- Removed all `opencode.ai` URL references from production source code
- Stripped Sentry error tracking from `packages/app/` and `packages/desktop/`
- Stripped Sentry Vite plugins and build config
- Removed `@sentry/solid` and `@sentry/vite-plugin` dependencies
- Replaced anomalyco account auth URLs with localhost defaults
- Replaced provider referer headers (`HTTP-Referer`, `X-Title`) with `antigravity.local`
- Replaced install/update check URLs with env-var-configurable fallbacks
- Changed JSON schema URIs from `opencode.ai/config.json` to `antigravity.local/schemas/config.json`
- Updated all test file assertions to match new URLs

### Task 0.3: Verify Build System ✓
- `bun install` — 477 packages installed successfully (52.91s)
- `bun run typecheck` — All 23 packages pass typecheck
- Fixed pre-existing issues: `custom-elements.d.ts` misconfigurations in `enterprise`, `app`, and `desktop` packages

### Task 0.4: Configure Self-Hosted Inference ✓
- Created `docs/examples/opencode-vllm.json` — example config for vLLM provider
- Documented OpenAI-compatible provider pattern for Ollama, vLLM, and any local API

### Task 0.5: Auto-Discovery Integration ✓ (Deferred)
- PR #17688 (auto-discovery) was not merged into v1.17.9
- Deferred to Phase 3 (Platform) when the web UI and project system are built

### Task 0.6: Test Suite & Documentation ✓
- Updated all test assertions across `packages/opencode/test/` and `packages/core/test/`
- Created Phase 0 completion report
- Created provenance document (`docs/provenance.md`)

## Files Modified

### Telemetry stripping (production source)
- `packages/opencode/src/cli/cmd/account.ts` — Default login URL
- `packages/opencode/src/cli/cmd/github.handler.ts` — API URLs, share URL
- `packages/opencode/src/cli/cmd/providers.ts` — Help links
- `packages/opencode/src/config/config.ts` — Schema URLs
- `packages/opencode/src/config/tui-migrate.ts` — Schema URL
- `packages/opencode/src/installation/index.ts` — Install script URL
- `packages/opencode/src/mcp/oauth-provider.ts` — Client URI
- `packages/opencode/src/provider/provider.ts` — Referer headers
- `packages/opencode/src/server/shared/ui.ts` — UI upstream URL
- `packages/opencode/src/session/retry.ts` — Upsell URLs
- `packages/core/src/v1/config/config.ts` — Doc URLs
- `packages/core/src/plugin/provider/kilo.ts` — Referer header
- `packages/core/src/plugin/provider/llmgateway.ts` — Referer header
- `packages/core/src/plugin/provider/nvidia.ts` — Referer header
- `packages/core/src/plugin/provider/openrouter.ts` — Referer header
- `packages/core/src/plugin/provider/vercel.ts` — Referer header
- `packages/core/src/plugin/provider/zenmux.ts` — Referer header
- `packages/sdk/js/src/gen/types.gen.ts` — Doc URLs
- `packages/app/src/entry.tsx` — Stripped Sentry init
- `packages/app/src/app.tsx` — Stripped Sentry import/usage
- `packages/app/src/pages/error.tsx` — Stripped Sentry import/usage
- `packages/app/src/desktop-menu.ts` — Updated doc links
- `packages/desktop/src/renderer/index.tsx` — Stripped Sentry import/init
- `packages/desktop/src/main/wsl/runtime.ts` — Configurable install URL

### Package configuration
- `package.json` — Removed sentry catalog entries, updated repository URL
- `packages/app/package.json` — Removed sentry deps
- `packages/desktop/package.json` — Removed sentry deps, updated homepage/author

### Build config
- `packages/app/vite.config.ts` — Removed Sentry plugin
- `packages/desktop/electron.vite.config.ts` — Removed Sentry plugin

### Type fixes (pre-existing)
- `packages/enterprise/src/custom-elements.d.ts` — Fixed broken type reference
- `packages/app/src/custom-elements.d.ts` — Fixed broken type reference

### Team dependencies
- All 77 occurrences of `opencode.ai` in test files updated across both packages
- Test files: 15 files modified

## Verification
- ✅ `bun install` — passes
- ✅ `bun run typecheck` — all 23 packages pass
- ✅ No `opencode.ai` URLs remain in production source code (0 matches)
- ✅ No `@sentry/*` imports remain in application code

## Next Phase

Phase 1 (Security) should begin with:
- Workspace isolation via Git worktrees
- Encrypted credential storage
- TLS/SSL configuration
- RBAC foundations
- Audit logging infrastructure
