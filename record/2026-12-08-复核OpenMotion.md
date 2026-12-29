# 2026-12-08 复核 OpenMotion（已在合集内）

用户提供 <https://github.com/nexu-io/openmotion>。该项目已在 `agent_production` 分类、scope `core`，本次不重复添加；按最新 README（2026-12-07）复核并更新条目。项目总数仍为 139。

## 本次更新

- 证据提交 `fcbaa2b0` → `45d5bf31`，证据从 3 条扩到 9 条：定位、HTML 代码视频/Studio/MP4、BYOA/BYOK、Motion.md、媒体模型、Cloud MCP OAuth、Node 26.11.1、Chrome/FFmpeg、Apache-2.0 边界。
- 描述更新为「全栈 agentic 视频工作台」：参考视频 → 本地 agent 拆解并在 HTML/CSS/JS 中重建 → BYOK 模型网关补图/视频/音乐/TTS → Studio 时间线 → MP4；Motion.md、300+ 模板指南、22 个 agent。
- 边界补齐：默认 Agent 路径是**托管 Cloud MCP（OAuth 2.1）**；本地源码需 Node 26.11.1 + Chrome/Chromium + FFmpeg/FFprobe；Skill 单独安装只复制说明、不连 MCP；BYOK 生成按各提供商计费，软件无订阅/按渲染费；发布/排期/平台连接仍是 planned，目前按 9:16/16:9/1:1 分别导出后手动上传；参考视频/人物/音乐/品牌需授权，HyperFrames 引擎固定 0.9.7。
- `reviewed_at` → 2026-12-08；分类、scope、baseline（false）不变。

## 指标

收录时 19,068 stars、1,894 forks、30 天 898 次提交、90 天 906 次提交，最后提交 2026-12-07；维护分 94.2。数字仅反映 GitHub 活跃度。

## 未验证

未下载桌面安装包、未连接 Cloud MCP、未跑本地源码或渲染；能力描述来自固定提交 README。BYOK 模型、模板、媒体、字体与第三方组件的许可仍需按各自 LICENSE/NOTICE 核验。

## 校验

`python scripts/refresh_metrics.py` → 139/139；`python scripts/build.py` → 16 个生成文件、139 个项目、5 语；`python -m unittest discover -s tests` → Ran 22 tests, OK；`python scripts/build.py --check` → 16 个文件一致。指标快照 `2026-12-07T16:54:03+00:00`。
