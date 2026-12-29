# 2026-12-26 收录 AI Canvas Tauri

- 项目:<https://github.com/Tenney95/AI-Canvas-tauri>
- 帖子:<https://x.com/iSm1le_/status/2136658169011273901>
- 分类:视频编辑与制作工作台（`workbenches`），范围 `restricted`
- 定位:本地优先 AI 短剧无限画布工作台（Tauri 2 + React 19 + React Flow 12，README 徽章 v0.12.2）；角色库整剧共用、每集独立画布，剧本/角色/分镜/图像视频生成同画布完成，集成 ComfyUI、对话 Agent 与 MCP。
- 许可:根 LICENSE 为自定义 AI Canvas Tauri Source-Available License（明确非 OSI 开源），GitHub SPDX 为 `NOASSERTION`；仅允许学习、研究、非商业/内部使用与保留声明的非商业分享，禁止未经书面授权的套壳销售、白标、源码转售与商业再分发。

## 核验结论

- **帖子核心属实**：无限画布节点组织文本/图像/视频/音频/动画/Markdown/分镜/全景/3D 导演台（README L15-L17、L113）；剧集栏保存完整剧本后 AI 提取全剧人物/场景/道具、预览确认入库，各集另行绑定出场清单（L130）；分镜由剧本生成并补摄影与资产引用（L126）；可直接执行本地/多服务器 ComfyUI、RunningHub 等云工作流和云端模型（L119），ComfyUI 工作流必须是 API 格式 JSON、内置 15 个工作流（`doc/ComfyUI工作流集成说明.md` L132、L138）；对话 Agent 可按授权调度智能体/Skill 改画布、生成媒体并沉淀项目记忆（L133）；MCP 可外部控制画布与媒体（L139）；内置多轨视频剪辑器可导出（L132）。
- **与帖子“免费开放、不要钱”的关键差异**：
  - **不是 OSI 开源**：根 LICENSE L1-L9 明示源码可用许可、并非 OSI 定义的开源协议，公开源码不授予商业再分发、套壳销售或白标授权；README L235-L239 重申禁止套壳销售/白标分发/源码转售/商业再分发，商业授权须另签书面协议（LICENSE L104-L109）。仅允许学习、研究、非商业/内部使用与保留声明的非商业分享修改版（LICENSE L40-L52）。本条按合集口径记为 `source_available` + `restricted`，而非“开源免费”。
  - **MIT 尚未生效**：README L11 称 Stars 达 10,000 时项目自有代码转 MIT，本次核验约 513 stars、条件未触发；在此之前仍以当前 Source-Available 条款为准。
  - **生成不是零成本**：本地 ComfyUI 需自备服务/模型/自定义节点/显存；云工作流、RunningHub、火山方舟等按量计费。README 赞助商的免费额度、折扣与每秒价格为赞助口径，未独立核验；批量“用量统计”只是本地估算、不等于官方账单（L148）。
- **在线版与桌面版差异**：在线版适合首屏体验与演示画布；用户插件、文件系统、凭据存储、独立窗口、3D 导演台、本地模型等依赖 Tauri 桌面环境，完整功能以桌面安装包为准（L32、L150、L194）。源码构建需 Node.js（Vite 8 要求，建议 LTS）、Rust stable，Windows 另需 VS Build Tools 2022（L169-L176）。
- **ComfyUI 边界**：默认服务地址 `http://127.0.0.1:8188`，未配置时执行直接报错；绑定服务器删除/失效时禁止改发默认服务器（ComfyUI 说明 L34-L35）。内置 15 个工作流不安装其模型与节点依赖，目标 ComfyUI 必须自备（L138-L150）。
- **安全与数据**：外部 MCP 默认关闭，同机优先 stdio、远程明文 HTTP 仅限可信网络，但持令牌客户端可修改项目并调用付费模型（L139）；JavaScript 插件受限运行，可信 Python 插件以当前用户权限执行（L128）；项目内容默认本地保存（L140），但云模型调用与可选 S3 云同步会外发内容。
- 第三方：Excalidraw 设计参考为 MIT 文件（README L243），React Flow、ComfyUI 节点/模型、云服务与生成内容、角色肖像/声音权利各自许可，见 LICENSE 第七条。未安装、未实跑。
- 证据固定提交:`b4a60326d01876db466b9afbf3f5f76d1b67d0fe`（默认分支 `master`，2026-05-27 创建，截至刷新约 513 stars / 100 forks）。

## 校验

`python scripts/refresh_metrics.py`、`python scripts/build.py`、`python -m unittest discover -s tests -v`、`python scripts/build.py --check`；`locales/{en,es,fr,hi}/entries.json` 同步补齐 `description`/`boundary`/`license_label`/`license_note`，非中文条目 CJK 检查为 0。
