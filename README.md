# ECC-software (bản gọn cho QuickPhoto)

Bản lọc từ [affaan-m/ECC](https://github.com/affaan-m/ECC) (MIT). Chỉ giữ những gì cần cho app Android (Kotlin + Jetpack Compose) và quy trình spec → TDD → review.
Commit gốc dùng để lọc: xem `.upstream-commit`. Bản đầy đủ được giữ ở nhánh `upstream-snapshot`.

## Đã giữ (30 mục)
**Skills (14)** — `.claude/skills/`
- Android/Kotlin: `android-clean-architecture`, `kotlin-patterns`, `kotlin-coroutines-flows`, `kotlin-testing`, `compose-multiplatform-patterns`
- Quy trình: `intent-driven-development` (viết AC), `tdd-workflow`, `verification-loop`, `architecture-decision-records`, `git-workflow`
- Chất lượng: `coding-standards`, `security-review`, `accessibility`, `make-interfaces-feel-better`

**Agents (10)** — `.claude/agents/`
`planner`, `architect`, `code-reviewer`, `kotlin-reviewer`, `kotlin-build-resolver`, `security-reviewer`, `tdd-guide`, `silent-failure-hunter`, `performance-optimizer`, `pr-test-analyzer`

**Commands (6)** — `.claude/commands/`
`/plan`, `/code-review`, `/kotlin-review`, `/kotlin-test`, `/kotlin-build`, `/gradle-build`

## Đã bỏ
- 314 skill, 62 agent, 93 command không liên quan (web, backend, tài chính, homelab, ...)
- hooks, rules, scripts, plugin manifest, cấu hình cho các tool khác (Codex, Cursor, ...)
- `CLAUDE.md` / `AGENTS.md` gốc: chúng sẽ nạp vào mọi thread của QuickPhoto, mà nội dung là để phát triển ECC.

## Lưu ý
- Bước `setup-package-manager.js` trong `tdd-workflow` cần script của ECC, không còn ở đây → bỏ qua bước đó.
- `performance-optimizer` thiên về web; dùng phần chung (đo, tìm điểm nghẽn).
- Muốn thêm một mục: lấy từ nhánh `upstream-snapshot`, đọc kỹ trước khi thêm.

## License
MIT, © 2026 Affaan Mustafa (xem `LICENSE`). Giữ nguyên file LICENSE khi chép.
