# CLAUDE.md — Operating Constitution

**Project:** WBS-TOOL
**Stack:** C#/.NET 10.0 (backend) + React/TypeScript/Vite (frontend)
**Initialized:** 2026-04-01

---

## 1. Mục đích dự án

A Work Breakdown Structure management tool for project planning and task organization. Enables project managers to break down complex projects into manageable components with hierarchical task management, resource allocation, and progress tracking.

---

## 2. Ngôn ngữ làm việc

- Code: English (identifiers, comments, commit messages)
- Tài liệu nội bộ: Tiếng Việt được chấp nhận

---

## 3. Nơi lưu trữ (Authoritative Locations)

| Loại tài liệu | Thư mục | Ghi chú |
|--------------|---------|---------|
| Architecture & design | `docs/architecture/` | overview.md, key-flows.md |
| Standards docs (quy tắc coding, testing, security — không phải source code) | `docs/standards/` | naming conventions, test strategy, checklist |
| Document templates | `docs/standards/templates/` | spec-pack, impl-plan, review-checklist, v.v. |
| Ticket deliverables | `docs/changes/<ticket-id>/` | spec, impl-plan, test-plan cho từng ticket |
| Phase maintenance logs | `docs/maintenance/` | execution-log, decisions, risk-register |
| Safety rules | `.claude/rules/` | 00-safety đến 40-testing |

> **Lưu ý:** Source code của ứng dụng (WBS_BE/, WBS_FE/, v.v.) không nằm trong bảng này.

**Quy tắc:** Không lưu thông tin quan trọng trong chat — phải lưu vào file.

---

## 4. Điều cấm (tóm tắt)

Chi tiết đầy đủ: xem `.claude/rules/00-safety.md`

- Không sửa source code trong Phase 0
- Không paste secrets/API keys vào bất kỳ file nào trong docs/
- Không dùng destructive commands (rm -rf, git reset --hard, force push)
- Không bỏ qua Quality Gate

---

## 5. Quy trình làm việc

1. Nhận task → đọc spec trong `docs/changes/<ticket-id>/`
2. Tuân theo standards trong `docs/standards/`
3. Tuân theo rules trong `.claude/rules/`
4. Để lại evidence trong file, không chỉ trong chat

---

## 6. Lệnh thường dùng

| Mục đích | Lệnh |
|---------|------|
| Build Backend | `cd WBS_BE && dotnet build` |
| Build Frontend | `cd WBS_FE && npm run build` |
| Test Backend | `cd WBS_BE && dotnet test` |
| Test Frontend | `cd WBS_FE && npm run test` |
| Lint Frontend | `cd WBS_FE && npm run lint` |
| Dev Frontend | `cd WBS_FE && npm run dev` |
| Docker Compose | `docker-compose up` |

---

## 7. Chiến lược đọc file

1. **Khai báo mục đích trước khi đọc** — "Tôi đọc file X để [lý do]"
2. **Bắt đầu với diffs và error logs** — đọc rộng hơn chỉ khi thực sự cần
3. **Không đọc:** `node_modules/`, `dist/`, `build/`, `bin/`, `obj/`, lock files, cache dirs
4. Nếu không chắc file nào liên quan → hỏi user trước

---

## 8. Khi bị chặn

| Tình huống | Cách unblock |
|-----------|-------------|
| Cần đọc file bị deny trong settings.json | Hỏi user — giải thích tại sao cần đọc |
| Không rõ spec của task | Đọc `docs/changes/<ticket-id>/spec-pack.md` |
| Standards conflict nhau | Đọc `docs/maintenance/phase0/phase0-decisions.md` |
| Không tìm thấy file cần thiết | Dùng Glob/Grep, không đoán path |
