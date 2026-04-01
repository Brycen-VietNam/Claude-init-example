# 00-safety — Absolute Prohibitions

**Project:** WBS-TOOL
**Effective:** 2026-04-01

---

## Tuyệt đối không được làm

### Destructive Commands
- KHÔNG dùng: `rm -rf`, `rm -r`, `git reset --hard`, `git push --force`, `git clean -f`
- KHÔNG dùng: `dd if=`, `mkfs`, hoặc bất kỳ lệnh nào ghi thẳng vào disk

### Secrets & Credentials
- KHÔNG đọc hoặc ghi: `.env*`, `*.key`, `*.pem`, `*.p12`, `*.keystore`, `id_rsa*`, `id_ed25519*`
- KHÔNG paste API keys, passwords, tokens vào bất kỳ file nào trong `docs/`
- Nếu cần cấu hình secrets: dùng Secret Manager hoặc `.env.local` (không check vào Git)

### Build Artifacts
- KHÔNG đọc: `node_modules/`, `dist/`, `build/`, `bin/`, `obj/`, `.vs/`, `coverage/`, lock files
- Giới hạn context — các thư mục này quá lớn và không cần đọc trong tác vụ thông thường

### Source Code (Phase 0 only)
- KHÔNG sửa source code của ứng dụng trong Phase 0
- Chỉ được tạo/sửa: `.claude/`, `docs/`

### Quality Gates
- KHÔNG bỏ qua Quality Gate để "tiết kiệm thời gian"
- KHÔNG merge nếu gate chưa Pass

### Database & Backup Files
- KHÔNG đọc hoặc ghi: `*.sql`, `*.dump`, `*backup*.sql`, `*.bak`
- Nếu cần phân tích schema: dùng `db/init.sql` hoặc database documentation

### Production Configuration
- KHÔNG đọc: `appsettings.Production.json`, `*prod*.json`, `*production*.config`
- Production config chứa environment-specific secrets và không nên expose

### SSL/TLS Certificates
- KHÔNG đọc hoặc ghi: `*.crt`, `*.pfx`, `*.jks`, `*.keystore`
- Certificates là sensitive assets

---

## Phải làm

- Ghi lại mọi quyết định vào file (không chỉ trong chat)
- Hỏi user trước khi thực hiện thao tác không rõ ràng
- Nếu phát hiện secrets bị expose: báo ngay cho user, không tự xử lý
- Kiểm tra settings.json allow/deny list trước khi đọc file không chắc chắn

---

## Lý do deny/ask policy

| Rule | Lý do |
|------|-------|
| Deny destructive commands | Ngăn mất dữ liệu — những lệnh này không thể hoàn tác |
| Deny secrets files | Ngăn Claude đọc credentials vô tình → leak secrets |
| Deny build artifacts | Tối ưu context — dirs lớn, không cần trong tác vụ thông thường |
| Deny production config | Production configs chứa environment-specific secrets + connection strings |
| Deny database backups | Backups là sensitive, có thể chứa PII hoặc production data |
| Ask git push/commit | Human confirmation — những lệnh này thay đổi remote repository |
| Ask docker/kubectl/terraform | Infrastructure changes — cần human review trước khi execute |
| Ask npm publish | Package publishing — cần confirmation trước release |

---

<!-- HTML comment pointer for Phase 0-B standards integration
Related standards will be defined in docs/standards/ and referenced here via:
- docs/standards/security.md — Secret management, credential handling
- docs/standards/testing.md — Build artifact strategy
-->
