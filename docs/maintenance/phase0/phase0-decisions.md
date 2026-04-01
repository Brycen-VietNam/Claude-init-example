# Phase 0 Decisions

**Project:** WBS-TOOL
**Started:** 2026-04-01

Format mỗi entry:
```
## [YYYY-MM-DD] Decision: Tên quyết định
**Quyết định:** ...
**Lý do:** ...
**Thay thế đã xem xét:** ... (nếu có)
**Ảnh hưởng:** ...
```

---

## [2026-04-01] Decision: Deny/Ask Policy Configuration
**Quyết định:** Cấu hình deny/ask rules trong `.claude/settings.json` với đầy đủ build artifact và sensitive file exclusions

**Lý do deny destructive commands:** Ngăn mất dữ liệu vô tình do lệnh không thể hoàn tác (rm -rf, git reset --hard, force push)

**Lý do deny secrets/credentials:** Ngăn Claude đọc/ghi credentials, API keys, tokens vô tình → tránh secret leak

**Lý do deny build artifacts:** Tối ưu context window — build dirs (node_modules/, bin/, obj/, dist/) rất lớn, không cần đọc trong tác vụ thông thường

**Lý do deny production config:** appsettings.Production.json và *prod*.json chứa environment-specific secrets và connection strings

**Lý do deny database/backup files:** *.sql, *.dump, *.bak là sensitive assets, có thể chứa PII hoặc production data

**Lý do ask cho git push/commit:** Cần human confirmation trước khi thay đổi remote repository

**Lý do ask cho docker/kubectl/terraform:** Infrastructure changes — cần human review trước execute

**Bổ sung của dự án này:** 
- *.sql, *.dump, *backup*.sql, *.bak — database backups
- appsettings.Production.json, *prod*.json, *production*.config — production config
- *.crt, *.pfx, *.jks, *.keystore — SSL/TLS certificates

**Thay thế đã xem xét:** 
- Allow all → quá nguy hiểm, dễ bị leak secrets hoặc mất data
- Ask all → quá phiền, yêu cầu confirmation cho mỗi thao tác

**Ảnh hưởng:** 
- Bảo vệ secrets và credentials khỏi accidental exposure
- Giới hạn context — giữ read requests trên files có liên quan
- Yêu cầu human approval cho infrastructure/remote changes
