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

**128 个项目，其中 22 个为用户参考项目，106 个为本轮新增。** 功能核验：2026-12-17；指标快照：`2026-12-17T08:42:47+00:00`（UTC）。

每个分类先按维护状态分层，再综合 star（40%）、90 天默认分支提交（35%）和最近提交（25%）排序。维护分不代表成片质量、模型能力、版权安全或生产成熟度。

## 活跃核心项目速览

仅展示核心候选、开放许可证已核验且近 90 天有提交的项目；受限许可、基础模型、研究基准和相邻工具不进入此表。

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 |
| --- | --- | --- | --- | --- | --- |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | 基于 HTML/CSS/JS 的代码视频与 Agent Skill 生态，可从 Remotion 等迁移并逐帧验证。 | 109,198 | 4,892 | 2026-12-17 | 100.0 |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 面向 coding agent 的多管线视频生产系统，覆盖研究、脚本、素材、配音、字幕和渲染。 | 89,142 | 272 | 2026-12-16 | 96.0 |
| [Concat](https://github.com/jub0t/Concat) | 本地跨平台多轨编辑器，含字幕、TTS、抠图、关键帧、特效和 4K 导出。 | 28,012 | 1,428 | 2026-12-16 | 95.5 |
| [OpenMotion](https://github.com/nexu-io/openmotion) | 面向本地 coding agent 的参考视频复刻与品牌化动效工作台，支持 Motion.md、可视化时间线和 MP4 导出。 | 20,136 | 944 | 2026-12-16 | 94.2 |
| [FFmpeg Skill](https://github.com/kajisho5/ffmpeg-skill) | 为 coding agent 提供本地 FFmpeg 剪辑、字幕、格式导出和输出检查的 CLI 与 MCP。 | 17,336 | 861 | 2026-12-17 | 93.9 |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | 支持大量站点的功能丰富命令行音视频下载器。 | 216,138 | 157 | 2026-12-14 | 92.8 |
| [EffectCraft](https://github.com/storytold/effectcraft) | 纯 Rust 写的开源动效与合成工作室：关键帧、308 种效果、图层样式、表达式、3D 摄像机与灯光、渲染队列，原生跑在 macOS、Windows、Linux 与浏览器。 | 9,915 | 6,731 | 2026-12-17 | 91.9 |
| [OpenFilm](https://github.com/openfilm/openfilm) | 让 coding agent 以代码创建、检查、编辑和渲染视频，并提供可编辑界面。 | 10,849 | 377 | 2026-12-16 | 90.5 |
| [Jellyfish](https://github.com/Forget-C/Jellyfish) | AI 短剧生产工作台，覆盖剧本拆解、分镜、角色与场景资产管理、镜头生成和导出。 | 7,694 | 2,362 | 2026-12-15 | 90.5 |
| [Clypra](https://github.com/AIEraDev/Clypra) | Rust/Tauri/React 构建的硬件加速跨平台视频编辑器。 | 3,420 | 1,097 | 2026-12-16 | 88.2 |
| [Agent Video Toolkit](https://github.com/digitalsamba/agent-video-toolkit) | 为 Claude Code 提供脚本、配音、音乐、图像与视频生成、质检、渲染和发布的 Skills、模板、命令与工具，并可迁移到 Codex、Kiro CLI。 | 3,050 | 870 | 2026-12-17 | 87.8 |
| [cinetic](https://github.com/Leonxlnx/cinetic) | 让 coding agent 当导演拍短片的技能：Remotion 组件套件、动力学文字、真实品牌图标与按瞬态对齐的授权音效，产出发布片、更新视频与动效段落。 | 2,503 | 1,207 | 2026-12-16 | 86.9 |

## 分类目录

`★用户参考` 表示用户直接提供的项目。模型、编辑器、Skill、CLI 与 benchmark 分开分类。

| 分类 | 数量 | 维护排序靠前的项目 |
| --- | --- | --- |
| 视频编辑器与制作工作台 | 23 | Concat、EffectCraft、Jellyfish |
| Agent 视频生产与自动化 | 9 | OpenMontage、OpenMotion、Rea Video |
| 知识类短视频、切片与讲解 | 10 | NeonClipping、Clipmint、ChrisHKAI Video |
| Agent Skills、MCP 与剪辑工具 | 21 | FFmpeg Skill、Agent Video Toolkit、Video Shotcraft |
| Code-to-video 与动效 | 13 | HyperFrames、Remotion、raea |
| 动画、3D 与编码基础组件 | 20 | three.js、Godot、Motion |
| ComfyUI 与开源视频生成 | 9 | VRGameDevGirl AI Video Builder、LTX-Video、HunyuanVideo |
| 数字人、肖像动画与唇同步 | 5 | LiveTalking、MuseTalk、LivePortrait |
| 下载、采集、转码与素材 CLI | 9 | FFmpeg、yt-dlp、Downvid |
| 评测、研究与外部索引 | 8 | Awesome AI Video for Creators、Aurora / AgentEdit-Bench、Awesome Video Editing |
| 历史与受限版本 | 1 | Palmier Pro |

### 视频编辑器与制作工作台

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Concat](https://github.com/jub0t/Concat) · ★用户参考 | 本地跨平台多轨编辑器，含字幕、TTS、抠图、关键帧、特效和 4K 导出。 | 28,012 | 1,428 | 2026-12-16 | 95.5 | AGPL-3.0 |
| [EffectCraft](https://github.com/storytold/effectcraft) | 纯 Rust 写的开源动效与合成工作室：关键帧、308 种效果、图层样式、表达式、3D 摄像机与灯光、渲染队列，原生跑在 macOS、Windows、Linux 与浏览器。 | 9,915 | 6,731 | 2026-12-17 | 91.9 | MIT OR Apache-2.0 |
| [Jellyfish](https://github.com/Forget-C/Jellyfish) | AI 短剧生产工作台，覆盖剧本拆解、分镜、角色与场景资产管理、镜头生成和导出。 | 7,694 | 2,362 | 2026-12-15 | 90.5 | Apache-2.0 |
| [Clypra](https://github.com/AIEraDev/Clypra) · ★用户参考 | Rust/Tauri/React 构建的硬件加速跨平台视频编辑器。 | 3,420 | 1,097 | 2026-12-16 | 88.2 | MIT |
| [Editroom](https://github.com/robbietilton/Editroom) · 许可注意 | macOS 原生 Swift 视频编辑器：4K 实时剪辑不建代理，内置调色、变速曲线、转场、混音与响度目标导出，还能用自然语言让 Claude、ChatGPT 或端侧模型下刀。 | 2,732 | 627 | 2026-12-17 | 87.4 | MIT（应用）+ 内置 FFmpeg LGPL-2.1+、Sparkle MIT |
| [OpenChatCut](https://github.com/0xsline/OpenChatCut) · ★用户参考 | 本地优先的对话式 AI 视频编辑器，含多轨时间线、Agent Skills、MCP 与 Remotion 渲染。 | 3,656 | 313 | 2026-12-16 | 85.6 | AGPL-3.0 |
| [CozyClay](https://github.com/HaD0Yun/CozyClay) · ★用户参考 | 浏览器内的场景搭建、角色走位、镜头剪切与 AI 视频预演工具。 | 1,732 | 1,987 | 2026-12-14 | 85.1 | AGPL-3.0 |
| [OpenDirector](https://github.com/ThinkFlowLab/OpenDirector) | 从对话、画布、素材组织到时间线导出的 Agent 视频创作工作流。 | 949 | 606 | 2026-12-17 | 83.8 | Apache-2.0 |
| [火宝短剧 Huobao Drama](https://github.com/chatfire-AI/huobao-drama) · 许可注意 | 一句话或粘贴小说即可自动改写剧本、出图、生成分镜视频、配音、上字幕并合成整部短剧的 Web/桌面平台，后端由 Mastra Agent 编排且技能可在界面编辑。 | 18,491 | 61 | 2026-12-16 | 82.2 | CC BY-NC-SA-4.0（禁止商用） |
| [OpenReel Video](https://github.com/Augani/openreel-video) · ★用户参考 | 浏览器与桌面端开源时间线编辑器，支持剪切、字幕、混音和无水印导出。 | 6,808 | 63 | 2026-12-12 | 77.9 | MIT |
| [AID Studio](https://github.com/shijue-aid/aid-studio) | 可自托管的 AI 漫剧、短剧与影视创作工作台：剧本成片流水线、无限画布、导演台、3D 预演台，外加配置模型、计费、Agent/Skill 与计算节点的管理后台。 | 2,086 | 85 | 2026-12-16 | 76.4 | MIT |
| [MakeMyClip Editor](https://github.com/MakeMyClip/editor) | 用本地浏览器时间线、CLI、MCP 和 Skill 封装 FFmpeg 剪辑能力。 | 112 | 463 | 2026-12-17 | 75.9 | MIT |
| [ComfyReel](https://github.com/jtydhr88/ComfyReel) | 跑在自己 ComfyUI 里的开源无限画布影视工作台：剧本、角色、镜头、片段、音乐与配音都是节点，含 3D Director、多轨时间线 Smart Edit 与可驱动全部功能的 Agent/MCP。 | 262 | 269 | 2026-12-16 | 75.7 | MIT |
| [CutVoke](https://github.com/frankShan001/CutVoke) | 本地优先的跨平台开源视频剪辑器，内置 MCP server，让 Claude Code、Codex、Cursor 等 Agent 与人在同一条非破坏性多轨时间线上剪辑。 | 75 | 615 | 2026-12-16 | 74.8 | MIT |
| [AI Video Production Editor](https://github.com/LudwigKienle/ai-video-production-editor) · ★用户参考 | 从脚本、导演处理、故事板、生成镜头到剪辑、调色和导出的本地工作台。 | 220 | 190 | 2026-12-14 | 72.5 | GPL-3.0 |
| [OpenKatana](https://github.com/rk0neki/OpenKatana) | 由 Agent 驱动的 Studio、CLI、MCP 与 ComfyUI 视频编辑引擎。 | 105 | 136 | 2026-12-17 | 68.9 | Apache-2.0 |
| [OpenScene](https://github.com/Theorvane/OpenScene) | 本地桌面视频编辑器，允许 AI Agent 操作时间线、生成媒体并导出。 | 11 | 112 | 2026-12-14 | 59.4 | MIT |
| [魔因漫创 Moyin Creator](https://github.com/MemeCalculate/moyin-creator) · 许可注意 | AI 影视生产级 Electron 桌面工具，按剧本→角色→场景→导演→Seedance 2.0 五段流水线上自动衔接，批量产出短剧与动漫番剧。 | 4,931 | 1 | 2026-11-30 | 54.1 | AGPL-3.0 + 商业双重许可 |
| [SeeCut](https://github.com/YeJe-cpu/SeeCut) · ★用户参考 · 许可注意 | 让 coding agent 自动理解、剪辑、渲染并视觉质检口播短视频的 Skill 工作区。 | 610 | 11 | 2026-10-30 | 51.0 | PolyForm Noncommercial-1.0.0 |
| [ScriptCut](https://github.com/FernandoAbishai/ScriptCut) | 通过编辑转录文本完成本地剪辑、短视频打包和社交媒体导出。 | 23 | 20 | 2026-11-27 | 48.2 | AGPL-3.0 |
| [Waoowaoo](https://github.com/waooAI/waoowaoo) · 许可注意 | AI 图片与视频创作工作台，通过画布和 Assistant 管理参考素材、生成内容并合并视频片段。 | 15,101 | 1 | 2026-09-21 | 46.9 | Elastic License 2.0 |
| [DramaMesh](https://github.com/Zoybzo/drama-mesh) | 开源 Web AI 短剧 / 漫剧生产工作台，支持局域网零配置多人实时协作、15 条确定性质量门、多 Agent 剧组编排、2D 走位与无限画布、对标拉片及 FFmpeg 1080p 成片导出。 | 0 | 33 | 2026-12-17 | 44.9 | MIT |
| [Cutline](https://github.com/Aepzie/cutline) | 浏览器时间线编辑器，提供一等 MCP 接口让 Agent 实时操作。 | 1 | 109 | 2026-10-16 | 41.4 | MIT |

### Agent 视频生产与自动化

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 面向 coding agent 的多管线视频生产系统，覆盖研究、脚本、素材、配音、字幕和渲染。 | 89,142 | 272 | 2026-12-16 | 96.0 | AGPL-3.0 |
| [OpenMotion](https://github.com/nexu-io/openmotion) | 面向本地 coding agent 的参考视频复刻与品牌化动效工作台，支持 Motion.md、可视化时间线和 MP4 导出。 | 20,136 | 944 | 2026-12-16 | 94.2 | Apache-2.0 |
| [Rea Video](https://github.com/JuneYaooo/rea-video) · ★用户参考 | 逆向拆解视频的实拍、AI 与代码成分，输出分镜级复刻方案和 VIDEO.md。 | 19,721 | 300 | 2026-12-17 | 91.5 | Apache-2.0 |
| [OpenFilm](https://github.com/openfilm/openfilm) | 让 coding agent 以代码创建、检查、编辑和渲染视频，并提供可编辑界面。 | 10,849 | 377 | 2026-12-16 | 90.5 | MIT |
| [Hypit](https://github.com/hypit-ai/hypit) · 许可注意 | 让 coding agent 把参考视频复刻为可编辑、可重复运行的完整工作流，并批量生成内容变体。 | 33,106 | 163 | 2026-12-09 | 87.7 | Hypit Open Source License（修改版 Apache-2.0） |
| [Video Autopilot Kit](https://github.com/Hao0321/video-autopilot-kit) · ★用户参考 | 负责视频计划、审计、审片和效果学习的自动化框架。 | 2,440 | 37 | 2026-12-02 | 68.7 | MIT |
| [Video Director](https://github.com/win4r/video-director) · ★用户参考 | 指导 Claude Code 用 HTML/Canvas/SVG/Three.js/GSAP/Remotion 计划、渲染和检查短片。 | 610 | 21 | 2026-12-01 | 60.6 | MIT |
| [Video Use](https://github.com/browser-use/video-use) | 通过 coding agent 与 FFmpeg 对原始素材进行剪辑、字幕、调色、动效叠加和输出检查。 | 32,458 | 2 | 2026-10-08 | 53.8 | MIT |
| [WeVisCut](https://github.com/Tencent/WeVisCut) | 将知识文章或解说稿通过规划、素材检索、剪辑、检查和修复生成多分钟视频。 | 129 | 10 | 2026-10-30 | 45.0 | Apache-2.0 |

### 知识类短视频、切片与讲解

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [NeonClipping](https://github.com/iamajmeena/neonclipping) | 粘贴链接就在本地把 YouTube/Twitch/Kick 长视频或自有 MP4 切成带烧录字幕的 9:16 片段，并生成标题与钩子。 | 3,652 | 91 | 2026-12-06 | 76.0 | MIT |
| [Clipmint](https://github.com/kleZ799/clipmint) | 把播客、访谈、教程和 VOD 变成带字幕的竖屏 Shorts/Reels/TikTok。 | 86 | 436 | 2026-12-14 | 74.1 | MIT |
| [ChrisHKAI Video](https://github.com/ChrisHKAI/ChrisHKAI-Video) · ★用户参考 | 把创作者公开资料组织为 3D 玩具风短片的 coding-agent Skill。 | 177 | 214 | 2026-12-02 | 69.4 | MIT |
| [Lanshu AI Presenter Video](https://github.com/cclank/lanshu-create-ai-presenter-video) · ★用户参考 | 把主题或脚本制作成经核验的数字人/风格化讲解视频的 Agent Skill。 | 3,135 | 17 | 2026-11-26 | 64.2 | MIT |
| [Claude Animated Shorts](https://github.com/mromidev/claude-animated-shorts) · ★用户参考 | 用 Three.js、Remotion、配乐与音效制作竖屏动画故事短片的 Skill。 | 7,132 | 2 | 2026-11-01 | 52.0 | MIT |
| [Vibe Knowledge](https://github.com/andyhuo520/vibe-knowledge) · ★用户参考 | 从知识点查证、写稿、配音、代码成片到质检和发布包的知识短片 Skill。 | 1,205 | 3 | 2026-10-28 | 46.8 | MIT |
| [Vox Director](https://github.com/alisa0808/vox-director) | 从主题到 Vox 风纸张拼贴讲解/广告视频的端到端 Agent Skill。 | 3,641 | 1 | 2026-10-05 | 43.5 | MIT |
| [Video to Shorts Skill](https://github.com/social-media-skills/video-to-shorts-skill) | 让 Agent 把长视频或播客变成逐词字幕竖屏短片并可选发布。 | 5 | 3 | 2026-11-11 | 30.9 | MIT |
| [Pixelle-Video](https://github.com/ATH-MaaS/Pixelle-Video) | 输入主题后生成文案、配图或视频、配音并合成短视频，支持 ComfyUI 工作流与媒体 API。 | 30,956 | 0 | 2026-06-14 | 39.1 | Apache-2.0 |
| [Atlas Explainer](https://github.com/AtlasCloudAI/atlas-explainer) | 从一个主题生成配音、纸艺风知识讲解视频的 Skill/CLI。 | 3 | 0 | 2026-07-10 | 9.0 | MIT |

### Agent Skills、MCP 与剪辑工具

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [FFmpeg Skill](https://github.com/kajisho5/ffmpeg-skill) | 为 coding agent 提供本地 FFmpeg 剪辑、字幕、格式导出和输出检查的 CLI 与 MCP。 | 17,336 | 861 | 2026-12-17 | 93.9 | MIT |
| [Agent Video Toolkit](https://github.com/digitalsamba/agent-video-toolkit) | 为 Claude Code 提供脚本、配音、音乐、图像与视频生成、质检、渲染和发布的 Skills、模板、命令与工具，并可迁移到 Codex、Kiro CLI。 | 3,050 | 870 | 2026-12-17 | 87.8 | MIT |
| [Video Shotcraft](https://github.com/Vincentwei1021/video-shotcraft) · ★用户参考 | 为 Agent 提供镜头配方、故事板、Remotion 动画、节拍剪辑与逐帧检查。 | 27,557 | 77 | 2026-12-14 | 84.2 | Apache-2.0 |
| [Remocn](https://github.com/Remocn/remocn) | 面向 Remotion 出片的 Claude Code 插件、Agent Skill 与 MCP server，用 935 个 MIT 组件先出分镜再写视频代码。 | 2,215 | 220 | 2026-12-14 | 81.3 | MIT |
| [Kinocut](https://github.com/KyaniteLabs/kinocut) | 带防护、预检、收据和质量门的本地视频编辑 MCP/Python/CLI。 | 314 | 567 | 2026-12-12 | 78.8 | Apache-2.0 |
| [Blender Agent Skills](https://github.com/EL4CTEO/blender-skills) | 28 个经测试的 Blender 技能，把建模、UV、贴图、烘焙、绑定、动画、布料、毛发、环境、卡通与优化等三维全流程交给 coding agent 执行。 | 6,588 | 50 | 2026-12-16 | 77.5 | MIT |
| [漫剧老李 Skill](https://github.com/lixiaoxiao9888-create/manju-laoli-skill) | 面向 AI 漫剧与短剧的 OpenClaw Skill 套装，覆盖剧本、资产锁定、分镜、打戏、Seedance 投喂提示词与机检。 | 3,923 | 45 | 2026-12-14 | 74.5 | MIT |
| [Remotion Agent Skills](https://github.com/remotion-dev/skills) · 许可注意 | 供 coding agent 创建、预览和渲染 Remotion 视频的官方 Skills。 | 9,591 | 25 | 2026-12-14 | 74.4 | 许可待核验 |
| [Wallstreet Explainer](https://github.com/HeyChengC/wallstreet-explainer) · 许可注意 | 华尔街式财经/科技解读短片的 coding agent Skill，含风格语言、图形组件模板与找片、截图、配音、抠像、渲染、混音脚本。 | 1,570 | 21 | 2026-12-12 | 66.7 | MIT（代码与文档）+ 样片第三方素材除外 |
| [Video Agent Skills](https://github.com/Melvynx/video-agent-skills) | 用 Markdown Skills 组织短视频/YouTube 的脚本、研究、剪辑、翻译和发布。 | 320 | 39 | 2026-12-13 | 64.7 | MIT |
| [pixelfx](https://github.com/patch-gg/pixelfx) · 许可注意 | 244 个以代码绘制的像素特效与动画库，附 Claude Code 特效生成 Skill 和精灵表、GIF/MP4 导出工具。 | 13,094 | 10 | 2026-11-12 | 63.4 | MIT（代码与特效）+ Patch Pixel 字体除外 |
| [Awesome Motion Design Agent Skills](https://github.com/frankxai/awesome-motion-design-agent-skills) | 五个可安装的 SKILL.md 动效工作流（含 remotion-video-agent、web-motion-auditor）加 GSAP、Motion、Remotion、Rive、Lottie 与 3D 工具索引。 | 358 | 31 | 2026-12-07 | 62.4 | CC0-1.0 |
| [ReelBench Skills](https://github.com/eternityspring/reelbench-skills) · ★用户参考 | 面向 Claude Code/Codex 的视频分析、复刻和制作 Skill 集合。 | 1,289 | 5 | 2026-11-09 | 51.4 | Apache-2.0 |
| [AI Filmmaking Camera Control (Seedance 2.5)](https://github.com/sirioberati/ai-filmmaking-camera-control-seedance-2-5) · 许可注意 | 137 套电影级运镜模板与 previs 管线：用 three.js + Remotion 渲染「条纹胶囊」参考视频，配现成提示词交给 Seedance 2.5 生成，含 Tein MCP/API 接入与 cinematic-previs 技能。 | 771 | 5 | 2026-11-07 | 49.3 | MIT（代码/提示词/笔记/pill 片段）+ Remotion 自有许可、Quaternius CC0、第三方素材除外 |
| [motionmaxxing](https://github.com/Tejashmakwana/motionmaxxing) | 把「AI 味」动画打磨成动效设计师水准的 agent 技能：12 条实测缓动、G0–G5 闸门与 lint 脚本，用数字判定构图、节奏与转场而不是主观描述。 | 2,282 | 2 | 2026-10-06 | 44.3 | Apache-2.0 |
| [HyperFrames Motion Library](https://github.com/nutllwhy/hyperframes-motion-library) · ★用户参考 | 以 HyperFrames 为内核的本地动效模板与参数化资产库。 | 366 | 2 | 2026-10-28 | 41.1 | MIT |
| [Video Editing Skill](https://github.com/social-media-skills/video-editing-skill) | 让 Agent 对口播、课程、访谈和 vlog 执行第一遍剪辑与字幕处理。 | 60 | 3 | 2026-11-11 | 38.9 | MIT |
| [GSAP Skills](https://github.com/greensock/gsap-skills) | 官方 Agent Skills，指导 coding agent 使用 GSAP 时间线、动效和插件。 | 20,053 | 0 | 2026-04-21 | 36.2 | MIT |
| [Narrator AI CLI Skill](https://github.com/NarratorAI-Studio/narrator-ai-cli-skill) · ★用户参考 | 指导 Agent 调用 narrator-ai-cli 自动制作影视解说视频。 | 3,502 | 0 | 2026-07-05 | 32.4 | MIT |
| [OpenClip Agent Skills](https://github.com/OpenClip-App/agent-skills) | 为 Agent 提供长视频切片、转录、转换、缩略图、抠图和 UGC 创意 Skill。 | 4 | 0 | 2026-08-07 | 11.4 | MIT |
| [MCP Video Editing](https://github.com/mfortne/mcp-video-editing) | 以 MCP、Python 库和 CLI 封装 FFmpeg、HyperFrames 与本地复用流程。 | 2 | 0 | 2026-06-04 | 6.7 | Apache-2.0 |

### Code-to-video 与动效

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | 基于 HTML/CSS/JS 的代码视频与 Agent Skill 生态，可从 Remotion 等迁移并逐帧验证。 | 109,198 | 4,892 | 2026-12-17 | 100.0 | Apache-2.0 |
| [Remotion](https://github.com/remotion-dev/remotion) · 许可注意 | 用 React/TypeScript 以代码创建和渲染视频的基础框架。 | 79,944 | 7,307 | 2026-12-16 | 99.1 | Remotion License |
| [raea](https://github.com/shinyobjectz/raea) · 许可注意 | 用 React/TypeScript 编写视频、动效、3D 与游戏，并在本地 GPU 渲染的引擎与桌面 Agent 工作台。 | 6,396 | 2,234 | 2026-12-17 | 90.4 | FSL-1.1-ALv2 |
| [cinetic](https://github.com/Leonxlnx/cinetic) | 让 coding agent 当导演拍短片的技能：Remotion 组件套件、动力学文字、真实品牌图标与按瞬态对齐的授权音效，产出发布片、更新视频与动效段落。 | 2,503 | 1,207 | 2026-12-16 | 86.9 | MIT |
| [Lemo Opuscar](https://github.com/lemomo-ai/lemo-opuscar) · 许可注意 | 提供电影风格、示例与 STYLE.md 指引，供 coding agent 用代码制作视频。 | 30,425 | 151 | 2026-11-26 | 84.0 | MIT 代码 + CC BY-NC 文档（附加许可） |
| [anidoodle](https://github.com/alexgreensh/anidoodle) | 用代码画手绘插画与动画：32 种笔触风格，覆盖插画、绘制延时、讲解片、互动网页艺术与配乐成片，同一份源码在任何机器、任何尺寸重绘同一画面。 | 3,237 | 317 | 2026-12-07 | 83.0 | Apache-2.0 |
| [Manim Community](https://github.com/ManimCommunity/manim) | 用 Python 编程制作数学与知识讲解动画的视频引擎。 | 44,312 | 66 | 2026-11-30 | 81.6 | MIT |
| [GiveMotion](https://github.com/givemotion/givemotion) | 让 Agent 编写 HTML/CSS、预览检查并渲染 MP4 的代码视频引擎。 | 571 | 272 | 2026-12-16 | 78.4 | MIT |
| [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | 艺术动画技能：36 张风格配方卡、9 种解说语法、8 种参数化片段与口播整片参考代码，让 coding agent 先设计一帧再让它动起来。 | 8,830 | 35 | 2026-12-11 | 75.1 | MIT |
| [15 Motion Design Styles](https://github.com/Vincentwei1021/mg-styles-15) | 15 种 MG 动态设计风格各一支 10 秒成片，全部由 Claude Opus 5.5 写代码做出，每支公开风格说明、完整提示词与全部源码。 | 4,943 | 41 | 2026-12-14 | 74.8 | MIT |
| [SenseNova Code2Video](https://github.com/OpenSenseNova/SenseNova-6.8-Code2Video) · ★用户参考 · 许可注意 | 用小型开放模型生成可执行代码并渲染短视频。 | 865 | 3 | 2026-11-26 | 51.1 | 待核验 |
| [Manim](https://github.com/3b1b/manim) | 面向数学讲解的 Python 动画引擎。 | 97,845 | 0 | 2026-09-09 | 48.3 | MIT |
| [Motion Canvas](https://github.com/motion-canvas/motion-canvas) | 用 TypeScript 和生成器函数创建动画、讲解和动态图形。 | 21,263 | 0 | 2026-07-02 | 38.5 | MIT |

### 动画、3D 与编码基础组件

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [three.js](https://github.com/mrdoob/three.js) | JavaScript 三维场景和渲染库，可为代码动效提供 3D 内容。 | 121,443 | 955 | 2026-12-17 | 100.0 | MIT |
| [Godot](https://github.com/godotengine/godot) | 用于构建二维和三维场景、交互及动画的开源游戏引擎。 | 122,309 | 1,998 | 2026-12-17 | 99.9 | MIT |
| [Motion](https://github.com/motiondivision/motion) | 面向 JavaScript、React 和 Vue 的界面与布局动画库。 | 36,807 | 1,487 | 2026-12-15 | 96.0 | MIT |
| [Blender](https://github.com/blender/blender) | 覆盖建模、角色绑定、动画、渲染、合成和视频剪辑的 3D 创作套件。 | 23,815 | 3,548 | 2026-12-17 | 95.0 | GPL-2.0-or-later |
| [Babylon.js](https://github.com/BabylonJS/Babylon.js) | JavaScript 3D 场景、游戏与渲染引擎，可作为代码动效基础。 | 26,686 | 437 | 2026-12-17 | 94.7 | Apache-2.0 |
| [Konva](https://github.com/konvajs/konva) | 二维 Canvas 场景图库，支持对象交互、变换、动画和导出。 | 15,319 | 154 | 2026-12-09 | 84.8 | MIT |
| [librosa](https://github.com/librosa/librosa) | Python 音频与音乐信号处理库，提供节拍、起音、频谱等基础算法，可把声音里的时间点转成卡点与切镜依据。 | 10,169 | 147 | 2026-12-14 | 84.5 | ISC |
| [Two.js](https://github.com/jonobr1/two.js) | 通过 WebGL、Canvas 或 SVG 创建二维图形和动画场景。 | 9,021 | 57 | 2026-12-12 | 78.1 | MIT |
| [Anime.js](https://github.com/juliangarnier/anime) | 对 CSS、SVG、DOM 和 JavaScript 属性制作时间线动画。 | 75,992 | 7 | 2026-12-16 | 75.5 | MIT |
| [WhisperX](https://github.com/m-bain/whisperX) | 带词级时间戳与说话人分离的自动语音识别：faster-whisper 批处理推理宣称 70× 实时，wav2vec2 强制对齐给出准确词时间，适合口播字幕、关键词高亮与音画同步。 | 26,891 | 12 | 2026-11-21 | 68.6 | BSD-2-Clause |
| [Shifty](https://github.com/jeremyckahn/shifty) | TypeScript 补间动画引擎，提供缓动与播放控制。 | 1,825 | 13 | 2026-12-07 | 63.3 | MIT |
| [react-postprocessing](https://github.com/pmndrs/react-postprocessing) | 把 postprocessing 封装成 react-three-fiber 组件，用很少的代码串起景深、辉光、噪点、暗角等后期效果链。 | 1,973 | 45 | 2026-10-21 | 61.2 | MIT |
| [three.quarks](https://github.com/Alchemist0823/three.quarks) | three.js 的高性能粒子与视觉特效库（TypeScript），用发射器、速度、生命周期等参数做实时 VFX，并提供可视化编辑器。 | 1,490 | 8 | 2026-11-17 | 55.6 | MIT |
| [Ola](https://github.com/franciscop/ola) | 用于实时数值平滑插值的轻量动画库。 | 2,125 | 3 | 2026-10-24 | 48.2 | MIT |
| [Tweakpane](https://github.com/cocopon/tweakpane) | 紧凑的参数面板库：把代码里的数值、颜色与位置变成可操作控件并实时监视变化，零依赖、可扩展，灵感来自 dat.GUI。 | 4,878 | 0 | 2026-03-15 | 30.7 | MIT |
| [Proton](https://github.com/drawcall/Proton) | JavaScript 粒子动画库，可制作火焰、烟花和爆炸等粒子效果。 | 2,604 | 0 | 2026-03-06 | 28.4 | MIT |
| [Lottie Web](https://github.com/airbnb/lottie-web) | 在网页中解析和渲染导出的 Lottie 矢量动画。 | 33,092 | 0 | 2024-11-19 | 36.2 | MIT |
| [TweenJS](https://github.com/CreateJS/TweenJS) | 为 JavaScript 数值和 CSS 属性提供补间及链式播放。 | 3,782 | 0 | 2021-03-27 | 28.6 | MIT |
| [LUME](https://github.com/lume/lume) | 使用 HTML 元素构建交互式二维和三维图形场景。 | 1,807 | 0 | 2025-10-14 | 26.3 | MIT |
| [gifenc](https://github.com/mattdesl/gifenc) | 在浏览器或 Node.js 中编码支持动画和透明度的 GIF。 | 595 | 0 | 2024-09-19 | 22.2 | MIT |

### ComfyUI 与开源视频生成

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [VRGameDevGirl AI Video Builder](https://github.com/vrgamegirl19/comfyui-vrgamedevgirl) · ★用户参考 · 许可注意 | 在 ComfyUI 中按场景管理规划、提示、生成、节奏、审阅和最终拼接。 | 976 | 606 | 2026-12-09 | 81.7 | VRGameDevGirl Community and Commercial License |
| [LTX-Video](https://github.com/Lightricks/LTX-Video) | 面向文本/图像到视频及音画生成的开放视频模型与推理工具。 | 11,742 | 2 | 2026-11-02 | 54.0 | Apache-2.0 |
| [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) · 许可注意 | 腾讯开源的大型视频生成基础模型与推理框架。 | 12,926 | 3 | 2026-10-08 | 52.2 | Tencent Hunyuan Community License |
| [Wan2.2](https://github.com/Wan-Video/Wan2.2) | 阿里 Wan 系列开放视频生成模型，覆盖文本/图像到视频等任务。 | 20,121 | 2 | 2026-09-21 | 50.1 | Apache-2.0 |
| [Mochi](https://github.com/genmoai/mochi) | Genmo 的开源视频生成模型与推理代码。 | 3,774 | 2 | 2026-10-22 | 48.3 | Apache-2.0 |
| [Open-Sora](https://github.com/hpcaitech/Open-Sora) | 开源高效视频生成训练与推理框架。 | 29,993 | 0 | 2026-04-09 | 37.3 | Apache-2.0 |
| [Bernini](https://github.com/bytedance/Bernini) | 结合语义规划器和 DiT 渲染器的视频生成与编辑研究框架。 | 1,385 | 0 | 2026-08-13 | 31.3 | Apache-2.0 |
| [HunyuanVideo-I2V](https://github.com/Tencent-Hunyuan/HunyuanVideo-I2V) · 许可注意 | 基于 HunyuanVideo 的可定制图生视频框架。 | 1,860 | 0 | 2026-04-07 | 27.6 | Tencent Hunyuan Community License |
| [CogVideo / CogVideoX](https://github.com/zai-org/CogVideo) | 开源文本/图像到视频模型与推理代码。 | 13,395 | 0 | 2025-11-04 | 33.3 | Apache-2.0 |

### 数字人、肖像动画与唇同步

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [LiveTalking](https://github.com/lipku/LiveTalking) | 结合多种数字人后端的实时交互式流媒体系统。 | 12,001 | 17 | 2026-12-14 | 73.1 | Apache-2.0 |
| [MuseTalk](https://github.com/TMElyralab/MuseTalk) | 面向实时高质量唇同步的音频驱动虚拟人模型。 | 7,254 | 4 | 2026-12-17 | 64.9 | MIT |
| [LivePortrait](https://github.com/KlingAIResearch/LivePortrait) | 高效肖像动画、拼接和重定向控制框架。 | 19,785 | 0 | 2026-06-01 | 37.1 | MIT |
| [SadTalker](https://github.com/OpenTalker/SadTalker) | 从单张人像和音频生成说话头像视频。 | 14,252 | 0 | 2023-10-10 | 33.2 | Apache-2.0 |
| [Wav2Lip](https://github.com/Rudrabha/Wav2Lip) · 许可注意 | 经典音视频唇同步研究实现。 | 13,315 | 0 | 2025-06-22 | 33.0 | 个人/研究/非商业许可 |

### 下载、采集、转码与素材 CLI

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [FFmpeg](https://github.com/FFmpeg/FFmpeg) · 许可注意 | 视频转码、滤镜、封装、合成和流处理的底层工具链。 | 69,673 | 3,473 | 2026-12-17 | 98.7 | LGPL-2.1+；启用 GPL 组件后为 GPL-2.0+ |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | 支持大量站点的功能丰富命令行音视频下载器。 | 216,138 | 157 | 2026-12-14 | 92.8 | Unlicense |
| [Downvid](https://github.com/Downvid/downvid) · ★用户参考 | 基于 yt-dlp 与 FFmpeg 的跨平台视频下载 GUI/WebUI。 | 2,072 | 416 | 2026-12-16 | 85.3 | MIT |
| [Streamlink](https://github.com/streamlink/streamlink) | 把在线直播流解析并管道传给本地播放器的 CLI。 | 12,048 | 105 | 2026-12-15 | 83.5 | BSD-2-Clause |
| [Openverse](https://github.com/WordPress/openverse) | 开放许可素材搜索引擎的开源 monorepo：Airflow 驱动的采集编目、Django REST API 与前端，可检索 GPL 兼容的图片与音频等素材。 | 1,219 | 252 | 2026-12-17 | 80.8 | MIT |
| [VidBee](https://github.com/nexmoe/VidBee) | 下载媒体，并在本地执行转录、说话人标注、摘要、翻译和媒体对话。 | 11,344 | 61 | 2026-12-14 | 79.8 | MIT |
| [cobalt](https://github.com/imputnet/cobalt) · 许可注意 | 无广告和追踪的媒体下载 Web 应用与可自托管 API，覆盖 YouTube、TikTok、Instagram 等站点。 | 48,012 | 0 | 2026-04-06 | 38.9 | AGPL-3.0（api 与其余部分）+ CC-BY-NC-SA-4.0（web） |
| [Lux](https://github.com/iawia002/lux) | Go 编写的多站点视频下载 CLI。 | 31,875 | 0 | 2025-12-29 | 36.5 | MIT |
| [you-get](https://github.com/soimort/you-get) | 从网页下载媒体内容的 Python 命令行工具。 | 56,833 | 0 | 2025-04-27 | 38.1 | MIT |

### 评测、研究与外部索引

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Awesome AI Video for Creators](https://github.com/sasateguh/awesome-ai-video-for-creators) | 按创作者工作流整理开源剪辑、字幕、切片、配音和代码视频工具。 | 29 | 20 | 2026-12-14 | 53.2 | CC0-1.0 |
| [Aurora / AgentEdit-Bench](https://github.com/yeates/Aurora) | 用工具使用型 Agent 统一视频编辑，并提供 AgentEdit-Bench。 | 471 | 4 | 2026-11-13 | 47.7 | MIT |
| [Awesome Video Editing](https://github.com/devanasolver/awesome-video-editing) | 整理开源视频编辑工具、Agent Skills 与可用素材。 | 7 | 2 | 2026-10-17 | 26.2 | CC0-1.0 |
| [Awesome AI Video](https://github.com/thoxakihiko/awesome-ai-video) | 整理文本/图像到视频模型、工具和资源。 | 3 | 3 | 2026-09-27 | 22.8 | CC0-1.0 |
| [CutCraft Bench](https://github.com/AlibabaResearch/cut-craft-bench) · 许可注意 | 评测多镜头音视频生成中的专业剪辑技法执行，并提供 Agent baseline。 | 45 | 0 | 2026-09-14 | 22.1 | 待核验 |
| [VEFX-Bench](https://github.com/Visko-Platform/VEFX-Bench) | 评测通用视频编辑和视觉特效的指令遵循与质量。 | 168 | 0 | 2026-05-16 | 20.1 | Apache-2.0 |
| [EditVerse](https://github.com/adobe-research/EditVerse) · 许可注意 | 图像/视频生成与编辑研究代码及 EditVerseBench。 | 141 | 0 | 2025-10-09 | 17.4 | Adobe Research License（部分文件） |
| [Video-Bench](https://github.com/Video-Bench/Video-Bench) | 整理和运行视频生成模型的多维评测。 | 82 | 0 | 2025-06-09 | 15.4 | Apache-2.0 |

### 历史与受限版本

| 项目 | 定位 | Stars | 90天提交 | 最近提交 UTC | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Palmier Pro](https://github.com/palmier-io/palmier-pro) · ★用户参考 · 归档/历史 · 许可注意 | 面向 AI 的视频编辑器，旧版本源码曾以 GPLv3 发布。 | 14,862 | 21 | 2026-12-17 | 75.7 | GPL-3.0（至 v0.7.6 源码）/ 后续二进制专有 |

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
