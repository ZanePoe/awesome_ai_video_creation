# 2026-12-09 收录 Studio（ai-video-editor）

- 项目:<https://github.com/sabbirhasan2304-sys/ai-video-editor>
- 来源:<https://x.com/DavidAlexlvw/status/2130534405131448321>
- 分类:剪辑器与制作工作台(`workbenches`),core
- 定位:本地 AI 剪辑器,浏览器时间线 + 34 工具 MCP server
- 许可:MIT(应用)+ 可选 Remotion/FFmpeg 另行遵守
- 证据提交:`feef50cec3813af24162dd3b03de88da663d6fde`

## 收录理由

Studio 把本地剪辑器做成 MCP 服务:浏览器时间线与 stdio MCP server 共用同一工程,Agent 的每次剪切、缩放、调色、字幕、图形叠加、QA 与 ffmpeg 导出都实时出现在时间线上,可 Ctrl+Z 或继续手改。34 个工具覆盖「看」(渲染帧、接触表、示波器、转写)、「分析」(静音、场景、响度)、「编辑」(一个 `edit` 工具含 35 种操作)、QA 与导出;19 种字幕样式和图形由内置渲染器画,无需浏览器;渲染全走 ffmpeg。

归入工作台而非 Skills:主体是可在浏览器操作的时间线编辑器,MCP 是它的 Agent 接口。

## 边界与风险

- **0.2 早期版本**。仅在 macOS Apple Silicon + Node.js 22/24 跑过 setup、测试、smoke 与 example;Linux/WSL/Windows 有代码路径但未实测,CI 尚无结果。
- Claude Code 完整会话未验证,其他 MCP 客户端未试。
- 自动 Whisper 字幕未运行(未装引擎);SRT 导入已验证。Whisper、Lottie、Remotion 为可选;Remotion 非 MIT(个人与 ≤3 人公司免费,大公司需付费),默认不装。
- 需 Node.js 22.12+ 与 PATH 中 ffmpeg/ffprobe;默认监听 `127.0.0.1` 且无登录,`STUDIO_HOST=0.0.0.0` 会暴露到网络。
- 示例是 ffmpeg 生成的测试素材,不是真实拍摄;画质与兼容性未独立复现。推文称「仅在苹果 M 芯片 Mac 跑通」与 README 一致。

## 指标

2 stars、0 forks、30/90 天各 19 次提交,最后提交 2026-12-08;维护分 45.5。仓库创建于 2026-12-08,数据样本极短。

## 校验

`python scripts/refresh_metrics.py` → 143/143;`python scripts/build.py` → 16 个生成文件、143 个项目、5 语;`python -m unittest discover -s tests` → Ran 22 tests, OK;`python scripts/build.py --check` → 16 个文件一致。四语 `locales/{en,es,hi,fr}/entries.json` 已同步。
