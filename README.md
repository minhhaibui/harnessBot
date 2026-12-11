# harnessBot

Dữ liệu retro telemetry theo tuần của harness (Claude Code) — ShopVid / AG Survey.

Mỗi file `YYYY-Www.json` là một tuần, gồm:

- `metrics` — số liệu tổng hợp (sessions, toolErrors, retryLoops, classifierDenials, corrections, compacts…)
- `samples` — mẫu sự kiện trong tuần (`kind`, `project`, `day`, `text`)
- `errorKinds` — thống kê lỗi theo loại lệnh/tool

Nguồn: `second-brain/private/harness/`. Repo private, backup cá nhân.
