# Phase 0 — Operations Policy

**Project:** WBS-TOOL
**Initialized:** 2026-04-01

---

## Mục đích thư mục này

`docs/maintenance/phase0/` lưu trữ toàn bộ evidence của Phase 0 (Safety & Foundation).
Đây là **nguồn chân lý duy nhất** cho các quyết định được đưa ra trong phase này.

---

## Các file và vai trò

| File | Vai trò | Cập nhật khi nào |
|------|---------|-----------------|
| `phase0-plan.md` | Plan + checklist ban đầu | Viết 1 lần trước khi bắt đầu |
| `phase0-execution-log.md` | Log từng action đã thực hiện | Append sau mỗi step |
| `phase0-decisions.md` | Các quyết định + lý do | Ghi ngay khi có quyết định |
| `phase0-risk-register.md` | Risks phát hiện + biện pháp | Ghi khi phát hiện risk |
| `phase0-review.md` | Self-review + Pass/Fail | Viết sau khi tất cả steps xong |

---

## Ai cập nhật, khi nào

- **Claude Code** cập nhật log, decisions, risk-register trong quá trình chạy commands
- **User** xác nhận và có thể bổ sung thêm sau mỗi step
- **phase0-review.md** được tạo tự động bởi `/setup.review` nhưng user phải xác nhận judgment

---

## Authoritative order

Nếu có conflict giữa chat và file: **file là đúng**.
Nếu có conflict giữa các files: `phase0-decisions.md` là authoritative cho decisions,
`phase0-review.md` là authoritative cho final judgment.
