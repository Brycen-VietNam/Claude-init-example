# Phase 0 Plan

**Project:** WBS-TOOL
**Description:** A Work Breakdown Structure management tool for project planning and task organization
**Target repo:** D:\Work\Projects\WBS-TOOL
**Stack:** C#/.NET 10.0 (backend) + React/TypeScript/Vite (frontend)
**Date:** 2026-04-01

---

## Files to Read (sau /setup.survey)

✅ Survey completed — files read:

**Config files:**
- [x] `WBS_FE/README.md` — Tech stack overview (React, Redux, Ant Design, Tailwind)
- [x] `WBS_FE/package.json` — Dependencies + test scripts (vitest, playwright)
- [x] `WBS_BE/.env.example` — Backend configuration defaults
- [x] `WBS_BE/Dockerfile` — Multi-stage build, .NET 10.0, non-root user
- [x] `WBS_BE/docker-compose.yml` — MariaDB 11.7.2, health checks, volumes
- [x] `WBS_BE/.github/workflows/backend-cicd.yml` — Build & push to Docker Hub

**Source files:**
- [x] `WBS_BE/src/WBS.API/Program.cs` — .NET entry point, Serilog, EF Core, audit logging
- [x] `WBS_FE/src/app.tsx` — React root component, Redux store, i18n, dayjs setup

**Test setup:**
- [x] `WBS_BE/tests/WBS.IntegrationTests/` — xUnit integration tests, appsettings.Test.json

---

## Files to Create/Update

### Phase 0-A
- [x] `docs/maintenance/phase0/README.md`
- [x] `docs/maintenance/phase0/phase0-plan.md` ← file này
- [x] `docs/maintenance/phase0/phase0-execution-log.md`
- [x] `docs/maintenance/phase0/phase0-decisions.md`
- [x] `docs/maintenance/phase0/phase0-risk-register.md`
- [x] `docs/architecture/` (thư mục)
- [x] `docs/standards/` (thư mục)
- [x] `docs/changes/` (thư mục)
- [x] `docs/maintenance/phase0/artifacts/` (thư mục)
- [x] `.claude/CLAUDE.md`
- [x] `.claude/settings.json`
- [x] `.claude/rules/00-safety.md`
- [x] `docs/maintenance/phase0/phase0-review.md` (tạo ở bước review)

### Phase 0-B
- [ ] `docs/architecture/overview.md`
- [ ] `docs/architecture/key-flows.md`
- [ ] `docs/standards/coding.md`
- [ ] `docs/standards/testing.md`
- [ ] `docs/standards/security.md`
- [ ] `docs/standards/templates/` (6 files)
- [ ] `.claude/rules/10-style.md`
- [ ] `.claude/rules/20-architecture.md`
- [ ] `.claude/rules/30-security.md`
- [ ] `.claude/rules/40-testing.md`

---

## Checkpoints

1. Sau `/setup.survey`: có danh sách files safe để đọc, có findings ban đầu
2. Sau `/setup.safety`: Safety Pack tồn tại, không có placeholder chưa điền
3. Sau `/setup.review`: phase0-review.md tồn tại với judgment rõ ràng (Pass/Fail)
4. Sau `/setup.arch-review`: architecture docs pass review
5. Sau `/setup.standards-review`: standards + templates pass review
6. Sau `/setup.rules-review`: rules pass review, có handoff checklist

---

## Risks

<!-- Điền risks phát hiện trong quá trình — xem chi tiết trong phase0-risk-register.md -->

---

## Task Checklist

### Phase 0-A
- [x] `/setup.init` — Evidence Pack skeleton
- [x] `/setup.survey` — Scan repo đích
- [x] `/setup.safety` — Tạo Safety Pack
- [x] `/setup.review` — Review + completion gate ✅ **PASS**

### Phase 0-B
- [ ] `/setup.arch` — Architecture docs
- [ ] `/setup.arch-review` — Review architecture
- [ ] `/setup.standards` — Standards + templates
- [ ] `/setup.standards-review` — Review standards
- [ ] `/setup.rules` — Claude rules
- [ ] `/setup.rules-review` — Review rules + handoff
