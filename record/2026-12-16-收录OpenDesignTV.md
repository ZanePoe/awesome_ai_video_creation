# 2026-12-16 收录 OpenDesign TV
- 来源:<https://x.com/tuturetom/status/2133163979937661242>
- 项目:<https://github.com/nexu-io/opendesign-tv>
- 分类:剪辑器与制作工作台(workbenches),scope core
- 定位:开源本地优先全栈 AI 影视/短剧工作台(Higgsfield/LibTV 替代),无限画布 + 22 种本地 Agent + MCP + BYOK 模型网关
- 许可:Apache-2.0(仓库代码)+ 专有 `@powerformer/vela-cli` 与第三方组件(`custom`)
- 证据提交:`8826a725351dddf74ebdc11be02d9afbd91ad093`

## 功能
- 无限画布 DAG:`text`/`script`/`director`/`image`/`video`/`audio`/`editor` 节点,分镜模式、角色/风格一致性锁、多 take A/B 对比、v1/v2 回溯、时间线、节点实时计费。
- 22 种本地 coding agent(BYOA)经 41 个 MCP 工具和 MCP Resources 驱动剧本拆解、角色、分镜、关键帧、视频、口型、配音、FFmpeg 1080p+SRT 合成;支持 stdio 与 Streamable HTTP(`127.0.0.1:41730/mcp`)。
- 双模模型网关:BYOK(AtlasCloud/Fal/WaveSpeed/OpenAI 兼容)或 OpenDesign Go 登录;README 称 631+ 模型;SSE 进度、异步 job、SHA-256 optimistic lock、1200s 超时。
- 项目为本地文件夹(`project.json`、canvas JSON、assets、sessions),可打 `.opentv.zip`;Electron 桌面(macOS/Windows/Linux)与 Web Studio;本地化多语言配音/口型/字幕工作流。
- Sculta 零 GPU 纯 Rust 3D 白模生成/多视角预览接入 `Image -> Video` DAG(`skills/opentv-3d-sculta`、`server/media/sculta.ts`);另有 `scripts/local-h3` 本地 MiniMax H3 安装/诊断脚本。
- README 声明 210+ 模板、示例成片、5 个 Sculta 3D 集、16 个 Director Skills;仓库树实际可见 4 个 `templates/workflows`、17 个 `skills` 目录与 `examples/`。

## 关键边界
- **不是零成本/包赚工具**:多数模型调用需 BYOK key 或 OpenDesign Go 付费登录;README 的 1/10 成本、$1.50–3.50/集、播放量/收入/上架赚钱均为示例或营销口径,未独立复现。
- **README 自身口径冲突**:顶部称 210+ 模板;`Shipped Today vs Roadmap` 写 Shipped 仅 4 个内置模板 + Save Any Canvas,Roadmap 仍列 TOP 100 模板。本地 MiniMax H3/ComfyUI“一键桌面”仍列在 Roadmap;仓库实际有 `scripts/local-h3` 与 `opentv_local_h3_status`,但未验证真实本地出片。该脚本要求 NVIDIA ≥8GB VRAM 或 Apple Silicon ≥24GB 统一内存,并需约 135GB 权重。
- **不是内建 Blender**:3D 是外调 Rust Sculta(其 skill 明确 GPL-3.0 边界,不得并入 `package.json`),只有白模/多视角调度,不是完整 Blender 或 25 万行代码的证明。
- 运行需 Node.js ≥22.19、FFmpeg/FFprobe;Web 源模式需 `ATLASCLOUD_API_KEY` 或 Go 登录;Electron 打包容积与平台支持以 Releases 为准。
- 本地 server/MCP 默认绑定 `127.0.0.1:41730`;HTTP MCP 对外暴露需自管访问控制;未知 Agent 执行结果应先查 job/provider 再决定是否重生成。MCP 执行必须显式 `nodeIds` 或 `all: true`,空/歧义 scope 会被拒绝。
- 生成内容、角色/声音/肖像、模板、社区作品、模型服务与 ReelShort/DramaBox/红果/TikTok 等发行平台各自条款;需遵守 AI 标识、版权和平台政策,不保证过审、播放或收益。
- **许可 composite**:仓库 LICENSE 为 Apache-2.0,但 NOTICE 说明桌面包含 UNLICENSED 的 `@powerformer/vela-cli` 0.1.14(Apache 不授权该二进制)、FFmpeg/ffprobe LGPL/OpenH264、Windows GCC runtime 等;模板/字体/素材与模型另计。
- 仓库 2026-12-14 创建、24 stars/0 forks、361 commits(30d、90d)、最新 release v0.1.1;非常新,未安装、未实跑。

## 校验
- `python scripts/refresh_metrics.py` -> 158/158 仓库(1 个消失仓库沿用旧快照:genmoai/mochi)。
- `python scripts/build.py` -> 16 个生成文件、158 个项目、5 语。
- `python -m unittest discover -s tests` -> Ran 22 tests, OK。
- `python scripts/build.py --check` -> 16 个文件一致。
