🌐 [English](../../README.md) · **简体中文** · [Español](../es/README.md) · [हिन्दी](../hi/README.md) · [Français](../fr/README.md)

# awesome_ai_video_creation

**开源 AI 视频生成、剪辑、知识短视频、数字人、Agent Skills、ComfyUI 与媒体 CLI 合集。**

Curated open-source AI video generation, editing, agentic production, code-to-video, digital presenters, ComfyUI workflows, media CLIs, and benchmarks — with evidence-linked descriptions and reproducible GitHub maintenance rankings.

本目录覆盖从合法素材获取、脚本与镜头规划、图像/视频生成、数字人、时间线剪辑、字幕配音、动效、质检到导出的完整链路。模型、工作台、Skill、CLI 和 benchmark 分开分类。

[分类目录](#分类目录) · [项目详表](docs/projects.md) · [CLI 对比](docs/cli-comparison.md) · [排序](docs/rankings.md) · [检索记录](docs/research.md) · [贡献](CONTRIBUTING.md)

```mermaid
flowchart LR
    A[主题 / 脚本 / 素材] --> B[镜头规划 / 故事板]
    B --> C[实拍 / 生成模型 / 代码动效]
    C --> D[时间线 / 字幕 / 配音 / 音乐]
    D --> E[审片 / 质检 / 修复]
    E --> D
    E --> F[导出 / 发布包]
```

首版提供可复核的生态地图，不声称穷尽所有视频模型、商业 API 或传统 NLE 插件。

## 分类导航

[视频编辑器与制作工作台](#视频编辑器与制作工作台) · [Agent 视频生产与自动化](#agent-视频生产与自动化) · [知识类短视频、切片与讲解](#知识类短视频切片与讲解) · [Agent Skills、MCP 与剪辑工具](#agent-skillsmcp-与剪辑工具) · [Code-to-video 与动效](#code-to-video-与动效) · [动画、3D 与编码基础组件](#动画3d-与编码基础组件) · [ComfyUI 与开源视频生成](#comfyui-与开源视频生成) · [数字人、肖像动画与唇同步](#数字人肖像动画与唇同步) · [下载、采集、转码与素材 CLI](#下载采集转码与素材-cli) · [评测、研究与外部索引](#评测研究与外部索引) · [历史与受限版本](#历史与受限版本)

## 当前收录

**180 个项目，其中 22 个为用户参考项目，158 个为本轮新增。** 功能核验：2026-12-29；指标快照：`2027-01-01T10:00:19+00:00`（UTC）。

每个分类先按维护状态分层，再综合 star（40%）、90 天默认分支提交（35%）和最近提交（25%）排序。维护分不代表成片质量、模型能力、版权安全或生产成熟度。

## 活跃核心项目速览

仅展示核心候选、开放许可证已核验且近 90 天有提交的项目；受限许可、基础模型、研究基准和相邻工具不进入此表。

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 |
| --- | --- | --- | --- | --- | --- |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | 基于 HTML/CSS/JS 的代码视频与 Agent Skill 生态，可从 Remotion 等迁移并逐帧验证。 | 117,831 | 5,003 | 2027-01-01 | 100.0 |
| [Concat](https://github.com/jub0t/Concat) | 免费开源、跨平台（macOS/Windows/Linux/Android）的多轨视频编辑器：自动字幕、声音分离、TTS/声音克隆、抠像/色键/遮罩、动画与关键帧、100+ 特效/转场、速度曲线、代理与最高 4K60/10-bit 导出；内置 MCP server 与 JSON-RPC API 供 agent/脚本剪辑。 | 31,246 | 1,154 | 2026-12-30 | 95.4 |
| [FFmpeg Skill](https://github.com/kajisho5/ffmpeg-skill) | 为 coding agent 提供本地 FFmpeg 剪辑、字幕、格式导出和输出检查的 CLI 与 MCP。 | 19,916 | 1,072 | 2027-01-01 | 94.4 |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 面向 coding agent 的多管线视频生产系统，覆盖研究、脚本、素材、配音、字幕和渲染。 | 92,355 | 273 | 2026-12-24 | 94.3 |
| [OpenMotion](https://github.com/nexu-io/openmotion) | 全栈 agentic 视频工作台与 Claude Motion/CapCut 开源替代：上传或粘贴参考视频，本地 agent 拆解镜头与转场并用 HTML/CSS/JS 重建，缺失素材走 BYOK 模型网关（图/视频/音乐/TTS），在 Studio 时间线改节奏后导出 MP4；提供 Motion.md 格式、300+ 模板指南与 22 个 agent 接入，可导入 HyperFrames 工程 ZIP 继续编辑，公开 MCP 扩至 23 个名称（含 OpenGame 只读模板目录与 Design Studio HTML 工具）。 | 21,899 | 955 | 2026-12-29 | 93.8 |
| [OpenFilm](https://github.com/openfilm/openfilm) | 让 coding agent 以代码创建、检查、编辑和渲染视频，并提供可编辑界面。 | 12,880 | 540 | 2027-01-01 | 92.8 |
| [cinetic](https://github.com/Leonxlnx/cinetic) | 为 coding agent 设计的动效制作 Skill（Cinetic Studio 3.1）：给一段发布、演示、更新或解说简报即协助写脚本、动画画面、卡音乐、检查导出，交付成片与可改源码；默认 1920×1080 60fps，Codex/Claude Code 插件同时含既有 v2 Remotion 套件供旧项目继续使用。 | 17,114 | 1,153 | 2026-12-26 | 92.3 |
| [EffectCraft](https://github.com/storytold/effectcraft) | 纯 Rust 写的开源动效与合成工作室：关键帧、308 种效果、图层样式、表达式、3D 摄像机与灯光、渲染队列，原生跑在 macOS、Windows、Linux 与浏览器。 | 10,343 | 8,197 | 2027-01-01 | 92.1 |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | 支持大量站点的功能丰富命令行音视频下载器。 | 219,979 | 155 | 2026-12-26 | 92.0 |
| [Bloodshot](https://github.com/anomalyco/bloodshot) | Anomaly（OpenCode 母公司）开源的代码优先电影引擎：用 Blood 语言把整部影片写成 t_ns -> Frame 的确定性程序，单文件编译为约 5 MB 原生二进制（Linux/Windows 另需 wgpu-native、FFmpeg 与系统媒体/字体库）、逐帧独立渲染；在同一代码库内完成 3D 程序化建模与贴图（车床/扫掠/放样/样条/SDF 布尔与雕刻、glTF/GLB 导入导出）、路径追踪与 OpenPBR 着色、流体/布料/火焰/碎裂/毛发等模拟与特效、2D 动态字与合成、剪辑时间线，以及拟音/音乐合成与 BS.1770-4 响度母带；CPU 毫秒级逐帧检查、--pick 像素检视、catalog API 搜索与 --set 免重编译调参面向 Agent 快速迭代，并附 skills/bloodshot Agent Skill 与示例长片 Celadon（2 秒 3D 路径追踪）/Copper Relay（2.5 秒 2D+音频）。 | 8,658 | 803 | 2027-01-01 | 91.5 |
| [Agent Video Toolkit](https://github.com/digitalsamba/agent-video-toolkit) | 为 Claude Code 提供脚本、配音、音乐、图像与视频生成、质检、渲染和发布的 Skills、模板、命令与工具，并可迁移到 Codex、Kiro CLI。 | 3,231 | 1,110 | 2026-12-31 | 88.0 |
| [Clypra](https://github.com/AIEraDev/Clypra) | Rust/Tauri/React 构建的硬件加速跨平台视频编辑器。 | 3,419 | 1,197 | 2026-12-30 | 87.8 |

## 分类目录

`★用户参考` 表示用户直接提供的项目。模型、编辑器、Skill、CLI 与 benchmark 分开分类。

| 分类 | 数量 | 维护排序靠前的项目 |
| --- | --- | --- |
| 视频编辑器与制作工作台 | 28 | Concat、EffectCraft、Clypra |
| Agent 视频生产与自动化 | 11 | OpenMontage、OpenMotion、Rea Video |
| 知识类短视频、切片与讲解 | 12 | PeakCut、Clipmint、NeonClipping |
| Agent Skills、MCP 与剪辑工具 | 50 | Open Capture、FFmpeg Skill、Agent Video Toolkit |
| Code-to-video 与动效 | 15 | HyperFrames、Remotion、cinetic |
| 动画、3D 与编码基础组件 | 30 | three.js、Godot、Motion |
| ComfyUI 与开源视频生成 | 10 | VRGameDevGirl AI Video Builder、LTX-Video、HunyuanVideo |
| 数字人、肖像动画与唇同步 | 5 | SadTalker、LiveTalking、MuseTalk |
| 下载、采集、转码与素材 CLI | 9 | FFmpeg、yt-dlp、Downvid |
| 评测、研究与外部索引 | 9 | Awesome AI Video for Creators、PrevisWorld、Aurora / AgentEdit-Bench |
| 历史与受限版本 | 1 | Palmier Pro |

### 视频编辑器与制作工作台

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Concat](https://github.com/jub0t/Concat) · ★用户参考 | 免费开源、跨平台（macOS/Windows/Linux/Android）的多轨视频编辑器：自动字幕、声音分离、TTS/声音克隆、抠像/色键/遮罩、动画与关键帧、100+ 特效/转场、速度曲线、代理与最高 4K60/10-bit 导出；内置 MCP server 与 JSON-RPC API 供 agent/脚本剪辑。 | 31,246 | 1,154 | 2026-12-30 | 95.4 | AGPL-3.0-or-later（可选商业许可） |
| [EffectCraft](https://github.com/storytold/effectcraft) | 纯 Rust 写的开源动效与合成工作室：关键帧、308 种效果、图层样式、表达式、3D 摄像机与灯光、渲染队列，原生跑在 macOS、Windows、Linux 与浏览器。 | 10,343 | 8,197 | 2027-01-01 | 92.1 | MIT OR Apache-2.0 |
| [Clypra](https://github.com/AIEraDev/Clypra) · ★用户参考 | Rust/Tauri/React 构建的硬件加速跨平台视频编辑器。 | 3,419 | 1,197 | 2026-12-30 | 87.8 | MIT |
| [OpenDesign TV](https://github.com/nexu-io/opentv) · 许可注意 | 开源本地优先全栈 AI 影视/短剧工作台（Higgsfield/LibTV 替代，OpenDesign 产品线）：无限画布 DAG（text/script/director/image/video/audio/editor 节点）、分镜/角色一致性锁/多 take 对比/时间线、互动影游（Interactive Film-Game）故事创作/校验/模拟/导出；22 种本地 Agent 经 50 个 headless MCP 工具与 MCP 资源驱动剧本、角色、分镜、出片、配音与 FFmpeg 1080p+SRT 合成；BYOK（AtlasCloud/Fal/WaveSpeed/OpenAI 兼容）或 OpenDesign Go 双模模型网关，README 称 631+ 模型；Electron 桌面与 Web Studio，含 Sculta 零 GPU 3D 白模调度与 210+ 模板/示例声明。 | 2,994 | 1,042 | 2027-01-01 | 87.8 | Apache-2.0（仓库代码）+ 专有 vela-cli 与第三方组件 |
| [Editroom](https://github.com/robbietilton/Editroom) · 许可注意 | macOS 原生 Swift 视频编辑器：4K 实时剪辑不建代理，内置调色、变速曲线、转场、混音与响度目标导出，还能用自然语言让 Claude、ChatGPT 或端侧模型下刀。 | 3,694 | 690 | 2026-12-28 | 87.4 | MIT（应用）+ 内置 FFmpeg LGPL-2.1+、Sparkle MIT |
| [Jellyfish](https://github.com/Forget-C/Jellyfish) | AI 短剧生产工作台，覆盖剧本拆解、分镜、角色与场景资产管理、镜头生成和导出。 | 7,853 | 2,352 | 2026-12-15 | 86.8 | Apache-2.0 |
| [CozyClay](https://github.com/HaD0Yun/CozyClay) · ★用户参考 | 浏览器内的场景搭建、角色走位、镜头剪切与 AI 视频预演工具。 | 1,865 | 1,528 | 2026-12-31 | 85.9 | AGPL-3.0 |
| [OpenReel Video](https://github.com/Augani/openreel-video) · ★用户参考 | 浏览器与桌面端开源时间线编辑器，支持剪切、字幕、混音和无水印导出。 | 6,929 | 248 | 2026-12-28 | 85.6 | MIT |
| [OpenDirector](https://github.com/ThinkFlowLab/OpenDirector) | 从对话、画布、素材组织到时间线导出的 Agent 视频创作工作流。 | 1,509 | 840 | 2027-01-01 | 85.4 | Apache-2.0 |
| [OpenChatCut](https://github.com/0xsline/OpenChatCut) · ★用户参考 | 本地优先的对话式 AI 视频编辑器，含多轨时间线、Agent Skills、MCP 与 Remotion 渲染。 | 3,953 | 257 | 2027-01-01 | 85.0 | AGPL-3.0 |
| [WeftCut](https://github.com/WeftCut/WeftCut) | 免费开源跨平台 AI 剪辑器（Electron + Rust）：本地 MCP server 把放置、裁剪、分割、字幕、混音、关键帧与导出等整套剪辑动作开放给 Claude、Codex、Cursor 等 MCP 客户端，编辑实时落到正在播放的时间线；带时间线 diff、检查点/回滚、Tacks 批注、代码写的 Motif 动效，以及 H.264/HEVC/AV1/ProRes 导出。 | 887 | 868 | 2026-12-31 | 83.4 | MIT（应用）+ FFmpeg 双轨另行遵守 |
| [AI Canvas Tauri](https://github.com/Tenney95/AI-Canvas-tauri) · 许可注意 | 本地优先的 AI 短剧无限画布工作台（Tauri 2 + React 19 + React Flow 12，README 徽章 v0.12.2）：把文本、图像、视频、音频、动画、Markdown、分镜、全景与 3D 导演台组织为可连接节点；角色库与项目记忆整剧共用、每集独立画布，剧集栏保存完整剧本后 AI 提取全剧人物/场景/道具预览确认入库，分镜由剧本生成并补摄影与资产引用；画布内可直接执行本地/多服务器 ComfyUI 工作流（API 格式导入、参数浮层、结果回填）、RunningHub 等云工作流与云端模型，内置视频剪辑器可多轨导出，对话 Agent 可按授权调度智能体/Skill 修改画布、生成媒体并沉淀项目记忆，MCP 可外部控制画布与媒体，配置后也可经 AI 应用节点与插件扩展。 | 528 | 1,487 | 2027-01-01 | 81.7 | AI Canvas Tauri Source-Available License（自定义源码可用，非 OSI 开源） |
| [MakeMyClip Editor](https://github.com/MakeMyClip/editor) | 用本地浏览器时间线、CLI、MCP 和 Skill 封装 FFmpeg 剪辑能力。 | 152 | 527 | 2026-12-31 | 77.1 | MIT |
| [ComfyReel](https://github.com/jtydhr88/ComfyReel) | 跑在自己 ComfyUI 里的开源无限画布影视工作台：剧本、角色、镜头、片段、音乐与配音都是节点，含 3D Director、多轨时间线 Smart Edit 与可驱动全部功能的 Agent/MCP。 | 310 | 279 | 2027-01-01 | 76.6 | MIT |
| [火宝短剧 Huobao Drama](https://github.com/chatfire-AI/huobao-drama) · 许可注意 | 一句话或粘贴小说即可自动改写剧本、出图、生成分镜视频、配音、上字幕并合成整部短剧的 Web/桌面平台，后端由 Mastra Agent 编排且技能可在界面编辑。 | 18,769 | 42 | 2026-12-17 | 76.5 | CC BY-NC-SA-4.0（禁止商用） |
| [CutVoke](https://github.com/frankShan001/CutVoke) | 本地优先的跨平台开源视频剪辑器，内置 MCP server，让 Claude Code、Codex、Cursor 等 Agent 与人在同一条非破坏性多轨时间线上剪辑。 | 81 | 699 | 2027-01-01 | 75.3 | MIT |
| [YUZU Creator Studio](https://github.com/animede/h3-creator-studio) · 许可注意 | 本地 AI 创作浏览器工作台（仓库名仍为 h3-creator-studio）：用图片、带声视频、音乐、MV、故事短片、剪辑 6 个标签页完成创作，无需连节点。视频/图像用 MiniMax-H3 / H3-Image，音乐用 ACE-Step，朗读用 AivisSpeech，配套本地 Gemma 4 LLM（setup 按需下载 E4B/12B/26B A4B）负责提示词强化、作词、演出编排与可选创作 Agent。视频支持 T2VA、首尾帧、图/视频/音频 Ref2VA；MV 用 Ref2VA + Vocal Lock 对口型，并以 Demucs 分离人声与按小节/呼吸切分场景；故事短片可烧录字幕并导出 SRT；剪辑非破坏、预览不需 GPU，支持可选 Real-ESRGAN/RTX VSR/SeedVR2 放大。应用统一调度 VRAM/RAM：40GB 以下逐引擎自动换载，40GB 以上按预算并行；6GB VRAM 起可跑、推荐 12GB+，32GB 系统内存为基准。2026-12-17 v3.3.0 新增 `[llm] resident` 让随应用管理的 LLM 常驻 GPU，`auto` 按显存档位选择 Gemma 4（12GB 级约 4GB 无缓存运行 26B A4B，16GB 级约 7GB；26B A4B 需 32GB+ RAM），并自动补齐视频提示词强化所需的 MiniMax-H3 官方 skill 三文件。 | 404 | 217 | 2026-12-29 | 75.3 | Apache-2.0（代码）+ MiniMax 社区许可与第三方模型/工具各自条款 |
| [AID Studio](https://github.com/shijue-aid/aid-studio) | 可自托管的 AI 漫剧、短剧与影视创作工作台：剧本成片流水线、无限画布、导演台、3D 预演台，外加配置模型、计费、Agent/Skill 与计算节点的管理后台。 | 2,179 | 61 | 2026-12-30 | 74.4 | MIT |
| [AI Video Production Editor](https://github.com/LudwigKienle/ai-video-production-editor) · ★用户参考 | 从脚本、导演处理、故事板、生成镜头到剪辑、调色和导出的本地工作台。 | 231 | 178 | 2026-12-23 | 70.8 | GPL-3.0 |
| [OpenKatana](https://github.com/rk0neki/OpenKatana) | 由 Agent 驱动的 Studio、CLI、MCP 与 ComfyUI 视频编辑引擎。 | 112 | 136 | 2026-12-17 | 65.2 | Apache-2.0 |
| [OpenScene](https://github.com/Theorvane/OpenScene) | 本地桌面视频编辑器，允许 AI Agent 操作时间线、生成媒体并导出。 | 11 | 83 | 2026-12-30 | 58.0 | MIT |
| [ScriptCut](https://github.com/FernandoAbishai/ScriptCut) | 通过编辑转录文本完成本地剪辑、短视频打包和社交媒体导出。 | 23 | 28 | 2026-12-29 | 54.1 | AGPL-3.0 |
| [魔因漫创 Moyin Creator](https://github.com/MemeCalculate/moyin-creator) · 许可注意 | AI 影视生产级 Electron 桌面工具，按剧本→角色→场景→导演→Seedance 2.0 五段流水线上自动衔接，批量产出短剧与动漫番剧。 | 4,951 | 1 | 2026-11-30 | 51.0 | AGPL-3.0 + 商业双重许可 |
| [Editkin](https://github.com/Hao0321/Editkin) · 许可注意 | 本地优先的视频编辑器与 agent 执行端：可编辑时间轴、共享 EditGraph 与面向 AI 工具的结构化命令；Codex、Claude Code 等 MCP agent 读取 Video Autopilot Kit 的剪辑规则后，用本地 MCP 工具准备、审计、应用可编辑的 v4 方案并渲染，时间轴与成片都可继续手改。 | 1,516 | 1 | 2026-11-05 | 42.7 | GPL-3.0-or-later（源码至 0.15）/ 0.16+ 二进制专有但免费 |
| [Studio](https://github.com/sabbirhasan2304-sys/ai-video-editor) | 本地 AI 剪辑器：浏览器时间线 + stdio MCP server，把 34 个工具（看帧/接触表/示波器、剪静音、转写剪辑、缩放、调色、19 种字幕、图形、QA、ffmpeg 导出）开放给 Claude 等 Agent，你在同一条时间线上实时看和 Ctrl+Z；渲染用 ffmpeg，图形由内置渲染器画。 | 5 | 19 | 2026-12-08 | 42.3 | MIT（应用）+ 可选 Remotion/FFmpeg 另行遵守 |
| [Cutline](https://github.com/Aepzie/cutline) | 浏览器时间线编辑器，提供一等 MCP 接口让 Agent 实时操作。 | 3 | 109 | 2026-10-16 | 41.9 | MIT |
| [SeeCut](https://github.com/YeJe-cpu/SeeCut) · ★用户参考 · 许可注意 | 让 coding agent 自动理解、剪辑、渲染并视觉质检口播短视频的 Skill 工作区。 | 640 | 2 | 2026-10-30 | 41.0 | PolyForm Noncommercial-1.0.0 |
| [Waoowaoo](https://github.com/waooAI/waoowaoo) · 许可注意 | AI 图片与视频创作工作台，通过画布和 Assistant 管理参考素材、生成内容并合并视频片段。 | 15,161 | 0 | 2026-09-21 | 41.5 | Elastic License 2.0 |

### Agent 视频生产与自动化

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 面向 coding agent 的多管线视频生产系统，覆盖研究、脚本、素材、配音、字幕和渲染。 | 92,355 | 273 | 2026-12-24 | 94.3 | AGPL-3.0 |
| [OpenMotion](https://github.com/nexu-io/openmotion) | 全栈 agentic 视频工作台与 Claude Motion/CapCut 开源替代：上传或粘贴参考视频，本地 agent 拆解镜头与转场并用 HTML/CSS/JS 重建，缺失素材走 BYOK 模型网关（图/视频/音乐/TTS），在 Studio 时间线改节奏后导出 MP4；提供 Motion.md 格式、300+ 模板指南与 22 个 agent 接入，可导入 HyperFrames 工程 ZIP 继续编辑，公开 MCP 扩至 23 个名称（含 OpenGame 只读模板目录与 Design Studio HTML 工具）。 | 21,899 | 955 | 2026-12-29 | 93.8 | Apache-2.0 |
| [Rea Video](https://github.com/JuneYaooo/rea-video) · ★用户参考 | 逆向拆解视频的实拍、AI 与代码成分，输出分镜级复刻方案和 VIDEO.md。 | 23,354 | 372 | 2026-12-30 | 92.8 | Apache-2.0 |
| [OpenFilm](https://github.com/openfilm/openfilm) | 让 coding agent 以代码创建、检查、编辑和渲染视频，并提供可编辑界面。 | 12,880 | 540 | 2027-01-01 | 92.8 | MIT |
| [ViMax](https://github.com/HKUDS/ViMax) | 把一句点子、剧本或整本小说变成多镜头成片的 agent 视频生产系统：先规划故事与分镜，抽取角色/场景/事件、生成角色参考与关键帧，跨镜头保持人物与场景一致，独立镜头并行渲染后再拼成成片；含 Idea2Video、Script2Video、Novel2Video、TUI/Web UI，以及 Codex/Claude Code 的 MCP 与插件。 | 13,838 | 88 | 2026-12-31 | 83.1 | MIT |
| [Hypit](https://github.com/hypit-ai/hypit) · 许可注意 | 让 coding agent 把参考视频复刻为可编辑、可重复运行的完整工作流，并批量生成内容变体。 | 33,961 | 100 | 2026-12-09 | 81.6 | Hypit Open Source License（修改版 Apache-2.0） |
| [Video Autopilot Kit](https://github.com/Hao0321/video-autopilot-kit) · ★用户参考 | 负责视频计划、审计、审片和效果学习的自动化框架。 | 2,454 | 29 | 2026-12-02 | 64.2 | MIT |
| [Magiviz](https://github.com/ItusiAI/Open-Magiviz) · 许可注意 | 开源 AI 视频创作平台（Next.js 16 + PostgreSQL）：五步工作流「剧情 → 角色 → 分镜 → 剧情视频 → 成片」，并行生成、首尾帧模式、编辑后只重生成受影响下游、暂停/续作与版本组；Kie.ai 接 Veo/Seedance/Kling/Wan/MiniMax H3/Gemini Omni 等模型，FAL 合成，Stripe 订阅/积分，R2 存储，Pusher 推送。 | 639 | 15 | 2026-12-26 | 61.4 | 未发现 LICENSE（推文称 MIT） |
| [Video Director](https://github.com/win4r/video-director) · ★用户参考 | 指导 Claude Code 用 HTML/Canvas/SVG/Three.js/GSAP/Remotion 计划、渲染和检查短片。 | 639 | 21 | 2026-12-01 | 57.6 | MIT |
| [Video Use](https://github.com/browser-use/video-use) | 通过 coding agent 与 FFmpeg 对原始素材进行剪辑、字幕、调色、动效叠加和输出检查。 | 32,966 | 1 | 2026-10-08 | 49.8 | MIT |
| [WeVisCut](https://github.com/Tencent/WeVisCut) | 将知识文章或解说稿通过规划、素材检索、剪辑、检查和修复生成多分钟视频。 | 127 | 10 | 2026-10-30 | 42.7 | Apache-2.0 |

### 知识类短视频、切片与讲解

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [PeakCut](https://github.com/haziqahmedqasmi/PeakCut) | 自托管的 AI 长视频/直播切片工具：粘贴 YouTube/Twitch/Kick 链接或上传文件，转写后由 AI 挑选高光、切成 9:16、加逐词字幕与钩子，并可排队/自动发布到 YouTube、Instagram、TikTok；支持边直播边切片。 | 2,436 | 171 | 2026-12-22 | 78.4 | MIT（名称/Logo 商标除外） |
| [Clipmint](https://github.com/kleZ799/clipmint) | 把播客、访谈、教程和 VOD 变成带字幕的竖屏 Shorts/Reels/TikTok。 | 109 | 465 | 2026-12-29 | 75.2 | MIT |
| [NeonClipping](https://github.com/iamajmeena/neonclipping) | 粘贴链接就在本地把 YouTube/Twitch/Kick 长视频或自有 MP4 切成带烧录字幕的 9:16 片段，并生成标题与钩子。 | 3,959 | 91 | 2026-12-06 | 72.9 | MIT |
| [HotClip](https://github.com/xixihhhh/hotclip) | 本地优先的开源长视频切片工具（Opus Clip 开源替代）：桌面应用 + CLI + 12 工具 MCP，把长视频、直播回放、播客/RSS 或本地音视频切成带动态逐字字幕的 9:16 竖屏短片。本地 ASR（SenseVoice/Parakeet TDT v3/Whisper Turbo/Paraformer/FireRedASR2，可选 Qwen3-ASR）配合 10 路多模态证据（词级转写、直播聊天/弹幕、响度、镜头切换与运动、人脸表情、OCR、可选 VLM、审阅偏好、平台表现反馈、YouTube Most-Replayed 热图）选高光并可跨段拼接；支持 12 种动态字幕模板、横转竖舒适取景/多机位播客自动切镜、VAD 安全跳切与去口癖、去噪、-14 LUFS 响度、HDR→SDR、封面与发布文案/合规检查（120+ 禁用词、Transform Score、AIGC 标识）；可导出 MP4、剪映/CapCut 草稿、FCPXML v1.10、CMX3600 EDL、离线 review.html、shot-manifest.json 与平台发布包；支持断点续传、看门狗目录、队列、MCP/CLI 自动化和平台表现 CSV/JSON 回流。 | 635 | 61 | 2026-12-31 | 70.3 | AGPL-3.0-only |
| [Lanshu AI Presenter Video](https://github.com/cclank/lanshu-create-ai-presenter-video) · ★用户参考 | 把主题或脚本制作成经核验的数字人/风格化讲解视频的 Agent Skill。 | 3,176 | 18 | 2026-12-26 | 68.1 | MIT |
| [ChrisHKAI Video](https://github.com/ChrisHKAI/ChrisHKAI-Video) · ★用户参考 | 把创作者公开资料组织为 3D 玩具风短片的 coding-agent Skill。 | 178 | 214 | 2026-12-02 | 66.1 | MIT |
| [Claude Animated Shorts](https://github.com/mromidev/claude-animated-shorts) · ★用户参考 | 用 Three.js、Remotion、配乐与音效制作竖屏动画故事短片的 Skill。 | 8,275 | 2 | 2026-11-01 | 50.2 | MIT |
| [Vibe Knowledge](https://github.com/andyhuo520/vibe-knowledge) · ★用户参考 | 从知识点查证、写稿、配音、代码成片到质检和发布包的知识短片 Skill。 | 1,318 | 3 | 2026-10-28 | 44.9 | MIT |
| [Vox Director](https://github.com/alisa0808/vox-director) | 从主题到 Vox 风纸张拼贴讲解/广告视频的端到端 Agent Skill。 | 3,860 | 1 | 2026-10-05 | 42.0 | MIT |
| [Video to Shorts Skill](https://github.com/social-media-skills/video-to-shorts-skill) | 让 Agent 把长视频或播客变成逐词字幕竖屏短片并可选发布。 | 8 | 3 | 2026-11-11 | 29.7 | MIT |
| [Pixelle-Video](https://github.com/ATH-MaaS/Pixelle-Video) | 输入主题后生成文案、配图或视频、配音并合成短视频，支持 ComfyUI 工作流与媒体 API。 | 31,215 | 0 | 2026-06-14 | 38.6 | Apache-2.0 |
| [Atlas Explainer](https://github.com/AtlasCloudAI/atlas-explainer) | 从一个主题生成配音、纸艺风知识讲解视频的 Skill/CLI。 | 3 | 0 | 2026-07-10 | 8.4 | MIT |

### Agent Skills、MCP 与剪辑工具

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Open Capture](https://github.com/Shubhamsaboo/awesome-llm-apps) | 面向 coding agent 的开源录屏与 PR 演示插件：记录桌面或浏览器，按声明式 Screenplay JSON 加缩放、光标点击波纹、键盘徽章、等待加速、字幕、区域高亮与两遍隐私遮罩，导出 MP4/WebM/GIF，并生成 Before/After 对比、经用户确认后附到 GitHub PR/GitLab MR；含 6 个 Skills 与 MCP。 | 150,203 | 889 | 2027-01-01 | 100.0 | MIT |
| [FFmpeg Skill](https://github.com/kajisho5/ffmpeg-skill) | 为 coding agent 提供本地 FFmpeg 剪辑、字幕、格式导出和输出检查的 CLI 与 MCP。 | 19,916 | 1,072 | 2027-01-01 | 94.4 | MIT |
| [Agent Video Toolkit](https://github.com/digitalsamba/agent-video-toolkit) | 为 Claude Code 提供脚本、配音、音乐、图像与视频生成、质检、渲染和发布的 Skills、模板、命令与工具，并可迁移到 Codex、Kiro CLI。 | 3,231 | 1,110 | 2026-12-31 | 88.0 | MIT |
| [Video Shotcraft](https://github.com/Vincentwei1021/video-shotcraft) · ★用户参考 | 为 Agent 提供镜头配方、故事板、Remotion 动画、节拍剪辑与逐帧检查。 | 30,198 | 90 | 2026-12-29 | 85.5 | Apache-2.0 |
| [Drama Skills (short-drama-review)](https://github.com/zenstory-ai/drama-skills) | ZenStory AI 开源的 AI 短剧/漫剧制作 Agent Skill 包（12 个 Skill、MIT，装进 Claude Code/Codex/Antigravity 等支持 Agent Skill 规范的环境；帖子点名的 short-drama-review 为其中之一）：覆盖原著/对标拆解→分集剧本→视觉设定→图片提示词与分镜→视频提示词→确认后生产→剪辑成片→审查。short-drama-review 对原著/对标拆解、大纲、剧本、视觉设定、提示词、分镜与连戏、剪辑单、生成素材及整集成片做跨场/跨镜连戏核查与出片归因，按 Blocker/Major/Minor/Note 输出带位置、证据、影响、最小修改要求与责任 Skill 的问题单；不直接改原稿、不调用生成。其余 11 个 Skill 负责开发/剧本/视觉设定/图片与视频提示词/分镜/生产/剪辑/对标拆解等。 | 6,555 | 135 | 2027-01-01 | 83.1 | MIT |
| [DesignCode Agent Skills (Video & 3D)](https://github.com/MengTo/Skills) | 同一 Meng To（DesignCode）仓库中面向视频/动态影像与 3D 的 310 Skill 集合：14 个 video-editing（长转 Short、教程规划/制作、发布、场景审查）、9 个 procedural-film（Three.js 第一人称短片的导演、运镜、转场、手部、眼镜与 3D 写实布光）、7 个 media（HTML 讲解视频/Reel、AI 头像/数字人、URL 转动效）、51 个 3D 渲染与 Blender 重打光/角色/布料、7 个战斗特效等；以 SKILL.md 加可选脚本/资产/HTML 演示交付，含 Playwright、ffmpeg、whisper、时间码 QA 流程与 TikTok Studio/Fil 发布前人工确认。 | 14,888 | 129 | 2026-12-21 | 82.9 | MIT |
| [Nanolize (nano-code2video)](https://github.com/NVlabs/nanolize) | NVlabs 仓库中的 nano-code2video Skill 与配套 harness：Skill 让单个 coding agent 用代码直接生成程序化视频、动画、动效、解说片与 Shader 短片（Python 2D numpy/PIL/cairo、Matplotlib/Manim、moderngl/GLSL、Blender bpy、浏览器 Three.js/Canvas、C++17+FFmpeg，以及 numpy/scipy 程序化音频），以硬编码规格、声明式镜头表、共享 helper、确定性种子和单条 render.sh 路径一次写出可编辑、可 Git 管理的源代码工程，并用接触表看图迭代加 ffprobe 终检；harness 是 Linux Slurm 集群上的多 Agent 协作制片系统（brief→分镜契约→多 Agent 并行建模→匿名评审与版本证据锁定→渲染农场→编码校验），README 另列 7 部成片的生产用量（如 Apollo 11 14,271 个 agent 会话、23,381M tokens、$14,660.39、500.43 GPU 小时；Rally in the Rain 515 个会话、6,281M tokens、$4,518.60、731.30 GPU 小时）；仓库还含 product=video 模式，按渲染比对把已有 Code2Video 工程压缩重写（本合集只收视频相关部分，通用仓库重写与 nano-coding 不在此列）。 | 4,771 | 149 | 2026-12-30 | 82.2 | Apache-2.0 |
| [Remocn](https://github.com/Remocn/remocn) | 面向 Remotion 出片的 Claude Code 插件、Agent Skill 与 MCP server，用 935 个 MIT 组件先出分镜再写视频代码。 | 2,402 | 241 | 2026-12-29 | 82.1 | MIT |
| [Explainer Video](https://github.com/doorlessai/explainer-video) | 把一句选题变成 1080p 代码生成解说/发布片的 Agent Skill：132 个 Three.js/WebGL/Canvas 确定性模板（100+ 受 Vox、Kurzgesagt、Fern、3Blue1Brown 等频道启发，按 8 个合集组织，另 32 个 SaaS 3D 发布/CLI 演示/Shorts）、16:9（1920×1080）与 9:16（1080×1920）双画幅、保留式脚本与分镜、edge-tts 配音与字幕、14 种程序化 Foley 与 6 种 BGM、-14 LUFS 混音；本地 headless Chromium 逐帧渲染 + FFmpeg 出 H.264 MP4，并带 readcheck 文字越界/碰撞/空帧/冻结 QA；支持 skills.sh 一行安装或完整 clone，standalone 安装会引导 Agent 将引擎克隆到 `~/.cache/doorlessai/explainer-video` 并 npm install。 | 8,383 | 82 | 2027-01-01 | 81.2 | MIT |
| [ContentSkills](https://github.com/blotato/contentskills) | 为 Claude Code、Codex、Cursor、Gemini CLI 等 coding agent 准备的竖屏内容技能集：脚本与分镜、剪辑与渲染、本地配音与转录、字幕、17 套视觉主题与特效库、质检，以及写作和发布技能。 | 1,421 | 214 | 2027-01-01 | 80.3 | MIT |
| [Kinocut](https://github.com/KyaniteLabs/kinocut) | 带防护、预检、收据和质量门的本地视频编辑 MCP/Python/CLI。 | 338 | 626 | 2027-01-01 | 80.2 | Apache-2.0 |
| [Blender Agent Skills](https://github.com/EL4CTEO/blender-skills) | 28 个经测试的 Blender 技能，把建模、UV、贴图、烘焙、绑定、动画、布料、毛发、环境、卡通与优化等三维全流程交给 coding agent 执行。 | 8,743 | 61 | 2026-12-30 | 79.2 | MIT |
| [Rust Blender MCP](https://github.com/EL4CTEO/rust-blender-mcp) | 用 Rust 重写的 Blender MCP 与 Blender 扩展：21 个强类型工具覆盖建模、材质/节点、UV、烘焙、动画、渲染、文件与导出，`batch` 一次最多 200 个调用且全成全败；每次改动是一个 undo 事务并返回场景 diff，支持后台多相机/多 pass 渲染、带标注的多角度看图、Python guarded/off、只读模式与远程 TCP。 | 1,861 | 146 | 2026-12-31 | 79.1 | Apache-2.0 |
| [dbskill (dontbesilent Skills)](https://github.com/dontbesilent2025/dbskill) · 许可注意 | dontbesilent 的中文 AI Skills 工具箱（41 个 Skill、v5.0.0，装到豆包/WorkBuddy/Claude Code/Codex 等支持 Skills 的 Agent），其中 7 个面向口播视频生产与分发：dbs-video-pause 按同一组剪点剪掉静音和拖沓气口并同步裁剪音画；dbs-video-navigation 按视频或带时间戳 SRT 分章并生成可导入剪辑软件的导航条 MP4；dbs-video-info-overlay 在画面顶部补口播外信息、11 种风格透明动画（仅 macOS）；dbs-script-flow 检查逐字稿衔接/信息密度/口播流畅度；dbs-title-cover-intro 生成小红书/B站/抖音/视频号标题、封面文字与开头；dbs-content-risk-check 发布前逐句检查机器审核信号与实质风险；dbs-social-data 查抖音等平台公开数据并从链接提取语音文字稿。其余 Skill 覆盖商业诊断、内容写作、学习与决策。 | 11,867 | 49 | 2026-12-25 | 77.7 | All Rights Reserved 自定义有限许可 + pause 目录 MIT + 部分内容 CC BY-NC 4.0 |
| [漫剧老李 Skill](https://github.com/lixiaoxiao9888-create/manju-laoli-skill) | 面向 AI 漫剧与短剧的 OpenClaw Skill 套装，覆盖剧本、资产锁定、分镜、打戏、Seedance 投喂提示词与机检。 | 4,299 | 48 | 2026-12-29 | 75.2 | MIT |
| [Remotion Agent Skills](https://github.com/remotion-dev/skills) · 许可注意 | 供 coding agent 创建、预览和渲染 Remotion 视频的官方 Skills。 | 10,723 | 23 | 2026-12-30 | 74.7 | 许可待核验 |
| [ai-video-marker](https://github.com/Lanqiao-Luca/ai-video-marker) | 中文 AI 视频制作工作流与 Agent Skill 包：9 条内容流程（6 正式、3 候选）+ 2 条辅助流程、9 项角色职责、10 项技能与六层方法（Graph/Loop/Workflow/Agent/Skill/Standards）；带 3 个可运行像素场景、36 秒机器人默认片、44 秒像素成片、18 个文字案例、Blender 分层动画与剪映方法、素材库与 Python 工具（渲染/音频/抽帧/检查/项目初始化）。 | 1,080 | 90 | 2027-01-01 | 74.6 | MIT（代码与明确注明的原创素材）+ 用户题材图除外 |
| [GPT-code-video-skills](https://github.com/zhenbai123/GPT-code-video-skills) | 中文 AI 纯代码视频技能包与逆向拆解 Skill：收录 662 个开源 AI 视频技能/工具（10 大类：通用框架、宣传、讲解、剪辑、短视频、数字人、故事动画、动效、剧本、MV），提供 13 份分类手册、双语技能库与安全评级；内置 `query_skills.py` 检索和 `reverse_video_probe.py` 对参考视频切镜/抽帧/音轨探测/生成故事板与 VIDEO.md 骨架，再按 rea-video 方法论反推提示词与纯代码复刻方案。 | 2,050 | 55 | 2026-12-28 | 73.0 | MIT（本项目）+ 第三方技能各自许可 |
| [太上老君（AI短视频编导）](https://github.com/liuhaisi2026212-maker/taishang-laojun) · 许可注意 | 面向抖音/小红书/视频号口播创作者的中文 Agent Skills 包《太上老君》：以柳爷的自媒体判断为炉心（七条底层判断与案例推演），总控 Skill 按任务调度访谈、找对标拆爆款、选题、系列策划、开头结构、完整成稿、发前合规排雷、标题、复盘与变现承接等八个子 Skill（可整仓作为项目安装，或用 npx skills add 全量安装），附精简与完整两份自包含 Bot 系统提示、去 AI 味规则与两个纯 Python 检查器（AI 味 linter 扫假对比句式、compliance linter 扫合规雷区），并提供三轮改稿与陪练工作流，把爆款方法炼成适配创作者本人条件与口吻的稿件。 | 916 | 80 | 2026-12-29 | 72.6 | CC BY-NC 4.0 |
| [Awesome Motion Design Agent Skills](https://github.com/frankxai/awesome-motion-design-agent-skills) | 五个可安装的 SKILL.md 动效工作流（含 remotion-video-agent、web-motion-auditor）加 GSAP、Motion、Remotion、Rive、Lottie 与 3D 工具索引。 | 385 | 62 | 2026-12-30 | 68.6 | CC0-1.0 |
| [Wallstreet Explainer](https://github.com/HeyChengC/wallstreet-explainer) · 许可注意 | 华尔街式财经/科技解读短片的 coding agent Skill，含风格语言、图形组件模板与找片、截图、配音、抠像、渲染、混音脚本；横屏 16:9 与竖屏 9:16 各分真人口播与无人出镜四种模式。 | 1,650 | 21 | 2026-12-12 | 63.2 | MIT（代码与文档）+ 样片第三方素材除外 |
| [AI Video Workflow](https://github.com/mizunoreisuke/AI-Video-Workflow) · 许可注意 | 便携的提示词驱动 AI 视频制作流程：通用创作包（8 个模板/规范/坐标文件）可上传给支持解压的 AI 助手，按 10 秒 4K60 固定镜头实拍感目标生成提示词、8K 空镜分块与验收步骤；私有仓库 GitHub Actions 按一句话或详细创意生成 10 文件制作任务 ZIP。v3.4.0 另附《宫门独行》V09 参考包：一个 C++17 单镜头程序化合成器，读取 4K 背景/人物 PNG、C3D 动作与 16 步节奏、预计算 rig/contacts 和 3 条音轨，可重渲染 3840×2160 60fps 600 帧 10 秒 MP4，支持距离、披风、袍身、风雪、明暗、音量与并发参数。 | 175 | 28 | 2027-01-01 | 61.9 | 许可待核验（未发现 LICENSE） |
| [Video Agent Skills](https://github.com/Melvynx/video-agent-skills) | 用 Markdown Skills 组织短视频/YouTube 的脚本、研究、剪辑、翻译和发布。 | 393 | 39 | 2026-12-13 | 61.7 | MIT |
| [pixelfx](https://github.com/patch-gg/pixelfx) · 许可注意 | 244 个以代码绘制的像素特效与动画库，附 Claude Code 特效生成 Skill 和精灵表、GIF/MP4 导出工具。 | 14,739 | 10 | 2026-11-12 | 61.2 | MIT（代码与特效）+ Patch Pixel 字体除外 |
| [videoRemake](https://github.com/limin112/min-skill) · 许可注意 | 把原片的运镜、节奏与节拍时间点整体保留、只换内容的 Claude Code Skill：每个节拍按原帧重绘一张关键帧，相邻两段共用接缝帧，可选深度白模锁住段内动作，再按所选模型或平台逐段生成、对齐帧数后拼接；支持换世界观、画风、角色或一路穿越画风。 | 875 | 32 | 2026-12-02 | 61.2 | MIT（仓库主体）/ AGPL-3.0（deep-live-cam-web） |
| [Bang Motion](https://github.com/bangtutorial/bang-motion) | 面向 coding agent 的浏览器动效 Skill/Claude Code 插件：把宣传片、开场、产品演示、动态文字与 6 类讲解片做成单个 index.html，先出风格 brief（3 个概念候选 + 色板来源）再写代码；用连续世界、真实运镜、主体持续与反 PPT 结构规则约束，提供 10 风格/19 概念/starter 模板、抽帧校验与可选 MP4 导出。 | 4,118 | 4 | 2026-12-23 | 60.7 | MIT |
| [Story Studio](https://github.com/konlu/story-studio) · 许可注意 | 面向历史与真实人物故事类中文短视频的一站式 Agent Skill：选题/钩子/口播稿（内置 57 篇历史 + 300+ 人物高赞语料与 Writing-DNA）→ 豆包 TTS 或自备配音 → Coli 本地离线 SRT 对齐 → 三套画风分镜配图（含参考图）→ pyJianYingDraft 生成可编辑剪映专业版草稿，可选 FFmpeg 渲染 final.mp4。 | 2,083 | 6 | 2026-12-15 | 58.2 | CC BY-NC-SA 4.0（禁止商用） |
| [rea-toon](https://github.com/JuneYaooo/rea-toon) · 许可注意 | 把真人短剧、AI 短剧、漫剧、动态漫画或解说逆向拆成可复查剧本与爆款报告的 Agent Skill + CLI：抽帧切镜/分轨/OCR → 角色表与逐句说话人 → 分场造型/戏剧节拍/逐镜看点 → 生成 index.html 报告、标准剧本、分镜脚本与 VIDEO.md 拆片包；整部剧支持断点续跑与跨集分析。 | 425 | 16 | 2026-12-02 | 54.9 | PolyForm Noncommercial 1.0.0（禁止商用） |
| [AI UGC Realism Skill](https://github.com/ESRHENG/ai-ugc-realism-skill) | 纯 Markdown Agent Skill（附 Muse 风格 skill.yaml 描述符）：面向手机实拍 UGC 风格 AI 视频，把 6 条真实感规则（镜头前不表演、手持跟焦/变焦/构图错误、具体生活化外貌、真实凌乱背景、房间声与双人自然对话、角色设定图锁身份）写成可复用流程，含 4 视图角色设定图提示模板、产品细节参考图映射、十段式提示词模板与完整填表示例；模型无关，面向支持参考图+原生音频的文生/图生视频模型（Muse Video/Kling/Seedance/Veo/Runway 等），含质量检查、6 秒实测自述与 AI 生成披露要求。 | 113 | 14 | 2026-12-24 | 54.6 | MIT |
| [Cook](https://github.com/Leonxlnx/cook) | 给 coding agent 的视觉长跑 Skill：以参考图/参考片为最低标准，先一次性收齐 brief，再循环「构建 → 按参考机位渲染静帧 → 并排对比 → 零上下文评审打分 → 修最弱项」，轮次、截图与评分写入 cook/ 以便跨对话续跑；面向 three.js/WebGL 3D 世界、代码渲染短片、发布视频、游戏与 UI，最终渲染须等用户批准静帧。 | 1,328 | 3 | 2026-12-19 | 54.5 | MIT |
| [Mannequin Master（白模制作）](https://github.com/DASungta/mannequin-master) · 许可注意 | Agent Skill + 本地脚本工具：把电影/视频片段（对白、打斗、舞蹈、多人快切）洗成红白哑光石膏素体 + 绿幕的白模动作母版，只保留动作、走位、节奏、视线与剪辑点，去原演员长相/服装/布景；用 ffmpeg/OpenCV/YOLO 本地脚本拆镜、叠化改硬切、近景只糊头去肖像、逐帧对照验收、红色偏橙校正、红白整镜对调修复、多段拼接与剪镜、合回原配音；可交给支持视频参考生成的模型换人换景（已跑通 YouArt MAGI-2 Reference 单镜头/多镜头快切、群舞与约 25 人群戏，以及 MiniMax H3 单镜头在 YouArt 上的验证），也可单独跑脚本；附 `mocap/` 本地动捕流程，用 GVHMR 解动作并导出 Blender 工程、FBX/BVH 与 Mixamo 角色重定向。 | 427 | 5 | 2026-12-20 | 53.0 | MIT（根仓库）/ 动捕非商用（GVHMR + SMPL-X） |
| [Code Animation Prompts](https://github.com/XiaoyeCodes/code-animation-prompts) · 许可注意 | Claude Code/Codex Skill：341 种代码动画风格提示词 + 196 张参考静帧 + 离线挑选器 + 检索/渲染脚本，按编号选型后由 Agent 生成可编辑 HTML/Canvas/SVG/Three.js 动画并本地渲染 MP4。 | 2,263 | 8 | 2026-11-05 | 52.5 | 混合来源：免费分享，禁止付费打包销售 |
| [KV-to-Video Director](https://github.com/mwddmmde12-del/kv-to-video-director-clean) | 面向效果广告的 KV-to-Video 导演 Skill：把已确认主视觉当作美术方向与人物关系依据，拆 KV、规划最小角色参考、自主写剧情节拍/表演/机位/运镜/声音，输出带完整时间轴、参考映射、负面约束与后期 QC 的导演提示词；含 A/B/C 预算链路。 | 16 | 37 | 2026-12-14 | 50.8 | MIT |
| [Diko AI 影视总导演](https://github.com/zhaidike123456ai-ux/diko-ai-film-director) · 许可注意 | Diko 维护的影视创作 Agent Skill 包，6 个同级模块装在隐藏目录 .agents/skills/：总导演 diko-ai-film-director（判断起点、管理稿件版本、跨专业分工）、编剧 diko-screenwriter（构思/改编/分场剧本与对白）、导演 diko-director（读戏、分镜、表演/动画/打戏调度、声画设计与独立审镜）、美术 diko-image（角色定妆、标准四格、场景、道具、首帧与生图词）、可灵 diko-kling（Kling 4.5 Preview 纯文生或单首帧提示词与验稿，默认禁止生成 BGM/配乐）、即梦 diko-seedance（即梦/Seedance 提示词、参考绑定、Diko V8 五段格式与 A/B 生产卡，check_asset_names.py 核对《@…》资产名）。默认只交可复制创作稿供用户手动到平台生成，不主动检测平台/版本/登录/额度，仅在明确委托且已接入对应 CLI/MCP 接口时才执行；专名改写默认关闭；安装用 scripts/install.py（--check 校验 6/6，--update 先备份差异模块）或手动完整复制 6 个文件夹。 | 119 | 6 | 2026-12-21 | 49.7 | 许可待核验（仓库无 LICENSE） |
| [Guiji Wedding MV](https://github.com/10291124jcjc-dotcom/guiji-wedding-mv) · 许可注意 | Codex Skill：从新人照片与恋爱故事出分段婚礼 MV 剧本，用 ImageGen 做定妆与空景、MAGI-2 一次生成约 30 秒 1080p 横屏成片，再配乐；含海边婚礼 30.16 秒实测样片、逐镜切点与完整剧本/提示词模板。 | 619 | 3 | 2026-12-07 | 49.1 | 许可待核验（未发现 LICENSE） |
| [koubou-video-edit（竖屏口播剪辑 Skill）](https://github.com/lishanglong90/koubou-video-edit) | 李尚龙一人公司自用工作流开源的竖屏口播剪辑 Skill + Python 脚本：把单人对镜头口播原片做成 1080x1920 竖屏成片（同一份设置可再出 1920x1080 横屏）——降噪听写逐字带时间、列出一秒以上空档、按人定 KEEP 段拼接并复听对字、双语大字字幕、网页卡片虚化/打码/划线与推镜、真乐器采样配乐并自动给人声让位、整条 -14 LUFS、竖封面与双语 SRT、交片前坏帧/黑场/定格/响度/破音/音画差自检；无 Claude 时脚本可逐条命令自跑，脚本模式不上传、不发布。 | 262 | 2 | 2026-12-26 | 49.1 | MIT |
| [AI Filmmaking Camera Control (Seedance 2.5)](https://github.com/sirioberati/ai-filmmaking-camera-control-seedance-2-5) · 许可注意 | 137 套电影级运镜模板与 previs 管线：用 three.js + Remotion 渲染「条纹胶囊」参考视频，配现成提示词交给 Seedance 2.5 生成，含 Tein MCP/API 接入与 cinematic-previs 技能。 | 880 | 5 | 2026-11-07 | 47.3 | MIT（代码/提示词/笔记/pill 片段）+ Remotion 自有许可、Quaternius CC0、第三方素材除外 |
| [Viral Shorts Kit](https://github.com/flowith-ai/viral-shorts-kit) | Flowith 开源的 5 种无脸 YouTube Shorts/TikTok 格式 Agent Skill 包：每个格式含 SKILL.md、提示词与渲染代码——Map facts（双城或地理问题→40–75s 卫星地图解说，3D 地球运镜与 CPU 渲染）、3D why stories（Blender 5.3 卡通解释 45–60s，含可编辑机舱/剖面场景、双语旁白、逐词字幕、道具构建与解码检查）、2D history stories（60–90s 带来源的插图历史故事，现为每场景一张图拆层后用代码分层动画）、AI fruit drama（约 60s 拟人水果剧情反转）、Ball escape（51s 代码物理节奏短片）；支持 npx skills add、手工 Python 3.11+FFmpeg（3D 另需 Blender）与 Flowith 模板/付费模型。 | 32 | 10 | 2026-12-17 | 46.7 | MIT（代码）+ CC BY 4.0（提示词/剧本文本/示例成片）+ 第三方资产各自许可 |
| [ReelBench Skills](https://github.com/eternityspring/reelbench-skills) · ★用户参考 | 面向 Claude Code/Codex 的视频分析、复刻和制作 Skill 集合。 | 1,306 | 3 | 2026-11-09 | 46.6 | Apache-2.0 |
| [Muse UGC Skills](https://github.com/Frio99/muse-ugc-skills) | 用 Muse 做真人感 AI UGC 视频的引导式 Agent Skills：准备 + 7 步闭环（台词脚本 → 参考照片反推提示词 → 定妆母图 → 分镜 → 首帧 → Muse 分段生成 → 剪辑成片）。默认手动：Gemini 网页/App 的 Nano Banana Pro 生图、Muse 网页逐段生成、CapCut 等按剪辑单剪；可逐项切换自动：Gemini API、Docker + muse2api 批量生视频、Hypit Skill 剪辑。含 `photo-reverse-prompt`（照片反推 350–450 词英文提示词）、四类英文模板、避坑清单、抽帧对比审片脚本（`review_sheet.py`），并把每条用户意见沉淀为 `my-rules.md` 规则：某步连续两条片无新问题后转自审，自审被否决则退回人工确认；进度写入 `progress.md` 可续跑。 | 230 | 4 | 2026-12-05 | 46.5 | MIT（仓库）+ 第三方依赖各自条款 |
| [motionmaxxing](https://github.com/Tejashmakwana/motionmaxxing) | 把「AI 味」动画打磨成动效设计师水准的 agent 技能：12 条实测缓动、G0–G5 闸门与 lint 脚本，用数字判定构图、节奏与转场而不是主观描述。 | 2,602 | 2 | 2026-10-06 | 43.0 | Apache-2.0 |
| [HyperFrames Motion Library](https://github.com/nutllwhy/hyperframes-motion-library) · ★用户参考 | 以 HyperFrames 为内核的本地动效模板与参数化资产库。 | 374 | 2 | 2026-10-28 | 39.0 | MIT |
| [Video Editing Skill](https://github.com/social-media-skills/video-editing-skill) | 让 Agent 对口播、课程、访谈和 vlog 执行第一遍剪辑与字幕处理。 | 88 | 3 | 2026-11-11 | 37.6 | MIT |
| [AI UGC Ad Kit](https://github.com/flowith-ai/ai-ugc-ad-kit) | AI UGC 视频广告开源素材与后期代码包：200 个虚构 AI 人物设定板（男女各 100、F001–F100/M001–M100）、1000 条分镜就绪提示词（20 品类 × 10 钩子 × 5 机位、含首帧/图生视频提示词与口播台词）、代码驱动的字幕/AI 标识/剪辑/交叉淡化/同帧渲染/响度与 QC；支持 9:16/1:1/16:9 与中英文，Flowith 模板可直接用人物板生成广告。 | 17 | 3 | 2026-12-09 | 37.2 | MIT（代码）+ CC BY 4.0（内容） |
| [Anatomy Reveal](https://github.com/annnguyentt/anatomy-reveal-skill) | Agent Skill（Anatomy 等距 3D 几何模板）：从实物照片或名称出发，按真实毫米尺寸重建大量小凸部件组成的等距剖面几何，产出 30fps 静音 MP4 reveal 短片和可交互拆解页；默认 9:16 1080×1920、10s，可选 4:5/1:1/16:9 与 3–60s 时长，包含翻转入场、微距细节、单一功能演示、爆炸拆解与回装，自适应运动模糊最高 40 子帧、白纸墨线风格。 | 263 | 1 | 2026-10-15 | 33.8 | MIT（含 Anatomy MIT 模板） |
| [YouTube Agent Skill](https://github.com/Jakeschincariol/youtube-agent-skill) | Jake Schincariol 的 YouTube 频道运营 Skill 包（11 个 Claude Skills + 6 个零依赖 Python 3 工具，README 称免注册、免 API Key）：/yt-script 按 21 条开头钩子公式写 5 个候选并用 hookscore.py 打分，再出带 [ON SCREEN] 节拍的完整口播脚本与 150 wpm 时长估算；/yt-package 把标题与缩略图当一对做截断/重复/空泛检查（title.py）；/yt-edit 从 SRT/VTT/Whisper JSON 转写输出剪辑决策表（死气、filler、重说，带时间码，deadair.py，不碰媒体）；/yt-retention 读 YouTube Studio 观众留存导出 CSV，用 retention.py 给 hook leak（前 30 秒流失 <25% 为健康）、cliff 与 slide；/yt-shorts 从长视频挖 20–55 秒自洽 Shorts 并为每条写新首句与循环点；/yt-viral 用 swipe.py 按相对各自频道中位数的倍数排序垂类爆款（需每频道 ≥4 条，仅公开列表）；另有 /yt-seo（描述、值得加的标签与 3 个目标搜索词）、/yt-chapters（按 YouTube 规则校验章节，chapters.py）、/yt-comment（评论四分法与口吻回复）、/yt-plan（按实际工时排一周）与 /yt-audit（全频道只给一个最优先修法）；全包读 ~/.claude/youtube/voice.md 声音档案，输出停在复制块并问 ship it, or change it?，从不发布。 | 12,836 | 0 | 2026-09-16 | 40.5 | MIT |
| [GSAP Skills](https://github.com/greensock/gsap-skills) | 官方 Agent Skills，指导 coding agent 使用 GSAP 时间线、动效和插件。 | 20,855 | 0 | 2026-04-21 | 36.0 | MIT |
| [Narrator AI CLI Skill](https://github.com/NarratorAI-Studio/narrator-ai-cli-skill) · ★用户参考 | 指导 Agent 调用 narrator-ai-cli 自动制作影视解说视频。 | 3,539 | 0 | 2026-07-05 | 31.8 | MIT |
| [OpenClip Agent Skills](https://github.com/OpenClip-App/agent-skills) | 为 Agent 提供长视频切片、转录、转换、缩略图、抠图和 UGC 创意 Skill。 | 6 | 0 | 2026-08-07 | 11.6 | MIT |
| [MCP Video Editing](https://github.com/mfortne/mcp-video-editing) | 以 MCP、Python 库和 CLI 封装 FFmpeg、HyperFrames 与本地复用流程。 | 2 | 0 | 2026-06-04 | 6.2 | Apache-2.0 |

### Code-to-video 与动效

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | 基于 HTML/CSS/JS 的代码视频与 Agent Skill 生态，可从 Remotion 等迁移并逐帧验证。 | 117,831 | 5,003 | 2027-01-01 | 100.0 | Apache-2.0 |
| [Remotion](https://github.com/remotion-dev/remotion) · 许可注意 | 用 React/TypeScript 以代码创建和渲染视频的基础框架。 | 82,831 | 8,587 | 2027-01-01 | 99.3 | Remotion License |
| [cinetic](https://github.com/Leonxlnx/cinetic) | 为 coding agent 设计的动效制作 Skill（Cinetic Studio 3.1）：给一段发布、演示、更新或解说简报即协助写脚本、动画画面、卡音乐、检查导出，交付成片与可改源码；默认 1920×1080 60fps，Codex/Claude Code 插件同时含既有 v2 Remotion 套件供旧项目继续使用。 | 17,114 | 1,153 | 2026-12-26 | 92.3 | MIT |
| [raea](https://github.com/shinyobjectz/raea) · 许可注意 | Render Anything Engine：用 React/TypeScript 写视频、动效、3D 与游戏，在本地 GPU 渲染；桌面 app 提供聊天、时间线、3D 场景漫游、Review 与 Index，CLI 支持 render/play/check/cut/export-game，并内置 agent skills。 | 9,982 | 2,595 | 2026-12-31 | 91.9 | FSL-1.1-ALv2 |
| [Bloodshot](https://github.com/anomalyco/bloodshot) | Anomaly（OpenCode 母公司）开源的代码优先电影引擎：用 Blood 语言把整部影片写成 t_ns -> Frame 的确定性程序，单文件编译为约 5 MB 原生二进制（Linux/Windows 另需 wgpu-native、FFmpeg 与系统媒体/字体库）、逐帧独立渲染；在同一代码库内完成 3D 程序化建模与贴图（车床/扫掠/放样/样条/SDF 布尔与雕刻、glTF/GLB 导入导出）、路径追踪与 OpenPBR 着色、流体/布料/火焰/碎裂/毛发等模拟与特效、2D 动态字与合成、剪辑时间线，以及拟音/音乐合成与 BS.1770-4 响度母带；CPU 毫秒级逐帧检查、--pick 像素检视、catalog API 搜索与 --set 免重编译调参面向 Agent 快速迭代，并附 skills/bloodshot Agent Skill 与示例长片 Celadon（2 秒 3D 路径追踪）/Copper Relay（2.5 秒 2D+音频）。 | 8,658 | 803 | 2027-01-01 | 91.5 | MIT |
| [Manim Community](https://github.com/ManimCommunity/manim) | 用 Python 编程制作数学与知识讲解动画的视频引擎。 | 45,287 | 86 | 2027-01-01 | 87.3 | MIT |
| [Lemo Opuscar](https://github.com/lemomo-ai/lemo-opuscar) · 许可注意 | 提供电影风格、示例与 STYLE.md 指引，供 coding agent 用代码制作视频。 | 34,976 | 132 | 2026-11-26 | 80.6 | MIT 代码 + CC BY-NC 文档（附加许可） |
| [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | 艺术动画技能：36 张风格配方卡、9 种解说语法、8 种参数化片段与口播整片参考代码，让 coding agent 先设计一帧再让它动起来。 | 9,375 | 37 | 2026-12-27 | 75.9 | MIT |
| [GiveMotion](https://github.com/givemotion/givemotion) | MIT 代码视频引擎：Agent 用单文件 HTML/CSS/JS 搭片，通过 check 查越界/重叠/对比度/节奏、snapshot 生成接触表、review/analyze 按节拍与参考片核对，再逐段渲染 MP4；零 npm 运行依赖，支持 12 种风格、竖屏、透明叠加与按 data 批量出多版本。 | 637 | 276 | 2026-12-17 | 75.3 | MIT |
| [anidoodle](https://github.com/alexgreensh/anidoodle) | 用代码画手绘插画与动画：32 种笔触风格，覆盖插画、绘制延时、讲解片、互动网页艺术与配乐成片，同一份源码在任何机器、任何尺寸重绘同一画面。 | 3,505 | 129 | 2026-12-07 | 74.8 | Apache-2.0 |
| [15 Motion Design Styles](https://github.com/Vincentwei1021/mg-styles-15) | 15 种 MG 动态设计风格各一支 10 秒成片，全部由 Claude Opus 5.5 写代码做出，每支公开风格说明、完整提示词与全部源码。 | 5,727 | 49 | 2026-12-23 | 74.7 | MIT |
| [SenseNova Code2Video](https://github.com/OpenSenseNova/SenseNova-6.8-Code2Video) · ★用户参考 · 许可注意 | 用小型开放模型生成可执行代码并渲染短视频。 | 894 | 3 | 2026-11-26 | 48.2 | 待核验 |
| [Manim](https://github.com/3b1b/manim) | 面向数学讲解的 Python 动画引擎。 | 98,437 | 0 | 2026-09-09 | 47.0 | MIT |
| [Motion Canvas](https://github.com/motion-canvas/motion-canvas) | 用 TypeScript 和生成器函数创建动画、讲解和动态图形。 | 21,871 | 0 | 2026-07-02 | 38.0 | MIT |
| [Claude Animation Base](https://github.com/JohnHeibel/ClaudeAnimationBase) | 给 coding agent 的手绘卡通动画起步包：p5.js + p5.brush 的 Clawd 角色、31 种情绪与多视图、时间轴/镜头/纸纹/灯光 API、ANIMATION_GUIDE 规则与 headless 渲染器；agent 按指南先分镜、逐镜构建、渲染 contact sheet 自检，最后输出 MP4。 | 3,901 | 0 | 2026-09-24 | 37.0 | MIT |

### 动画、3D 与编码基础组件

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [three.js](https://github.com/mrdoob/three.js) | JavaScript 三维场景和渲染库，可为代码动效提供 3D 内容。 | 123,746 | 982 | 2027-01-01 | 100.0 | MIT |
| [Godot](https://github.com/godotengine/godot) | 用于构建二维和三维场景、交互及动画的开源游戏引擎。 | 123,371 | 1,812 | 2026-12-27 | 98.7 | MIT |
| [Motion](https://github.com/motiondivision/motion) | 面向 JavaScript、React 和 Vue 的界面与布局动画库。 | 38,035 | 1,343 | 2026-12-31 | 96.4 | MIT |
| [Blender](https://github.com/blender/blender) | 覆盖建模、角色绑定、动画、渲染、合成和视频剪辑的 3D 创作套件。 | 24,770 | 3,424 | 2027-01-01 | 95.1 | GPL-2.0-or-later |
| [Babylon.js](https://github.com/BabylonJS/Babylon.js) | JavaScript 3D 场景、游戏与渲染引擎，可作为代码动效基础。 | 26,925 | 599 | 2026-12-30 | 95.0 | Apache-2.0 |
| [Humanoit](https://github.com/azakhary/humanoit) · 许可注意 | 浏览器 3D 角色编辑器（MetaHuman/Ornatrix/Marvelous Designer 工作流合一的 MIT 开源替代）：在 Chrome/Edge 中编辑人体比例与面部雕塑、表情、逐缕头发梳理/染色、2D 服装纸样缝合并模拟布料、动态肌肉/牙齿/手足/虹膜等细节，播放/保留动画帧并导出 .humanoit 项目、带骨骼 GLB、动画 rig GLB、OBJ、测量 CSV 与 PNG；通过本地 Companion（GPU/CPU 求解器）与 stdio MCP（配对、检查、面板/发色/服装染色共 5 个工具）接入 Agent。 | 9,337 | 624 | 2026-12-30 | 91.3 | MIT（原创代码/文档 + Soft Porcelain 贴图）+ 第三方资产/模型各自条款 |
| [Tone.js](https://github.com/Tonejs/Tone.js) | 浏览器 Web Audio 框架：提供全局 transport 与事件调度、合成器、采样器、效果器、信号与复杂控制，可用代码编排交互音乐、音效与节奏。 | 15,234 | 155 | 2026-12-31 | 86.7 | MIT |
| [WaveSurfer.js](https://github.com/katspaugh/wavesurfer.js) | 浏览器音频波形渲染与播放库：解码音频、绘制波形与进度，提供缩放、选区/区域、时间轴、频谱、录音等插件，可为剪辑器、字幕和音频审阅提供时间轴界面。 | 10,527 | 171 | 2026-12-27 | 84.8 | BSD-3-Clause |
| [PixiJS](https://github.com/pixijs/pixijs) | 面向 Web 的 2D 渲染引擎：WebGL 与 WebGPU 双后端，提供场景图、Sprite、文本、SVG/图元绘制、遮罩、滤镜、混合模式、资源加载与多点触控，可搭建分层 2D 动效和交互画面。 | 49,416 | 95 | 2026-12-18 | 84.8 | MIT |
| [Konva](https://github.com/konvajs/konva) | 二维 Canvas 场景图库，支持对象交互、变换、动画和导出。 | 15,612 | 111 | 2026-12-25 | 83.2 | MIT |
| [Two.js](https://github.com/jonobr1/two.js) | 通过 WebGL、Canvas 或 SVG 创建二维图形和动画场景。 | 9,263 | 78 | 2026-12-29 | 80.5 | MIT |
| [librosa](https://github.com/librosa/librosa) | Python 音频与音乐信号处理库，提供节拍、起音、频谱等基础算法，可把声音里的时间点转成卡点与切镜依据。 | 10,694 | 132 | 2026-12-14 | 80.3 | ISC |
| [FormFrame](https://github.com/sungkue/FormFrame) · 许可注意 | 面向 AI agent 与游戏/视频管线的纯 Rust 无依赖 headless 3D CLI：一个 JSON 接口提供 33 个操作，覆盖程序化建模、重拓扑与烘焙、多视图/无骨架剪影动作捕捉、120Hz 二级物理、HDR/AgX CPU 渲染、通用 VFX 与多镜头剪辑，可输出 PNG/GLB/MP4；0% GPU，Windows/macOS/Linux。 | 224 | 355 | 2026-12-24 | 74.8 | MIT（主体）+ GPL-3.0-or-later（内置 Forma CLI） |
| [WhisperX](https://github.com/m-bain/whisperX) | 带词级时间戳与说话人分离的自动语音识别：faster-whisper 批处理推理宣称 70× 实时，wav2vec2 强制对齐给出准确词时间，适合口播字幕、关键词高亮与音画同步。 | 27,326 | 14 | 2026-12-24 | 73.7 | BSD-2-Clause |
| [React Three Fiber](https://github.com/pmndrs/react-three-fiber) | Three.js 的 React 渲染器：用可复用组件声明式搭建 3D 场景，组件可参与 React 状态与指针事件，并以 useFrame 接入逐帧循环，可与 drei、postprocessing 等生态组合。 | 34,836 | 25 | 2026-12-03 | 72.9 | MIT |
| [react-postprocessing](https://github.com/pmndrs/react-postprocessing) | 把 postprocessing 封装成 react-three-fiber 组件，用很少的代码串起景深、辉光、噪点、暗角等后期效果链。 | 2,048 | 44 | 2026-12-29 | 72.2 | MIT |
| [Anime.js](https://github.com/juliangarnier/anime) | 对 CSS、SVG、DOM 和 JavaScript 属性制作时间线动画。 | 76,822 | 7 | 2026-12-16 | 71.7 | MIT |
| [Shifty](https://github.com/jeremyckahn/shifty) | TypeScript 补间动画引擎，提供缓动与播放控制。 | 2,008 | 12 | 2026-12-07 | 59.8 | MIT |
| [Anime Character Studio](https://github.com/ycwdjb599-hub/anime-character-studio) · 许可注意 | 面向动画/游戏视频制作的 Codex + Blender 动漫角色 Skill（v0.1.2）：从用户有权使用的角色原画和/或 8–10 秒头部转面视频（A 现成视频 / B 用即梦等外部工具生成 / C 仅凭图片并标注推断）开始，在 Blender 中制作可编辑的动漫风人物。先拟合正/侧/斜视的头型、五官、发/耳/后脑并设色，再按需做全身比例、服装、手指、骨架与权重；测试表情、眨眼/微笑、抬臂/行走等动作；以最差视角优先迭代、比对实际 Blender 渲染，保留已认可版本并区分视觉验收、技术检查与未完成项。可选本地工具（Python 3.10+、FFmpeg/ffprobe，Blender 5.1.2 测试）提供转面视频抽帧、参数化头部起稿、正/侧/斜/背/表情与 360° 轨道渲染、HTML/MP4 轨道查看、参考叠线差异和回读审计；脚本不自动计算相似度。 | 393 | 10 | 2026-12-24 | 57.1 | 许可待核验（未发现 LICENSE） |
| [three.quarks](https://github.com/Alchemist0823/three.quarks) | three.js 的高性能粒子与视觉特效库（TypeScript），用发射器、速度、生命周期等参数做实时 VFX，并提供可视化编辑器。 | 1,656 | 8 | 2026-11-17 | 53.2 | MIT |
| [GSAP](https://github.com/greensock/GSAP) · 许可注意 | GreenSock/Webflow 维护的框架无关 JavaScript 动画库（v3.15.1）：时间轴、easing、stagger、interpolate/mapRange/modifiers 等核心，加 ScrollTrigger、ScrollSmoother、SplitText、MorphSVG、DrawSVG、MotionPath、Flip、Draggable、Observer 等插件；可动画 CSS、SVG、Canvas、React、Vue、WebGL 与普通对象，零依赖、ESM/UMD，供网页/设计原型与代码渲染动效使用。 | 33,524 | 1 | 2026-11-04 | 53.2 | Standard 'No Charge' License（Webflow/GreenSock 自定义；免费商用，非 OSI） |
| [Rapier](https://github.com/dimforge/rapier) | Rust 编写的 2D/3D 物理引擎：刚体、碰撞、约束、软体与 SIMD 批处理，提供 Rust、C/C++、JavaScript/TypeScript、Python 与 Bevy 绑定，可用于动画、游戏和机器人仿真。 | 6,706 | 4 | 2026-10-10 | 49.6 | Apache-2.0 |
| [Ola](https://github.com/franciscop/ola) | 用于实时数值平滑插值的轻量动画库。 | 2,337 | 3 | 2026-10-24 | 46.4 | MIT |
| [Tweakpane](https://github.com/cocopon/tweakpane) | 紧凑的参数面板库：把代码里的数值、颜色与位置变成可操作控件并实时监视变化，零依赖、可扩展，灵感来自 dat.GUI。 | 4,912 | 0 | 2026-03-15 | 30.5 | MIT |
| [Proton](https://github.com/drawcall/Proton) | JavaScript 粒子动画库，可制作火焰、烟花和爆炸等粒子效果。 | 2,611 | 0 | 2026-03-06 | 28.2 | MIT |
| [Lottie Web](https://github.com/airbnb/lottie-web) | 在网页中解析和渲染导出的 Lottie 矢量动画。 | 33,576 | 0 | 2024-11-19 | 36.2 | MIT |
| [TweenJS](https://github.com/CreateJS/TweenJS) | 为 JavaScript 数值和 CSS 属性提供补间及链式播放。 | 3,946 | 0 | 2021-03-27 | 28.8 | MIT |
| [@react-three/rapier](https://github.com/pmndrs/react-three-rapier) | 把 Rapier WASM 物理引擎封装进 react-three-fiber 的 React 物理库：Physics 根组件延迟加载 Rapier（需 Suspense），RigidBody 可自动生成 cuboid/ball/trimesh/hull 碰撞体或手工 compound colliders；支持碰撞/接触力事件、sensors、固定/球/转动/滑动/绳/弹簧 joints、碰撞过滤、手动 step、独立 requestAnimationFrame 与 on-demand 渲染、world snapshot 恢复，可用于程序化 3D 视频/动效中的刚体运动、碰撞、爆炸与镜头。 | 2,606 | 0 | 2025-11-03 | 27.6 | MIT |
| [LUME](https://github.com/lume/lume) | 使用 HTML 元素构建交互式二维和三维图形场景。 | 2,017 | 0 | 2025-10-14 | 26.6 | MIT |
| [gifenc](https://github.com/mattdesl/gifenc) | 在浏览器或 Node.js 中编码支持动画和透明度的 GIF。 | 784 | 0 | 2024-09-19 | 23.2 | MIT |

### ComfyUI 与开源视频生成

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [VRGameDevGirl AI Video Builder](https://github.com/vrgamegirl19/comfyui-vrgamedevgirl) · ★用户参考 · 许可注意 | 在 ComfyUI 中按场景管理规划、提示、生成、节奏、审阅和最终拼接。 | 1,006 | 473 | 2026-12-27 | 82.3 | VRGameDevGirl Community and Commercial License |
| [LTX-Video](https://github.com/Lightricks/LTX-Video) | 面向文本/图像到视频及音画生成的开放视频模型与推理工具。 | 11,927 | 2 | 2026-11-02 | 51.7 | Apache-2.0 |
| [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) · 许可注意 | 腾讯开源的大型视频生成基础模型与推理框架。 | 13,012 | 3 | 2026-10-08 | 50.4 | Tencent Hunyuan Community License |
| [Mochi](https://github.com/genmoai/mochi) | Genmo 的开源视频生成模型与推理代码。 | 3,775 | 2 | 2026-10-22 | 46.2 | Apache-2.0 |
| [Wan2.2](https://github.com/Wan-Video/Wan2.2) | 阿里 Wan 系列开放视频生成模型，覆盖文本/图像到视频等任务。 | 21,853 | 0 | 2026-09-21 | 42.8 | Apache-2.0 |
| [Open-Sora](https://github.com/hpcaitech/Open-Sora) | 开源高效视频生成训练与推理框架。 | 30,020 | 0 | 2026-04-09 | 37.1 | Apache-2.0 |
| [Bernini](https://github.com/bytedance/Bernini) | 结合语义规划器和 DiT 渲染器的视频生成与编辑研究框架。 | 1,400 | 0 | 2026-08-13 | 30.4 | Apache-2.0 |
| [HunyuanVideo-I2V](https://github.com/Tencent-Hunyuan/HunyuanVideo-I2V) · 许可注意 | 基于 HunyuanVideo 的可定制图生视频框架。 | 1,865 | 0 | 2026-04-07 | 27.4 | Tencent Hunyuan Community License |
| [CogVideo / CogVideoX](https://github.com/zai-org/CogVideo) | 开源文本/图像到视频模型与推理代码。 | 13,451 | 0 | 2025-11-04 | 33.3 | Apache-2.0 |
| [Cosmos DiffusionRenderer](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer) · 许可注意 | 基于 NVIDIA Cosmos 的视频去光照与重光照框架：先逆渲染估计 albedo、normal、depth、roughness、metallic 等 G-buffer，再用自定义 HDRI 环境图、预设环境或随机种子前向重渲染，可对已拍图片与视频更换布光、旋转环境光，并可批量生成不同光照数据。 | 899 | 0 | 2025-10-02 | 23.8 | Apache-2.0（代码）；NVIDIA Open Model License（模型） |

### 数字人、肖像动画与唇同步

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [SadTalker](https://github.com/OpenTalker/SadTalker) | 从单张人像和音频生成说话头像视频。 | 14,288 | 37 | 2026-12-24 | 76.6 | Apache-2.0 |
| [LiveTalking](https://github.com/lipku/LiveTalking) | 结合多种数字人后端的实时交互式流媒体系统。 | 12,323 | 22 | 2026-12-31 | 75.1 | Apache-2.0 |
| [MuseTalk](https://github.com/TMElyralab/MuseTalk) | 面向实时高质量唇同步的音频驱动虚拟人模型。 | 7,424 | 4 | 2026-12-17 | 61.1 | MIT |
| [LivePortrait](https://github.com/KlingAIResearch/LivePortrait) | 高效肖像动画、拼接和重定向控制框架。 | 19,991 | 0 | 2026-06-01 | 36.7 | MIT |
| [Wav2Lip](https://github.com/Rudrabha/Wav2Lip) · 许可注意 | 经典音视频唇同步研究实现。 | 13,321 | 0 | 2025-06-22 | 33.0 | 个人/研究/非商业许可 |

### 下载、采集、转码与素材 CLI

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [FFmpeg](https://github.com/FFmpeg/FFmpeg) · 许可注意 | 视频转码、滤镜、封装、合成和流处理的底层工具链。 | 71,418 | 4,103 | 2027-01-01 | 98.8 | LGPL-2.1+；启用 GPL 组件后为 GPL-2.0+ |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | 支持大量站点的功能丰富命令行音视频下载器。 | 219,979 | 155 | 2026-12-26 | 92.0 | Unlicense |
| [Downvid](https://github.com/Downvid/downvid) · ★用户参考 | 基于 yt-dlp 与 FFmpeg 的跨平台视频下载 GUI/WebUI。 | 2,147 | 425 | 2026-12-31 | 85.4 | MIT |
| [Streamlink](https://github.com/streamlink/streamlink) | 把在线直播流解析并管道传给本地播放器的 CLI。 | 12,084 | 91 | 2026-12-27 | 81.9 | BSD-2-Clause |
| [Openverse](https://github.com/WordPress/openverse) | 开放许可素材搜索引擎的开源 monorepo：Airflow 驱动的采集编目、Django REST API 与前端，可检索 GPL 兼容的图片与音频等素材。 | 1,502 | 272 | 2026-12-31 | 81.7 | MIT |
| [VidBee](https://github.com/nexmoe/VidBee) | 下载媒体，并在本地执行转录、说话人标注、摘要、翻译和媒体对话。 | 11,384 | 50 | 2026-12-14 | 75.0 | MIT |
| [cobalt](https://github.com/imputnet/cobalt) · 许可注意 | 无广告和追踪的媒体下载 Web 应用与可自托管 API，覆盖 YouTube、TikTok、Instagram 等站点。 | 48,423 | 0 | 2026-04-06 | 38.7 | AGPL-3.0（api 与其余部分）+ CC-BY-NC-SA-4.0（web） |
| [you-get](https://github.com/soimort/you-get) | 从网页下载媒体内容的 Python 命令行工具。 | 56,816 | 0 | 2025-04-27 | 38.1 | MIT |
| [Lux](https://github.com/iawia002/lux) | Go 编写的多站点视频下载 CLI。 | 31,922 | 0 | 2025-12-29 | 36.5 | MIT |

### 评测、研究与外部索引

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Awesome AI Video for Creators](https://github.com/sasateguh/awesome-ai-video-for-creators) | 按创作者工作流整理开源剪辑、字幕、切片、配音和代码视频工具。 | 30 | 22 | 2026-12-28 | 53.5 | CC0-1.0 |
| [PrevisWorld](https://github.com/PrevisWorld/PrevisWorld) · 许可注意 | 把文本、图像或视频 brief 变成可编辑 Blender 场景的分层 3D 预演基准：coding agent 构建 L1 空间白模、L2 动作预演、L3 细节预演，渲染出的 proxy 再送进 omni-reference 视频模型，评测覆盖 proxy 构建、proxy 转视频与成片三段；含 205 个任务、615 个 L1–L3 版本，论文评测 8 个 code agent 与 6 个视频模型。 | 274 | 3 | 2026-12-02 | 45.3 | CC BY-NC 4.0（数据集）/ 代码未单独声明；tools/harbor 为 MIT |
| [Aurora / AgentEdit-Bench](https://github.com/yeates/Aurora) | 用工具使用型 Agent 统一视频编辑，并提供 AgentEdit-Bench。 | 475 | 4 | 2026-11-13 | 45.1 | MIT |
| [Awesome Video Editing](https://github.com/devanasolver/awesome-video-editing) | 整理开源视频编辑工具、Agent Skills 与可用素材。 | 9 | 2 | 2026-10-17 | 25.0 | CC0-1.0 |
| [CutCraft Bench](https://github.com/AlibabaResearch/cut-craft-bench) · 许可注意 | 评测多镜头音视频生成中的专业剪辑技法执行，并提供 Agent baseline。 | 46 | 0 | 2026-09-14 | 20.8 | 待核验 |
| [VEFX-Bench](https://github.com/Visko-Platform/VEFX-Bench) | 评测通用视频编辑和视觉特效的指令遵循与质量。 | 170 | 0 | 2026-05-16 | 19.8 | Apache-2.0 |
| [Awesome AI Video](https://github.com/thoxakihiko/awesome-ai-video) | 整理文本/图像到视频模型、工具和资源。 | 3 | 0 | 2026-09-27 | 13.4 | CC0-1.0 |
| [EditVerse](https://github.com/adobe-research/EditVerse) · 许可注意 | 图像/视频生成与编辑研究代码及 EditVerseBench。 | 141 | 0 | 2025-10-09 | 17.4 | Adobe Research License（部分文件） |
| [Video-Bench](https://github.com/Video-Bench/Video-Bench) | 整理和运行视频生成模型的多维评测。 | 83 | 0 | 2025-06-09 | 15.4 | Apache-2.0 |

### 历史与受限版本

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Palmier Pro](https://github.com/palmier-io/palmier-pro) · ★用户参考 · 归档/历史 · 许可注意 | 面向 AI 的视频编辑器，旧版本源码曾以 GPLv3 发布。 | 14,969 | 20 | 2026-12-22 | 72.9 | GPL-3.0（至 v0.7.6 源码）/ 后续二进制专有 |

## 如何选择

- 有素材、需要剪片：看编辑器/工作台或 Skills/MCP。
- 从主题、脚本到成片：看 Agent 生产与知识短视频。
- 做动效、产品演示和数据故事：看 Code-to-video。
- 本地扩散生成：看 ComfyUI 与开源模型。
- 做数字人/口播：看肖像动画与唇同步，并优先检查人物授权。
- 获取合法授权的素材：看 [CLI 对比](docs/cli-comparison.md)。

完整边界见 [项目详表](docs/projects.md)，分类口径见 [范围与分类](docs/taxonomy.md)。

## 数据与维护

- [综合、Star、活跃度、最近提交排序](docs/rankings.md)
- [Downvid 与下载/媒体 CLI 对比](docs/cli-comparison.md)
- [排序方法与限制](docs/methodology.md)
- [检索关键词、来源与覆盖](docs/research.md)
- [贡献指南](CONTRIBUTING.md)

```sh
python scripts/refresh_metrics.py
python scripts/build.py
python -m unittest discover -s tests -v
python scripts/build.py --check
```

## 许可与致谢

本目录原创整理与脚本采用 [MIT](../../LICENSE)，链接项目、模型、权重、素材和字体遵循各自许可。Source-available、非商业、社区模型和条件许可均保留原边界。

项目发现参考 [Awesome Video Editing](https://github.com/devanasolver/awesome-video-editing) 等外部索引，最终条目回到官方仓库核验。

[变更记录](../../record/) 保留核验当时的原文（中文），用于审计每条判断的来源和当时的措辞。
