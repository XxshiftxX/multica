# Repository Instructions

Multica is a task management platform where people and agents collaborate on issues. Architecture boundaries, icon imports, visual/radius/focus/motion/typography tokens, dependency catalogs, test cache inputs, and SQL migration safety rules (no foreign keys/cascades, `CREATE [UNIQUE] INDEX CONCURRENTLY` in single-statement files, cleanup registration, `gofmt`) are enforced by ESLint, Go tests, and CI check scripts—run the checks below rather than relying on memory.

## Scope and On-Demand References

- Before editing `apps/mobile/`, read [apps/mobile/AGENTS.md](apps/mobile/AGENTS.md).
- For naming, i18n glossary, or Chinese UI/docs copy, read [conventions.mdx](apps/docs/content/docs/developers/conventions.mdx) and [conventions.zh.mdx](apps/docs/content/docs/developers/conventions.zh.mdx).
- For layout-changing UI motion (overlays, expand/collapse, list rows, drag and drop, content switches, indicators, value feedback), read [packages/ui/docs/motion.md](packages/ui/docs/motion.md) and attach a GIF + `scripts/motion/capture.mjs` output to the PR.
- To draw a missing icon in `@multica/ui/icons`, follow `.agents/skills/multica-icons/SKILL.md`.

## Package Boundaries

Dependency direction is `views -> core + ui` (`core` and `ui` stay independent); `apps/web` and `apps/desktop` own framework/Electron wiring; `apps/mobile` is independent and imports only types and pure utility subpaths from `@multica/core`. ESLint enforces the `packages/core`, `packages/ui`, `packages/views`, and `apps/mobile` import/store/storage rules.

- Extract logic shared by web and desktop into `packages/core` or `packages/views`; inject platform UI through props/slots and wire shared features into both web routes and the desktop router/overlay.
- Keep `apps/docs/content/docs/developers/conventions*.mdx` (all locales) in sync when changing package boundaries.
- Pre-workspace routes use a single word or `/{noun}/{verb}` (no hyphenated root paths). When changing reserved slugs, update `server/internal/handler/reserved_slugs.json`, run `pnpm generate:reserved-slugs`, and commit `packages/core/paths/reserved-slugs.ts`.

## Verification

Run from repo root (`make up`/`make down` manage worktree environments via `.env.worktree`; run `make sqlc` after SQL changes):

- Frontend (excluding mobile): `pnpm typecheck`, `pnpm lint`, `pnpm test`, `pnpm check:ui-tokens`
- `.github/` or `scripts/`: `pnpm test:scripts` (plus `bash scripts/<name>.test.sh` for edited shell scripts)
- Go backend: `make test` (or `cd server && go test ./internal/migrations ./cmd/migrate` for migrations)
- Combined: `make check`; E2E: `pnpm exec playwright test`
- Mobile: `pnpm --filter @multica/mobile typecheck && pnpm --filter @multica/mobile lint && pnpm --filter @multica/mobile test`

## Non-Enforceable Invariants

### State, Mutations & API Compatibility
- TanStack Query owns server state; Zustand owns client state (filters, drafts, modals, tab layout). Persist only durable preferences/drafts/layout, never server data or ephemeral UI state.
- Desktop tabs in a window share one Zustand store set while mounting one tab at a time: navigation provenance (source list, selection, highlight) must be per-tab, never global single-page state.
- Workspace-scoped Query keys include `wsId`; account-level keys stay account-scoped. Zustand selectors must return stable references (use shallow comparison for allocated objects/arrays).
- WebSocket events patch or invalidate Query caches, never server payloads in Zustand.
- Optimistic field patches require snapshot + rollback on failure + settle invalidation. Never optimistically create, delete, or leave entities—await the server before navigation/cleanup (known debt: workspace leave in `packages/views/settings/components/workspace-tab.tsx` clears/navigates first to avoid a `member:removed` race; do not copy this pattern).
- Unmount-safe mutations: when the caller can unmount before settle (dialogs, menus, row actions), attach toasts and follow-up work to `useMutation`'s own callbacks or `mutateAsync().then(onSuccess, onError)`, not per-call `mutate(vars, { onSuccess, onError })`, which React Query skips once unmounted.
- Installed desktop clients may talk to newer backends: parse all UI-consumed JSON through lenient Zod schemas + `parseWithFallback` (`packages/core/api/schema.ts`), never `as T`; provide defaults for optional fields and fallbacks for unknown server enums, and update malformed-response tests with endpoint changes.

### Backend, Row Lock Order & Migrations
- **Row lock order (MUL-9501)**: Task enqueue locks `agent` first, then `lock_task_owner_rows` takes `FOR KEY SHARE` on `workspace`, `issue`, and `agent_runtime`. Any path locking `agent_runtime` before `agent` must allow `FOR KEY SHARE` by using `FOR NO KEY UPDATE` (`LockAgentRuntimeForClaimDelivery`, `LockAgentRuntimeForAccessChange`); reserve `FOR UPDATE` (`LockAgentRuntime`) for runtime delete/teardown only. Ship an interleaving test (like `server/internal/handler/chat_send_claim_deadlock_test.go`) for any new reverse-order path. Known unfixed debt: runtime delete/teardown (`TeardownRuntime`, runtime delete handlers, runtime GC sweeper) still locks `agent_runtime` then `agent` via `ListUserAgentsByRuntimeForUpdate`.
- **Handler UUIDs (`server/internal/handler/`)**: resolve UUID-or-human-readable resource params via loaders (`loadIssueForUser`, `loadSkillForUser`, `loadAgentForUser`, `requireDaemonRuntimeAccess`) and write with `entity.ID`; validate pure UUID request input with `parseUUIDOrBadRequest(w, s, fieldName)` (return immediately when `!ok`); reserve `parseUUID(s)` (panics) for trusted sqlc/fixture round-trips; outside handlers use `util.ParseUUID(s)` and check the error.
- Filter workspace-scoped queries by `workspace_id` (`X-Workspace-ID`); interpret polymorphic assignees with both `assignee_id` and `assignee_type`.
- Conditionally skipped migrations are still recorded in `schema_migrations`: later DDL touching conditional objects must be idempotent (`IF EXISTS` / `IF NOT EXISTS`). Before merging any migration PR, fetch `origin/main` and run `node scripts/check-migration-numbers.mjs --head <PR head>`; renumber on collision.

### Desktop & UI
- Pre-workspace one-shot flows (create workspace, accept invite) use `WindowOverlay` (`apps/desktop/src/renderer/src/stores/window-overlay-store.ts`), not new routes.
- Workspace route layouts own `setCurrentWorkspace(slug, uuid)` (and `(null, null)` on exit). Cross-workspace navigation must use `switchWorkspace(slug, targetPath)`.
- Full-window views outside the dashboard shell mount `<DragStrip />` (`@multica/views/platform`) as the first flex child; interactive controls in the top 48px need `WebkitAppRegion: "no-drag"`.
- Issue links must use identifiers (`paths.issueDetail(issueRouteRef(issue))`, or `useIssueRouteRef`/`cachedIssueRouteRef` from a UUID); a raw UUID URL rewrites after load and double-mounts the issue page on web.
- UI descriptions are optional and omitted by default; add help text only for non-obvious choices, constraints, or consequences.

### Testing
- Colocate tests by layer (`core`, `views`, `apps`, `e2e/`, `server`). DOM-free `.test.ts` files start with `// @vitest-environment node` (unless it switches the code under test to an SSR path).
- DB-backed Go tests share one database across parallel packages: when code scans across workspaces (sweeps, outbox, GC), assert on your fixture's own rows/IDs, never on global totals or result length. Keep `cmd/migrate` tests in the bounded batch.
- Other packages write the same tables while your test runs: scope fault-injection triggers to your fixture's rows, never rename or drop shared tables, and don't put short wall-clock deadlines on DB-backed correctness flows (use `t.Context()`; `go test -timeout` bounds a hang) — a loaded CI runner can stall for a minute.
- Default tests must never resolve or execute user-installed agent CLIs (pass fake/missing paths; add new default CLI names to `scripts/agent-cli-command-names.txt`).
- 실제 에이전트 연동 테스트는 명시적으로 허가받은 경우에만 실행한다. `agentintegration` 빌드 태그로 분리하고, 실행 파일 탐색이나 계정 접근 전에 `MULTICA_RUN_REAL_AGENT_TESTS=1`을 확인한다. 실행할 테스트를 지정한다: `(cd server && MULTICA_RUN_REAL_AGENT_TESTS=1 go test -tags=agentintegration ./pkg/agent -run '<test-name>' -count=1 -v)`.
- 테스트 이름과 설명은 검증 대상을 구체적으로 쓴다. 간단한 검증은 “기본 동작 테스트”, “빌드 확인”, “연동 테스트”처럼 이해하기 쉬운 표현을 사용한다.

### Docs Sync & Feature Flags
- When changing user-visible behavior, a setting, a default, a shortcut, or an entry point, `rg` `apps/docs/content/docs` for the feature name and old terms, and update every affected page across all locale siblings in the same PR.
- Exception (PR #11111): do **not** document features gated behind a default-off flag in `server/internal/featureflags/keys.go` (permanently enabled compat keys excluded) in `apps/docs/content/docs/` or `README*.md`; note why in the PR description, and add all-locale docs when flipping the flag default-on / GA.

## Public Repository Writing

This repository is public and history on `main` is permanent. Write PR titles/descriptions, commit messages, code comments, tests, fixtures, docs, and screenshots strictly from what a reader can verify from the code and published product. Reference internal tracking issues by key (`MUL-xxx`) only; never include unpublished business details (pricing, plan limits, costs, vendor terms, customers, roadmap), production data, private repo internals, internal hosts/paths, or exploit steps for unpatched vulnerabilities (use [SECURITY.md](SECURITY.md)). Keep changes scoped without speculative complexity or unrequested internal compatibility shims; follow `.github/PULL_REQUEST_TEMPLATE.md` and attach screenshots/recordings for UI changes.

- PR 제목·본문, 이슈 설명, 리뷰, 커밋 메시지의 설명 부분, 코드 주석, 개발 문서는 기본적으로 한국어로 작성한다. 기존 내용을 수정할 때는 변경하는 부분부터 적용하며, 언어 통일만을 위한 일괄 번역은 하지 않는다. 코드 식별자·명령어·API 이름과 Conventional Commit 접두사(`feat:`, `fix:` 등)는 원형을 유지한다. 제품 UI와 번역 파일은 해당 로케일의 언어 규칙을 따른다. 사용자가 별도 언어를 지정하면 그 요청을 우선한다.
- Use names, types, and tests to express behavior. Keep comments for non-obvious rationale and constraints; remove superseded plans and incident narratives when updating code. Preserve tool directives and mixed-version contracts.

## Shift Deployment Skill

For Shift fork releases and deployment to k3s or the local daemon, use
[`.agents/skills/multica-deploy/SKILL.md`](.agents/skills/multica-deploy/SKILL.md).

승인된 일반 이미지 배포는 필수 CI·릴리스 발행 → 정상 GitOps 변경 → 대상 버전·rollout·health와 변경한 핵심 기능 확인으로 끝낸다. 직전 정상 digest와 기존 revert 절차를 기록하되, 매 배포마다 이전 이미지 manifest 조회·재pull·실제 롤백 시험이나 전체 운영 회귀를 새 관문으로 요구하지 않는다. 제품팀이 배포·확인을 소유하고 기존 운영 CI 접근을 먼저 사용한다. 실제 공유 기반 문제만 SRE에 넘긴다.

DB migration·데이터 형식의 비호환, 새 복구 방식, 비가역 데이터 변경, secret 원본·권한·신뢰 경계·보호 우회는 별도 판단한다. 기존 백업의 유효성과 migration 변경을 확인하며 새 dump/restore 시험을 모든 릴리스에 강제하지 않는다. 최종 SHA 필수 CI·브랜치 보호·기존 리뷰, 데몬의 실행 중 작업 보호와 API 호환성 규칙은 유지한다. 공통 기준은 [shift-infra 배포 문서](https://github.com/XxshiftxX/shift-infra/blob/main/docs/deployment.md)를 따른다.
