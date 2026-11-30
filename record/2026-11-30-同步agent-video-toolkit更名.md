# 2026-11-30 同步 agent-video-toolkit 仓库更名

收录 ComfyReel 并刷新全量指标时，`validate()` 的 canonical 校验失败：`digitalsamba/claude-code-video-toolkit` 的 GitHub 规范名已变为 `digitalsamba/agent-video-toolkit`（旧地址仍重定向，新 README 写明 "Formerly Claude Code Video Toolkit (`claude-code-video-toolkit`). Old links and clones still work."）。与 `awesome_novel_writing` 的 Pagekin 更名处理同一口径。

已同步的内容：

- `data/projects.json`：`repo` 与 `name` 改为 `digitalsamba/agent-video-toolkit` / `Agent Video Toolkit`；三条证据 URL 与 `license_review.source` 换成新仓库路径，`evidence_commit` 保持 `b3437fcd462c23b3c46cfd28f8cb61b71039269b`（该提交在新仓库中可解析，`blob/<sha>` 链接有效）。
- `locales/{en,es,hi,fr}/entries.json`：条目键改为新 `repo`，文案未改（描述仍以固定提交的 README 为准，那里写的是 Claude Code）。
- `boundary` 追加一句更名事实与新定位（面向多种 coding agent），`reviewed_at` 保持 2026-11-24：没有因为更名把功能重新标为刚刚核验，也未重跑证据行号。
- 生成文件（README、`docs/projects.md`、`docs/rankings.md`、`data/rankings.csv`、四语镜像）由 `scripts/build.py` 重出；`record/2026-11-24-收录ClaudeCodeVideoToolkit.md` 作为审计记录保留原名，不改写。

指标变化：2,851 Stars、543 次 90 天提交、最后提交 2026-11-29。

校验：`refresh_metrics.py` → 114/114；`build.py` → 16 个生成文件、114 个项目；`unittest` → Ran 22 tests, OK；`build.py --check` 幂等。
