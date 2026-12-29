# 2026-12-10 收录 Open Capture
- 来源:<https://x.com/aigclink/status/2130859598513106957>
- 项目:Open Capture,位于 `Shubhamsaboo/awesome-llm-apps` 的 `plugins/open-capture` 子目录
- 分类:Agent Skills、MCP 与剪辑工具(skills_mcp)
- 定位:给 coding agent 用的录屏/PR 演示插件,自动录制、按 Screenplay JSON 剪辑并附到 PR
- 许可:子目录 MIT；父仓库整体 Apache-2.0
- 证据提交:`152095ab55af8fcbba36ca560961aedec744ab54`

## 功能摘要
- 支持 Antigravity、Claude Code、Codex、Cursor 及其他 MCP-capable agent；含 `.claude-plugin`、`.codex-plugin`、`.cursor-plugin` 与 MCP 配置。
- 录制桌面/窗口或通过 Playwright CDP 录浏览器；`capture-plan` 先列 3 步镜头并检查敏感信息。
- 声明式 `screenplay.json`:平滑缩放、合成光标与点击波纹、键盘徽章、`>>` 等待加速、字幕、区域高亮、封面帧。
- 两遍隐私遮罩:在重采样前与叠加后各涂一次,避免缩放时像素渗出。
- 导出 VP9 WebM、H.264 MP4、GIF；可把 Before/After 截图或视频并排拼接。
- `capture-share` 在用户确认后把媒体上传到 GitHub PR 或 GitLab MR；`capture-pr-offer` 用本地 PR 视觉变更启发式与 `ask/always/never` 偏好决定是否提议录制。
- 零 npm 依赖:Node.js ≥22 ESM + 系统 `ffmpeg`/`ffprobe`,自带 PNG 编解码、矢量字体与 2D RGBA 合成器。

## 重要边界
- **不是独立仓库**:条目 repo 指向父仓库 `Shubhamsaboo/awesome-llm-apps`；目录内 `package.json` 的 `repository` 也指向该父仓库。排行榜显示的 stars/commits 属于整个 awesome-llm-apps(约 14.7 万 stars),不代表插件本身热度；已把 scope 标为 `adjacent` 并在 boundary 明示。
- 需 Node.js ≥22 与 ffmpeg/ffprobe；macOS 桌面/窗口录制需屏幕录制权限,浏览器录制走 CDP。
- 默认本地、无遥测；只有 `capture-share` 在用户批准后上传媒体到 PR/MR。
- 未安装、未实机录制；作者示例 PR #1441 与演示视频为作者自测。
- MIT 只覆盖插件子目录；示例媒体、字体、第三方依赖与 GitHub/GitLab 条款另计。父仓库整体 Apache-2.0,不覆盖本子目录的 MIT 判定。

## 校验
- `python scripts/refresh_metrics.py` → 152/152 仓库(1 个消失仓库沿用旧快照:genmoai/mochi)。
- `python scripts/build.py` → 16 个生成文件、152 个项目、5 语。
- `python -m unittest discover -s tests` → Ran 22 tests, OK。
- `python scripts/build.py --check` → 16 个文件一致。
