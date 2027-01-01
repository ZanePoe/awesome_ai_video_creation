# 项目说明与证据

每项定位来自固定提交的官方 README，未安装运行全部项目。指标刷新不会自动重审功能和许可证。


## [Concat](https://github.com/jub0t/Concat)

免费开源、跨平台（macOS/Windows/Linux/Android）的多轨视频编辑器：自动字幕、声音分离、TTS/声音克隆、抠像/色键/遮罩、动画与关键帧、100+ 特效/转场、速度曲线、代理与最高 4K60/10-bit 导出；内置 MCP server 与 JSON-RPC API 供 agent/脚本剪辑。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：AGPL-3.0-or-later，另有闭源商业许可；App 标注 beta；Windows/macOS 构建未签名，需手动放行。字幕/语音/抠像模型首次从 Settings 下载后离线运行；声音克隆仅桌面版；Android 与桌面功能覆盖不保证一致。源码构建需 Rust 1.93+、FFmpeg 7+ 开发库、cmake 与 C++ 编译器；模型权重、字体、素材、第三方依赖与商业许可各自条款。
- 维护状态：近90天有提交；30 天提交 153 次，90 天提交 1154 次。
- 许可：[AGPL-3.0-or-later（可选商业许可）](https://github.com/jub0t/Concat/blob/ef21b1520bb72fd49f6db26191f80784f0ab491f/LICENSE)；开放许可证已核验。仓库 LICENSE 为 AGPL-3.0，README 写 AGPL-3.0-or-later；另提供闭源商业许可（LICENSING.md）。AI 模型权重、字体、素材、FFmpeg 构建与第三方依赖各自许可；商业许可与托管服务另计。
- 功能核验：2026-12-08；[来源1](https://github.com/jub0t/Concat/blob/ef21b1520bb72fd49f6db26191f80784f0ab491f/README.md#L6) · [来源2](https://github.com/jub0t/Concat/blob/ef21b1520bb72fd49f6db26191f80784f0ab491f/README.md#L49) · [来源3](https://github.com/jub0t/Concat/blob/ef21b1520bb72fd49f6db26191f80784f0ab491f/README.md#L51) · [来源4](https://github.com/jub0t/Concat/blob/ef21b1520bb72fd49f6db26191f80784f0ab491f/README.md#L55) · [来源5](https://github.com/jub0t/Concat/blob/ef21b1520bb72fd49f6db26191f80784f0ab491f/README.md#L78) · [来源6](https://github.com/jub0t/Concat/blob/ef21b1520bb72fd49f6db26191f80784f0ab491f/README.md#L87) · [来源7](https://github.com/jub0t/Concat/blob/ef21b1520bb72fd49f6db26191f80784f0ab491f/README.md#L104) · [来源8](https://github.com/jub0t/Concat/blob/ef21b1520bb72fd49f6db26191f80784f0ab491f/README.md#L150) · [来源9](https://github.com/jub0t/Concat/blob/ef21b1520bb72fd49f6db26191f80784f0ab491f/README.md#L151)。

## [EffectCraft](https://github.com/storytold/effectcraft)

纯 Rust 写的开源动效与合成工作室：关键帧、308 种效果、图层样式、表达式、3D 摄像机与灯光、渲染队列，原生跑在 macOS、Windows、Linux 与浏览器。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：作者自述项目「年轻、迭代快、已可用」，功能与稳定性需按版本自行验证；对外以 ArtCraft 品牌与 getartcraft.com 发布，GitHub 仓库名仍是 effectcraft；许可为 MIT 或 Apache-2.0 双许可并附 NOTICE，第三方组件各自授权。
- 维护状态：近90天有提交；30 天提交 2619 次，90 天提交 8197 次。
- 许可：[MIT OR Apache-2.0](https://github.com/storytold/effectcraft/blob/9dcb887121559bee7039f2fb4d050d7e6c103e47/LICENSE-APACHE)；开放许可证已核验。仓库同时提供 LICENSE-MIT 与 LICENSE-APACHE，按双许可任选其一，另有 NOTICE 保留第三方归属；GitHub 的 SPDX 识别只显示 Apache-2.0。
- 功能核验：2026-12-03；[来源1](https://github.com/storytold/effectcraft/blob/9dcb887121559bee7039f2fb4d050d7e6c103e47/README.md#L18) · [来源2](https://github.com/storytold/effectcraft/blob/9dcb887121559bee7039f2fb4d050d7e6c103e47/README.md#L23) · [来源3](https://github.com/storytold/effectcraft/blob/9dcb887121559bee7039f2fb4d050d7e6c103e47/README.md#L24)。

## [Clypra](https://github.com/AIEraDev/Clypra)

Rust/Tauri/React 构建的硬件加速跨平台视频编辑器。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：通用编辑器为主；AI 功能范围和移动端成熟度需按版本验证。
- 维护状态：近90天有提交；30 天提交 518 次，90 天提交 1197 次。
- 许可：[MIT](https://api.github.com/repos/AIEraDev/Clypra/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/AIEraDev/Clypra/blob/aa6b9c619cf98f7a1dfab6446345ec5f5660b93c/README.md#L9)。

## [OpenDesign TV](https://github.com/nexu-io/opentv)

开源本地优先全栈 AI 影视/短剧工作台（Higgsfield/LibTV 替代，OpenDesign 产品线）：无限画布 DAG（text/script/director/image/video/audio/editor 节点）、分镜/角色一致性锁/多 take 对比/时间线、互动影游（Interactive Film-Game）故事创作/校验/模拟/导出；22 种本地 Agent 经 50 个 headless MCP 工具与 MCP 资源驱动剧本、角色、分镜、出片、配音与 FFmpeg 1080p+SRT 合成；BYOK（AtlasCloud/Fal/WaveSpeed/OpenAI 兼容）或 OpenDesign Go 双模模型网关，README 称 631+ 模型；Electron 桌面与 Web Studio，含 Sculta 零 GPU 3D 白模调度与 210+ 模板/示例声明。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：不是无成本、保证爆款或收益的工具：多数模型调用需 BYOK API key 或 OpenDesign Go 登录付费；README 的 1/10 成本、$1.50–3.50/集与播放/收入均是示例或营销口径，未独立复现。README 存在口径冲突：顶部称 210+ 模板，Shipped Today 写 4 个内置模板 + Save Any Canvas，Roadmap 仍列 TOP 100 模板；本地 MiniMax H3/ComfyUI 一键桌面仍列在 roadmap，仓库虽有 `scripts/local-h3` 安装/诊断与 MCP 状态工具，未验证真实本地出片，且要求 NVIDIA ≥8GB 显存或 Apple Silicon ≥24GB 统一内存与约 135GB 权重；3D 为外调 Rust Sculta（skill 声明 GPL-3.0 边界且不得并入 package.json），不是内建 Blender。需 Node.js ≥22.19、FFmpeg/FFprobe；Web 源模式需 `ATLASCLOUD_API_KEY` 或 Go 登录。本地服务/MCP 默认 `127.0.0.1:41730`，HTTP MCP 暴露需自管访问边界；未知 Agent 执行结果应先查 job/provider 而非盲目重生成。生成内容、角色/声音/肖像、模板、社区作品、模型服务与 ReelShort/DramaBox/红果/TikTok 等发行平台各自条款；遵守 AI 标识、版权与平台政策，不保证上架、播放或收益。许可：仓库 LICENSE 为 Apache-2.0，但桌面打包含 UNLICENSED 的 `@powerformer/vela-cli`（Apache 不授权该二进制）、FFmpeg/ffprobe LGPL/OpenH264 与 Windows GCC runtime 等，模板/字体/素材与模型另计。仓库 2026-12-14 创建，2026-12-24 刷新时约 2,409 stars/478 forks；未安装、未实跑。
- 维护状态：近90天有提交；30 天提交 1042 次，90 天提交 1042 次。
- 许可：[Apache-2.0（仓库代码）+ 专有 vela-cli 与第三方组件](https://github.com/nexu-io/opentv/blob/eb2ae8f0eb63f2d586cc5bc6f14281b4243f7b1d/LICENSE)；复合/条件许可。仓库 LICENSE 为 Apache-2.0；NOTICE 说明桌面包内 @powerformer/vela-cli 0.1.15 为 UNLICENSED（Apache 不授权该可执行文件），并含 FFmpeg/ffprobe LGPL/OpenH264 与 Windows GCC runtime；模板/社区素材/字体、模型服务与发行平台另计。
- 功能核验：2026-12-24；[来源1](https://github.com/nexu-io/opentv/blob/eb2ae8f0eb63f2d586cc5bc6f14281b4243f7b1d/README.md#L33) · [来源2](https://github.com/nexu-io/opentv/blob/eb2ae8f0eb63f2d586cc5bc6f14281b4243f7b1d/README.md#L35) · [来源3](https://github.com/nexu-io/opentv/blob/eb2ae8f0eb63f2d586cc5bc6f14281b4243f7b1d/README.md#L36) · [来源4](https://github.com/nexu-io/opentv/blob/eb2ae8f0eb63f2d586cc5bc6f14281b4243f7b1d/README.md#L37) · [来源5](https://github.com/nexu-io/opentv/blob/eb2ae8f0eb63f2d586cc5bc6f14281b4243f7b1d/README.md#L38) · [来源6](https://github.com/nexu-io/opentv/blob/eb2ae8f0eb63f2d586cc5bc6f14281b4243f7b1d/README.md#L39) · [来源7](https://github.com/nexu-io/opentv/blob/eb2ae8f0eb63f2d586cc5bc6f14281b4243f7b1d/README.md#L105) · [来源8](https://github.com/nexu-io/opentv/blob/eb2ae8f0eb63f2d586cc5bc6f14281b4243f7b1d/README.md#L171) · [来源9](https://github.com/nexu-io/opentv/blob/eb2ae8f0eb63f2d586cc5bc6f14281b4243f7b1d/README.md#L381) · [来源10](https://github.com/nexu-io/opentv/blob/eb2ae8f0eb63f2d586cc5bc6f14281b4243f7b1d/README.md#L384) · [来源11](https://github.com/nexu-io/opentv/blob/eb2ae8f0eb63f2d586cc5bc6f14281b4243f7b1d/README.md#L451) · [来源12](https://github.com/nexu-io/opentv/blob/eb2ae8f0eb63f2d586cc5bc6f14281b4243f7b1d/README.md#L458) · [来源13](https://github.com/nexu-io/opentv/blob/eb2ae8f0eb63f2d586cc5bc6f14281b4243f7b1d/README.md#L463) · [来源14](https://github.com/nexu-io/opentv/blob/eb2ae8f0eb63f2d586cc5bc6f14281b4243f7b1d/README.md#L491) · [来源15](https://github.com/nexu-io/opentv/blob/eb2ae8f0eb63f2d586cc5bc6f14281b4243f7b1d/README.md#L514) · [来源16](https://github.com/nexu-io/opentv/blob/eb2ae8f0eb63f2d586cc5bc6f14281b4243f7b1d/NOTICE#L54) · [来源17](https://github.com/nexu-io/opentv/blob/eb2ae8f0eb63f2d586cc5bc6f14281b4243f7b1d/NOTICE#L67)。

## [Editroom](https://github.com/robbietilton/Editroom)

macOS 原生 Swift 视频编辑器：4K 实时剪辑不建代理，内置调色、变速曲线、转场、混音与响度目标导出，还能用自然语言让 Claude、ChatGPT 或端侧模型下刀。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：仅支持 macOS 14 及以上的 Apple Silicon；Magic 的 Local 模式还需 macOS 26 的 Apple Intelligence，Claude 与 ChatGPT 模式需已登录对应客户端。「7.5 MB」「无代理、无缓冲」为官方 README 自述，未实机安装验证；帖子所称 23MB 与 README 及 v1.0.11 的 DMG 实际大小 12,238,527 字节都不一致。Claude/ChatGPT 经 MCP 直接改动当前打开的工程，Magic 编辑可撤销，但素材上传范围与隐私边界需按所选模式自行核验。
- 维护状态：近90天有提交；30 天提交 171 次，90 天提交 690 次。
- 许可：[MIT（应用）+ 内置 FFmpeg LGPL-2.1+、Sparkle MIT](https://github.com/robbietilton/Editroom/blob/6390ae7f3847d924126b2d4f7a964b9fee4e71a2/LICENSE)；复合/条件许可。仓库根 LICENSE 为 MIT；应用内附 FFmpeg 9.1（LGPL-2.1+，未启用 GPL 或非自由部件，由 scripts/build-ffmpeg.sh 从 ffmpeg.org 源码构建，仅作独立进程转封装 macOS 打不开格式），更新组件 Sparkle 为 MIT；再分发需按 LGPL 提供 FFmpeg 源码与 configure 选项，Vendor/ffmpeg/README.md 已说明来源与构建方式
- 功能核验：2026-11-27；[来源1](https://github.com/robbietilton/Editroom/blob/6390ae7f3847d924126b2d4f7a964b9fee4e71a2/README.md#L5) · [来源2](https://github.com/robbietilton/Editroom/blob/6390ae7f3847d924126b2d4f7a964b9fee4e71a2/README.md#L7) · [来源3](https://github.com/robbietilton/Editroom/blob/6390ae7f3847d924126b2d4f7a964b9fee4e71a2/README.md#L50) · [来源4](https://github.com/robbietilton/Editroom/blob/6390ae7f3847d924126b2d4f7a964b9fee4e71a2/README.md#L59) · [来源5](https://github.com/robbietilton/Editroom/blob/6390ae7f3847d924126b2d4f7a964b9fee4e71a2/README.md#L87)。

## [Jellyfish](https://github.com/Forget-C/Jellyfish)

AI 短剧生产工作台，覆盖剧本拆解、分镜、角色与场景资产管理、镜头生成和导出。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：资产复用可帮助保持一致性，但不保证生成质量；模型服务、成本和部署要求需按配置核验。
- 维护状态：近90天有提交；30 天提交 165 次，90 天提交 2352 次。
- 许可：[Apache-2.0](https://github.com/Forget-C/Jellyfish/blob/a9678194ddf2d9be3ccbe78d4287d87d5089e123/LICENSE)；开放许可证已核验。根目录 LICENSE 为 Apache-2.0；模型、素材和第三方服务条款另计。
- 功能核验：2026-11-20；[来源1](https://github.com/Forget-C/Jellyfish/blob/a9678194ddf2d9be3ccbe78d4287d87d5089e123/README.md#L30)。

## [CozyClay](https://github.com/HaD0Yun/CozyClay)

浏览器内的场景搭建、角色走位、镜头剪切与 AI 视频预演工具。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：输出主要是 previs 和镜头参考，最终生成质量取决于外部视频模型。
- 维护状态：近90天有提交；30 天提交 313 次，90 天提交 1528 次。
- 许可：[AGPL-3.0](https://api.github.com/repos/HaD0Yun/CozyClay/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/HaD0Yun/CozyClay/blob/297dd2a8a077613b329962d68e2a9bb4355be091/README.md#L6)。

## [OpenReel Video](https://github.com/Augani/openreel-video)

浏览器与桌面端开源时间线编辑器，支持剪切、字幕、混音和无水印导出。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：通用编辑能力为主，不将其自动视为生成式 AI Agent。
- 维护状态：近90天有提交；30 天提交 189 次，90 天提交 248 次。
- 许可：[MIT](https://api.github.com/repos/Augani/openreel-video/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/Augani/openreel-video/blob/367d7e90b61b5181f9861b852bb8b9d7a7d2954a/README.md#L7)。

## [OpenDirector](https://github.com/ThinkFlowLab/OpenDirector)

从对话、画布、素材组织到时间线导出的 Agent 视频创作工作流。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：首版项目；完整生产稳定性和模型成本需实测。
- 维护状态：近90天有提交；30 天提交 439 次，90 天提交 840 次。
- 许可：[Apache-2.0](https://api.github.com/repos/ThinkFlowLab/OpenDirector/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/ThinkFlowLab/OpenDirector/blob/39288dfdf4f816798e5479c53363258fceeb6e11/README.md#L18)。

## [OpenChatCut](https://github.com/0xsline/OpenChatCut)

本地优先的对话式 AI 视频编辑器，含多轨时间线、Agent Skills、MCP 与 Remotion 渲染。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：内置 Agent、桌面版和外部 coding agent 的能力边界需分开验证。
- 维护状态：近90天有提交；30 天提交 115 次，90 天提交 257 次。
- 许可：[AGPL-3.0](https://api.github.com/repos/0xsline/OpenChatCut/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/0xsline/OpenChatCut/blob/9242a95aea248ff3a8dab495514384e858320d47/README.md#L12)。

## [WeftCut](https://github.com/WeftCut/WeftCut)

免费开源跨平台 AI 剪辑器（Electron + Rust）：本地 MCP server 把放置、裁剪、分割、字幕、混音、关键帧与导出等整套剪辑动作开放给 Claude、Codex、Cursor 等 MCP 客户端，编辑实时落到正在播放的时间线；带时间线 diff、检查点/回滚、Tacks 批注、代码写的 Motif 动效，以及 H.264/HEVC/AV1/ProRes 导出。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：仍在 v1.0 前开发，功能与 UI 可能变化。发布版支持 Windows 10/11 x64、macOS 13+ Apple Silicon、x86_64 Linux glibc 2.28+，其他系统需源码构建（Node 24+、Rust、Go、C/C++ 工具链与 libclang）。不内置 AI 模型，需接外部 MCP agent；语音识别（whisper.cpp/FunASR）与视觉/云服务按需下载或按 provider 计费。安装包捆绑 FFmpeg：共享库 LGPL 用于进程内解码，CLI 为 GPL 独立进程，需遵守 THIRD-PARTY-NOTICES 与 docs/licensing；MCP 在 localhost 走 bearer token。作者称代码可写成可编辑动效，实际质量与格式兼容性未独立复现。
- 维护状态：近90天有提交；30 天提交 178 次，90 天提交 868 次。
- 许可：[MIT（应用）+ FFmpeg 双轨另行遵守](https://github.com/WeftCut/WeftCut/blob/8043ff6683c36ab6dba033324694a64427b496c6/LICENSE)；开放许可证已核验。仓库 LICENSE 为 MIT（Copyright 2026 UncleChair）；安装包捆绑的 FFmpeg 共享库为 LGPL（进程内解码）、CLI 为 GPL（独立进程），另有 THIRD-PARTY-NOTICES.md 与 docs/licensing.md；字体、模型下载、云语音/视觉 provider 与示例媒体各自条款。
- 功能核验：2026-12-08；[来源1](https://github.com/WeftCut/WeftCut/blob/8043ff6683c36ab6dba033324694a64427b496c6/README.md#L8) · [来源2](https://github.com/WeftCut/WeftCut/blob/8043ff6683c36ab6dba033324694a64427b496c6/README.md#L32) · [来源3](https://github.com/WeftCut/WeftCut/blob/8043ff6683c36ab6dba033324694a64427b496c6/README.md#L40) · [来源4](https://github.com/WeftCut/WeftCut/blob/8043ff6683c36ab6dba033324694a64427b496c6/README.md#L51) · [来源5](https://github.com/WeftCut/WeftCut/blob/8043ff6683c36ab6dba033324694a64427b496c6/README.md#L71) · [来源6](https://github.com/WeftCut/WeftCut/blob/8043ff6683c36ab6dba033324694a64427b496c6/README.md#L107) · [来源7](https://github.com/WeftCut/WeftCut/blob/8043ff6683c36ab6dba033324694a64427b496c6/README.md#L122) · [来源8](https://github.com/WeftCut/WeftCut/blob/8043ff6683c36ab6dba033324694a64427b496c6/README.md#L131) · [来源9](https://github.com/WeftCut/WeftCut/blob/8043ff6683c36ab6dba033324694a64427b496c6/README.md#L187)。

## [AI Canvas Tauri](https://github.com/Tenney95/AI-Canvas-tauri)

本地优先的 AI 短剧无限画布工作台（Tauri 2 + React 19 + React Flow 12，README 徽章 v0.12.2）：把文本、图像、视频、音频、动画、Markdown、分镜、全景与 3D 导演台组织为可连接节点；角色库与项目记忆整剧共用、每集独立画布，剧集栏保存完整剧本后 AI 提取全剧人物/场景/道具预览确认入库，分镜由剧本生成并补摄影与资产引用；画布内可直接执行本地/多服务器 ComfyUI 工作流（API 格式导入、参数浮层、结果回填）、RunningHub 等云工作流与云端模型，内置视频剪辑器可多轨导出，对话 Agent 可按授权调度智能体/Skill 修改画布、生成媒体并沉淀项目记忆，MCP 可外部控制画布与媒体，配置后也可经 AI 应用节点与插件扩展。

- 分类：视频编辑器与制作工作台；受限许可。
- 适用边界：画布工作台，不是生成模型或一键出片服务：实际图像/视频/文本质量与费用取决于所接 ComfyUI 工作流、云模型与 API 账户，本地工作流需自备 ComfyUI 服务、模型、自定义节点与显存，云工作流/RunningHub/火山方舟等按量计费（README 赞助商的免费额度、折扣与每秒价格为赞助口径，未独立核验）；批量“用量统计”只是本地估算、不等于官方账单。在线版仅适合首屏体验与演示画布，用户插件、文件系统、凭据存储、独立窗口、3D 导演台与本地模型等依赖 Tauri 桌面环境，完整功能以桌面安装包为准。ComfyUI 工作流必须是 API 格式 JSON（界面格式导入识别不到 class_type），内置 15 个工作流不安装其模型与节点依赖，服务地址未配置时执行直接报错，绑定服务器失效时禁止改发默认服务器。安全边界：外部 MCP 默认关闭，同机优先 stdio、远程明文 HTTP 仅限可信网络，但持令牌客户端可修改项目并调用付费模型；JavaScript 插件受限运行，而可信 Python 插件以当前用户权限执行；项目内容（原文、手稿、素材）默认本地，但云模型调用与可选 S3 云同步会外发内容，须核对所选服务。重要许可纠正：帖子“免费开放/不要钱”与仓库不一致——根 LICENSE 是自定义 AI Canvas Tauri Source-Available License，明确并非 OSI 开源；仅允许学习、研究、非商业/内部使用与保留声明的非商业分享，禁止未经书面授权的套壳销售、白标、源码转售、商业再分发及作为同类产品商业化，商业授权须另签书面协议。README 称 Stars 达 10,000 时项目自有代码转 MIT，本次核验约 513 stars、尚未触发。第三方（Excalidraw 设计参考 MIT 文件、React Flow、ComfyUI 节点/模型、云服务）与生成内容、角色肖像/声音权利另计。未安装、未实跑。
- 维护状态：近90天有提交；30 天提交 471 次，90 天提交 1487 次。
- 许可：[AI Canvas Tauri Source-Available License（自定义源码可用，非 OSI 开源）](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/LICENSE#L1)；源码可见但非 OSI 开源。根 LICENSE 为自定义源码可用协议（明确非 OSI 开源）：允许学习、研究、非商业/内部使用与保留声明的非商业分享；禁止未经书面授权的套壳销售、白标、源码转售、商业再分发与作为同类产品商业化，商业授权须另签书面协议。README 称 Stars 达 10,000 时自有代码转 MIT，核验时约 513 stars、尚未触发。第三方组件（Excalidraw 设计参考 MIT、React Flow、ComfyUI 节点/模型、云服务）与生成内容、角色肖像/声音权利各自许可另计，见 LICENSE 第七条。
- 功能核验：2026-12-26；[来源1](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/README.md#L11) · [来源2](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/README.md#L15) · [来源3](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/README.md#L17) · [来源4](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/README.md#L26) · [来源5](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/README.md#L32) · [来源6](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/README.md#L110) · [来源7](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/README.md#L113) · [来源8](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/README.md#L119) · [来源9](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/README.md#L128) · [来源10](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/README.md#L129) · [来源11](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/README.md#L130) · [来源12](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/README.md#L132) · [来源13](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/README.md#L133) · [来源14](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/README.md#L139) · [来源15](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/README.md#L142) · [来源16](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/README.md#L148) · [来源17](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/README.md#L194) · [来源18](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/README.md#L235) · [来源19](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/README.md#L237) · [来源20](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/README.md#L239) · [来源21](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/LICENSE#L1) · [来源22](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/LICENSE#L7) · [来源23](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/LICENSE#L44) · [来源24](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/LICENSE#L58) · [来源25](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/LICENSE#L104) · [来源26](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/doc/ComfyUI%E5%B7%A5%E4%BD%9C%E6%B5%81%E9%9B%86%E6%88%90%E8%AF%B4%E6%98%8E.md#L34) · [来源27](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/doc/ComfyUI%E5%B7%A5%E4%BD%9C%E6%B5%81%E9%9B%86%E6%88%90%E8%AF%B4%E6%98%8E.md#L132) · [来源28](https://github.com/Tenney95/AI-Canvas-tauri/blob/b4a60326d01876db466b9afbf3f5f76d1b67d0fe/doc/ComfyUI%E5%B7%A5%E4%BD%9C%E6%B5%81%E9%9B%86%E6%88%90%E8%AF%B4%E6%98%8E.md#L138)。

## [MakeMyClip Editor](https://github.com/MakeMyClip/editor)

用本地浏览器时间线、CLI、MCP 和 Skill 封装 FFmpeg 剪辑能力。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：本地编辑不需要其云 API；浏览器 UI、CLI 与 Agent 工具是同一项目的不同入口。
- 维护状态：近90天有提交；30 天提交 347 次，90 天提交 527 次。
- 许可：[MIT](https://api.github.com/repos/MakeMyClip/editor/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/MakeMyClip/editor/blob/f6f05206c1d2234d74134da27d322caebb260e6d/README.md#L7)。

## [ComfyReel](https://github.com/jtydhr88/ComfyReel)

跑在自己 ComfyUI 里的开源无限画布影视工作台：剧本、角色、镜头、片段、音乐与配音都是节点，含 3D Director、多轨时间线 Smart Edit 与可驱动全部功能的 Agent/MCP。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：以 custom_nodes 形式安装，需自备 ComfyUI 与所用模型权重（Qwen Image 2.1、Z-Image Turbo、MiniMax H3，以及 Kokoro、CosyVoice 3、IndexTTS 2、VoxCPM2、Hybrid Demucs 等），首次使用会自动下载字体库与模型，存在网络外发；官方自陈限制：MiniMax H3 每段 5–15 秒，视频编辑、主体替换与重制只吃 ≤15 秒片段，框选或涂抹式编辑要求固定机位，字幕擦除仅处理烧录的中英文字幕，语音停顿实际短于文本；Smart Edit 可导出 MP4、Premiere 或 CapCut；接入网络内其他 ComfyUI 机器需以 --listen 暴露端口，结果回传到本机画布；ComfyReel Agent 与 MCP 能直接改动画布并调用生成，声音克隆与真人角色参考的授权需使用者自行确认；未实机安装，功能与限制取自固定提交的 README 与 docs-site 文档。
- 维护状态：近90天有提交；30 天提交 171 次，90 天提交 279 次。
- 许可：[MIT](https://github.com/jtydhr88/ComfyReel/blob/4c854433cef3ec15f4b2f8ddc74a24756b6030a7/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 MIT；nodes/vendor/mossformer2/ 移植自 ClearerVoice-Studio（Apache-2.0），nodes/vendor/torchaudio_ports/ 的 Hybrid Demucs 分离与相位声码器来自 torchaudio（MIT 与 BSD-2-Clause），许可与声明文件在各自目录内保留；Qwen、MiniMax、Kokoro、CosyVoice、IndexTTS、VoxCPM 等模型权重与素材遵循各自许可，生成结果能否发布需按模型条款与素材授权核验
- 功能核验：2026-11-30；[来源1](https://github.com/jtydhr88/ComfyReel/blob/4c854433cef3ec15f4b2f8ddc74a24756b6030a7/README.md#L7) · [来源2](https://github.com/jtydhr88/ComfyReel/blob/4c854433cef3ec15f4b2f8ddc74a24756b6030a7/README.md#L21) · [来源3](https://github.com/jtydhr88/ComfyReel/blob/4c854433cef3ec15f4b2f8ddc74a24756b6030a7/README.md#L24) · [来源4](https://github.com/jtydhr88/ComfyReel/blob/4c854433cef3ec15f4b2f8ddc74a24756b6030a7/README.md#L52) · [来源5](https://github.com/jtydhr88/ComfyReel/blob/4c854433cef3ec15f4b2f8ddc74a24756b6030a7/docs-site/guides/comfyui-instances.mdx#L5)。

## [火宝短剧 Huobao Drama](https://github.com/chatfire-AI/huobao-drama)

一句话或粘贴小说即可自动改写剧本、出图、生成分镜视频、配音、上字幕并合成整部短剧的 Web/桌面平台，后端由 Mastra Agent 编排且技能可在界面编辑。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：许可为 CC BY-NC-SA-4.0，明确禁止商用（含付费服务、商业部署与转售）；文本、图片与视频能力都需自行配置模型服务 API Key，README 引导使用作者的 FireMux 密钥；Seedance 引用本地参考资源需要 PUBLIC_BASE_URL 公网地址，桌面版无公网入口会直接报错；SQLite 与 data 目录存储，迁移需手动拷贝媒体文件。
- 维护状态：近90天有提交；30 天提交 12 次，90 天提交 42 次。
- 许可：[CC BY-NC-SA-4.0（禁止商用）](https://github.com/chatfire-AI/huobao-drama/blob/24d4c17612e71cf10c8eeb1a8b6439afa73e2c07/LICENSE)；源码可见但非 OSI 开源。LICENSE 为 CC BY-NC-SA 4.0 全文，README 许可证一节明确禁止商用，商业用途需作者书面许可；GitHub licenseInfo 因此识别为 NOASSERTION；所调用模型服务、素材与配音版权另计
- 功能核验：2026-11-25；[来源1](https://github.com/chatfire-AI/huobao-drama/blob/24d4c17612e71cf10c8eeb1a8b6439afa73e2c07/README.md#L33) · [来源2](https://github.com/chatfire-AI/huobao-drama/blob/24d4c17612e71cf10c8eeb1a8b6439afa73e2c07/README.md#L55) · [来源3](https://github.com/chatfire-AI/huobao-drama/blob/24d4c17612e71cf10c8eeb1a8b6439afa73e2c07/README.md#L131)。

## [CutVoke](https://github.com/frankShan001/CutVoke)

本地优先的跨平台开源视频剪辑器，内置 MCP server，让 Claude Code、Codex、Cursor 等 Agent 与人在同一条非破坏性多轨时间线上剪辑。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：桌面包内置 FFmpeg（GPLv3）等第三方组件；字幕用可选的本地 faster-whisper，模型需首次下载；所连接的 Agent 多为云服务，账号、费用与数据政策另计；v0.3.6 为冻结预览且与 main 不同步，官方列出导出窗口复用、试听超时、竖屏长字幕裁切等已知问题，macOS 包仅 ad-hoc 签名未公证；项目 2026-09 创建，成熟度低。
- 维护状态：近90天有提交；30 天提交 119 次，90 天提交 699 次。
- 许可：[MIT](https://github.com/frankShan001/CutVoke/blob/a4920ad493c6317774141a9bccbd55eafe439b7c/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 MIT；桌面包附带 FFmpeg（GPLv3）等自有许可的第三方组件，社区特效配方、faster-whisper 模型与所连 AI 服务条款另计
- 功能核验：2026-11-25；[来源1](https://github.com/frankShan001/CutVoke/blob/a4920ad493c6317774141a9bccbd55eafe439b7c/README.md#L28) · [来源2](https://github.com/frankShan001/CutVoke/blob/a4920ad493c6317774141a9bccbd55eafe439b7c/README.md#L121) · [来源3](https://github.com/frankShan001/CutVoke/blob/a4920ad493c6317774141a9bccbd55eafe439b7c/README.md#L159)。

## [YUZU Creator Studio](https://github.com/animede/h3-creator-studio)

本地 AI 创作浏览器工作台（仓库名仍为 h3-creator-studio）：用图片、带声视频、音乐、MV、故事短片、剪辑 6 个标签页完成创作，无需连节点。视频/图像用 MiniMax-H3 / H3-Image，音乐用 ACE-Step，朗读用 AivisSpeech，配套本地 Gemma 4 LLM（setup 按需下载 E4B/12B/26B A4B）负责提示词强化、作词、演出编排与可选创作 Agent。视频支持 T2VA、首尾帧、图/视频/音频 Ref2VA；MV 用 Ref2VA + Vocal Lock 对口型，并以 Demucs 分离人声与按小节/呼吸切分场景；故事短片可烧录字幕并导出 SRT；剪辑非破坏、预览不需 GPU，支持可选 Real-ESRGAN/RTX VSR/SeedVR2 放大。应用统一调度 VRAM/RAM：40GB 以下逐引擎自动换载，40GB 以上按预算并行；6GB VRAM 起可跑、推荐 12GB+，32GB 系统内存为基准。2026-12-17 v3.3.0 新增 `[llm] resident` 让随应用管理的 LLM 常驻 GPU，`auto` 按显存档位选择 Gemma 4（12GB 级约 4GB 无缓存运行 26B A4B，16GB 级约 7GB；26B A4B 需 32GB+ RAM），并自动补齐视频提示词强化所需的 MiniMax-H3 官方 skill 三文件。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：应用代码为 Apache-2.0，但模型与引擎分别授权，商用前须逐项核对：MiniMax-H3/H3-Image 模型权重为 MiniMax Community License（非商用免费；商用限年营收低于 $20M 且需署名，以官方模型卡为准），配套 Diffusers_minimax-h3 为 Apache-2.0、minimax-h3-image-server 为 MIT；ACE-Step 为 MIT；AivisSpeech-Engine 为 LGPL-3.0（独立 HTTP 进程），aivm 声库按各作者条款；Gemma 4 遵循 Gemma Terms of Use / Prohibited Use Policy（下载即视为同意）；Demucs 为 MIT、librosa 为 ISC、ffmpeg 依 PATH 构建为 LGPL/GPL；RTX Video Super Resolution 为 NVIDIA 专有许可且不随包附带。仅支持 Windows 10/11 x64 与 Linux x64，需 NVIDIA GPU 与 CUDA 13 对应驱动（580+）；首次模型下载可达数小时，磁盘约 104–191GB+，低显存/48/80GB 等实机验证并不完整。应用主体默认本地且不上传素材，但安装/更新、模型与部分工具需联网；可选制作 Agent 支持外部 OpenAI 兼容 API（需配置密钥），会把相应内容发往外部服务，隐私与费用自负。制作 Agent 的生成/修改/删除必须经过确认卡，但质量与提速数字来自作者实测（8GB RTX 4060 Laptop 的 MV 场 228→193 秒；12/16GB `resident` 真机当时未测），未独立复现。生成内容的肖像、声音/克隆、版权、AI 标识、投稿与商用合规另计。未安装、未实跑。
- 维护状态：近90天有提交；30 天提交 113 次，90 天提交 217 次。
- 许可：[Apache-2.0（代码）+ MiniMax 社区许可与第三方模型/工具各自条款](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/LICENSE)；复合/条件许可。应用代码 LICENSE 为 Apache-2.0（© 2026 YUZUKI），NOTICE 要求复制发布时保留署名/NOTICE，基于其代码的新应用需保留 copyright 与 Based on credit。MiniMax-H3/H3-Image 权重为 MiniMax Community License（非商用免费；商用限年营收低于 $20M 且需署名，以官方模型卡为准）；Diffusers_minimax-h3 Apache-2.0、minimax-h3-image-server MIT；ACE-Step 与 ACE-Step-1.5-fast MIT；AivisSpeech-Engine LGPL-3.0、aivm 按各作者条款；Gemma 4 按 Gemma Terms/Prohibited Use；Demucs MIT、librosa ISC、ffmpeg 按构建 LGPL/GPL；RTX Video Super Resolution 为 NVIDIA 专有（不随包附带）；SeedVR2/Real-ESRGAN 等可选工具各自条款；样片素材 CC0（README L595），生成内容权利另计。
- 功能核验：2026-12-18；[来源1](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L1) · [来源2](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L7) · [来源3](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L9) · [来源4](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L10) · [来源5](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L13) · [来源6](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L18) · [来源7](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L69) · [来源8](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L75) · [来源9](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L78) · [来源10](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L79) · [来源11](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L80) · [来源12](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L83) · [来源13](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L87) · [来源14](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L88) · [来源15](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L89) · [来源16](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L108) · [来源17](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L127) · [来源18](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L132) · [来源19](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L159) · [来源20](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#165) · [来源21](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L847) · [来源22](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L848) · [来源23](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L849) · [来源24](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L850) · [来源25](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L851) · [来源26](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/README.md#L860) · [来源27](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/docs/USAGE.md#L517) · [来源28](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/docs/USAGE.md#L549) · [来源29](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/docs/USAGE.md#L561) · [来源30](https://github.com/animede/h3-creator-studio/blob/df4c3e838f63c009c5a87b81e55f26e5f4d6f17f/LICENSE#L1)。

## [AID Studio](https://github.com/shijue-aid/aid-studio)

可自托管的 AI 漫剧、短剧与影视创作工作台：剧本成片流水线、无限画布、导演台、3D 预演台，外加配置模型、计费、Agent/Skill 与计算节点的管理后台。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：模型调用、存储和计算资源可能另行收费，供应商与计费在管理后台自行绑定；生产部署要 64 位 Linux，中间件同机且未启用 RocketMQ 时最低 2 核 CPU / 4 GB 内存 / 40 GB 磁盘，统一安装器从 AtomGit API 下载，本地开发另需 JDK 17、Maven、Docker 与 MySQL、Redis；官方示例图片、音频、视频资产包随版本单独分发，可导入本地存储或 OSS/COS；案例广场需审核后才公开展示；仓库同时托管在 GitHub 与 AtomGit；生成内容与剧本、人物、素材的授权须自行核验。
- 维护状态：近90天有提交；30 天提交 12 次，90 天提交 61 次。
- 许可：[MIT](https://github.com/shijue-aid/aid-studio/blob/af612b82666a3ca4c1cac0257e1bde6a44991217/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 MIT，版权归光子讯息（杭州）科技有限公司，NOTICE 保留 RuoYi-Vue 等第三方归属；官方示例资产包单独分发，模型供应商、存储和计算资源条款另计
- 功能核验：2026-12-03；[来源1](https://github.com/shijue-aid/aid-studio/blob/af612b82666a3ca4c1cac0257e1bde6a44991217/README.md#L13) · [来源2](https://github.com/shijue-aid/aid-studio/blob/af612b82666a3ca4c1cac0257e1bde6a44991217/README.md#L47) · [来源3](https://github.com/shijue-aid/aid-studio/blob/af612b82666a3ca4c1cac0257e1bde6a44991217/README.md#L131) · [来源4](https://github.com/shijue-aid/aid-studio/blob/af612b82666a3ca4c1cac0257e1bde6a44991217/README.md#L170) · [来源5](https://github.com/shijue-aid/aid-studio/blob/af612b82666a3ca4c1cac0257e1bde6a44991217/README.md#L192)。

## [AI Video Production Editor](https://github.com/LudwigKienle/ai-video-production-editor)

从脚本、导演处理、故事板、生成镜头到剪辑、调色和导出的本地工作台。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：BYOK 仍会把请求发送至配置的模型服务；部分托管/计费能力需自备外部项目。
- 维护状态：近90天有提交；30 天提交 70 次，90 天提交 178 次。
- 许可：[GPL-3.0](https://api.github.com/repos/LudwigKienle/ai-video-production-editor/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/LudwigKienle/ai-video-production-editor/blob/a368af45b6cfd35e22bd3b5e101db198e1ac89a9/README.md#L4)。

## [OpenKatana](https://github.com/rk0neki/OpenKatana)

由 Agent 驱动的 Studio、CLI、MCP 与 ComfyUI 视频编辑引擎。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：更偏代码化编辑引擎，实际生成模型和 ComfyUI 应用需另行配置。
- 维护状态：近90天有提交；30 天提交 10 次，90 天提交 136 次。
- 许可：[Apache-2.0](https://api.github.com/repos/rk0neki/OpenKatana/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/rk0neki/OpenKatana/blob/b9282bf0740a7df5b5a8862b5e289ef4cd642641/README.md#L7)。

## [OpenScene](https://github.com/Theorvane/OpenScene)

本地桌面视频编辑器，允许 AI Agent 操作时间线、生成媒体并导出。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：默认分支为开发分支；移动端和生成能力需按当前实现验证。
- 维护状态：近90天有提交；30 天提交 29 次，90 天提交 83 次。
- 许可：[MIT](https://api.github.com/repos/Theorvane/OpenScene/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/Theorvane/OpenScene/blob/4bd3d3c4c15fb27dd0b521065643b3a2d516be08/README.md#L8)。

## [ScriptCut](https://github.com/FernandoAbishai/ScriptCut)

通过编辑转录文本完成本地剪辑、短视频打包和社交媒体导出。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：聚焦文本式粗剪，不等于完整视觉特效与生成工作台。
- 维护状态：近90天有提交；30 天提交 8 次，90 天提交 28 次。
- 许可：[AGPL-3.0](https://api.github.com/repos/FernandoAbishai/ScriptCut/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/FernandoAbishai/ScriptCut/blob/12c6fe495939da344e6af3e942a45dfdfb2132fa/README.md#L7)。

## [魔因漫创 Moyin Creator](https://github.com/MemeCalculate/moyin-creator)

AI 影视生产级 Electron 桌面工具，按剧本→角色→场景→导演→Seedance 2.0 五段流水线上自动衔接，批量产出短剧与动漫番剧。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：需自备 AI 服务商 API Key（支持多供应商调度与 Key 轮询），生成按供应商计费；采用 AGPL-3.0 与商业许可双许可，闭源修改、集成进商业产品或做 SaaS 需购买商业许可；角色一致性依赖角色圣经与参考图，跨镜一致性和成片质量需按所用模型核验；默认分支自 2026-08-27 后仅有 README 改动，最新发布为赞助商标注的定制版标签，README 网盘包版本与 Releases 也不一致。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 1 次。
- 许可：[AGPL-3.0 + 商业双重许可](https://github.com/MemeCalculate/moyin-creator/blob/7e5c5655de94d49885e13c369f0a71212893a0aa/COMMERCIAL_LICENSE.md)；复合/条件许可。LICENSE 为 AGPL-3.0 正文，README 与 COMMERCIAL_LICENSE.md 声明双重许可：闭源修改、集成商业产品或 SaaS 不开源需取得商业许可；内部使用 `@opencut/ai-core` 等依赖及模型服务条款另计
- 功能核验：2026-11-25；[来源1](https://github.com/MemeCalculate/moyin-creator/blob/7e5c5655de94d49885e13c369f0a71212893a0aa/README.md#L70) · [来源2](https://github.com/MemeCalculate/moyin-creator/blob/7e5c5655de94d49885e13c369f0a71212893a0aa/README.md#L105) · [来源3](https://github.com/MemeCalculate/moyin-creator/blob/7e5c5655de94d49885e13c369f0a71212893a0aa/README.md#L122)。

## [Editkin](https://github.com/Hao0321/Editkin)

本地优先的视频编辑器与 agent 执行端：可编辑时间轴、共享 EditGraph 与面向 AI 工具的结构化命令；Codex、Claude Code 等 MCP agent 读取 Video Autopilot Kit 的剪辑规则后，用本地 MCP 工具准备、审计、应用可编辑的 v4 方案并渲染，时间轴与成片都可继续手改。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：仓库是 0.15.0-preview.20261029 的社区源码快照，之后不再更新；0.16+ 官方二进制为免费专有软件（可商用），源码与二进制两条线不要混为一谈。仓库只含中性默认预设、合成测试素材与社区默认数据，不含维护者的音乐、创作包、模型权重、签名凭据与预构建媒体运行时。浏览器构建只能导入、预览与编辑时间轴，不能渲染视频，Export 只导出 EditGraph JSON，且刷新不保存；本地 Whisper、FFmpeg、转写与媒体分析需要桌面构建。桌面构建需 Node 22.13+、Rust stable 与各平台媒体运行时，源码快照不含已签名安装包；高级渲染、字体、色彩转换、字幕与原生模型功能依赖另行获取的组件。agent 端规则在另一个 Video Autopilot Kit 仓库，Editkin 只负责执行与可编辑方案；素材与成片质量仍需人工复核。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 1 次。
- 许可：[GPL-3.0-or-later（源码至 0.15）/ 0.16+ 二进制专有但免费](https://github.com/Hao0321/Editkin/blob/51b1e3172142fffcf8da1d7110377caa3b42f9f4/LICENSE)；复合/条件许可。仓库 LICENSE 为 GPL-3.0，package.json 写 GPL-3.0-or-later，覆盖源码与社区默认数据；README 声明源码停在 0.15.0-preview.20261029，0.16+ 官方二进制为免费专有软件、可商用。字体为 SIL OFL 1.1，ACES 配置沿用上游许可；Editkin 名称、图标、签名与更新渠道由维护者控制（TRADEMARKS.md），GPL 不授予品牌权；FFmpeg、Whisper、ONNX Runtime、模型权重与私有创作包不随源码分发，各自许可另计。
- 功能核验：2026-12-07；[来源1](https://github.com/Hao0321/Editkin/blob/51b1e3172142fffcf8da1d7110377caa3b42f9f4/README.md#L3) · [来源2](https://github.com/Hao0321/Editkin/blob/51b1e3172142fffcf8da1d7110377caa3b42f9f4/README.md#L7) · [来源3](https://github.com/Hao0321/Editkin/blob/51b1e3172142fffcf8da1d7110377caa3b42f9f4/README.md#L11) · [来源4](https://github.com/Hao0321/Editkin/blob/51b1e3172142fffcf8da1d7110377caa3b42f9f4/README.md#L21) · [来源5](https://github.com/Hao0321/Editkin/blob/51b1e3172142fffcf8da1d7110377caa3b42f9f4/README.md#L25) · [来源6](https://github.com/Hao0321/Editkin/blob/51b1e3172142fffcf8da1d7110377caa3b42f9f4/README.md#L34) · [来源7](https://github.com/Hao0321/Editkin/blob/51b1e3172142fffcf8da1d7110377caa3b42f9f4/README.md#L36) · [来源8](https://github.com/Hao0321/Editkin/blob/51b1e3172142fffcf8da1d7110377caa3b42f9f4/README.md#L42)。

## [Studio](https://github.com/sabbirhasan2304-sys/ai-video-editor)

本地 AI 剪辑器：浏览器时间线 + stdio MCP server，把 34 个工具（看帧/接触表/示波器、剪静音、转写剪辑、缩放、调色、19 种字幕、图形、QA、ffmpeg 导出）开放给 Claude 等 Agent，你在同一条时间线上实时看和 Ctrl+Z；渲染用 ffmpeg，图形由内置渲染器画。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：0.2 早期版本。仅在 macOS Apple Silicon + Node.js 22/24 跑过 setup、测试、smoke 与 example；Linux/WSL/Windows 有代码路径但未实测，CI 尚无结果。Claude Code 完整会话未验证，其他 MCP 客户端未试。自动 Whisper 字幕未运行（未装引擎），SRT 导入已验证；Whisper、Lottie、Remotion 为可选，Remotion 非 MIT（个人与 ≤3 人公司免费，大公司需付费），默认不装。需 Node.js 22.12+ 与 PATH 中 ffmpeg/ffprobe；默认监听 127.0.0.1 且无登录，`STUDIO_HOST=0.0.0.0` 会暴露到网络。示例是 ffmpeg 生成的测试素材，不是真实拍摄；画质与兼容性未独立复现。
- 维护状态：近90天有提交；30 天提交 12 次，90 天提交 19 次。
- 许可：[MIT（应用）+ 可选 Remotion/FFmpeg 另行遵守](https://github.com/sabbirhasan2304-sys/ai-video-editor/blob/feef50cec3813af24162dd3b03de88da663d6fde/LICENSE)；开放许可证已核验。仓库 LICENSE 为 MIT（Copyright 2026 Sabbir Hasan）；默认依赖、字体与音效在 THIRD-PARTY.md 逐项列明；Remotion 为可选非 MIT（个人与 ≤3 人公司免费，大公司需付费），ffmpeg 不捆绑、其 LGPL/GPL 构建与 H.264/AAC 专利需自行处理。
- 功能核验：2026-12-09；[来源1](https://github.com/sabbirhasan2304-sys/ai-video-editor/blob/feef50cec3813af24162dd3b03de88da663d6fde/README.md#L3) · [来源2](https://github.com/sabbirhasan2304-sys/ai-video-editor/blob/feef50cec3813af24162dd3b03de88da663d6fde/README.md#L16) · [来源3](https://github.com/sabbirhasan2304-sys/ai-video-editor/blob/feef50cec3813af24162dd3b03de88da663d6fde/README.md#L35) · [来源4](https://github.com/sabbirhasan2304-sys/ai-video-editor/blob/feef50cec3813af24162dd3b03de88da663d6fde/README.md#L39) · [来源5](https://github.com/sabbirhasan2304-sys/ai-video-editor/blob/feef50cec3813af24162dd3b03de88da663d6fde/README.md#L42) · [来源6](https://github.com/sabbirhasan2304-sys/ai-video-editor/blob/feef50cec3813af24162dd3b03de88da663d6fde/README.md#L48) · [来源7](https://github.com/sabbirhasan2304-sys/ai-video-editor/blob/feef50cec3813af24162dd3b03de88da663d6fde/README.md#L174) · [来源8](https://github.com/sabbirhasan2304-sys/ai-video-editor/blob/feef50cec3813af24162dd3b03de88da663d6fde/README.md#L177) · [来源9](https://github.com/sabbirhasan2304-sys/ai-video-editor/blob/feef50cec3813af24162dd3b03de88da663d6fde/README.md#L252)。

## [Cutline](https://github.com/Aepzie/cutline)

浏览器时间线编辑器，提供一等 MCP 接口让 Agent 实时操作。

- 分类：视频编辑器与制作工作台；核心候选。
- 适用边界：大素材代理文件和浏览器编码路径仍需按部署方式评估。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 109 次。
- 许可：[MIT](https://api.github.com/repos/Aepzie/cutline/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/Aepzie/cutline/blob/ab71520285881d8dfa78f5ebca00f8a166e84962/README.md#L8)。

## [SeeCut](https://github.com/YeJe-cpu/SeeCut)

让 coding agent 自动理解、剪辑、渲染并视觉质检口播短视频的 Skill 工作区。

- 分类：视频编辑器与制作工作台；受限许可。
- 适用边界：它是 Skill/流程，不是独立桌面 NLE；剪映草稿仅为可选后续微调。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 2 次。
- 许可：[PolyForm Noncommercial-1.0.0](https://github.com/YeJe-cpu/SeeCut/blob/b05d7ed27404a064060e0d370402f562b0c0c02e/LICENSE)；源码可见但非 OSI 开源。仅非商业用途，不是 OSI 开源许可
- 功能核验：2026-11-12；[来源1](https://github.com/YeJe-cpu/SeeCut/blob/b05d7ed27404a064060e0d370402f562b0c0c02e/README.md#L5)。

## [Waoowaoo](https://github.com/waooAI/waoowaoo)

AI 图片与视频创作工作台，通过画布和 Assistant 管理参考素材、生成内容并合并视频片段。

- 分类：视频编辑器与制作工作台；受限许可。
- 适用边界：当前为测试版，图像与视频能力取决于模型；OpenRouter 等外部模型调用可能收费。
- 维护状态：91–365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[Elastic License 2.0](https://github.com/waooAI/waoowaoo/blob/dfec20e32298ed675050329e4a41477024148399/LICENSE)；源码可见但非 OSI 开源。自 v0.5.0-beta.1 起采用 ELv2，禁止未经许可向第三方提供主要功能的托管服务；不是 OSI 开源许可，旧版本许可可能不同。
- 功能核验：2026-11-20；[来源1](https://github.com/waooAI/waoowaoo/blob/dfec20e32298ed675050329e4a41477024148399/README_zh.md#L24)。

## [OpenMontage](https://github.com/OpenMontageInc/OpenMontage)

面向 coding agent 的多管线视频生产系统，覆盖研究、脚本、素材、配音、字幕和渲染。

- 分类：Agent 视频生产与自动化；核心候选。
- 适用边界：部分生成与语音提供商为付费服务；大量 Skill 文件不等于全部流程已统一实测。
- 维护状态：近90天有提交；30 天提交 29 次，90 天提交 273 次。
- 许可：[AGPL-3.0](https://api.github.com/repos/OpenMontageInc/OpenMontage/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/OpenMontageInc/OpenMontage/blob/fecb9a1e3cc23ef84de30b272059457a427f16f8/README.md#L14)。

## [OpenMotion](https://github.com/nexu-io/openmotion)

全栈 agentic 视频工作台与 Claude Motion/CapCut 开源替代：上传或粘贴参考视频，本地 agent 拆解镜头与转场并用 HTML/CSS/JS 重建，缺失素材走 BYOK 模型网关（图/视频/音乐/TTS），在 Studio 时间线改节奏后导出 MP4；提供 Motion.md 格式、300+ 模板指南与 22 个 agent 接入，可导入 HyperFrames 工程 ZIP 继续编辑，公开 MCP 扩至 23 个名称（含 OpenGame 只读模板目录与 Design Studio HTML 工具）。

- 分类：Agent 视频生产与自动化；核心候选。
- 适用边界：默认 Agent 路径是云端 OpenMotion MCP（OAuth 2.1，托管服务）；本地源码运行需 Node 26.11.1、Chrome/Chromium 与 FFmpeg/FFprobe。Skill 单独安装只复制说明，不会自动连接 MCP。BYOK 媒体生成按各提供商计费，软件本身无订阅/按渲染费；也可只用自有素材、不调用生成 API。参考视频、人物、音乐、品牌与素材需自行授权；templates/media/fonts/vendor 各有 LICENSE/NOTICE，HyperFrames 引擎固定 0.9.7。发布、排期与平台连接仍是 planned，当前需按 9:16/16:9/1:1 分别出片并手动上传。
- 维护状态：近90天有提交；30 天提交 64 次，90 天提交 955 次。
- 许可：[Apache-2.0](https://github.com/nexu-io/openmotion/blob/ce1962a7ffdfd0d911e898508786a9c339bd5499/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 Apache-2.0；第三方代码、模板、媒体与字体保留各自许可与署名，HyperFrames 引擎固定 0.9.7；OpenDesign 云 MCP、BYOK 模型服务与桌面安装包另有服务条款。
- 功能核验：2026-12-24；[来源1](https://github.com/nexu-io/openmotion/blob/ce1962a7ffdfd0d911e898508786a9c339bd5499/README.md#L44) · [来源2](https://github.com/nexu-io/openmotion/blob/ce1962a7ffdfd0d911e898508786a9c339bd5499/README.md#L47) · [来源3](https://github.com/nexu-io/openmotion/blob/ce1962a7ffdfd0d911e898508786a9c339bd5499/README.md#L48) · [来源4](https://github.com/nexu-io/openmotion/blob/ce1962a7ffdfd0d911e898508786a9c339bd5499/README.md#L94) · [来源5](https://github.com/nexu-io/openmotion/blob/ce1962a7ffdfd0d911e898508786a9c339bd5499/README.md#L116) · [来源6](https://github.com/nexu-io/openmotion/blob/ce1962a7ffdfd0d911e898508786a9c339bd5499/README.md#L131) · [来源7](https://github.com/nexu-io/openmotion/blob/ce1962a7ffdfd0d911e898508786a9c339bd5499/README.md#L378) · [来源8](https://github.com/nexu-io/openmotion/blob/ce1962a7ffdfd0d911e898508786a9c339bd5499/README.md#L429) · [来源9](https://github.com/nexu-io/openmotion/blob/ce1962a7ffdfd0d911e898508786a9c339bd5499/README.md#L497) · [来源10](https://github.com/nexu-io/openmotion/blob/ce1962a7ffdfd0d911e898508786a9c339bd5499/README.md#L587) · [来源11](https://github.com/nexu-io/openmotion/blob/ce1962a7ffdfd0d911e898508786a9c339bd5499/README.md#L753) · [来源12](https://github.com/nexu-io/openmotion/blob/ce1962a7ffdfd0d911e898508786a9c339bd5499/README.md#L800)。

## [Rea Video](https://github.com/JuneYaooo/rea-video)

逆向拆解视频的实拍、AI 与代码成分，输出分镜级复刻方案和 VIDEO.md。

- 分类：Agent 视频生产与自动化；相邻基础设施。
- 适用边界：主要做分析与复刻规划，不直接等同最终剪辑或生成器。
- 维护状态：近90天有提交；30 天提交 126 次，90 天提交 372 次。
- 许可：[Apache-2.0](https://api.github.com/repos/JuneYaooo/rea-video/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/JuneYaooo/rea-video/blob/4111ad9adb4936d92f6d57657000b414fee9f01f/README.md#L8)。

## [OpenFilm](https://github.com/openfilm/openfilm)

让 coding agent 以代码创建、检查、编辑和渲染视频，并提供可编辑界面。

- 分类：Agent 视频生产与自动化；核心候选。
- 适用边界：代码化镜头与传统素材时间线不同；素材和声音库许可需按资产核验。
- 维护状态：近90天有提交；30 天提交 231 次，90 天提交 540 次。
- 许可：[MIT](https://api.github.com/repos/openfilm/openfilm/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/openfilm/openfilm/blob/f59cd4e0973feaf6917dcf3229b178b6baf9ad3f/README.md#L7)。

## [ViMax](https://github.com/HKUDS/ViMax)

把一句点子、剧本或整本小说变成多镜头成片的 agent 视频生产系统：先规划故事与分镜，抽取角色/场景/事件、生成角色参考与关键帧，跨镜头保持人物与场景一致，独立镜头并行渲染后再拼成成片；含 Idea2Video、Script2Video、Novel2Video、TUI/Web UI，以及 Codex/Claude Code 的 MCP 与插件。

- 分类：Agent 视频生产与自动化；核心候选。
- 适用边界：MIT 只覆盖代码；实际生成依赖外部 LLM、图像与视频 API（如 OpenRouter、云雾）及密钥，费用、地区、内容审核与商用条款按服务商；Novel2Video 另需 embedding 与 reranker 端点。PyPI 安装面向 Linux/Windows，Codex/Claude Code 集成文档写 Linux/macOS；Web UI 默认只监听 127.0.0.1:4173，远程访问需 SSH 隧道。帖子对成片质量的评价是发帖人观感，仓库未提供独立基准；人物一致性、镜头连续性与故事完整度仍取决于所选模型与提示词。示例视频、论文与 13.1k stars 不代表对所有题材或语言的生产保证。
- 维护状态：近90天有提交；30 天提交 85 次，90 天提交 88 次。
- 许可：[MIT](https://github.com/HKUDS/ViMax/blob/6427c3b916fb27acdf923e65199b40914853bc15/LICENSE)；开放许可证已核验。仓库 LICENSE 为 MIT（版权 2025），pyproject.toml 写 MIT；依赖（LangChain、OpenCV、MoviePy、FAISS 等）各自许可；实际生成调用的 LLM、图像、视频、embedding 与 reranker 服务按各自服务条款计费与授权；示例视频、论文与生成内容不随代码许可自动授权。
- 功能核验：2026-12-07；[来源1](https://github.com/HKUDS/ViMax/blob/6427c3b916fb27acdf923e65199b40914853bc15/readme.md#L37) · [来源2](https://github.com/HKUDS/ViMax/blob/6427c3b916fb27acdf923e65199b40914853bc15/readme.md#L45) · [来源3](https://github.com/HKUDS/ViMax/blob/6427c3b916fb27acdf923e65199b40914853bc15/readme.md#L103) · [来源4](https://github.com/HKUDS/ViMax/blob/6427c3b916fb27acdf923e65199b40914853bc15/readme.md#L112) · [来源5](https://github.com/HKUDS/ViMax/blob/6427c3b916fb27acdf923e65199b40914853bc15/readme.md#L114) · [来源6](https://github.com/HKUDS/ViMax/blob/6427c3b916fb27acdf923e65199b40914853bc15/readme.md#L151) · [来源7](https://github.com/HKUDS/ViMax/blob/6427c3b916fb27acdf923e65199b40914853bc15/readme.md#L175) · [来源8](https://github.com/HKUDS/ViMax/blob/6427c3b916fb27acdf923e65199b40914853bc15/docs/models.md#L6)。

## [Hypit](https://github.com/hypit-ai/hypit)

让 coding agent 把参考视频复刻为可编辑、可重复运行的完整工作流，并批量生成内容变体。

- 分类：Agent 视频生产与自动化；受限许可。
- 适用边界：热门视频复刻涉及原视频、人物、音乐、素材和品牌授权；生成模型与 API 为可选外部服务，费用和数据路径依各提供商。
- 维护状态：近90天有提交；30 天提交 5 次，90 天提交 100 次。
- 许可：[Hypit Open Source License（修改版 Apache-2.0）](https://github.com/hypit-ai/hypit/blob/6bacce093695ccc2bde5aa5d7de230e9682ffa79/LICENSE)；源码可见但非 OSI 开源。限制多租户托管、商业再分发及移除品牌/版权信息；需要这些用途时须取得商业许可，不是标准 Apache-2.0
- 功能核验：2026-11-13；[来源1](https://github.com/hypit-ai/hypit/blob/6bacce093695ccc2bde5aa5d7de230e9682ffa79/README.md#L51) · [来源2](https://github.com/hypit-ai/hypit/blob/6bacce093695ccc2bde5aa5d7de230e9682ffa79/README.md#L164) · [来源3](https://github.com/hypit-ai/hypit/blob/6bacce093695ccc2bde5aa5d7de230e9682ffa79/README.md#L338)。

## [Video Autopilot Kit](https://github.com/Hao0321/video-autopilot-kit)

负责视频计划、审计、审片和效果学习的自动化框架。

- 分类：Agent 视频生产与自动化；核心候选。
- 适用边界：实际剪辑和渲染依赖 Editkin；单独安装本仓库不能完成成片。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 29 次。
- 许可：[MIT](https://api.github.com/repos/Hao0321/video-autopilot-kit/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/Hao0321/video-autopilot-kit/blob/b48c7d9a624ebceaa3a99f3f4aad6006e2be53fb/README.md#L1)。

## [Magiviz](https://github.com/ItusiAI/Open-Magiviz)

开源 AI 视频创作平台（Next.js 16 + PostgreSQL）：五步工作流「剧情 → 角色 → 分镜 → 剧情视频 → 成片」，并行生成、首尾帧模式、编辑后只重生成受影响下游、暂停/续作与版本组；Kie.ai 接 Veo/Seedance/Kling/Wan/MiniMax H3/Gemini Omni 等模型，FAL 合成，Stripe 订阅/积分，R2 存储，Pusher 推送。

- 分类：Agent 视频生产与自动化；受限许可。
- 适用边界：不是开箱即用的 SaaS：需 Node.js 20+、PostgreSQL、Stripe、Kie.ai、DeepSeek、FAL 与 Pusher，R2 可选；仓库无 `.env.example`，30+ 环境变量与三个 webhook/HMAC 需手配，回调地址必须公网可达。模型、拼接、LLM 与存储费用由各服务计；模型兼容性、首尾帧支持与上传限额是代码内硬编码表。仓库未提供 LICENSE 文件，GitHub 识别为空；推文称前后端 MIT，但当前提交没有许可文本，复用/分发前需作者确认。未独立部署验证。
- 维护状态：近90天有提交；30 天提交 10 次，90 天提交 15 次。
- 许可：[未发现 LICENSE（推文称 MIT）](https://github.com/ItusiAI/Open-Magiviz/tree/1b2341acec6065a749832ba399f9ec2d0af6d4e7)；许可待核验。仓库根与文件树未发现 LICENSE，GitHub 许可识别为空；推文称前后端均为 MIT，但当前提交没有许可文本，默认保留全部权利。Stripe、Kie.ai、FAL、DeepSeek、R2、Pusher 与模型服务各自条款。
- 功能核验：2026-12-09；[来源1](https://github.com/ItusiAI/Open-Magiviz/blob/1b2341acec6065a749832ba399f9ec2d0af6d4e7/README.md#L28) · [来源2](https://github.com/ItusiAI/Open-Magiviz/blob/1b2341acec6065a749832ba399f9ec2d0af6d4e7/README.md#L58) · [来源3](https://github.com/ItusiAI/Open-Magiviz/blob/1b2341acec6065a749832ba399f9ec2d0af6d4e7/README.md#L65) · [来源4](https://github.com/ItusiAI/Open-Magiviz/blob/1b2341acec6065a749832ba399f9ec2d0af6d4e7/README.md#L213) · [来源5](https://github.com/ItusiAI/Open-Magiviz/blob/1b2341acec6065a749832ba399f9ec2d0af6d4e7/README.md#L557) · [来源6](https://github.com/ItusiAI/Open-Magiviz/blob/1b2341acec6065a749832ba399f9ec2d0af6d4e7/README.md#L585) · [来源7](https://github.com/ItusiAI/Open-Magiviz/blob/1b2341acec6065a749832ba399f9ec2d0af6d4e7/README.md#L622)。

## [Video Director](https://github.com/win4r/video-director)

指导 Claude Code 用 HTML/Canvas/SVG/Three.js/GSAP/Remotion 计划、渲染和检查短片。

- 分类：Agent 视频生产与自动化；核心候选。
- 适用边界：主要针对特定 Claude 模型调优；其他 Agent 的质量未自动继承。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 21 次。
- 许可：[MIT](https://api.github.com/repos/win4r/video-director/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/win4r/video-director/blob/02d1912ab251bf5235b45e8e7aad81b4bc786b15/README.md#L11)。

## [Video Use](https://github.com/browser-use/video-use)

通过 coding agent 与 FFmpeg 对原始素材进行剪辑、字幕、调色、动效叠加和输出检查。

- 分类：Agent 视频生产与自动化；核心候选。
- 适用边界：不是浏览器自动化视频操作工具；具体依赖和云服务路径按项目配置核验。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 1 次。
- 许可：[MIT](https://github.com/browser-use/video-use/blob/43cfc566833548093455c9d4a46bd69913b7e552/LICENSE)；开放许可证已核验。根 LICENSE 为 MIT；模型服务、素材和外部依赖许可另计。
- 功能核验：2026-11-21；[来源1](https://github.com/browser-use/video-use/blob/43cfc566833548093455c9d4a46bd69913b7e552/README.md#L7)。

## [WeVisCut](https://github.com/Tencent/WeVisCut)

将知识文章或解说稿通过规划、素材检索、剪辑、检查和修复生成多分钟视频。

- 分类：Agent 视频生产与自动化；核心候选。
- 适用边界：9B 策略模型、工具运行时与 Studio 需要按官方环境部署；作者结果不作为跨项目排名。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 10 次。
- 许可：[Apache-2.0](https://github.com/Tencent/WeVisCut/blob/94dc8a7fe43a5e0da21e97d5aaf470a39329db3a/LICENSE)；开放许可证已核验。根目录 LICENSE 明确代码、参数和公开权重采用 Apache-2.0；第三方组件另计
- 功能核验：2026-11-12；[来源1](https://github.com/Tencent/WeVisCut/blob/94dc8a7fe43a5e0da21e97d5aaf470a39329db3a/README.md#L7)。

## [PeakCut](https://github.com/haziqahmedqasmi/PeakCut)

自托管的 AI 长视频/直播切片工具：粘贴 YouTube/Twitch/Kick 链接或上传文件，转写后由 AI 挑选高光、切成 9:16、加逐词字幕与钩子，并可排队/自动发布到 YouTube、Instagram、TikTok；支持边直播边切片。

- 分类：知识类短视频、切片与讲解；核心候选。
- 适用边界：需要 Python 3.10+、ffmpeg 与可用 AI key（Gemini/OpenAI/Grok/Groq/OpenRouter/Claude/Ollama 或任意 OpenAI 兼容端点），无 key 不出片；语音转写本地运行，首次下载约 480MB 模型。AI 按量计费，1 小时视频约 4 次请求；直播录制只在自托管机器开机时进行；被 YouTube 拦截的链接需先自行下载；发布到 YouTube/TikTok 需要自建 Google/TikTok 开发者应用并配置 OAuth。可选账号/Postgres、GPU facecam、Arabic 模型；缓冲质量评审默认关闭，会把画面帧发给 AI 且可能漏掉快速或安静的瞬间。MIT 不覆盖 PeakCut 名称与 Logo 商标。
- 维护状态：近90天有提交；30 天提交 83 次，90 天提交 171 次。
- 许可：[MIT（名称/Logo 商标除外）](https://github.com/haziqahmedqasmi/PeakCut/blob/79221a9b7fdb6d2a9c7d4f1072d4bb29af4d91cd/LICENSE)；开放许可证已核验。仓库 LICENSE 为 MIT（版权 2026 PeakCut contributors），但 TRADEMARKS.md 明确不授予 PeakCut 名称、winking play-button 与 logo 文件的使用权；AI 服务、yt-dlp 下载内容、字体/emoji、托管版 peakcut.live 与第三方依赖各自条款。
- 功能核验：2026-12-08；[来源1](https://github.com/haziqahmedqasmi/PeakCut/blob/79221a9b7fdb6d2a9c7d4f1072d4bb29af4d91cd/README.md#L3) · [来源2](https://github.com/haziqahmedqasmi/PeakCut/blob/79221a9b7fdb6d2a9c7d4f1072d4bb29af4d91cd/README.md#L10) · [来源3](https://github.com/haziqahmedqasmi/PeakCut/blob/79221a9b7fdb6d2a9c7d4f1072d4bb29af4d91cd/README.md#L44) · [来源4](https://github.com/haziqahmedqasmi/PeakCut/blob/79221a9b7fdb6d2a9c7d4f1072d4bb29af4d91cd/README.md#L46) · [来源5](https://github.com/haziqahmedqasmi/PeakCut/blob/79221a9b7fdb6d2a9c7d4f1072d4bb29af4d91cd/README.md#L53) · [来源6](https://github.com/haziqahmedqasmi/PeakCut/blob/79221a9b7fdb6d2a9c7d4f1072d4bb29af4d91cd/README.md#L61) · [来源7](https://github.com/haziqahmedqasmi/PeakCut/blob/79221a9b7fdb6d2a9c7d4f1072d4bb29af4d91cd/README.md#L67) · [来源8](https://github.com/haziqahmedqasmi/PeakCut/blob/79221a9b7fdb6d2a9c7d4f1072d4bb29af4d91cd/README.md#L105) · [来源9](https://github.com/haziqahmedqasmi/PeakCut/blob/79221a9b7fdb6d2a9c7d4f1072d4bb29af4d91cd/README.md#L145)。

## [Clipmint](https://github.com/kleZ799/clipmint)

把播客、访谈、教程和 VOD 变成带字幕的竖屏 Shorts/Reels/TikTok。

- 分类：知识类短视频、切片与讲解；核心候选。
- 适用边界：亮点识别、裁切和上传依赖本地模型及平台配置。
- 维护状态：近90天有提交；30 天提交 246 次，90 天提交 465 次。
- 许可：[MIT](https://api.github.com/repos/kleZ799/clipmint/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/kleZ799/clipmint/blob/f2f7ed16871a390d0fd5274fb28b157f22ac57e3/README.md#L7)。

## [NeonClipping](https://github.com/iamajmeena/neonclipping)

粘贴链接就在本地把 YouTube/Twitch/Kick 长视频或自有 MP4 切成带烧录字幕的 9:16 片段，并生成标题与钩子。

- 分类：知识类短视频、切片与讲解；核心候选。
- 适用边界：剪辑依赖 yt-dlp、Streamlink、faster-whisper、FFmpeg 与可选本地 Ollama 模型；无 YouTube 字幕的素材需本地识别或导入字幕，质量会下降；README 的速度与 187 项检查为作者自测，非独立基准；下载与再分发受平台条款和素材授权约束。
- 维护状态：近90天有提交；30 天提交 2 次，90 天提交 91 次。
- 许可：[MIT](https://github.com/iamajmeena/neonclipping/blob/052500437bc8d44ed5c8311e8ce686373e098086/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 MIT；requirements 中的 yt-dlp、faster-whisper、Streamlink、av、static-ffmpeg 等依赖，以及 Ollama 拉取的模型权重与系统字体许可另计
- 功能核验：2026-11-23；[来源1](https://github.com/iamajmeena/neonclipping/blob/052500437bc8d44ed5c8311e8ce686373e098086/README.md#L5) · [来源2](https://github.com/iamajmeena/neonclipping/blob/052500437bc8d44ed5c8311e8ce686373e098086/README.md#L45) · [来源3](https://github.com/iamajmeena/neonclipping/blob/052500437bc8d44ed5c8311e8ce686373e098086/README.md#L114)。

## [HotClip](https://github.com/xixihhhh/hotclip)

本地优先的开源长视频切片工具（Opus Clip 开源替代）：桌面应用 + CLI + 12 工具 MCP，把长视频、直播回放、播客/RSS 或本地音视频切成带动态逐字字幕的 9:16 竖屏短片。本地 ASR（SenseVoice/Parakeet TDT v3/Whisper Turbo/Paraformer/FireRedASR2，可选 Qwen3-ASR）配合 10 路多模态证据（词级转写、直播聊天/弹幕、响度、镜头切换与运动、人脸表情、OCR、可选 VLM、审阅偏好、平台表现反馈、YouTube Most-Replayed 热图）选高光并可跨段拼接；支持 12 种动态字幕模板、横转竖舒适取景/多机位播客自动切镜、VAD 安全跳切与去口癖、去噪、-14 LUFS 响度、HDR→SDR、封面与发布文案/合规检查（120+ 禁用词、Transform Score、AIGC 标识）；可导出 MP4、剪映/CapCut 草稿、FCPXML v1.10、CMX3600 EDL、离线 review.html、shot-manifest.json 与平台发布包；支持断点续传、看门狗目录、队列、MCP/CLI 自动化和平台表现 CSV/JSON 回流。

- 分类：知识类短视频、切片与讲解；核心候选。
- 适用边界：不是云端 SaaS、AI 生成模型或一键全平台直发：定位是本地剪辑/重排工具，输出质量取决于原片、本地模型与人工审阅。桌面端 Windows（未签名）、macOS 13+ Apple Silicon（ad-hoc 签名、未公证）与 Linux 实验性 AppImage；下载表只有 macOS Apple Silicon 包，Linux 标为实验性。桌面用户无需账号、Python、Docker；源码构建需 Node 20+/pnpm。ASR、VAD、镜头/人脸/表情/OCR 等需首次联网下载本地模型，之后可离线运行；高光检测需要 OpenAI 兼容 LLM，可配本地 Ollama/VLM 实现 100% 离线，也可 BYOK 云 LLM（默认只发转写文本/紧凑元数据，不传原始音视频；可选云 VLM 发联系表图片、可选 ElevenLabs 云 ASR 发音频轨、可选 Atlas Cloud 发送文本生成封面/BGM）；URL/RSS 导入需联网抓取，更新检查访问 GitHub Releases。无账号、无分析信标、无遥测、原片不上传（PRIVACY）。MCP 为 12 工具零克隆 GitHub Release tarball；README 的 `npx -y hotclip-mcp` 截至 2026-12-25 尚未发布到 npm（npm 404），需用 release tarball URL；仅 `detect_highlights`/`clip_video` 需要 LLM 配置，其余 10 个 MCP 工具可离线。帖中“直接发抖音/快手/B站/小红书/视频号”不准确：它生成各平台发布包/文案/封面，可选草稿优先的 Postiz/social-auto-upload 桥接，并未内置上述平台原生直发。源视频无时长上限，但输出候选默认 1–12 条、片段时长档位约 8–120 秒；速度/成本（1 小时源→6 条约 4–6 分钟、$0 等）、竞品 $15–29/月、Transform Score 与“快十倍”均为作者口径或未复现宣传，非独立基准；不保证高光质量、去重/合规或爆款。下载/切片源视频、弹幕/聊天与平台数据须遵守平台条款与著作权，仓库声明仅用于自有或获授权内容；AGPL-3.0-only 具强 copyleft（修改后通过网络提供服务须提供对应源码），第三方依赖/本地模型（sherpa-onnx、SenseVoice/FunASR、FireRedASR、pyannote-audio、3D-Speaker、FFmpeg+libass、onnxruntime 等）、Ollama 模型、云 LLM/VLM/ASR 服务、字体/素材与生成内容各自许可/条款另计。未安装、未实跑。
- 维护状态：近90天有提交；30 天提交 42 次，90 天提交 61 次。
- 许可：[AGPL-3.0-only](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/LICENSE#L1)；开放许可证已核验。根仓库 LICENSE 与 package.json 均为 AGPL-3.0-only（强 copyleft；修改后通过网络向用户提供服务须按 AGPL 提供对应源码）。第三方依赖与本地模型（sherpa-onnx、SenseVoice/FunASR、FireRedASR、pyannote-audio、3D-Speaker、FFmpeg+libass、onnxruntime 等）、本地 Ollama/云 LLM/VLM/ASR/Cover/BGM 服务、平台下载与发布条款、字体/素材及生成内容各自许可和条款另计；README 声明仅用于自有或获授权内容。
- 功能核验：2026-12-25；[来源1](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L12) · [来源2](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L14) · [来源3](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L31) · [来源4](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L46) · [来源5](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L93) · [来源6](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L94) · [来源7](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L97) · [来源8](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L98) · [来源9](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L99) · [来源10](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L100) · [来源11](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L105) · [来源12](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L106) · [来源13](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L136) · [来源14](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L137) · [来源15](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L149) · [来源16](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L155) · [来源17](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L185) · [来源18](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L188) · [来源19](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L222) · [来源20](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L267) · [来源21](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L286) · [来源22](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L292) · [来源23](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L297) · [来源24](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L306) · [来源25](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L307) · [来源26](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L337) · [来源27](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L338) · [来源28](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L340) · [来源29](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L362) · [来源30](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L391) · [来源31](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L430) · [来源32](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L441) · [来源33](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/README.md#L442) · [来源34](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/LICENSE#L1) · [来源35](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/PRIVACY.md#L3) · [来源36](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/PRIVACY.md#L12) · [来源37](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/PRIVACY.md#L16) · [来源38](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/PRIVACY.md#L17) · [来源39](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/PRIVACY.md#L25) · [来源40](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/install.md#L3) · [来源41](https://github.com/xixihhhh/hotclip/blob/ca71975463974b9c51174600b1e4f23b4aff0381/install.md#L60)。

## [Lanshu AI Presenter Video](https://github.com/cclank/lanshu-create-ai-presenter-video)

把主题或脚本制作成经核验的数字人/风格化讲解视频的 Agent Skill。

- 分类：知识类短视频、切片与讲解；核心候选。
- 适用边界：数字人、声音、唇同步和识别由运行时选择的外部提供商决定。
- 维护状态：近90天有提交；30 天提交 3 次，90 天提交 18 次。
- 许可：[MIT](https://api.github.com/repos/cclank/lanshu-create-ai-presenter-video/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/cclank/lanshu-create-ai-presenter-video/blob/762d3ee42623b75a4ec63ad6aa61ace69d78ce6e/README.md#L23)。

## [ChrisHKAI Video](https://github.com/ChrisHKAI/ChrisHKAI-Video)

把创作者公开资料组织为 3D 玩具风短片的 coding-agent Skill。

- 分类：知识类短视频、切片与讲解；核心候选。
- 适用边界：Codex 完整成片质量尚未验证；公开资料使用和肖像授权需由用户负责。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 214 次。
- 许可：[MIT](https://api.github.com/repos/ChrisHKAI/ChrisHKAI-Video/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/ChrisHKAI/ChrisHKAI-Video/blob/15b66ee613e621f82ba781d27547a67e76c55f50/README.md#L7)。

## [Claude Animated Shorts](https://github.com/mromidev/claude-animated-shorts)

用 Three.js、Remotion、配乐与音效制作竖屏动画故事短片的 Skill。

- 分类：知识类短视频、切片与讲解；核心候选。
- 适用边界：基于一个已完成样片的方法包，题材和视觉泛化需实测。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 2 次。
- 许可：[MIT](https://api.github.com/repos/mromidev/claude-animated-shorts/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/mromidev/claude-animated-shorts/blob/e3b817b6afc6cd413466d43f11ba31209e034bbf/README.md#L5)。

## [Vibe Knowledge](https://github.com/andyhuo520/vibe-knowledge)

从知识点查证、写稿、配音、代码成片到质检和发布包的知识短片 Skill。

- 分类：知识类短视频、切片与讲解；核心候选。
- 适用边界：增强镜头可能调用外部生成平台；基础代码插画与增强档应分开比较。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 3 次。
- 许可：[MIT](https://api.github.com/repos/andyhuo520/vibe-knowledge/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/andyhuo520/vibe-knowledge/blob/c3a13a85f7cc560e5d396f063baecea4b2748e1e/README.md#L5)。

## [Vox Director](https://github.com/alisa0808/vox-director)

从主题到 Vox 风纸张拼贴讲解/广告视频的端到端 Agent Skill。

- 分类：知识类短视频、切片与讲解；核心候选。
- 适用边界：素材生成依赖 Atlas Cloud 与 FFmpeg；风格模仿需注意品牌和版权边界。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 1 次。
- 许可：[MIT](https://api.github.com/repos/alisa0808/vox-director/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/alisa0808/vox-director/blob/6a85a7c341610442a6a5b1885e6e0217ab82a11f/README.md#L5)。

## [Video to Shorts Skill](https://github.com/social-media-skills/video-to-shorts-skill)

让 Agent 把长视频或播客变成逐词字幕竖屏短片并可选发布。

- 分类：知识类短视频、切片与讲解；核心候选。
- 适用边界：自动发布涉及平台凭证；下载源视频时应遵守平台条款和授权。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 3 次。
- 许可：[MIT](https://api.github.com/repos/social-media-skills/video-to-shorts-skill/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/social-media-skills/video-to-shorts-skill/blob/2e20fb008b584f3927798f36f580401d75318600/README.md#L3)。

## [Pixelle-Video](https://github.com/ATH-MaaS/Pixelle-Video)

输入主题后生成文案、配图或视频、配音并合成短视频，支持 ComfyUI 工作流与媒体 API。

- 分类：知识类短视频、切片与讲解；核心候选。
- 适用边界：原 AIDC-AI 地址已迁移；本地 ComfyUI、RunningHub 或模型 API 的配置、费用和素材许可需分别核验。
- 维护状态：91–365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[Apache-2.0](https://github.com/ATH-MaaS/Pixelle-Video/blob/848b054e4fae40dabc62ec58e960b573e83793ac/LICENSE)；开放许可证已核验。根目录 LICENSE 为 Apache-2.0；NOTICE 列出第三方依赖及相应许可。
- 功能核验：2026-11-20；[来源1](https://github.com/ATH-MaaS/Pixelle-Video/blob/848b054e4fae40dabc62ec58e960b573e83793ac/README.md#L52)。

## [Atlas Explainer](https://github.com/AtlasCloudAI/atlas-explainer)

从一个主题生成配音、纸艺风知识讲解视频的 Skill/CLI。

- 分类：知识类短视频、切片与讲解；核心候选。
- 适用边界：图像、语音等生成依赖 Atlas Cloud API，不是完全本地生产链。
- 维护状态：91–365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[MIT](https://api.github.com/repos/AtlasCloudAI/atlas-explainer/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/AtlasCloudAI/atlas-explainer/blob/02f0d82392191a1c980a8a40348eb686b9e157dd/README.md#L3)。

## [Open Capture](https://github.com/Shubhamsaboo/awesome-llm-apps)

面向 coding agent 的开源录屏与 PR 演示插件：记录桌面或浏览器，按声明式 Screenplay JSON 加缩放、光标点击波纹、键盘徽章、等待加速、字幕、区域高亮与两遍隐私遮罩，导出 MP4/WebM/GIF，并生成 Before/After 对比、经用户确认后附到 GitHub PR/GitLab MR；含 6 个 Skills 与 MCP。

- 分类：Agent Skills、MCP 与剪辑工具；相邻基础设施。
- 适用边界：条目位于 Shubhamsaboo/awesome-llm-apps 的 plugins/open-capture 子目录,不是独立仓库；目录内 package.json 的 repository 也指向该父仓库,因此本条目显示的 stars/commits 属于整个 awesome-llm-apps,不代表插件本身热度。需 Node.js ≥22 与系统 ffmpeg/ffprobe；macOS 桌面/窗口录制需屏幕录制权限,浏览器录制走 Playwright CDP；默认本地、无遥测,但 capture-share 会把用户批准的媒体上传到 PR/MR。未安装、未实机录制；作者示例 PR #1441 与演示视频为作者自测。MIT 覆盖代码,示例媒体、字体、第三方依赖与 PR 平台条款另计。
- 维护状态：近90天有提交；30 天提交 687 次，90 天提交 889 次。
- 许可：[MIT](https://github.com/Shubhamsaboo/awesome-llm-apps/blob/152095ab55af8fcbba36ca560961aedec744ab54/plugins/open-capture/LICENSE)；开放许可证已核验。子目录 LICENSE 为 MIT（Copyright 2026 Open Capture Contributors）；示例视频/图片、字体、第三方依赖与 GitHub/GitLab 平台条款另计。父仓库整体为 Apache-2.0,但本插件目录单独采用 MIT。
- 功能核验：2026-12-10；[来源1](https://github.com/Shubhamsaboo/awesome-llm-apps/blob/152095ab55af8fcbba36ca560961aedec744ab54/plugins/open-capture/README.md#L5) · [来源2](https://github.com/Shubhamsaboo/awesome-llm-apps/blob/152095ab55af8fcbba36ca560961aedec744ab54/plugins/open-capture/README.md#L7) · [来源3](https://github.com/Shubhamsaboo/awesome-llm-apps/blob/152095ab55af8fcbba36ca560961aedec744ab54/plugins/open-capture/README.md#L13) · [来源4](https://github.com/Shubhamsaboo/awesome-llm-apps/blob/152095ab55af8fcbba36ca560961aedec744ab54/plugins/open-capture/README.md#L29) · [来源5](https://github.com/Shubhamsaboo/awesome-llm-apps/blob/152095ab55af8fcbba36ca560961aedec744ab54/plugins/open-capture/README.md#L30) · [来源6](https://github.com/Shubhamsaboo/awesome-llm-apps/blob/152095ab55af8fcbba36ca560961aedec744ab54/plugins/open-capture/README.md#L31) · [来源7](https://github.com/Shubhamsaboo/awesome-llm-apps/blob/152095ab55af8fcbba36ca560961aedec744ab54/plugins/open-capture/README.md#L32) · [来源8](https://github.com/Shubhamsaboo/awesome-llm-apps/blob/152095ab55af8fcbba36ca560961aedec744ab54/plugins/open-capture/README.md#L92)。

## [FFmpeg Skill](https://github.com/kajisho5/ffmpeg-skill)

为 coding agent 提供本地 FFmpeg 剪辑、字幕、格式导出和输出检查的 CLI 与 MCP。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：需要本机 FFmpeg 和 Python；技能、FFmpeg 构建及素材遵循各自许可，具体效果未实测。
- 维护状态：近90天有提交；30 天提交 316 次，90 天提交 1072 次。
- 许可：[MIT](https://github.com/kajisho5/ffmpeg-skill/blob/45df6b9ab0740cecc15d0169165e8cfbcefdfb0b/LICENSE)；开放许可证已核验。技能仓库根 LICENSE 为 MIT；FFmpeg 及编码器许可需按具体构建核验。
- 功能核验：2026-11-21；[来源1](https://github.com/kajisho5/ffmpeg-skill/blob/45df6b9ab0740cecc15d0169165e8cfbcefdfb0b/README.md#L67)。

## [Agent Video Toolkit](https://github.com/digitalsamba/agent-video-toolkit)

为 Claude Code 提供脚本、配音、音乐、图像与视频生成、质检、渲染和发布的 Skills、模板、命令与工具，并可迁移到 Codex、Kiro CLI。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：需要 Node 22+ 与 Claude Code，AI 模型部署在你自己的 Modal/RunPod 云 GPU 账户按成本计费；README 的 $0.33 成本与示例片为作者自测；社区插件、第三方设计 Skill 与托管发布服务各有许可与条款；生成内容、克隆声音和素材授权需自行核验。2026-11-30 上游将仓库由 claude-code-video-toolkit 更名为 agent-video-toolkit，新 README 改为面向多种 coding agent 并声明旧链接与克隆仍可用；本条功能证据仍固定于更名前提交 b3437fcd，未因更名重新核验。
- 维护状态：近90天有提交；30 天提交 589 次，90 天提交 1110 次。
- 许可：[MIT](https://github.com/digitalsamba/agent-video-toolkit/blob/b3437fcd462c23b3c46cfd28f8cb61b71039269b/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 MIT（版权 Digital Samba）；调用的 Qwen3-TTS、FLUX.2、Ideogram 4、ACE-Step、LTX-Video 等模型权重、ElevenLabs 等外部服务、Remotion 渲染器与社区插件（如 PolyForm Perimeter 的 arkiv）许可各自独立
- 功能核验：2026-11-24；[来源1](https://github.com/digitalsamba/agent-video-toolkit/blob/b3437fcd462c23b3c46cfd28f8cb61b71039269b/README.md#L9) · [来源2](https://github.com/digitalsamba/agent-video-toolkit/blob/b3437fcd462c23b3c46cfd28f8cb61b71039269b/README.md#L12) · [来源3](https://github.com/digitalsamba/agent-video-toolkit/blob/b3437fcd462c23b3c46cfd28f8cb61b71039269b/README.md#L66)。

## [Video Shotcraft](https://github.com/Vincentwei1021/video-shotcraft)

为 Agent 提供镜头配方、故事板、Remotion 动画、节拍剪辑与逐帧检查。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：镜头库是创作方法和代码资产，不能替代通用时间线编辑器。
- 维护状态：近90天有提交；30 天提交 40 次，90 天提交 90 次。
- 许可：[Apache-2.0](https://api.github.com/repos/Vincentwei1021/video-shotcraft/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/Vincentwei1021/video-shotcraft/blob/6700db2ba80572ebc777b99d72049679fed9840c/README.md#L26)。

## [Drama Skills (short-drama-review)](https://github.com/zenstory-ai/drama-skills)

ZenStory AI 开源的 AI 短剧/漫剧制作 Agent Skill 包（12 个 Skill、MIT，装进 Claude Code/Codex/Antigravity 等支持 Agent Skill 规范的环境；帖子点名的 short-drama-review 为其中之一）：覆盖原著/对标拆解→分集剧本→视觉设定→图片提示词与分镜→视频提示词→确认后生产→剪辑成片→审查。short-drama-review 对原著/对标拆解、大纲、剧本、视觉设定、提示词、分镜与连戏、剪辑单、生成素材及整集成片做跨场/跨镜连戏核查与出片归因，按 Blocker/Major/Minor/Note 输出带位置、证据、影响、最小修改要求与责任 Skill 的问题单；不直接改原稿、不调用生成。其余 11 个 Skill 负责开发/剧本/视觉设定/图片与视频提示词/分镜/生产/剪辑/对标拆解等。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：是 Agent 指令与本地脚本的混合包，不是一键成片服务，也不是自动合规判定器：short-drama-review 自身只有 SKILL.md + references（无脚本、零运行依赖），依赖宿主 Agent 读取用户提供的文档、字幕、素材或看片反馈做审查；未提供或未查看的材料必须标未知，不能凭文件名猜测，不保证发现所有剧情/事实/连戏问题或观众喜好。审查采用软门禁：只有编号/路径/时长算术/安全等 100% 确定性机械问题由脚本硬阻断，语义保真、连戏锁、台词溯源等由上下文审定；Blocker 或未获创作者豁免的 Major 才触发 REVISE，Minor/Note（craft_default/taste_option，如套路重复、节奏审美）不单独触发 REVISE，创作者可显式豁免 Major；不承诺播放量、过审或收益。审查只出问题单、结论与返修分派，落盘为 Markdown（如 审查/EP001-审查.md），出处只引文件名/标题编号/行号/短摘录，不建隐藏 JSON/哈希，不直接改稿、不调用生成接口。整套 12 个 Skill 中带脚本的 7 个需 Python 3.9+；short-drama-edit 与 short-drama-breakdown 另需 FFmpeg/ffprobe，可选 Remotion 复杂文字/字幕叠层需 Node/npm/npx；本地自动化脚本面向标准中文目录与五份中文 Markdown 文档 + 剪辑单.md，直接用于其他语言或已有项目时主要用创作/审查指导层，不能假设脚本可直接运行。short-drama-produce 通过项目外配置的平台密钥按对应平台计费调用外部图像/视频/语音/配乐接口（README 列 Seedance、OpenAI GPT Image、MiniMax H3/Speech/Music 等），须先预览确认后才批量生成；README 含 Hiapi 赞助/专属注册链接及 ZenStory 同组织其他项目链接，第三方模型/平台数据/素材/字体与发布平台 AI 标识、版权规则另计。仓库 2026-07-16 创建；MIT 只覆盖本仓库代码与文档；未安装、未实跑。
- 维护状态：近90天有提交；30 天提交 26 次，90 天提交 135 次。
- 许可：[MIT](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 MIT（Copyright 2026 drama-skills contributors）；各 Skill 目录中的脚本/文档随仓库 MIT。第三方模型与平台服务（Seedance、OpenAI GPT Image、MiniMax H3/Speech/Music、Hiapi 等）、平台数据与 API 条款、生成内容/素材/字体、用户原稿与发布平台（抖音/快手/小红书/YouTube Shorts/TikTok 等）的 AI 标识与版权规则另行核验；README 的 Hiapi 注册链接为赞助/联盟推广。
- 功能核验：2026-12-24；[来源1](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/README.md#L45) · [来源2](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/README.md#L52) · [来源3](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/README.md#L58) · [来源4](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/README.md#L61) · [来源5](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/README.md#L68) · [来源6](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/README.md#L71) · [来源7](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/README.md#L76) · [来源8](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/README.md#L150) · [来源9](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/README.md#L262) · [来源10](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/README.md#L290) · [来源11](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/skills/short-drama-review/SKILL.md#L3) · [来源12](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/skills/short-drama-review/SKILL.md#L4) · [来源13](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/skills/short-drama-review/SKILL.md#L9) · [来源14](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/skills/short-drama-review/SKILL.md#L14) · [来源15](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/skills/short-drama-review/SKILL.md#L15) · [来源16](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/skills/short-drama-review/SKILL.md#L16) · [来源17](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/skills/short-drama-review/SKILL.md#L47) · [来源18](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/skills/short-drama-review/SKILL.md#L48) · [来源19](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/skills/short-drama-review/SKILL.md#L49) · [来源20](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/skills/short-drama-review/SKILL.md#L54) · [来源21](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/skills/short-drama-review/SKILL.md#L58) · [来源22](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/skills/short-drama-review/SKILL.md#L60) · [来源23](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/skills/short-drama-review/SKILL.md#L72) · [来源24](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/skills/short-drama-review/references/stage-contract.md#L3) · [来源25](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/skills/short-drama-review/references/stage-contract.md#L13) · [来源26](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/skills/short-drama-review/references/stage-contract.md#L15) · [来源27](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/skills/short-drama-review/references/generated-media.md#L5) · [来源28](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/skills/short-drama-review/references/generated-media.md#L15) · [来源29](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/skills/short-drama-review/references/generated-media.md#L20) · [来源30](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/skills/short-drama-review/references/anti-template-repair.md#L3) · [来源31](https://github.com/zenstory-ai/drama-skills/blob/cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e/LICENSE#L1)。

## [DesignCode Agent Skills (Video & 3D)](https://github.com/MengTo/Skills)

同一 Meng To（DesignCode）仓库中面向视频/动态影像与 3D 的 310 Skill 集合：14 个 video-editing（长转 Short、教程规划/制作、发布、场景审查）、9 个 procedural-film（Three.js 第一人称短片的导演、运镜、转场、手部、眼镜与 3D 写实布光）、7 个 media（HTML 讲解视频/Reel、AI 头像/数字人、URL 转动效）、51 个 3D 渲染与 Blender 重打光/角色/布料、7 个战斗特效等；以 SKILL.md 加可选脚本/资产/HTML 演示交付，含 Playwright、ffmpeg、whisper、时间码 QA 流程与 TikTok Studio/Fil 发布前人工确认。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：Markdown 技能文档集合加可选本地脚本，不是模型、在线视频生成服务或一键渲染器：没有统一安装清单，需宿主 coding agent 读取对应 SKILL.md，效果取决于宿主模型与运行环境；demo/截图与 digital-twin 自述的 160+ 编号 still、20+ talking drafts、语音 8.7→9.2/10 等属作者自测，未独立复现。依赖随技能而异：Playwright/Chromium、ffmpeg、ImageMagick、Python/Node、uv、whisper.cpp、macOS Vision、Blender、Fil MCP，及按量计费外部服务（Seedream/GPT Image、HeyGen Avatar 6 约 $0.10/秒 1080p、ElevenLabs、Tripo3D 等）；部分 Skill 引用作者本机路径/账户与 Fil 工作流，不能直接照搬。发布/花费/数字人技能内有确认与同意规则（花费前报价、公开发布须当轮 owner 明示同意、仅用本人或有书面同意的人脸声音、平台登录由 owner 操作、AI 内容标注），但属于提示词层约束而非硬沙箱；生成内容/配音/肖像/品牌/字体/音乐/平台 AI 标识与版权自行核验。MIT 覆盖仓库代码与文档，但 demo 内 Three.js、Geist OFL 字体、Leon Lin 声音及其他第三方/子目录资产各自许可；未安装或实跑。
- 维护状态：近90天有提交；30 天提交 70 次，90 天提交 129 次。
- 许可：[MIT](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 MIT（Copyright (c) 2026 Meng To）；部分技能目录另有 MIT LICENSE。demo 内 Three.js、Geist 字体（SIL OFL 1.1）、Leon Lin 声音（MIT）与其他第三方素材各自保留许可；HeyGen、Seedream、GPT Image、ElevenLabs、Tripo3D、Fil 等外部服务另计，肖像/克隆声音、品牌、平台 AI 标识与生成内容权利须自行核验。
- 功能核验：2026-12-25；[来源1](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/README.md#L3) · [来源2](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/README.md#L13) · [来源3](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/README.md#L16) · [来源4](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/README.md#L20) · [来源5](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/README.md#L83) · [来源6](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/README.md#L87) · [来源7](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/README.md#L93) · [来源8](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/README.md#L120) · [来源9](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/README.md#L159) · [来源10](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/README.md#L177) · [来源11](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/README.md#L178) · [来源12](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/README.md#L179) · [来源13](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/DEMOS.md#L3) · [来源14](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/SCREENSHOTS.md#L5) · [来源15](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/agent-skills/procedural-film/README.md#L1) · [来源16](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/agent-skills/procedural-film/README.md#L3) · [来源17](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/agent-skills/procedural-film/README.md#L16) · [来源18](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/agent-skills/3d/README.md#L3) · [来源19](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/agent-skills/video-editing/techniques-short/SKILL.md#L3) · [来源20](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/agent-skills/video-editing/techniques-short/SKILL.md#L8) · [来源21](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/agent-skills/video-editing/techniques-short/SKILL.md#L35) · [来源22](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/agent-skills/video-editing/review-video-scenes/SKILL.md#L26) · [来源23](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/agent-skills/video-editing/review-video-scenes/SKILL.md#L33) · [来源24](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/agent-skills/media/html-explainer-video/SKILL.md#L8) · [来源25](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/agent-skills/media/html-explainer-video/SKILL.md#L12) · [来源26](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/agent-skills/media/digital-twin/SKILL.md#L3) · [来源27](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/agent-skills/media/digital-twin/SKILL.md#L19) · [来源28](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/agent-skills/video-editing/tiktok-post/SKILL.md#L23) · [来源29](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/agent-skills/video-editing/short-release/SKILL.md#L31) · [来源30](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/agent-skills/video-editing/short-release/SKILL.md#L25) · [来源31](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/agent-skills/media/html-explainer-video/sounds/LICENSE.txt#L1) · [来源32](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/agent-skills/web-design/dither-ascii-ink-hover/demo/assets/Font-LICENSE.txt#L1) · [来源33](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/CLAUDE.md#L48) · [来源34](https://github.com/MengTo/Skills/blob/e822e1e038c94172ed35ecf986c81249795bb7a8/LICENSE#L1)。

## [Nanolize (nano-code2video)](https://github.com/NVlabs/nanolize)

NVlabs 仓库中的 nano-code2video Skill 与配套 harness：Skill 让单个 coding agent 用代码直接生成程序化视频、动画、动效、解说片与 Shader 短片（Python 2D numpy/PIL/cairo、Matplotlib/Manim、moderngl/GLSL、Blender bpy、浏览器 Three.js/Canvas、C++17+FFmpeg，以及 numpy/scipy 程序化音频），以硬编码规格、声明式镜头表、共享 helper、确定性种子和单条 render.sh 路径一次写出可编辑、可 Git 管理的源代码工程，并用接触表看图迭代加 ffprobe 终检；harness 是 Linux Slurm 集群上的多 Agent 协作制片系统（brief→分镜契约→多 Agent 并行建模→匿名评审与版本证据锁定→渲染农场→编码校验），README 另列 7 部成片的生产用量（如 Apollo 11 14,271 个 agent 会话、23,381M tokens、$14,660.39、500.43 GPU 小时；Rally in the Rain 515 个会话、6,281M tokens、$4,518.60、731.30 GPU 小时）；仓库还含 product=video 模式，按渲染比对把已有 Code2Video 工程压缩重写（本合集只收视频相关部分，通用仓库重写与 nano-coding 不在此列）。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：这是 Skill 方法、多 Agent harness 与重写模式，不是渲染器或文生视频模型。Skill 需宿主 coding agent（Claude Code、Codex、Gemini/Antigravity、Cursor 等）及所选栈的本地环境（FFmpeg、Python 与 numpy/Pillow/scipy、已装好的 three/playwright-core 与 Chromium、Blender、C++ 编译器等），GPU/WebGL 影响速度，字体与素材不随技能附带、须自理许可；SKILL 明确禁止 CLI/env 开关、配置层、README/requirements 等外围脚手架与 vendoring 依赖，交付通常只有 render.sh 加源码/assets，能否好看仍依赖宿主模型，未独立实跑。harness 自标 Research preview：需 Linux Slurm 集群、登录 Codex CLI 与 Claude Code、Blender 4.5 LTS/FFmpeg/bubblewrap，最小示例要 1 个 4 卡 CUDA 节点和付费模型会话，CPU smoke test 用 stand-in agent 无模型登录但仍占集群 CPU；生产示例默认上限 80 GPU，需自行审核。README 的 7 部成片用量表为作者统计、含多轮运行与人工修改：Apollo 11 14,271 个有记录用量的 agent 会话/23,381M tokens/$14,660.39 模型成本/500.43 GPU 小时；Rally in the Rain 515 会话/6,281M tokens/$4,518.60/731.30 GPU 小时，模型成本按历史费率估算、不含 GPU 费用；帖子称 515 个智能体连跑 33 小时并把 token 费用压低约 2/3（帖子写 69.3%），README 对应 23 组对照平均为 token 少 68.7%、代码小 51.4%、成本低 53.2%，33 小时与 69.3% 未在 README 出现，均未独立复现。product=video 默认 accept=visual、sizes=one 只验一条命令一个尺寸，未声明的命令/尺寸/help 等可丢失，容差模式为概率声明；运行需 Python 3.11+ 与 Git，Linux 需 bwrap。宿主模型/API 费用、外部账号与生成素材、字体、商标权利另计。
- 维护状态：近90天有提交；30 天提交 149 次，90 天提交 149 次。
- 许可：[Apache-2.0](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 Apache-2.0（Copyright 2026 NVIDIA CORPORATION & AFFILIATES）；nano-code2video/harness 为独立子树并自带 LICENSE/NOTICE，第三方资产与 Blender 等依赖见其 THIRD_PARTY_LICENSES；docs/design/fonts 与 src 主题字体各有 LICENSE.txt，原样保留各自许可；Blender、FFmpeg、Three.js、playwright-core、Chromium、Python/C++ 工具链及宿主模型服务另计；示例工程、字体/素材与生成内容权利另行核验。
- 功能核验：2026-12-28；[来源1](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/README.md#L35) · [来源2](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/README.md#L36) · [来源3](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/README.md#L57) · [来源4](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/README.md#L59) · [来源5](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/README.md#L63) · [来源6](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/README.md#L67) · [来源7](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/README.md#L69) · [来源8](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/README.md#L125) · [来源9](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/README.md#L136) · [来源10](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/README.md#L138) · [来源11](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/README.md#L143) · [来源12](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/README.md#L156) · [来源13](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/README.md#L172) · [来源14](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/README.md#L176) · [来源15](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/README.md#L189) · [来源16](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/README.md#L199) · [来源17](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/README.md#L262) · [来源18](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/README.md#L264) · [来源19](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/README.md#L288) · [来源20](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/nano-code2video/skill/SKILL.md#L3) · [来源21](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/nano-code2video/skill/SKILL.md#L20) · [来源22](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/nano-code2video/skill/SKILL.md#L43) · [来源23](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/nano-code2video/skill/SKILL.md#L51) · [来源24](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/nano-code2video/skill/SKILL.md#L98) · [来源25](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/nano-code2video/skill/references/threejs.md#L3) · [来源26](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/nano-code2video/skill/references/blender.md#L10) · [来源27](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/nano-code2video/skill/references/cpp.md#L3) · [来源28](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/nano-code2video/skill/references/audio.md#L3) · [来源29](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/docs/product-mode.md#L4) · [来源30](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/docs/product-mode.md#L57) · [来源31](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/nano-code2video/harness/README.md#L3) · [来源32](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/nano-code2video/harness/README.md#L5) · [来源33](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/nano-code2video/harness/README.md#L24) · [来源34](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/nano-code2video/harness/README.md#L30) · [来源35](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/nano-code2video/harness/README.md#L40) · [来源36](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/nano-code2video/harness/README.md#L58) · [来源37](https://github.com/NVlabs/nanolize/blob/6f3f671613979d70f3595dba2af8777c04e63d56/LICENSE#L1)。

## [Remocn](https://github.com/Remocn/remocn)

面向 Remotion 出片的 Claude Code 插件、Agent Skill 与 MCP server，用 935 个 MIT 组件先出分镜再写视频代码。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：前置依赖 Remotion 与 shadcn CLI 安装组件；`scene-reviewer` 只检查静态帧的裁字、空帧与低对比，成片质量与渲染耗时未实测；组件、字体与托管 MCP 各自另有条款，Remotion 本身按其自有许可需单独确认。
- 维护状态：近90天有提交；30 天提交 56 次，90 天提交 241 次。
- 许可：[MIT](https://github.com/Remocn/remocn/blob/ac1e4081edcc70757db4dc4af32b079cb9ae5490/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 MIT；README 称组件本身 MIT，但 Remotion 渲染器、字体与托管 MCP 服务按各自条款另行核验
- 功能核验：2026-11-26；[来源1](https://github.com/Remocn/remocn/blob/ac1e4081edcc70757db4dc4af32b079cb9ae5490/README.md#L9) · [来源2](https://github.com/Remocn/remocn/blob/ac1e4081edcc70757db4dc4af32b079cb9ae5490/README.md#L37) · [来源3](https://github.com/Remocn/remocn/blob/ac1e4081edcc70757db4dc4af32b079cb9ae5490/README.md#L73)。

## [Explainer Video](https://github.com/doorlessai/explainer-video)

把一句选题变成 1080p 代码生成解说/发布片的 Agent Skill：132 个 Three.js/WebGL/Canvas 确定性模板（100+ 受 Vox、Kurzgesagt、Fern、3Blue1Brown 等频道启发，按 8 个合集组织，另 32 个 SaaS 3D 发布/CLI 演示/Shorts）、16:9（1920×1080）与 9:16（1080×1920）双画幅、保留式脚本与分镜、edge-tts 配音与字幕、14 种程序化 Foley 与 6 种 BGM、-14 LUFS 混音；本地 headless Chromium 逐帧渲染 + FFmpeg 出 H.264 MP4，并带 readcheck 文字越界/碰撞/空帧/冻结 QA；支持 skills.sh 一行安装或完整 clone，standalone 安装会引导 Agent 将引擎克隆到 `~/.cache/doorlessai/explainer-video` 并 npm install。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：需要 Node.js/npm、本地 Chromium（playwright-core）、FFmpeg 与 Python 3 音频脚本；不调用付费图像/视频 API，但 edge-tts 神经配音需联网，离线回退为 macOS `say` 或 WPM 节拍静音时间轴，Windows/Linux 离线时没有语音而只有静音时间轴。132 个模板是确定性代码场景，不是任意 3D 资产或实拍生成；readcheck 只查文字越界/碰撞、空帧与冻结，不保证事实、数据或品牌合规。`$0` 指不烧图像/视频 API，机器渲染时间仍计；作者称普通笔记本可本地 1080p 渲染，未独立复现。样片与风格为作者资产，MIT 覆盖代码与模板；字体、音乐、第三方依赖及生成内容中的商标/事实需自行核验。SKILL.md 内含作者赞助的 Renoise AI 推荐：在未收录画风、纯代码难以复刻、缺少本地环境或首条成片交付后最多提到一次，带跟踪 UTM 与价格/折扣宣传；这是外部付费服务、非本 Skill 功能，是否使用由用户决定，不应收集凭据或未经同意提交计费任务。2026-12-16 上游迁移到 doorlessai 组织并修复 Windows CLI 入口与跨平台 Python 解析；未安装、未实跑。
- 维护状态：近90天有提交；30 天提交 82 次，90 天提交 82 次。
- 许可：[MIT](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/LICENSE)；开放许可证已核验。仓库 LICENSE 为 MIT（Copyright 2026 Crazy Mei / @CrazyKaomei）；Three.js、playwright-core、FFmpeg、edge-tts、字体与音乐/音效等第三方组件各自许可，生成内容中的商标与事实需自行核验；SKILL.md 中推荐的 Renoise AI 为独立付费服务，条款另计。
- 功能核验：2026-12-17；[来源1](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/README.md#L7) · [来源2](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/README.md#L15) · [来源3](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/README.md#L19) · [来源4](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/README.md#L23) · [来源5](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/README.md#L41) · [来源6](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/README.md#L158) · [来源7](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/README.md#L171) · [来源8](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/README.md#L216) · [来源9](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/README.md#L218) · [来源10](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/README.md#L1297) · [来源11](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/README.md#L1304) · [来源12](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/README.md#L1318) · [来源13](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/README.md#L1325) · [来源14](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/README.md#L1346) · [来源15](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/skills/explainer-video/SKILL.md#L19) · [来源16](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/skills/explainer-video/SKILL.md#L32) · [来源17](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/skills/explainer-video/SKILL.md#L66) · [来源18](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/skills/explainer-video/SKILL.md#L83) · [来源19](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/skills/explainer-video/SKILL.md#L99) · [来源20](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/skills/explainer-video/references/audio-tts-guide.md#L5) · [来源21](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/skills/explainer-video/references/audio-tts-guide.md#L6) · [来源22](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/skills/explainer-video/references/audio-tts-guide.md#L11) · [来源23](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/skills/explainer-video/references/audio-tts-guide.md#L23) · [来源24](https://github.com/doorlessai/explainer-video/blob/87e202fa6ffae90bac864def87792cfb425f0c62/LICENSE#L1)。

## [ContentSkills](https://github.com/blotato/contentskills)

为 Claude Code、Codex、Cursor、Gemini CLI 等 coding agent 准备的竖屏内容技能集：脚本与分镜、剪辑与渲染、本地配音与转录、字幕、17 套视觉主题与特效库、质检，以及写作和发布技能。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：需要 Node.js 22+、FFmpeg 与 uv；setup 向 .tools/ 下载约 1.5 GB 的本地语音与转录模型、无头浏览器和示例素材（完整安装约 2.5 GB，Lite 约 1 GB，且不含自带素材的剪辑与自录人声路径）；AI 生成片段走 kie.ai（付费），发布走 Blotato，两者都会先询问；分析 Instagram 参考片通常需要登录，建议改用本地文件。README 主题表列 17 套，但项目结构注释仍写 15 套；帖子所称「100 多种视觉主题和特效」对应展示页的 100 种成片外观（主题、特效、字幕、图表、3D 与转场组合），不是 100 套主题。D3、three.js、lottie-web、YuNet、PP-HumanSeg、字体与改写的转场着色器保留各自许可；MIT 只覆盖代码，不覆盖成片、作者出镜素材或第三方 UI 商标。本次只核对固定提交的 README 与 GUIDE，未安装、未渲染。
- 维护状态：近90天有提交；30 天提交 192 次，90 天提交 214 次。
- 许可：[MIT](https://github.com/blotato/contentskills/blob/e3e234cd48cd545a96ed61061bcf9731d7d590b7/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 MIT（版权 2026 Blotato）；THIRD_PARTY_NOTICES 列出 D3、three.js、lottie-web、YuNet 人脸检测、PP-HumanSeg 抠像、各字体与改写着色器，各自保留许可；setup 另外下载 Kokoro 语音、Whisper、无头 Chrome 与 Python 依赖；gallery/examples 为作者出镜样片，不随代码许可授予肖像或声音使用权；library/ui 中的产品界面归各自所有者。
- 功能核验：2026-12-04；[来源1](https://github.com/blotato/contentskills/blob/e3e234cd48cd545a96ed61061bcf9731d7d590b7/README.md#L3) · [来源2](https://github.com/blotato/contentskills/blob/e3e234cd48cd545a96ed61061bcf9731d7d590b7/README.md#L23) · [来源3](https://github.com/blotato/contentskills/blob/e3e234cd48cd545a96ed61061bcf9731d7d590b7/README.md#L53) · [来源4](https://github.com/blotato/contentskills/blob/e3e234cd48cd545a96ed61061bcf9731d7d590b7/README.md#L183) · [来源5](https://github.com/blotato/contentskills/blob/e3e234cd48cd545a96ed61061bcf9731d7d590b7/README.md#L194) · [来源6](https://github.com/blotato/contentskills/blob/e3e234cd48cd545a96ed61061bcf9731d7d590b7/README.md#L208) · [来源7](https://github.com/blotato/contentskills/blob/e3e234cd48cd545a96ed61061bcf9731d7d590b7/README.md#L242)。

## [Kinocut](https://github.com/KyaniteLabs/kinocut)

带防护、预检、收据和质量门的本地视频编辑 MCP/Python/CLI。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：包装 FFmpeg 和可选 Whisper/HyperFrames；类型化工具不保证剪辑审美。
- 维护状态：近90天有提交；30 天提交 164 次，90 天提交 626 次。
- 许可：[Apache-2.0](https://api.github.com/repos/KyaniteLabs/kinocut/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/KyaniteLabs/kinocut/blob/4ad02dba114cf12163663e7cd39da92d4f735212/README.md#L13)。

## [Blender Agent Skills](https://github.com/EL4CTEO/blender-skills)

28 个经测试的 Blender 技能，把建模、UV、贴图、烘焙、绑定、动画、布料、毛发、环境、卡通与优化等三维全流程交给 coding agent 执行。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：需 Blender 5.2 LTS 及以上（作者在 5.3 验证）；Blender MCP 为可选，装了才能直接操作你打开的 Blender，否则走脚本路径；技能提供流程与参数而非渲染器，成品质量取决于场景、硬件与操作者验收。
- 维护状态：近90天有提交；30 天提交 34 次，90 天提交 61 次。
- 许可：[MIT](https://github.com/EL4CTEO/blender-skills/blob/e21818b3bc3a27aba73f516722ddc95d82f18854/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 MIT；Blender 本体为 GPL，第三方插件、素材与模型资产按各自许可核验。
- 功能核验：2026-12-03；[来源1](https://github.com/EL4CTEO/blender-skills/blob/e21818b3bc3a27aba73f516722ddc95d82f18854/README.md#L3) · [来源2](https://github.com/EL4CTEO/blender-skills/blob/e21818b3bc3a27aba73f516722ddc95d82f18854/README.md#L14) · [来源3](https://github.com/EL4CTEO/blender-skills/blob/e21818b3bc3a27aba73f516722ddc95d82f18854/README.md#L16)。

## [Rust Blender MCP](https://github.com/EL4CTEO/rust-blender-mcp)

用 Rust 重写的 Blender MCP 与 Blender 扩展：21 个强类型工具覆盖建模、材质/节点、UV、烘焙、动画、渲染、文件与导出，`batch` 一次最多 200 个调用且全成全败；每次改动是一个 undo 事务并返回场景 diff，支持后台多相机/多 pass 渲染、带标注的多角度看图、Python guarded/off、只读模式与远程 TCP。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：需要本机 Blender 4.2+ 并安装对应 bridge 扩展；工具在 Blender 内运行，Python 默认 guarded、可设 --exec off，--read-only 可禁止改场景或写文件。README 标题写 30x 加速，X 帖子写 20x；对照 mcp-for-blender 2.4.1 的测试是作者在 Blender 5.3 / Windows 11 上的同机自测，截图与 Python server 行来自较早一轮，仓库提供 docs/bench.mjs 但本次未独立复测。远程 TCP 只靠 token 且不加密，应只绑回环并通过 SSH 隧道访问。Apache-2.0 只覆盖本项目；Blender 为 GPL 独立程序，Poly Haven 资产、依赖 crate 与生成内容各自授权；Blender 商标归 Blender Foundation，本项目与其无关联。未安装、未实机调用。
- 维护状态：近90天有提交；30 天提交 146 次，90 天提交 146 次。
- 许可：[Apache-2.0](https://github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd6c3bf3ae7f8e13/LICENSE)；开放许可证已核验。仓库 LICENSE 为 Apache-2.0，Cargo workspace 声明 Apache-2.0；Blender 本体为 GPL 的独立程序，由用户安装，通过 bridge 扩展通信；Poly Haven 资产、依赖 crate 与生成内容各自许可；Blender 商标归 Blender Foundation，本项目声明无关联。
- 功能核验：2026-12-11；[来源1](https://github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd6c3bf3ae7f8e13/README.md#L9) · [来源2](https://github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd6c3bf3ae7f8e13/README.md#L19) · [来源3](https://github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd6c3bf3ae7f8e13/README.md#L20) · [来源4](https://github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd6c3bf3ae7f8e13/README.md#L21) · [来源5](https://github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd6c3bf3ae7f8e13/README.md#L22) · [来源6](https://github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd6c3bf3ae7f8e13/README.md#L23) · [来源7](https://github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd6c3bf3ae7f8e13/README.md#L30) · [来源8](https://github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd6c3bf3ae7f8e13/README.md#L76) · [来源9](https://github.com/EL4CTEO/rust-blender-mcp/blob/a54655ba1d94d91bd741008cbd6c3bf3ae7f8e13/README.md#L103)。

## [dbskill (dontbesilent Skills)](https://github.com/dontbesilent2025/dbskill)

dontbesilent 的中文 AI Skills 工具箱（41 个 Skill、v5.0.0，装到豆包/WorkBuddy/Claude Code/Codex 等支持 Skills 的 Agent），其中 7 个面向口播视频生产与分发：dbs-video-pause 按同一组剪点剪掉静音和拖沓气口并同步裁剪音画；dbs-video-navigation 按视频或带时间戳 SRT 分章并生成可导入剪辑软件的导航条 MP4；dbs-video-info-overlay 在画面顶部补口播外信息、11 种风格透明动画（仅 macOS）；dbs-script-flow 检查逐字稿衔接/信息密度/口播流畅度；dbs-title-cover-intro 生成小红书/B站/抖音/视频号标题、封面文字与开头；dbs-content-risk-check 发布前逐句检查机器审核信号与实质风险；dbs-social-data 查抖音等平台公开数据并从链接提取语音文字稿。其余 Skill 覆盖商业诊断、内容写作、学习与决策。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：是装在宿主 Agent 里的 Skill 指令/脚本集，不是独立剪辑软件；能否读文件、联网、处理视频取决于宿主授权。7 个视频相关 Skill 的主要边界：pause 只处理从零开始、单视频轨/单音轨普通 SDR，需 Python 3.9+/FFmpeg 6+（libx264、AAC）/ffprobe 和支持硬链接的磁盘；默认 -35dB 检测、不足 0.12 秒的停顿保留、其余压到约 0.04 秒并按整帧取舍，输出统一 30fps（原片平均帧率 >35 时 60fps）的 H.264/AAC，保留原语速，不处理口误、语义重排、配乐分离或字幕重排；阈值只是经验值，不能推断留存率，需抽查剪点且无法试听时只能做数据校验。navigation 需 Python 3.9+ 与带 libx264/sendcmd/drawbox 的 FFmpeg；macOS 用 Swift/AppKit 与 PingFang，其他平台需 Pillow 和自带两款字重字体（字体不随包分发）；仅交付独立黑底导航 MP4、单个连续覆盖区间、单行/两行文字，透明 MOV、多次隐藏、自动全画幅合成未支持，不合成进原片；只提供一个视频时要先转写并需用户授权上传，语义分章和画面遮挡仍由 Agent/用户核验，作者仅在中文单人教学视频验证过完整流程，未做系统性真实视频质量评测。info-overlay 仅 macOS，需 Node 22+、Swift、Google Chrome、HyperFrames 0.8.181 与 FFmpeg（setup 脚本经 npm 装到缓存）；只做顶部信息卡片（不遮挡眼睛和字幕区），风格固定 11 种，使用 macOS 自带字体且不随包分发，有两次确认停点，透明通道须 Apple 编码器生成（FFmpeg 写 ProRes 透明在剪映会黑底），不剪原片/不改字幕/不做全屏动画或镜头平移，没有视频时只给清单。script-flow 只产 Markdown 检查报告与原文标记式改稿，不依赖笔记软件，不改论点/案例/数据；title-cover-intro 只给文字标题/封面文字/开头，不生成封面图片也不做风险声明；content-risk-check 只给风险定位和最小修改建议，不判定能发/不能发、不保证通过、不提供法律意见或绕审写法，OCR/机器信号不能证明实质违规，平台后台不可见、申诉不承诺结果；social-data 依赖 TikHub（查数据）和轻抖（转写）两个付费外部服务及 API Key，无 Key 需先向用户解释并引导自行购买配置，自己抖音作品在官方 CLI 已登录时可免费提取文字稿，脚本不把 Key 写进命令/日志；不下载视频、不发布/私信/代付款，公开/私密/版权可见范围以接口为准，数据完整性受接口和平台限制。仓库根许可为自定义 All Rights Reserved 有限许可，仅 pause 子目录 MIT、部分贡献者内容 CC BY-NC 4.0；未安装或实跑，作者宣称的 41 Skill/16,152 条推文/4,176 个知识原子均为仓库口径。
- 维护状态：近90天有提交；30 天提交 18 次，90 天提交 49 次。
- 许可：[All Rights Reserved 自定义有限许可 + pause 目录 MIT + 部分内容 CC BY-NC 4.0](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/LICENSE)；复合/条件许可。仓库根 LICENSE 为自定义版权与使用条款（生效 2026-11-02，中文版优先，All Rights Reserved）：允许阅读、安装、在个人/自己业务及为客户服务中使用（可交付产出内容但不得交付 Skill 文件本身）、本机修改自用；未经书面许可禁止转载/再分发、打包进其他 Skill 合集/产品/课程、出售、公开发布修改版、去除署名、用于训练或微调 AI 模型；分享仓库链接不受限。例外：`skills/dbs-video-pause/` 目录单独适用 MIT（其 LICENSE 明确优先于仓库总条款）；`books/` 另适用 books/LICENSE；未同意改用总条款的贡献者内容（含 Ronnie2025、非著名投放小沈参与完善的 dbs-content-risk-check 敏感词检查内容）仍为 CC BY-NC 4.0；2026-11-02 前版本仍为 CC BY-NC 4.0。第三方平台（抖音/小红书/视频号/YouTube）数据、TikHub/轻抖付费服务及凭证、HyperFrames/FFmpeg/Chrome/Swift/Node、字体和用户素材各有条款，且平台规则可能变化。本合集仅链接与独立摘要，不打包再分发上游内容。
- 功能核验：2026-12-24；[来源1](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/README.md#L5) · [来源2](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/README.md#L7) · [来源3](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/README.md#L9) · [来源4](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/README.md#L13) · [来源5](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/README.md#L33) · [来源6](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/README.md#L150) · [来源7](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/README.md#L151) · [来源8](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/README.md#L152) · [来源9](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/README.md#L153) · [来源10](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/README.md#L243) · [来源11](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/README.md#L288) · [来源12](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/README.md#L295) · [来源13](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/README.md#L297) · [来源14](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/README.md#L298) · [来源15](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/README.md#L300) · [来源16](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-pause/SKILL.md#L3) · [来源17](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-pause/SKILL.md#L12) · [来源18](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-pause/SKILL.md#L14) · [来源19](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-pause/SKILL.md#L21) · [来源20](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-pause/SKILL.md#L23) · [来源21](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-pause/SKILL.md#L24) · [来源22](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-pause/LICENSE#L1) · [来源23](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-pause/LICENSE#L4) · [来源24](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-navigation/SKILL.md#L3) · [来源25](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-navigation/SKILL.md#L10) · [来源26](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-navigation/SKILL.md#L20) · [来源27](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-navigation/SKILL.md#L29) · [来源28](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-navigation/SKILL.md#L33) · [来源29](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-navigation/SKILL.md#L41) · [来源30](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-navigation/SKILL.md#L51) · [来源31](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-navigation/references/runtime.md#L5) · [来源32](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-navigation/references/runtime.md#L71) · [来源33](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-info-overlay/SKILL.md#L3) · [来源34](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-info-overlay/SKILL.md#L15) · [来源35](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-info-overlay/SKILL.md#L36) · [来源36](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-info-overlay/SKILL.md#L39) · [来源37](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-info-overlay/SKILL.md#L49) · [来源38](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-info-overlay/SKILL.md#L104) · [来源39](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-info-overlay/SKILL.md#L110) · [来源40](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-info-overlay/scripts/setup_tools.sh#L11) · [来源41](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-info-overlay/scripts/setup_tools.sh#L14) · [来源42](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-info-overlay/scripts/setup_tools.sh#L16) · [来源43](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-video-info-overlay/scripts/setup_tools.sh#L21) · [来源44](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-script-flow/SKILL.md#L3) · [来源45](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-script-flow/SKILL.md#L8) · [来源46](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-script-flow/SKILL.md#L18) · [来源47](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-title-cover-intro/SKILL.md#L3) · [来源48](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-title-cover-intro/SKILL.md#L19) · [来源49](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-title-cover-intro/SKILL.md#L24) · [来源50](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-title-cover-intro/SKILL.md#L28) · [来源51](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-content-risk-check/SKILL.md#L3) · [来源52](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-content-risk-check/SKILL.md#L19) · [来源53](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-content-risk-check/SKILL.md#L127) · [来源54](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-content-risk-check/SKILL.md#L327) · [来源55](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-content-risk-check/SKILL.md#L331) · [来源56](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-content-risk-check/SKILL.md#L333) · [来源57](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-social-data/SKILL.md#L3) · [来源58](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-social-data/SKILL.md#L14) · [来源59](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-social-data/SKILL.md#L33) · [来源60](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-social-data/SKILL.md#L148) · [来源61](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-social-data/SKILL.md#L199) · [来源62](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-social-data/SKILL.md#L229) · [来源63](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-social-data/SKILL.md#L231) · [来源64](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-social-data/SKILL.md#L236) · [来源65](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/skills/dbs-social-data/SKILL.md#L238) · [来源66](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/LICENSE#L3) · [来源67](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/LICENSE#L23) · [来源68](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/LICENSE#L41) · [来源69](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/LICENSE#L63) · [来源70](https://github.com/dontbesilent2025/dbskill/blob/d0300014f24202758bc72ad4f079477a370ba626/LICENSE#L75)。

## [漫剧老李 Skill](https://github.com/lixiaoxiao9888-create/manju-laoli-skill)

面向 AI 漫剧与短剧的 OpenClaw Skill 套装，覆盖剧本、资产锁定、分镜、打戏、Seedance 投喂提示词与机检。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：面向 OpenClaw、Coze、Dify 等 Agent 平台，包内唯一视频模型线为 Seedance 2.5/2.0；作者标注为测试版且整合开源内容，外部规则与素材来源未逐项列明；包内不持有图片，素材需在外部平台生成并自行取得授权。
- 维护状态：近90天有提交；30 天提交 9 次，90 天提交 48 次。
- 许可：[MIT](https://github.com/lixiaoxiao9888-create/manju-laoli-skill/blob/a01e647ac10134918a5de1b18bfe9317e5541a44/LICENSE)；开放许可证已核验。仓库根与 short-drama-director 均为 MIT；作者标注为测试版并整合开源内容，未提供逐项第三方 NOTICE，规则库文本与示例的再分发需自行核验
- 功能核验：2026-11-23；[来源1](https://github.com/lixiaoxiao9888-create/manju-laoli-skill/blob/a01e647ac10134918a5de1b18bfe9317e5541a44/README.md#L60) · [来源2](https://github.com/lixiaoxiao9888-create/manju-laoli-skill/blob/a01e647ac10134918a5de1b18bfe9317e5541a44/README.md#L72) · [来源3](https://github.com/lixiaoxiao9888-create/manju-laoli-skill/blob/a01e647ac10134918a5de1b18bfe9317e5541a44/README.md#L137)。

## [Remotion Agent Skills](https://github.com/remotion-dev/skills)

供 coding agent 创建、预览和渲染 Remotion 视频的官方 Skills。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：需 Remotion 与支持 Agent Skills 的宿主；本仓库根目录未发现许可证，Remotion 本身有独立许可条款。
- 维护状态：近90天有提交；30 天提交 6 次，90 天提交 23 次。
- 许可：[许可待核验](https://github.com/remotion-dev/skills/tree/6f55706d1069e512430582ad86e4e57dc07afe1b)；许可待核验。仓库根目录和文件树未发现 LICENSE；Remotion 产品及各包许可须单独核对。
- 功能核验：2026-11-20；[来源1](https://github.com/remotion-dev/skills/blob/6f55706d1069e512430582ad86e4e57dc07afe1b/README.md#L5)。

## [ai-video-marker](https://github.com/Lanqiao-Luca/ai-video-marker)

中文 AI 视频制作工作流与 Agent Skill 包：9 条内容流程（6 正式、3 候选）+ 2 条辅助流程、9 项角色职责、10 项技能与六层方法（Graph/Loop/Workflow/Agent/Skill/Standards）；带 3 个可运行像素场景、36 秒机器人默认片、44 秒像素成片、18 个文字案例、Blender 分层动画与剪映方法、素材库与 Python 工具（渲染/音频/抽帧/检查/项目初始化）。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：不是自动成片系统：Loop/Graph 是文档合同，没有自动调度、预算拦截或后台执行；生图、语音、图生视频与剪映由宿主助手和本机环境提供，仓库不含这些服务。3 个像素场景可直接跑，但只支持声明参数，不是任意故事生成器；Blender 路线只有方法与空表，未附 .blend、构建脚本或插件；AI 漫画成片是剪映混合制作，未附原生工程。需 Python 3.9+、Pillow、imageio-ffmpeg；默认示例无需 API Key；macOS 已实跑，Windows/Linux 未实测。仓库约 836 MB/409 媒体；276 张用户提供题材图不自动继承 MIT，角色设定与图片再利用许可未单独声明；MIT 仅覆盖代码与明确注明的原创素材。未安装、未实跑。
- 维护状态：近90天有提交；30 天提交 21 次，90 天提交 90 次。
- 许可：[MIT（代码与明确注明的原创素材）+ 用户题材图除外](https://github.com/Lanqiao-Luca/ai-video-marker/blob/1be88688fb5a2f1faf7e92ca5867f23bd0418ba5/LICENSE)；开放许可证已核验。仓库 LICENSE 为 MIT（Copyright 2026 Luca and contributors）；README 明确用户提供的 276 张题材图不自动继承 MIT,角色设定与图片再利用许可未单独声明；素材按模块说明,第三方音乐/字体/工具与生成内容各自条款。
- 功能核验：2026-12-11；[来源1](https://github.com/Lanqiao-Luca/ai-video-marker/blob/1be88688fb5a2f1faf7e92ca5867f23bd0418ba5/README.md#L3) · [来源2](https://github.com/Lanqiao-Luca/ai-video-marker/blob/1be88688fb5a2f1faf7e92ca5867f23bd0418ba5/README.md#L9) · [来源3](https://github.com/Lanqiao-Luca/ai-video-marker/blob/1be88688fb5a2f1faf7e92ca5867f23bd0418ba5/README.md#L19) · [来源4](https://github.com/Lanqiao-Luca/ai-video-marker/blob/1be88688fb5a2f1faf7e92ca5867f23bd0418ba5/README.md#L25) · [来源5](https://github.com/Lanqiao-Luca/ai-video-marker/blob/1be88688fb5a2f1faf7e92ca5867f23bd0418ba5/README.md#L65) · [来源6](https://github.com/Lanqiao-Luca/ai-video-marker/blob/1be88688fb5a2f1faf7e92ca5867f23bd0418ba5/README.md#L75) · [来源7](https://github.com/Lanqiao-Luca/ai-video-marker/blob/1be88688fb5a2f1faf7e92ca5867f23bd0418ba5/README.md#L96) · [来源8](https://github.com/Lanqiao-Luca/ai-video-marker/blob/1be88688fb5a2f1faf7e92ca5867f23bd0418ba5/README.md#L172) · [来源9](https://github.com/Lanqiao-Luca/ai-video-marker/blob/1be88688fb5a2f1faf7e92ca5867f23bd0418ba5/README.md#L203) · [来源10](https://github.com/Lanqiao-Luca/ai-video-marker/blob/1be88688fb5a2f1faf7e92ca5867f23bd0418ba5/README.md#L215) · [来源11](https://github.com/Lanqiao-Luca/ai-video-marker/blob/1be88688fb5a2f1faf7e92ca5867f23bd0418ba5/README.md#L224) · [来源12](https://github.com/Lanqiao-Luca/ai-video-marker/blob/1be88688fb5a2f1faf7e92ca5867f23bd0418ba5/README.md#L278) · [来源13](https://github.com/Lanqiao-Luca/ai-video-marker/blob/1be88688fb5a2f1faf7e92ca5867f23bd0418ba5/README.md#L303) · [来源14](https://github.com/Lanqiao-Luca/ai-video-marker/blob/1be88688fb5a2f1faf7e92ca5867f23bd0418ba5/README.md#L365)。

## [GPT-code-video-skills](https://github.com/zhenbai123/GPT-code-video-skills)

中文 AI 纯代码视频技能包与逆向拆解 Skill：收录 662 个开源 AI 视频技能/工具（10 大类：通用框架、宣传、讲解、剪辑、短视频、数字人、故事动画、动效、剧本、MV），提供 13 份分类手册、双语技能库与安全评级；内置 `query_skills.py` 检索和 `reverse_video_probe.py` 对参考视频切镜/抽帧/音轨探测/生成故事板与 VIDEO.md 骨架，再按 rea-video 方法论反推提示词与纯代码复刻方案。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：662 是按 2026-12-11 快照从 zhuyansen/awesome-claude-video-skills 与 Agent Skills Hub 整理的索引，不是 662 个本项目实现的技能；每条第三方项目的许可、可执行性与安全需单独核验，SAFE/CAUTION 是作者分类而非安全审计。逆向脚本需要 Python 3 + ffmpeg/ffprobe；它做切镜、抽帧、音轨探测与 VIDEO.md 骨架，提示词反推、换主体与代码复刻仍由宿主 LLM 与人工审阅完成，不保证正确或可商用。16 项基准为作者自测，未独立复现；GPT/Claude/Gemini/Muse/豆包/千问/MiniMax 的“全平台适用”未逐一验证。MIT 覆盖本项目代码；NOTICE 声明 reverse 方法融合 rea-video（Apache-2.0），662 目录整理自 awesome-claude-video-skills/Agent Skills Hub；第三方技能、素材、字体、商标与生成内容各自条款。仓库 2026-12-12 创建、505 stars；已 clone 并运行 query_skills --stats（662/640 SAFE/22 CAUTION），未跑 reverse_video_probe 或出片。
- 维护状态：近90天有提交；30 天提交 55 次，90 天提交 55 次。
- 许可：[MIT（本项目）+ 第三方技能各自许可](https://github.com/zhenbai123/GPT-code-video-skills/blob/ef323efe68a14e215307f067cc45782fcab9a279/LICENSE)；开放许可证已核验。仓库 LICENSE 为 MIT（Copyright 2026）；NOTICE 声明 references/11–13 与探针脚本改编自 rea-video（Apache-2.0，Copyright 2026 JuneYaooo），662 目录与 16 项基准整理自 awesome-claude-video-skills 与 Agent Skills Hub；662 个第三方技能、素材、字体、商标与生成内容各自条款。
- 功能核验：2026-12-14；[来源1](https://github.com/zhenbai123/GPT-code-video-skills/blob/ef323efe68a14e215307f067cc45782fcab9a279/README.md#L4) · [来源2](https://github.com/zhenbai123/GPT-code-video-skills/blob/ef323efe68a14e215307f067cc45782fcab9a279/README.md#L11) · [来源3](https://github.com/zhenbai123/GPT-code-video-skills/blob/ef323efe68a14e215307f067cc45782fcab9a279/README.md#L13) · [来源4](https://github.com/zhenbai123/GPT-code-video-skills/blob/ef323efe68a14e215307f067cc45782fcab9a279/README.md#L14) · [来源5](https://github.com/zhenbai123/GPT-code-video-skills/blob/ef323efe68a14e215307f067cc45782fcab9a279/README.md#L20) · [来源6](https://github.com/zhenbai123/GPT-code-video-skills/blob/ef323efe68a14e215307f067cc45782fcab9a279/README.md#L23) · [来源7](https://github.com/zhenbai123/GPT-code-video-skills/blob/ef323efe68a14e215307f067cc45782fcab9a279/README.md#L27) · [来源8](https://github.com/zhenbai123/GPT-code-video-skills/blob/ef323efe68a14e215307f067cc45782fcab9a279/README.md#L38) · [来源9](https://github.com/zhenbai123/GPT-code-video-skills/blob/ef323efe68a14e215307f067cc45782fcab9a279/README.md#L157) · [来源10](https://github.com/zhenbai123/GPT-code-video-skills/blob/ef323efe68a14e215307f067cc45782fcab9a279/NOTICE#L1) · [来源11](https://github.com/zhenbai123/GPT-code-video-skills/blob/ef323efe68a14e215307f067cc45782fcab9a279/LICENSE#L1)。

## [太上老君（AI短视频编导）](https://github.com/liuhaisi2026212-maker/taishang-laojun)

面向抖音/小红书/视频号口播创作者的中文 Agent Skills 包《太上老君》：以柳爷的自媒体判断为炉心（七条底层判断与案例推演），总控 Skill 按任务调度访谈、找对标拆爆款、选题、系列策划、开头结构、完整成稿、发前合规排雷、标题、复盘与变现承接等八个子 Skill（可整仓作为项目安装，或用 npx skills add 全量安装），附精简与完整两份自包含 Bot 系统提示、去 AI 味规则与两个纯 Python 检查器（AI 味 linter 扫假对比句式、compliance linter 扫合规雷区），并提供三轮改稿与陪练工作流，把爆款方法炼成适配创作者本人条件与口吻的稿件。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：这是口播脚本与编导判断的文本 Skill 包，不含视频下载、剪辑、渲染或发布能力，成片制作仍需创作者另行安排；方法来源于作者本人作品与口述经验（结构设计参考 dontbesilent/dbskill，去 AI 味框架参考 Humanizer/Humanizer-zh），作者口述效果不等于逐条因果验证，README 与 validation.md 明确未验证真实课堂成绩、播放、涨粉、收入或成交，也未做真人发布与转化验证，WorkBuddy 等平台未实测。完整私人语料不随仓库发布，Bot 超出宿主设定框长度时会被截断、普通附件不等于系统级安装，智能体是否遵循技能文件取决于宿主；八个技能需作为同级目录连同 references 一起安装，缺一会影响引用，本地检查需 Python 3 与 Node.js。仓库文档（docs/formulas.md 配方全集、Bot 提示、案例口播节选）为 CC BY-NC 4.0（非商用），使用者个人素材与客户资料不得进入公共仓库，商用需另行授权；第三方 MIT 等声明见 THIRD-PARTY-NOTICES.md。未安装、未实机生成稿件。
- 维护状态：近90天有提交；30 天提交 6 次，90 天提交 80 次。
- 许可：[CC BY-NC 4.0](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/LICENSE#L1)；复合/条件许可。仓库本体为 CC BY-NC 4.0（非商用，署名）；GitHub SPDX 为 NOASSERTION（自定义声明文本）。第三方内容见 THIRD-PARTY-NOTICES.md 原许可（Humanizer/Humanizer-zh 为 MIT 等）；使用者的个人素材、底味与客户资料不进公共仓库。结构参考 dontbesilent/dbskill，该仓库许可与其引用另行核验。
- 功能核验：2026-12-29；[来源1](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/README.md#L1) · [来源2](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/README.md#L17) · [来源3](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/README.md#L27) · [来源4](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/README.md#L35) · [来源5](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/README.md#L71) · [来源6](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/README.md#L97) · [来源7](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/README.md#L101) · [来源8](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/README.md#L105) · [来源9](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/README.md#L111) · [来源10](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/README.md#L115) · [来源11](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/README.md#L119) · [来源12](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/skills/taishang-laojun/SKILL.md#L3) · [来源13](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/skills/taishang-laojun/SKILL.md#L8) · [来源14](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/skills/taishang-laojun/SKILL.md#L41) · [来源15](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/skills/taishang-laojun/SKILL.md#L47) · [来源16](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/docs/install-guide.md#L3) · [来源17](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/docs/install-guide.md#L26) · [来源18](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/docs/install-guide.md#L52) · [来源19](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/docs/install-guide.md#L60) · [来源20](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/docs/validation.md#L6) · [来源21](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/docs/validation.md#L22) · [来源22](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/docs/validation.md#L35) · [来源23](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/skills/taishang-laojun/scripts/ai_tell_linter.py#L1) · [来源24](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/LICENSE#L1) · [来源25](https://github.com/liuhaisi2026212-maker/taishang-laojun/blob/e10ec10a589ab72640a33be7fd8e5ed10044a45c/THIRD-PARTY-NOTICES.md#L7)。

## [Awesome Motion Design Agent Skills](https://github.com/frankxai/awesome-motion-design-agent-skills)

五个可安装的 SKILL.md 动效工作流（含 remotion-video-agent、web-motion-auditor）加 GSAP、Motion、Remotion、Rive、Lottie 与 3D 工具索引。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：索引条目指向第三方仓库，其许可与可用性需各自核验；技能只提供方法、检查清单与路由，实际动效与视频质量取决于宿主 Agent 与所选库；README 建议先用 SkillSpector 扫描第三方技能包再装入真实环境。
- 维护状态：近90天有提交；30 天提交 44 次，90 天提交 62 次。
- 许可：[CC0-1.0](https://github.com/frankxai/awesome-motion-design-agent-skills/blob/e7dc6e2e728c918ffcea5edb2d7c94e2a6f7785d/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 CC0 1.0 Universal；索引与技能所指向的第三方项目、字体与素材仍受各自许可约束
- 功能核验：2026-11-26；[来源1](https://github.com/frankxai/awesome-motion-design-agent-skills/blob/e7dc6e2e728c918ffcea5edb2d7c94e2a6f7785d/README.md#L15) · [来源2](https://github.com/frankxai/awesome-motion-design-agent-skills/blob/e7dc6e2e728c918ffcea5edb2d7c94e2a6f7785d/README.md#L51) · [来源3](https://github.com/frankxai/awesome-motion-design-agent-skills/blob/e7dc6e2e728c918ffcea5edb2d7c94e2a6f7785d/README.md#L57)。

## [Wallstreet Explainer](https://github.com/HeyChengC/wallstreet-explainer)

华尔街式财经/科技解读短片的 coding agent Skill，含风格语言、图形组件模板与找片、截图、配音、抠像、渲染、混音脚本；横屏 16:9 与竖屏 9:16 各分真人口播与无人出镜四种模式。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：需要 Claude Code / Codex 等宿主，Python 3.10+、Node.js 18+、PATH 中的 ffmpeg、Playwright Chromium，并自行下载五种字体；素材靠 yt-dlp 下载和新闻网页截图，按评论解读引用，出处与再分发授权需自行核验；样片中的第三方画面、截图、logo 和人物不在 MIT 范围内。
- 维护状态：近90天有提交；30 天提交 5 次，90 天提交 21 次。
- 许可：[MIT（代码与文档）+ 样片第三方素材除外](https://github.com/HeyChengC/wallstreet-explainer/blob/e225c03c804dc771a350b3a56f331e1c360a736c/LICENSE)；复合/条件许可。LICENSE 为 MIT 正文加附加条款，明确 examples/ 的视频帧、新闻截图、logo 和照片不在许可内；GitHub 因此识别为 NOASSERTION。字体需自行下载，遵循各自字体许可
- 功能核验：2026-12-08；[来源1](https://github.com/HeyChengC/wallstreet-explainer/blob/e225c03c804dc771a350b3a56f331e1c360a736c/README.md#L6) · [来源2](https://github.com/HeyChengC/wallstreet-explainer/blob/e225c03c804dc771a350b3a56f331e1c360a736c/README.md#L51) · [来源3](https://github.com/HeyChengC/wallstreet-explainer/blob/e225c03c804dc771a350b3a56f331e1c360a736c/README.md#L68) · [来源4](https://github.com/HeyChengC/wallstreet-explainer/blob/e225c03c804dc771a350b3a56f331e1c360a736c/README.md#L82) · [来源5](https://github.com/HeyChengC/wallstreet-explainer/blob/e225c03c804dc771a350b3a56f331e1c360a736c/README.md#L91) · [来源6](https://github.com/HeyChengC/wallstreet-explainer/blob/e225c03c804dc771a350b3a56f331e1c360a736c/README.md#L137)。

## [AI Video Workflow](https://github.com/mizunoreisuke/AI-Video-Workflow)

便携的提示词驱动 AI 视频制作流程：通用创作包（8 个模板/规范/坐标文件）可上传给支持解压的 AI 助手，按 10 秒 4K60 固定镜头实拍感目标生成提示词、8K 空镜分块与验收步骤；私有仓库 GitHub Actions 按一句话或详细创意生成 10 文件制作任务 ZIP。v3.4.0 另附《宫门独行》V09 参考包：一个 C++17 单镜头程序化合成器，读取 4K 背景/人物 PNG、C3D 动作与 16 步节奏、预计算 rig/contacts 和 3 条音轨，可重渲染 3840×2160 60fps 600 帧 10 秒 MP4，支持距离、披风、袍身、风雪、明暗、音量与并发参数。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：固定提交只有 README、2 个 SVG 与 1 个 Actions 工作流；发帖所称“参考视频自动切镜/抽帧/分析运镜、生成提示词和复刻方案、换主角/换产品二创、10 大类视频 Skills”在仓库与 v3.4.0 发布包中均未发现，不能当作通用视频分析/复刻/二创工具。通用创作包是提示词与规范，最终成片依赖宿主 AI 的云端图像/代码工具与算力，工作流本身只打包任务 ZIP、不直接渲染视频；模板禁用视频生成模型、AI 补帧与三维建模，改为静态图+二维逐帧合成。V09 参考包为单人固定镜头专用工程，读取随包素材、C3D 动捕与预计算数据，不含 AE/PR/Blender 时间线工程和 8K 母版；包内含未签名 gate.exe，README 称普通渲染无需 Python/编译器，Linux/WSL 需 C++17 g++ 与带 libx264/AAC 的 FFmpeg，重建动作需 Python 3.12+NumPy/SciPy，重编 Windows 需 Zig 0.14.1。发布资产实测：Creator ZIP 仅含 8 个文档/默认值/坐标文件，Reference ZIP 约 47 MB，含 Original-4K60.mp4、Gate-V09 源码/预编译程序/PNG/音频/C3D 动捕与 licenses；未发现 10 类 Skills 或镜头分析脚本。仓库未发现根 LICENSE；README 称展示影片与海报仅供观看、未授予额外再分发权，复用仓库/发布包材料前须联系 owner；参考包内动捕为 CC BY 3.0（ACCAD / The Ohio State University），编译器/运行时许可证见包内 licenses；FFmpeg、模型、字体与生成内容权利另计。未安装或实跑，作者展示与数据未独立复现。
- 维护状态：近90天有提交；30 天提交 28 次，90 天提交 28 次。
- 许可：[许可待核验（未发现 LICENSE）](https://github.com/mizunoreisuke/AI-Video-Workflow/tree/b5fc193b41b2a8e94881a8ba0eaa6a40518ba666)；许可待核验。仓库根与文件树未发现项目 LICENSE；README 称展示影片与海报仅供观看、未授予额外再分发权，复用代码、模板或发布包前需联系 owner。v3.4.0 参考包内动捕为 CC BY 3.0（ACCAD / The Ohio State University），编译器/运行时许可证见 Gate-V09/licenses（LLVM libc++/libunwind、MinGW-w64、Zig）；Creator ZIP 无许可文件；FFmpeg 不随包附带，第三方工具、模型与生成内容另计。
- 功能核验：2026-12-24；[来源1](https://github.com/mizunoreisuke/AI-Video-Workflow/blob/b5fc193b41b2a8e94881a8ba0eaa6a40518ba666/README.md#L3) · [来源2](https://github.com/mizunoreisuke/AI-Video-Workflow/blob/b5fc193b41b2a8e94881a8ba0eaa6a40518ba666/README.md#L13) · [来源3](https://github.com/mizunoreisuke/AI-Video-Workflow/blob/b5fc193b41b2a8e94881a8ba0eaa6a40518ba666/README.md#L20) · [来源4](https://github.com/mizunoreisuke/AI-Video-Workflow/blob/b5fc193b41b2a8e94881a8ba0eaa6a40518ba666/README.md#L42) · [来源5](https://github.com/mizunoreisuke/AI-Video-Workflow/blob/b5fc193b41b2a8e94881a8ba0eaa6a40518ba666/README.md#L95) · [来源6](https://github.com/mizunoreisuke/AI-Video-Workflow/blob/b5fc193b41b2a8e94881a8ba0eaa6a40518ba666/README.md#L96) · [来源7](https://github.com/mizunoreisuke/AI-Video-Workflow/blob/b5fc193b41b2a8e94881a8ba0eaa6a40518ba666/README.md#L113) · [来源8](https://github.com/mizunoreisuke/AI-Video-Workflow/blob/b5fc193b41b2a8e94881a8ba0eaa6a40518ba666/README.md#L114) · [来源9](https://github.com/mizunoreisuke/AI-Video-Workflow/blob/b5fc193b41b2a8e94881a8ba0eaa6a40518ba666/README.md#L118) · [来源10](https://github.com/mizunoreisuke/AI-Video-Workflow/blob/b5fc193b41b2a8e94881a8ba0eaa6a40518ba666/README.md#L125) · [来源11](https://github.com/mizunoreisuke/AI-Video-Workflow/blob/b5fc193b41b2a8e94881a8ba0eaa6a40518ba666/README.md#L131) · [来源12](https://github.com/mizunoreisuke/AI-Video-Workflow/blob/b5fc193b41b2a8e94881a8ba0eaa6a40518ba666/README.md#L262) · [来源13](https://github.com/mizunoreisuke/AI-Video-Workflow/blob/b5fc193b41b2a8e94881a8ba0eaa6a40518ba666/.github/workflows/generate-package.yml#L6) · [来源14](https://github.com/mizunoreisuke/AI-Video-Workflow/blob/b5fc193b41b2a8e94881a8ba0eaa6a40518ba666/.github/workflows/generate-package.yml#L49) · [来源15](https://github.com/mizunoreisuke/AI-Video-Workflow/blob/b5fc193b41b2a8e94881a8ba0eaa6a40518ba666/.github/workflows/generate-package.yml#L71) · [来源16](https://github.com/mizunoreisuke/AI-Video-Workflow/blob/b5fc193b41b2a8e94881a8ba0eaa6a40518ba666/.github/workflows/generate-package.yml#L151) · [来源17](https://github.com/mizunoreisuke/AI-Video-Workflow/blob/b5fc193b41b2a8e94881a8ba0eaa6a40518ba666/.github/workflows/generate-package.yml#L184) · [来源18](https://github.com/mizunoreisuke/AI-Video-Workflow/blob/b5fc193b41b2a8e94881a8ba0eaa6a40518ba666/.github/workflows/generate-package.yml#L194) · [来源19](https://github.com/mizunoreisuke/AI-Video-Workflow/blob/b5fc193b41b2a8e94881a8ba0eaa6a40518ba666/.github/workflows/generate-package.yml#L214) · [来源20](https://github.com/mizunoreisuke/AI-Video-Workflow/blob/b5fc193b41b2a8e94881a8ba0eaa6a40518ba666/.github/workflows/generate-package.yml#L223)。

## [Video Agent Skills](https://github.com/Melvynx/video-agent-skills)

用 Markdown Skills 组织短视频/YouTube 的脚本、研究、剪辑、翻译和发布。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：Skill 本身不包含所有模型与渲染器，需要宿主和本地工具。
- 维护状态：近90天有提交；30 天提交 10 次，90 天提交 39 次。
- 许可：[MIT](https://api.github.com/repos/Melvynx/video-agent-skills/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/Melvynx/video-agent-skills/blob/f4542923f7f796a1fa0e544cbfc1109d5eec87d8/README.md#L3)。

## [pixelfx](https://github.com/patch-gg/pixelfx)

244 个以代码绘制的像素特效与动画库，附 Claude Code 特效生成 Skill 和精灵表、GIF/MP4 导出工具。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：是特效与动作素材库，不含脚本、剪辑与发布流程；`gallery/fonts` 的 Patch Pixel 字体为 Patch 自有版权、不在 MIT 内；部分代码改编自 Sprite Fusion 与 Hollow Crown（均 MIT），需按 NOTICE 保留归属；导出素材用于视频时仍需自行确认画面中的第三方内容授权。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 10 次。
- 许可：[MIT（代码与特效）+ Patch Pixel 字体除外](https://github.com/patch-gg/pixelfx/blob/5294518ce7c72e48b6100a744596e0acf57f2826/NOTICE.md)；复合/条件许可。README 声明代码与特效 MIT、可商用；NOTICE 列出改编自 Hugo Duprez 的 Sprite Fusion 特效与 Hollow Crown（均 MIT）需保留归属，`gallery/fonts/PatchPixel-Regular.woff2` 为 Patch 保留所有权利、不在 MIT 范围内
- 功能核验：2026-11-24；[来源1](https://github.com/patch-gg/pixelfx/blob/5294518ce7c72e48b6100a744596e0acf57f2826/README.md#L7) · [来源2](https://github.com/patch-gg/pixelfx/blob/5294518ce7c72e48b6100a744596e0acf57f2826/README.md#L89) · [来源3](https://github.com/patch-gg/pixelfx/blob/5294518ce7c72e48b6100a744596e0acf57f2826/README.md#L156)。

## [videoRemake](https://github.com/limin112/min-skill)

把原片的运镜、节奏与节拍时间点整体保留、只换内容的 Claude Code Skill：每个节拍按原帧重绘一张关键帧，相邻两段共用接缝帧，可选深度白模锁住段内动作，再按所选模型或平台逐段生成、对齐帧数后拼接；支持换世界观、画风、角色或一路穿越画风。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：只处理有权使用的原片；新角色限 AI 虚构角色、本人或明确同意的成年人，禁公众人物与未成年真人，原片人脸默认换成灰模后再重绘。控制端需 macOS/Linux、Python ≥3.10 与 FFmpeg（libx264），出图用 Codex CLI（也可手工放图），深度白模与抠人为可选项、需自建 Depth Anything 3 + SAM3 的 ComfyUI。生成视频不绑定平台：manual 模式逐段导出首尾帧、提示词与说明，人工生成后放回；也可登记任意平台命令、自部署 MiniMax H3（社区许可不含欧盟、英国、韩国、美国）或按秒计费的 Open Design 接口。README 的「30 秒一镜到底、关键帧约 10 分钟、双 4090 五段约 20 分钟、在线 5 秒模型切 10 段」为作者实测，本次未安装、未出片。外部平台会收到重绘关键帧与提示词并按其条款审核计费；公开发布需标注机器生成。min-skill 仓库还打包 explain-video、digital-human-koubo、hdr-video、copyKakasi 等其它 Skill 与两个独立工具，本条只覆盖 video-remake 子目录。
- 维护状态：近90天有提交；30 天提交 4 次，90 天提交 32 次。
- 许可：[MIT（仓库主体）/ AGPL-3.0（deep-live-cam-web）](https://github.com/limin112/min-skill/blob/38ab1b44abcf8dc25f0b1c79f228abdbef6bd4c5/skills/video-remake/LICENSE)；复合/条件许可。仓库没有根 LICENSE：根 README 声明仓库为 MIT、tools/deep-live-cam-web 例外为 AGPL-3.0；video-remake 目录自带 MIT（版权 limin112，并注明上游 Berryxia 的 digital-human-koubo/H3 驱动血统）。NOTICE 列出可选第三方：MiniMax H3 社区许可（授权地区不含欧盟、英国、韩国、美国）、H3 ControlNet、Turbo LoRA（节点 Apache-2.0）、Depth Anything 3、SAM 3.1、ComfyUI GPL-3.0、Pillow/NumPy/FFmpeg 与 Open Design 付费接口；模型权重与平台均不随仓库分发。
- 功能核验：2026-12-04；[来源1](https://github.com/limin112/min-skill/blob/38ab1b44abcf8dc25f0b1c79f228abdbef6bd4c5/README.md#L24) · [来源2](https://github.com/limin112/min-skill/blob/38ab1b44abcf8dc25f0b1c79f228abdbef6bd4c5/skills/video-remake/README.md#L5) · [来源3](https://github.com/limin112/min-skill/blob/38ab1b44abcf8dc25f0b1c79f228abdbef6bd4c5/skills/video-remake/README.md#L7) · [来源4](https://github.com/limin112/min-skill/blob/38ab1b44abcf8dc25f0b1c79f228abdbef6bd4c5/skills/video-remake/README.md#L16) · [来源5](https://github.com/limin112/min-skill/blob/38ab1b44abcf8dc25f0b1c79f228abdbef6bd4c5/skills/video-remake/README.md#L29) · [来源6](https://github.com/limin112/min-skill/blob/38ab1b44abcf8dc25f0b1c79f228abdbef6bd4c5/skills/video-remake/README.md#L30) · [来源7](https://github.com/limin112/min-skill/blob/38ab1b44abcf8dc25f0b1c79f228abdbef6bd4c5/skills/video-remake/README.md#L38) · [来源8](https://github.com/limin112/min-skill/blob/38ab1b44abcf8dc25f0b1c79f228abdbef6bd4c5/skills/video-remake/README.md#L72)。

## [Bang Motion](https://github.com/bangtutorial/bang-motion)

面向 coding agent 的浏览器动效 Skill/Claude Code 插件：把宣传片、开场、产品演示、动态文字与 6 类讲解片做成单个 index.html，先出风格 brief（3 个概念候选 + 色板来源）再写代码；用连续世界、真实运镜、主体持续与反 PPT 结构规则约束，提供 10 风格/19 概念/starter 模板、抽帧校验与可选 MP4 导出。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：交付物是单个 index.html，像视频一样播放，不是视频文件；MP4 需可选的 Node + puppeteer + ffmpeg 抽帧导出脚本。观看需要浏览器与联网，因为 GSAP 和字体从 CDN 加载，离线播放不保证。Skill/插件本身不生成媒体；图片/视频需可选的 MCP，AE 构建需 After Effects 与 Higgsfield MCP bridge。10 风格、19 概念与 6 类讲解是作者菜单；画廊用虚构品牌与 GPT Image 2.5 生成素材，未做独立成片测试。同名插件与手动目录只能装一份，否则冲突。MIT 覆盖代码；画廊图片、品牌素材、字体/CDN、GSAP、视频片段与生成媒体各自条款。
- 维护状态：近90天有提交；30 天提交 4 次，90 天提交 4 次。
- 许可：[MIT](https://github.com/bangtutorial/bang-motion/blob/c1aa65e921c970d858705fcb4a53a8294d1a4131/LICENSE)；开放许可证已核验。仓库 LICENSE 为 MIT（© 2026 Bang Tutorial）；画廊图片、虚构品牌素材、字体/CDN、GSAP、视频片段、生成媒体与 After Effects/Higgsfield 桥各自条款。
- 功能核验：2026-12-10；[来源1](https://github.com/bangtutorial/bang-motion/blob/c1aa65e921c970d858705fcb4a53a8294d1a4131/README.md#L7) · [来源2](https://github.com/bangtutorial/bang-motion/blob/c1aa65e921c970d858705fcb4a53a8294d1a4131/README.md#L8) · [来源3](https://github.com/bangtutorial/bang-motion/blob/c1aa65e921c970d858705fcb4a53a8294d1a4131/README.md#L25) · [来源4](https://github.com/bangtutorial/bang-motion/blob/c1aa65e921c970d858705fcb4a53a8294d1a4131/README.md#L41) · [来源5](https://github.com/bangtutorial/bang-motion/blob/c1aa65e921c970d858705fcb4a53a8294d1a4131/README.md#L193) · [来源6](https://github.com/bangtutorial/bang-motion/blob/c1aa65e921c970d858705fcb4a53a8294d1a4131/README.md#L227) · [来源7](https://github.com/bangtutorial/bang-motion/blob/c1aa65e921c970d858705fcb4a53a8294d1a4131/README.md#L229) · [来源8](https://github.com/bangtutorial/bang-motion/blob/c1aa65e921c970d858705fcb4a53a8294d1a4131/README.md#L245) · [来源9](https://github.com/bangtutorial/bang-motion/blob/c1aa65e921c970d858705fcb4a53a8294d1a4131/README.md#L246) · [来源10](https://github.com/bangtutorial/bang-motion/blob/c1aa65e921c970d858705fcb4a53a8294d1a4131/README.md#L282) · [来源11](https://github.com/bangtutorial/bang-motion/blob/c1aa65e921c970d858705fcb4a53a8294d1a4131/README.md#L321)。

## [Story Studio](https://github.com/konlu/story-studio)

面向历史与真实人物故事类中文短视频的一站式 Agent Skill：选题/钩子/口播稿（内置 57 篇历史 + 300+ 人物高赞语料与 Writing-DNA）→ 豆包 TTS 或自备配音 → Coli 本地离线 SRT 对齐 → 三套画风分镜配图（含参考图）→ pyJianYingDraft 生成可编辑剪映专业版草稿，可选 FFmpeg 渲染 final.mp4。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：CC BY-NC-SA 4.0，仅限个人学习交流与非商业创作，禁止商业转售、付费二次打包、商业课程分发或作为付费工具提供服务。语料库只用于叙事结构与技法参考，不构成已核实史实依据；内置参考图与封面为 AI/作者样例，不是历史原照。首次调用会在用户数据目录安装 Python 3.11（uv）、Node 20+、Coli（sherpa-onnx）、FFmpeg、pyJianYingDraft 等，需要系统授权与磁盘；豆包 TTS 与宿主生图工具按服务商计费，密钥存 DPAPI/0600 文件。剪映草稿目录与桌面版依赖平台，Windows 可检测/协助安装，其他平台导入需自行验证；成片质量与史实准确性仍需人工核对。
- 维护状态：近90天有提交；30 天提交 1 次，90 天提交 6 次。
- 许可：[CC BY-NC-SA 4.0（禁止商用）](https://github.com/konlu/story-studio/blob/6a95820d297c2663a9a7f4a197c11b68c34d0457/LICENSE)；源码可见但非 OSI 开源。LICENSE 为 CC BY-NC-SA 4.0（Copyright 2026 konlu），非 OSI 开源；README 明确仅个人学习交流与非商业创作，禁止商业转售、付费打包、商业课程或付费工具。内置语料与参考图仅作技法/样例，不构成史实或素材再分发授权；pyJianYingDraft、Coli、sherpa-onnx、FFmpeg、豆包 TTS 与生图工具各自许可/条款。
- 功能核验：2026-12-08；[来源1](https://github.com/konlu/story-studio/blob/6a95820d297c2663a9a7f4a197c11b68c34d0457/README.md#L5) · [来源2](https://github.com/konlu/story-studio/blob/6a95820d297c2663a9a7f4a197c11b68c34d0457/README.md#L28) · [来源3](https://github.com/konlu/story-studio/blob/6a95820d297c2663a9a7f4a197c11b68c34d0457/README.md#L50) · [来源4](https://github.com/konlu/story-studio/blob/6a95820d297c2663a9a7f4a197c11b68c34d0457/README.md#L53) · [来源5](https://github.com/konlu/story-studio/blob/6a95820d297c2663a9a7f4a197c11b68c34d0457/README.md#L103) · [来源6](https://github.com/konlu/story-studio/blob/6a95820d297c2663a9a7f4a197c11b68c34d0457/README.md#L111) · [来源7](https://github.com/konlu/story-studio/blob/6a95820d297c2663a9a7f4a197c11b68c34d0457/README.md#L123) · [来源8](https://github.com/konlu/story-studio/blob/6a95820d297c2663a9a7f4a197c11b68c34d0457/README.md#L177) · [来源9](https://github.com/konlu/story-studio/blob/6a95820d297c2663a9a7f4a197c11b68c34d0457/README.md#L284) · [来源10](https://github.com/konlu/story-studio/blob/6a95820d297c2663a9a7f4a197c11b68c34d0457/README.md#L330)。

## [rea-toon](https://github.com/JuneYaooo/rea-toon)

把真人短剧、AI 短剧、漫剧、动态漫画或解说逆向拆成可复查剧本与爆款报告的 Agent Skill + CLI：抽帧切镜/分轨/OCR → 角色表与逐句说话人 → 分场造型/戏剧节拍/逐镜看点 → 生成 index.html 报告、标准剧本、分镜脚本与 VIDEO.md 拆片包；整部剧支持断点续跑与跨集分析。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：必须能看图：默认由 agent 自己作答，或配置 OpenAI 兼容的视觉模型（按调用计费）；每集约 30 次视觉调用，整部剧 token 消耗大，建议先用 --first 5 试跑。需要 Python 3.10+、ffmpeg、rea-video 与本地切镜/OCR。只处理本地视频，不下载链接；合集需先确认每集边界再切分。输出语言跟随对话语言，原片台词/字幕保留原语言；中英文页面框架内置，其他语言用英文框架。PolyForm Noncommercial 1.0.0：仅个人学习、研究等非商业用途，商用需作者书面许可；demo 素材版权归原剧方，仅用于演示。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 16 次。
- 许可：[PolyForm Noncommercial 1.0.0（禁止商用）](https://github.com/JuneYaooo/rea-toon/blob/22c0123cf7a25a381fd27eb8d1d2408715713268/LICENSE)；源码可见但非 OSI 开源。LICENSE 为 PolyForm Noncommercial 1.0.0，非 OSI 开源；个人学习、研究等非商业用途可修改与分发并需保留许可/版权声明，任何商业使用须先取得作者书面许可。依赖 rea-video、RapidOCR、OpenCV、Pillow/numpy 等各自许可；demo 中的剧集画面/声音版权归原剧方。
- 功能核验：2026-12-08；[来源1](https://github.com/JuneYaooo/rea-toon/blob/22c0123cf7a25a381fd27eb8d1d2408715713268/README.md#L8) · [来源2](https://github.com/JuneYaooo/rea-toon/blob/22c0123cf7a25a381fd27eb8d1d2408715713268/README.md#L12) · [来源3](https://github.com/JuneYaooo/rea-toon/blob/22c0123cf7a25a381fd27eb8d1d2408715713268/README.md#L39) · [来源4](https://github.com/JuneYaooo/rea-toon/blob/22c0123cf7a25a381fd27eb8d1d2408715713268/README.md#L46) · [来源5](https://github.com/JuneYaooo/rea-toon/blob/22c0123cf7a25a381fd27eb8d1d2408715713268/README.md#L48) · [来源6](https://github.com/JuneYaooo/rea-toon/blob/22c0123cf7a25a381fd27eb8d1d2408715713268/README.md#L52) · [来源7](https://github.com/JuneYaooo/rea-toon/blob/22c0123cf7a25a381fd27eb8d1d2408715713268/README.md#L63) · [来源8](https://github.com/JuneYaooo/rea-toon/blob/22c0123cf7a25a381fd27eb8d1d2408715713268/README.md#L83) · [来源9](https://github.com/JuneYaooo/rea-toon/blob/22c0123cf7a25a381fd27eb8d1d2408715713268/README.md#L87) · [来源10](https://github.com/JuneYaooo/rea-toon/blob/22c0123cf7a25a381fd27eb8d1d2408715713268/README.md#L125)。

## [AI UGC Realism Skill](https://github.com/ESRHENG/ai-ugc-realism-skill)

纯 Markdown Agent Skill（附 Muse 风格 skill.yaml 描述符）：面向手机实拍 UGC 风格 AI 视频，把 6 条真实感规则（镜头前不表演、手持跟焦/变焦/构图错误、具体生活化外貌、真实凌乱背景、房间声与双人自然对话、角色设定图锁身份）写成可复用流程，含 4 视图角色设定图提示模板、产品细节参考图映射、十段式提示词模板与完整填表示例；模型无关，面向支持参考图+原生音频的文生/图生视频模型（Muse Video/Kling/Seedance/Veo/Runway 等），含质量检查、6 秒实测自述与 AI 生成披露要求。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：文档型 Prompt/Skill 模板，不是视频模型、API 客户端或自动生成器：固定提交只有 README、SKILL.md、skill.yaml、两份 references 与 LICENSE，没有脚本、示例成片或评测视频；“已完整优化并实测跑通”仅有 README L40 作者自述（真实 6 秒生成），未独立复现。必须由宿主 Agent 按 SKILL.md 执行，并在提交付费任务前核对所用平台关于画幅、分辨率、时长、原生音频和参考图字段/语法的真实接口；方法仅在模型支持参考图与原生音频时成立。默认 9:16、720p、约 15 秒；高分辨率更暴露渲染瑕疵且更贵；出片随机，需预留 2–3 次尝试并每次只改一个 block；角色图同款服装、灰色背景与多视图须在提示词声明仅作身份参考，否则可能复制灰底或出现两个人物；小字/刻字可能不可读，需另拍特写或后期叠层；示例成本（角色图 <$0.01、预算路线约 $0.04/秒、高端代理约 $0.10/秒）为作者当时口径，平台价格会变。伦理与合规：逼真合成 UGC 可能误导观众，产品推广必须按平台要求在字幕/发布处披露 AI 生成；不得用来伪造真人证言或评价；生成人物、产品素材与品牌、字体/平台条款另计。许可 MIT（Copyright 2026 Keane）；不包含 API key；未安装、未实跑。
- 维护状态：近90天有提交；30 天提交 14 次，90 天提交 14 次。
- 许可：[MIT](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/LICENSE)；开放许可证已核验。LICENSE 为 MIT（Copyright (c) 2026 Keane @esrhengwu）；第三方视频/图像模型、平台接口、品牌/产品素材、生成人物肖像与发布平台 AI 标识规则另计；方法强调推广内容须披露 AI 生成与不得伪造证言。
- 功能核验：2026-12-25；[来源1](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/README.md#L3) · [来源2](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/README.md#L9) · [来源3](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/README.md#L12) · [来源4](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/README.md#L16) · [来源5](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/README.md#L28) · [来源6](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/README.md#L32) · [来源7](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/README.md#L36) · [来源8](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/README.md#L40) · [来源9](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/README.md#L44) · [来源10](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/SKILL.md#L11) · [来源11](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/SKILL.md#L23) · [来源12](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/SKILL.md#L25) · [来源13](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/SKILL.md#L28) · [来源14](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/SKILL.md#L34) · [来源15](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/SKILL.md#L43) · [来源16](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/SKILL.md#L49) · [来源17](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/SKILL.md#L66) · [来源18](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/SKILL.md#L70) · [来源19](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/SKILL.md#L76) · [来源20](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/SKILL.md#L81) · [来源21](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/references/character-sheet-prompt.md#L3) · [来源22](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/references/prompt-template.md#L62) · [来源23](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/skill.yaml#L1) · [来源24](https://github.com/ESRHENG/ai-ugc-realism-skill/blob/93c4bb1b5cdbc2df5a365abe8fff885483013f47/LICENSE#L1)。

## [Cook](https://github.com/Leonxlnx/cook)

给 coding agent 的视觉长跑 Skill：以参考图/参考片为最低标准，先一次性收齐 brief，再循环「构建 → 按参考机位渲染静帧 → 并排对比 → 零上下文评审打分 → 修最弱项」，轮次、截图与评分写入 cook/ 以便跨对话续跑；面向 three.js/WebGL 3D 世界、代码渲染短片、发布视频、游戏与 UI，最终渲染须等用户批准静帧。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：Skill 只有 Markdown 与一个 Node 并排对比脚本（Node 18+、ffmpeg），不提供渲染器或模板；实际 3D/视频输出由宿主 agent 写代码完成，质量取决于模型与参考。作者示例 Athenaion（9 张参考、约 45 小时、55 个子代理、约 45k 行 JavaScript、约 1.8k–2.3k 美元 API 等价成本、4K 在集显上离线渲染）为作者自述，本次未复现。规则里的「零外部素材」「slop 禁用清单」与「至少 8 小时」是可被 brief 覆盖的默认值；评审是零上下文 LLM 打分，不是人工评审或客观基准。安装面向 Codex 与 Claude Code，本次未实机运行。
- 维护状态：近90天有提交；30 天提交 2 次，90 天提交 3 次。
- 许可：[MIT](https://github.com/Leonxlnx/cook/blob/b23cac6fd9439dfddcab61b14808e7bf72549b46/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 MIT（版权 2026 Leon Lin）；并排脚本依赖 Node 与 ffmpeg，各自许可另计；运行中引入的参考图、音乐与素材保留各自权利，Skill 的「零外部素材」默认规则不构成第三方授权。
- 功能核验：2026-12-04；[来源1](https://github.com/Leonxlnx/cook/blob/b23cac6fd9439dfddcab61b14808e7bf72549b46/README.md#L7) · [来源2](https://github.com/Leonxlnx/cook/blob/b23cac6fd9439dfddcab61b14808e7bf72549b46/README.md#L30) · [来源3](https://github.com/Leonxlnx/cook/blob/b23cac6fd9439dfddcab61b14808e7bf72549b46/README.md#L40) · [来源4](https://github.com/Leonxlnx/cook/blob/b23cac6fd9439dfddcab61b14808e7bf72549b46/README.md#L51) · [来源5](https://github.com/Leonxlnx/cook/blob/b23cac6fd9439dfddcab61b14808e7bf72549b46/README.md#L55) · [来源6](https://github.com/Leonxlnx/cook/blob/b23cac6fd9439dfddcab61b14808e7bf72549b46/README.md#L83) · [来源7](https://github.com/Leonxlnx/cook/blob/b23cac6fd9439dfddcab61b14808e7bf72549b46/SKILL.md#L100) · [来源8](https://github.com/Leonxlnx/cook/blob/b23cac6fd9439dfddcab61b14808e7bf72549b46/README.md#L108)。

## [Mannequin Master（白模制作）](https://github.com/DASungta/mannequin-master)

Agent Skill + 本地脚本工具：把电影/视频片段（对白、打斗、舞蹈、多人快切）洗成红白哑光石膏素体 + 绿幕的白模动作母版，只保留动作、走位、节奏、视线与剪辑点，去原演员长相/服装/布景；用 ffmpeg/OpenCV/YOLO 本地脚本拆镜、叠化改硬切、近景只糊头去肖像、逐帧对照验收、红色偏橙校正、红白整镜对调修复、多段拼接与剪镜、合回原配音；可交给支持视频参考生成的模型换人换景（已跑通 YouArt MAGI-2 Reference 单镜头/多镜头快切、群舞与约 25 人群戏，以及 MiniMax H3 单镜头在 YouArt 上的验证），也可单独跑脚本；附 `mocap/` 本地动捕流程，用 GVHMR 解动作并导出 Blender 工程、FBX/BVH 与 Mixamo 角色重定向。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：白模不是独立生成模型或一键换人服务：白模画面仍依赖外部“视频参考生成”模型（需严格跟随参考动作与剪辑点），平台调用按次计费且需在花钱前确认；文档只验证过上述平台/镜头类型，官方 API 未直接调用；糊过头后表情与口型只能靠提示词、红色素体几乎每次都偏砖红/偏橙需本地校色、头发/裙摆甩动被去掉、后排小人手型与道具偶有出入。电影/视频片源仅限个人非商用，上传前须用户同意并在本地糊头去肖像（有一帧露脸就不上传），不得伪装片源绕过审核，提示词不写原作角色名/演员名，仓库不含电影画面或生成视频。本地脚本需 ffmpeg/ffprobe（建议 6.0+）、bash 3.2+、Python 3.9+；GPU 脚本需 PyTorch/ultralytics/opencv-python-headless/numpy，`swap_matrix.py` 另需自行下载 RVM 权重，CPU 慢一个数量级。根仓库 MIT，但 `mocap/scripts/mm_gvhmr.py` 沿用 GVHMR 非商用条款（不适用 MIT），其余 mocap 脚本虽为 MIT 却依赖 GVHMR 与 SMPL-X 研究许可，整套动捕流程只能非商业使用；`mocap/` 需 NVIDIA 显卡（RTX 2070 8GB 验证过）、GVHMR 环境与权重、Blender 5.2（验证版）、SMPL-X（注册后下载，导出 FBX 含 SMPL-X 网格不得再分发），面向红/白双人动捕，画外与遮挡肢体靠猜、深度误差、手接触与滑步 10–20 cm、无表情且手指只有预设；Runtime 下载的 ultralytics/YOLO 为 AGPL-3.0，RVM 权重为 GPL-3.0。未安装、未实跑。
- 维护状态：近90天有提交；30 天提交 5 次，90 天提交 5 次。
- 许可：[MIT（根仓库）/ 动捕非商用（GVHMR + SMPL-X）](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/README.md#L151)；复合/条件许可。根仓库与多数脚本为 MIT；提示词骨架改编自 gnipbao/video-to-mannequin（MIT）；运行时 pip/下载的 ultralytics/YOLO 为 AGPL-3.0、RVM 权重 GPL-3.0；mocap/scripts/mm_gvhmr.py 沿用 GVHMR 非商用条款、不适用 MIT，其余 mocap 脚本虽为 MIT 但依赖 GVHMR 与 SMPL-X 研究许可，实际仅非商业使用；SMPL-X 模型不随仓分发，导出含 SMPL-X 网格的 FBX 不得再分发。
- 功能核验：2026-12-25；[来源1](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/README.md#L5) · [来源2](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/README.md#L28) · [来源3](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/README.md#L30) · [来源4](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/README.md#L31) · [来源5](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/README.md#L41) · [来源6](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/README.md#L47) · [来源7](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/README.md#L50) · [来源8](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/README.md#L74) · [来源9](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/README.md#L109) · [来源10](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/README.md#L129) · [来源11](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/README.md#L151) · [来源12](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/README.md#L153) · [来源13](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/skills/mannequin-master/SKILL.md#L9) · [来源14](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/skills/mannequin-master/SKILL.md#L18) · [来源15](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/skills/mannequin-master/SKILL.md#L30) · [来源16](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/skills/mannequin-master/SKILL.md#L40) · [来源17](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/skills/mannequin-master/references/pitfalls.md#L29) · [来源18](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/skills/mannequin-master/references/pitfalls.md#L41) · [来源19](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/mocap/README.md#L3) · [来源20](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/mocap/README.md#L23) · [来源21](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/mocap/README.md#L109) · [来源22](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/mocap/README.md#L117) · [来源23](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/THIRD_PARTY_NOTICES.md#L11) · [来源24](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/THIRD_PARTY_NOTICES.md#L18) · [来源25](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/THIRD_PARTY_NOTICES.md#L22) · [来源26](https://github.com/DASungta/mannequin-master/blob/e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d/LICENSE#L1)。

## [Code Animation Prompts](https://github.com/XiaoyeCodes/code-animation-prompts)

Claude Code/Codex Skill：341 种代码动画风格提示词 + 196 张参考静帧 + 离线挑选器 + 检索/渲染脚本，按编号选型后由 Agent 生成可编辑 HTML/Canvas/SVG/Three.js 动画并本地渲染 MP4。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：Skill 只提供风格索引、提示词与制作流程，视频仍由 Claude Code/Codex 等编程助手写代码并在本地渲染；查风格无需 API key，助手本身费用另计。341 条中 196 条有参考静帧、145 条仅文字；静帧只表示视觉方向，成片取决于内容、实现与渲染。随附 HTML→MP4 工具需 Playwright + Chromium + FFmpeg，页面须提供 `window.renderAt(t)` 并在 `?export=1` 时关闭实时循环，不是通用网页录屏器，原始示例需先适配；B6 仅为示例、不计入 341。98 条奥斯卡影片风格与第三方库为原素材整理，模型名只是素材记录，不代表已验证或背书；影片风格、商标与参考图权利需自行核对。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 8 次。
- 许可：[混合来源：免费分享，禁止付费打包销售](https://github.com/XiaoyeCodes/code-animation-prompts/blob/2e6396abb45c2d183e91bc5a6583597411860217/LICENSE.md)；复合/条件许可。原素材约定免费使用与转分享，但禁止包装成付费课程/付费 skills/其他收费内容出售；Lemo-Opuscar、mg-styles-15、code-video 三部分保留各自 MIT 许可；整个混合来源合集不统一标为 MIT，GitHub 因此识别为 NOASSERTION。参考静帧、示例视频、影片风格与商标权利按原素材与各自作者。
- 功能核验：2026-12-09；[来源1](https://github.com/XiaoyeCodes/code-animation-prompts/blob/2e6396abb45c2d183e91bc5a6583597411860217/README.md#L9) · [来源2](https://github.com/XiaoyeCodes/code-animation-prompts/blob/2e6396abb45c2d183e91bc5a6583597411860217/README.md#L26) · [来源3](https://github.com/XiaoyeCodes/code-animation-prompts/blob/2e6396abb45c2d183e91bc5a6583597411860217/README.md#L41) · [来源4](https://github.com/XiaoyeCodes/code-animation-prompts/blob/2e6396abb45c2d183e91bc5a6583597411860217/README.md#L123) · [来源5](https://github.com/XiaoyeCodes/code-animation-prompts/blob/2e6396abb45c2d183e91bc5a6583597411860217/README.md#L179) · [来源6](https://github.com/XiaoyeCodes/code-animation-prompts/blob/2e6396abb45c2d183e91bc5a6583597411860217/README.md#L190) · [来源7](https://github.com/XiaoyeCodes/code-animation-prompts/blob/2e6396abb45c2d183e91bc5a6583597411860217/README.md#L230) · [来源8](https://github.com/XiaoyeCodes/code-animation-prompts/blob/2e6396abb45c2d183e91bc5a6583597411860217/LICENSE.md#L9)。

## [KV-to-Video Director](https://github.com/mwddmmde12-del/kv-to-video-director-clean)

面向效果广告的 KV-to-Video 导演 Skill：把已确认主视觉当作美术方向与人物关系依据，拆 KV、规划最小角色参考、自主写剧情节拍/表演/机位/运镜/声音，输出带完整时间轴、参考映射、负面约束与后期 QC 的导演提示词；含 A/B/C 预算链路。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：只承载分析、决策、提示词与交付规范，不包含可直接调用图像/视频模型的自动化执行；无人值守需另配 MCP/CLI/API 与任务处理。实际验证路径为 GPT Image 2 角色参考 + Seedance 2.5 参考条件多镜头，不保证其他模型、时长或参考数量兼容；HappyWan 45 秒等平台能力需按官方核对。大规模批量稳定性、跨品类/跨模型成功率、单条合格成本尚无标准化统计；案例来自制作方反馈，未独立复现。适合效果广告与社媒信息流，不以精修 TVC、短剧、长片为目标；生成内容的事实、权益、品牌与广告监管需人工审核。
- 维护状态：近90天有提交；30 天提交 37 次，90 天提交 37 次。
- 许可：[MIT](https://github.com/mwddmmde12-del/kv-to-video-director-clean/blob/64bd71fa2a5755ee8002da18877a70bcc4df8efb/LICENSE)；开放许可证已核验。仓库 LICENSE 为 MIT（Copyright 2026 MA WEN DUO）；图像/视频模型、HappyWan/fal、参考素材、字体与生成内容中的品牌/广告声明各自条款。
- 功能核验：2026-12-09；[来源1](https://github.com/mwddmmde12-del/kv-to-video-director-clean/blob/64bd71fa2a5755ee8002da18877a70bcc4df8efb/README.md#L3) · [来源2](https://github.com/mwddmmde12-del/kv-to-video-director-clean/blob/64bd71fa2a5755ee8002da18877a70bcc4df8efb/README.md#L49) · [来源3](https://github.com/mwddmmde12-del/kv-to-video-director-clean/blob/64bd71fa2a5755ee8002da18877a70bcc4df8efb/README.md#L104) · [来源4](https://github.com/mwddmmde12-del/kv-to-video-director-clean/blob/64bd71fa2a5755ee8002da18877a70bcc4df8efb/README.md#L149) · [来源5](https://github.com/mwddmmde12-del/kv-to-video-director-clean/blob/64bd71fa2a5755ee8002da18877a70bcc4df8efb/README.md#L193) · [来源6](https://github.com/mwddmmde12-del/kv-to-video-director-clean/blob/64bd71fa2a5755ee8002da18877a70bcc4df8efb/README.md#L219) · [来源7](https://github.com/mwddmmde12-del/kv-to-video-director-clean/blob/64bd71fa2a5755ee8002da18877a70bcc4df8efb/README.md#L249)。

## [Diko AI 影视总导演](https://github.com/zhaidike123456ai-ux/diko-ai-film-director)

Diko 维护的影视创作 Agent Skill 包，6 个同级模块装在隐藏目录 .agents/skills/：总导演 diko-ai-film-director（判断起点、管理稿件版本、跨专业分工）、编剧 diko-screenwriter（构思/改编/分场剧本与对白）、导演 diko-director（读戏、分镜、表演/动画/打戏调度、声画设计与独立审镜）、美术 diko-image（角色定妆、标准四格、场景、道具、首帧与生图词）、可灵 diko-kling（Kling 4.5 Preview 纯文生或单首帧提示词与验稿，默认禁止生成 BGM/配乐）、即梦 diko-seedance（即梦/Seedance 提示词、参考绑定、Diko V8 五段格式与 A/B 生产卡，check_asset_names.py 核对《@…》资产名）。默认只交可复制创作稿供用户手动到平台生成，不主动检测平台/版本/登录/额度，仅在明确委托且已接入对应 CLI/MCP 接口时才执行；专名改写默认关闭；安装用 scripts/install.py（--check 校验 6/6，--update 先备份差异模块）或手动完整复制 6 个文件夹。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：Agent Skills 包而非生成平台、模型或渲染器：需要能读取 SKILL.md 的宿主 Agent；根目录 SKILL.md 只是整仓调用入口（不是第 7 个模块），只识别根目录 SKILL.md 的安装器会漏装隐藏目录里的 6 个模块。默认只产出提示词与文档，不调用可灵、即梦、Seedance 或图像生成；即使用户已登录或已接入接口，也不代表授权，日常创作不会搜索、试跑 CLI/MCP、打开网页或检查额度；内嵌资料以本地记录为准（如 Kling 4.5 Preview 本地记录 2026-12-14：单次 45 秒、提示词 16,000 tokens），不会实时核实平台现行参数。全新视频稿未指定目标且无约定时默认即梦；可灵 4.5 Preview 图生每条只用一张首帧；Diko 独立审镜与验稿需要宿主主智能体调用子智能体（没有子代理时需按文档自行复核）。视频提示词是否可用仍取决于目标模型与素材，未实机生成或独立验证成片效果。来源帖中 DeRonin 教程的 122 条素材/25 小时剪辑/首 30 秒 56 分钟/$150 生成费/4K 30fps AIGC 超分 210.98 积分/45 秒约 20 镜头等是个人创作者口径，不是本仓库的独立测试结论；提示词与生成素材受可灵、即梦平台条款及角色/同人 IP 版权限制，商业使用需自行确认。许可未明示：仓库无 LICENSE 文件，文档与提示词均为默认保留权利，打包或商用前需向作者确认授权。
- 维护状态：近90天有提交；30 天提交 6 次，90 天提交 6 次。
- 许可：[许可待核验（仓库无 LICENSE）](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/tree/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad)；许可待核验。固定提交的文件树仅见 THIRD_PARTY_NOTICES.md，没有 LICENSE/COPYING；GitHub licenseInfo 为空，README 也无许可章节。未明示授权即默认保留权利（非开源许可），自行学习/引用与打包商用前需向作者确认授权；可灵 4.5 示例提示词等第三方资料与模型平台条款另计。
- 功能核验：2026-12-28；[来源1](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/README.md#L3) · [来源2](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/README.md#L13) · [来源3](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/README.md#L21) · [来源4](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/README.md#L28) · [来源5](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/README.md#L30) · [来源6](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/README.md#L32) · [来源7](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/README.md#L38) · [来源8](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/README.md#L40) · [来源9](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/README.md#L43) · [来源10](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/README.md#L57) · [来源11](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/README.md#L65) · [来源12](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/README.md#L85) · [来源13](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/README.md#L97) · [来源14](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/README.md#L121) · [来源15](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/SKILL.md#L3) · [来源16](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/SKILL.md#L10) · [来源17](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/SKILL.md#L14) · [来源18](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/SKILL.md#L16) · [来源19](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/AGENTS.md#L5) · [来源20](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/AGENTS.md#L9) · [来源21](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/AGENTS.md#L11) · [来源22](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/AGENTS.md#L22) · [来源23](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/AGENTS.md#L23) · [来源24](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/AGENTS.md#L25) · [来源25](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-ai-film-director/SKILL.md#L3) · [来源26](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-ai-film-director/SKILL.md#L14) · [来源27](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-ai-film-director/SKILL.md#L15) · [来源28](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-ai-film-director/SKILL.md#L17) · [来源29](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-ai-film-director/SKILL.md#L21) · [来源30](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-screenwriter/SKILL.md#L3) · [来源31](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-screenwriter/SKILL.md#L14) · [来源32](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-screenwriter/SKILL.md#L34) · [来源33](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-director/SKILL.md#L3) · [来源34](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-director/SKILL.md#L27) · [来源35](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-director/SKILL.md#L31) · [来源36](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-image/SKILL.md#L3) · [来源37](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-image/SKILL.md#L10) · [来源38](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-image/SKILL.md#L30) · [来源39](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-kling/SKILL.md#L3) · [来源40](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-kling/SKILL.md#L20) · [来源41](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-kling/SKILL.md#L24) · [来源42](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-kling/references/timing-sound.md#L5) · [来源43](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-kling/references/timing-sound.md#L19) · [来源44](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-kling/references/kling-method.md#L3) · [来源45](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-seedance/SKILL.md#L3) · [来源46](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-seedance/SKILL.md#L10) · [来源47](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-seedance/SKILL.md#L26) · [来源48](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-seedance/SKILL.md#L31) · [来源49](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-seedance/references/production-handoff.md#L3) · [来源50](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-seedance/references/production-handoff.md#L7) · [来源51](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-director/references/fight-direction.md#L25) · [来源52](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/scripts/install.py#L1) · [来源53](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/scripts/install.py#L8) · [来源54](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/scripts/install.py#L54) · [来源55](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/scripts/install.py#L93) · [来源56](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-ai-film-director/scripts/init_project.py#L1) · [来源57](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/.agents/skills/diko-seedance/scripts/check_asset_names.py#L1) · [来源58](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/THIRD_PARTY_NOTICES.md#L3) · [来源59](https://github.com/zhaidike123456ai-ux/diko-ai-film-director/blob/ef2a5181480c2a7b28713edeaae2fb69ee6aaaad/THIRD_PARTY_NOTICES.md#L6)。

## [Guiji Wedding MV](https://github.com/10291124jcjc-dotcom/guiji-wedding-mv)

Codex Skill：从新人照片与恋爱故事出分段婚礼 MV 剧本，用 ImageGen 做定妆与空景、MAGI-2 一次生成约 30 秒 1080p 横屏成片，再配乐；含海边婚礼 30.16 秒实测样片、逐镜切点与完整剧本/提示词模板。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：面向 Codex 用户 Skill 目录（默认 ~/.codex/skills/guiji-wedding-mv），提供剧本、参考图清单与提示词，不是可独立运行的生成器；实际出片依赖可用的 ImageGen、MAGI-2 与 Renoise 渠道，时长、画幅、参考图数量、声音与价格随渠道变化并可能付费。仓库未提供 LICENSE，默认保留全部权利，复用或再分发代码、Skill 文本、样片与新人肖像前需取得授权；真人定制需新人同意使用照片。样片为作者一次生成加剪辑配乐结果，未独立复现；约 30 秒横屏、无对白，长片或誓词需另行分镜。
- 维护状态：近90天有提交；30 天提交 3 次，90 天提交 3 次。
- 许可：[许可待核验（未发现 LICENSE）](https://github.com/10291124jcjc-dotcom/guiji-wedding-mv/tree/253002334f013094b2b0719ce823de9bf2fd3341)；许可待核验。仓库根与文件树未发现 LICENSE，默认保留全部权利；Skill 文本、提示词、样片、新人肖像与 ImageGen/MAGI-2/Renoise 渠道各有条款，复用前需取得授权。
- 功能核验：2026-12-08；[来源1](https://github.com/10291124jcjc-dotcom/guiji-wedding-mv/blob/253002334f013094b2b0719ce823de9bf2fd3341/README.md#L7) · [来源2](https://github.com/10291124jcjc-dotcom/guiji-wedding-mv/blob/253002334f013094b2b0719ce823de9bf2fd3341/README.md#L11) · [来源3](https://github.com/10291124jcjc-dotcom/guiji-wedding-mv/blob/253002334f013094b2b0719ce823de9bf2fd3341/README.md#L12) · [来源4](https://github.com/10291124jcjc-dotcom/guiji-wedding-mv/blob/253002334f013094b2b0719ce823de9bf2fd3341/README.md#L13) · [来源5](https://github.com/10291124jcjc-dotcom/guiji-wedding-mv/blob/253002334f013094b2b0719ce823de9bf2fd3341/README.md#L17) · [来源6](https://github.com/10291124jcjc-dotcom/guiji-wedding-mv/blob/253002334f013094b2b0719ce823de9bf2fd3341/README.md#L18) · [来源7](https://github.com/10291124jcjc-dotcom/guiji-wedding-mv/blob/253002334f013094b2b0719ce823de9bf2fd3341/SKILL.md#L26) · [来源8](https://github.com/10291124jcjc-dotcom/guiji-wedding-mv/blob/253002334f013094b2b0719ce823de9bf2fd3341/SKILL.md#L28)。

## [koubou-video-edit（竖屏口播剪辑 Skill）](https://github.com/lishanglong90/koubou-video-edit)

李尚龙一人公司自用工作流开源的竖屏口播剪辑 Skill + Python 脚本：把单人对镜头口播原片做成 1080x1920 竖屏成片（同一份设置可再出 1920x1080 横屏）——降噪听写逐字带时间、列出一秒以上空档、按人定 KEEP 段拼接并复听对字、双语大字字幕、网页卡片虚化/打码/划线与推镜、真乐器采样配乐并自动给人声让位、整条 -14 LUFS、竖封面与双语 SRT、交片前坏帧/黑场/定格/响度/破音/音画差自检；无 Claude 时脚本可逐条命令自跑，脚本模式不上传、不发布。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：口播剪辑 Skill 与确定性脚本，不是生成式视频模型或一键全自动剪辑：剪哪句、留哪句、画面出什么、字幕在哪断须由人或 Claude 读听写与抽帧决定，脚本模式由使用者自写 plan.py 的 KEEP，配乐好不好听要人耳听（Claude 听不见）。平台与依赖很窄：仅在 Ubuntu 24.04 x86_64 实测，需 Python 3.12–3.14、带 libass 与 libx264 的 ffmpeg、git、curl 与 Noto Sans CJK SC Bold/Black，首次 setup 联网下载约 630 MB 模型与乐器录音并校验和（Python 包另约 470 MB），固定 numpy/scipy/opencv-headless/Pillow/soundfile/onnxruntime/sherpa-onnx 版本；苹果 M 系与 ARM Linux 只有安装包未实测、苹果 Intel 无 onnxruntime 包装不上、Windows 不支持。适用面有限：中文听写为主（夹英文可以、整条英文未试），只管单人且脸位须量一次、人走动不跟随，HDR 只提醒不转换须先转 SDR、双音轨只用第一条，输出固定 30fps H.264+AAC、剪口可有至多半帧约 17ms 音画差，听写时间戳最多晚 0.2 秒须复核；只试过六分钟成片，配乐混音整条入内存（六分钟约 1.6 GB）、无显卡两核机六分钟片约需一刻钟、4K 再慢约三倍。plan.py 与 score.py 是直接执行的 Python，他人给的须先审阅再跑；脚本安装后可离线运行且脚本关闭 onnxruntime 统计上报，但让 Claude 剪时听写文本与抽帧会发给 Claude。官方 16 项核对、22.6 秒合成片全流程与七种原片测试及单条真人片均为作者自测口径（测试脚本与测试片未公开），未独立复现；封面抠图 ISNet 权重许可未写清、商用前须核 THIRD_PARTY.md，网页与肖像合规由使用者判断。
- 维护状态：近90天有提交；30 天提交 2 次，90 天提交 2 次。
- 许可：[MIT](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/LICENSE#L1)；开放许可证已核验。仓库自写脚本、文档、模板与示例图为 MIT（Copyright (c) 2026 koubou-video-edit contributors），根与 skills/koubou-video-edit 子目录各一份。运行时第三方不打包于仓库外获取、均按各自许可：封面 ISNet 代码 Apache-2.0 但权重无单独许可且其 DIS5K 训练集仅非商业研究教学、商用可用性未明（可 --no-cover 跳过）；ffmpeg 须用带 GPL 部分的构建（libx264/hqdn3d，GPL-2.0+），仅外部调用未打包，若打包分发须按 GPL；SenseVoiceSmall 为 FunASR 模型协议 1.1（可商用须注明出处保留模型名）；DeepFilterNet MIT/Apache-2.0、Silero VAD MIT、Paraformer Apache-2.0、VSCO 2 CE CC0 1.0、Python 包与 Noto 字体各按其许可，见 THIRD_PARTY.md。
- 功能核验：2026-12-27；[来源1](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L3) · [来源2](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L15) · [来源3](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L16) · [来源4](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L17) · [来源5](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L18) · [来源6](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L19) · [来源7](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L20) · [来源8](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L22) · [来源9](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L30) · [来源10](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L46) · [来源11](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L50) · [来源12](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L58) · [来源13](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L99) · [来源14](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L100) · [来源15](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L101) · [来源16](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L102) · [来源17](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L103) · [来源18](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L104) · [来源19](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L105) · [来源20](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L109) · [来源21](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L110) · [来源22](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L129) · [来源23](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L131) · [来源24](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L171) · [来源25](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L175) · [来源26](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/README.md#L176) · [来源27](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/skills/koubou-video-edit/SKILL.md#L3) · [来源28](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/skills/koubou-video-edit/SKILL.md#L12) · [来源29](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/skills/koubou-video-edit/THIRD_PARTY.md#L11) · [来源30](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/skills/koubou-video-edit/THIRD_PARTY.md#L52) · [来源31](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/skills/koubou-video-edit/THIRD_PARTY.md#L53) · [来源32](https://github.com/lishanglong90/koubou-video-edit/blob/b62cc1a6594522e7d8ec23d82d0753d6178ed836/LICENSE#L1)。

## [AI Filmmaking Camera Control (Seedance 2.5)](https://github.com/sirioberati/ai-filmmaking-camera-control-seedance-2-5)

137 套电影级运镜模板与 previs 管线：用 three.js + Remotion 渲染「条纹胶囊」参考视频，配现成提示词交给 Seedance 2.5 生成，含 Tein MCP/API 接入与 cinematic-previs 技能。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：成片必须走 Tein（tein.ai）托管的 Seedance 2.5，需自备密钥（仓库不存密钥，但首页与仓库描述直接导流该服务），draft 为 480p 更便宜；渲染需 Node 22.12+、ffmpeg 与首次联网下载 headless Chrome，仓库内 pill.mp4 多为 960 宽缩略副本，完整结果视频在 v0.1.0 release 的 zip 而非 git；137 条方法问答中 4 条被作者标为 UNPROVEN；NOTICE.md 记录 33 条相机预设蒸馏自 E.T. 数据集（源片段为受版权电影，仓库只发曲线）、示例含作者真人面孔与声音、部分产品照带可见品牌标记，均不在 MIT 范围；Remotion 对个人、≤3 人营利组织与非营利免费，更大营利团队需公司许可；仓库 2026-11-07 创建并于同日最后一次推送，运镜效果与成片质量未实机复现。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 5 次。
- 许可：[MIT（代码/提示词/笔记/pill 片段）+ Remotion 自有许可、Quaternius CC0、第三方素材除外](https://github.com/sirioberati/ai-filmmaking-camera-control-seedance-2-5/blob/602aa2348b0ae67589ce533fff571adced724811/NOTICE.md)；复合/条件许可。仓库根 LICENSE 为 MIT，但只覆盖代码、提示词、笔记与自制的 pill 片段；NOTICE.md 另列 Quaternius 动画 rig（CC0，附原文与校验和）、Remotion 4.0.522（个人、≤3 人营利组织与非营利免费，更大营利团队需公司许可）、three.js/React/three-gpu-pathtracer（MIT）与 Rapier（Apache-2.0）；示例中的真人面孔与声音、带品牌标记的产品照、以及蒸馏自受版权电影的 33 条相机曲线均不在 MIT 授权范围，商用前需自行核验数据集与服务条款
- 功能核验：2026-11-27；[来源1](https://github.com/sirioberati/ai-filmmaking-camera-control-seedance-2-5/blob/602aa2348b0ae67589ce533fff571adced724811/README.md#L3) · [来源2](https://github.com/sirioberati/ai-filmmaking-camera-control-seedance-2-5/blob/602aa2348b0ae67589ce533fff571adced724811/README.md#L8) · [来源3](https://github.com/sirioberati/ai-filmmaking-camera-control-seedance-2-5/blob/602aa2348b0ae67589ce533fff571adced724811/README.md#L84) · [来源4](https://github.com/sirioberati/ai-filmmaking-camera-control-seedance-2-5/blob/602aa2348b0ae67589ce533fff571adced724811/NOTICE.md#L9) · [来源5](https://github.com/sirioberati/ai-filmmaking-camera-control-seedance-2-5/blob/602aa2348b0ae67589ce533fff571adced724811/NOTICE.md#L14)。

## [Viral Shorts Kit](https://github.com/flowith-ai/viral-shorts-kit)

Flowith 开源的 5 种无脸 YouTube Shorts/TikTok 格式 Agent Skill 包：每个格式含 SKILL.md、提示词与渲染代码——Map facts（双城或地理问题→40–75s 卫星地图解说，3D 地球运镜与 CPU 渲染）、3D why stories（Blender 5.3 卡通解释 45–60s，含可编辑机舱/剖面场景、双语旁白、逐词字幕、道具构建与解码检查）、2D history stories（60–90s 带来源的插图历史故事，现为每场景一张图拆层后用代码分层动画）、AI fruit drama（约 60s 拟人水果剧情反转）、Ball escape（51s 代码物理节奏短片）；支持 npx skills add、手工 Python 3.11+FFmpeg（3D 另需 Blender）与 Flowith 模板/付费模型。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：是 Agent Skills + 渲染代码/提示词资源包，不是一键成片服务：Map facts、3D why stories、Ball escape 为纯代码渲染、无需付费模型调用，但默认用在线 Edge TTS 配音，商用前需核对 Edge 条款；History story（约 2,700 credits/双语 14–16 场景集，21 场景成片约 3,200 credits）在 2026-12-15 改版后不使用视频模型——每个场景一张图拆成图层再用代码做分层动画（转弯/行走不在该方法内），经 Flowith 登录调用付费图像与语音模型；Fruit drama（约 4,930 credits 用 Magi-2，或 34,270 用 Seedance 2.5）另调视频模型；1 credit=$0.001，Agent 自身消耗另计，默认先展示价格。手工运行需 Linux + Python 3.11–3.13、FFmpeg libx264/ffprobe；3d-story 另需 Blender 5.3（Cycles）、FFmpeg/ffprobe libx264/ebur128、Python NumPy 与 `pip install -r assets/requirements.txt`；新主题需核对原始资料并写 plan.json（或配置可信 PIP_WRITER），校验器只查结构不查真伪，无 plan/writer 时在生成前停止，仍需人工核对事实与抽帧 QC。Skill 目录含字体/地图/Blender 场景/音频，Flowith 技能上传上限 4MB 仅覆盖 fruit-drama 与 history-story。README 的播放量来自第三方频道公开数据（GeoGlobeTales、Zelva、vidIQ、媒体报道等），作者声明无关联、不保证播放量；示例片由 Codex 在 Flowith 画布生成，是作者演示而非独立基准。事实需自行核查并保留来源，发布时按平台要求标注 AI 生成，保留原创角色，不得把示例归为被引用频道作品。许可：根 LICENSE 与各 skill LICENSE 为 MIT，但根 LICENSE 仅写代码并列出 scripts//motion/*.html/package.json，与当前目录布局不完全对应；LICENSE-CONTENT 将 prompts、剧本文本、character sheets/story notes 与示例成片/图片定为 CC BY 4.0（需署名 Viral Shorts Kit by Flowith），复用前按具体文件确认。NASA/USGS 卫星图与 Natural Earth 数据为公有领域，字体 SIL OFL，Seed Audio 合成样例与第三方服务各自条款。仓库 2026-12-15 创建；未安装、未实跑。
- 维护状态：近90天有提交；30 天提交 10 次，90 天提交 10 次。
- 许可：[MIT（代码）+ CC BY 4.0（提示词/剧本文本/示例成片）+ 第三方资产各自许可](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/LICENSE)；开放许可证已核验。根 LICENSE 与各 skill 目录 LICENSE 为 MIT；LICENSE-CONTENT 将 skills/* 的提示词、剧本文本、character sheets/story notes 及示例成片/图片定为 CC BY 4.0（需署名 Viral Shorts Kit by Flowith）。根 LICENSE 仅写代码并列出 scripts//motion/*.html/package.json，与当前目录布局不完全对应，复用前按具体文件核对。NASA/USGS 与 Natural Earth 为公有领域；字体 SIL OFL；Seed Audio 合成样例、Flowith/模型服务与生成内容另计。
- 功能核验：2026-12-24；[来源1](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/README.md#L3) · [来源2](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/README.md#L5) · [来源3](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/README.md#L14) · [来源4](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/README.md#L20) · [来源5](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/README.md#L21) · [来源6](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/README.md#L22) · [来源7](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/README.md#L23) · [来源8](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/README.md#L24) · [来源9](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/README.md#L26) · [来源10](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/README.md#L40) · [来源11](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/README.md#L55) · [来源12](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/README.md#L62) · [来源13](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/README.md#L65) · [来源14](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/README.md#L69) · [来源15](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/README.md#L70) · [来源16](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/README.md#L71) · [来源17](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/README.md#L72) · [来源18](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/README.md#L74) · [来源19](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/README.md#L82) · [来源20](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/LICENSE#L23) · [来源21](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/LICENSE-CONTENT.md#L5) · [来源22](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/CREDITS.md#L7) · [来源23](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/skills/map-facts/SKILL.md#L10) · [来源24](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/skills/3d-story/SKILL.md#L3) · [来源25](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/skills/3d-story/SKILL.md#L10) · [来源26](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/skills/3d-story/SKILL.md#L28) · [来源27](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/skills/3d-story/SKILL.md#L30) · [来源28](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/skills/3d-story/SKILL.md#L33) · [来源29](https://github.com/flowith-ai/viral-shorts-kit/blob/6187e888039748cf07ae586b9dc523b6e780a214/skills/3d-story/SKILL.md#L42)。

## [ReelBench Skills](https://github.com/eternityspring/reelbench-skills)

面向 Claude Code/Codex 的视频分析、复刻和制作 Skill 集合。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：部分关联产品和素材服务为付费或外部提供，需按具体 Skill 核验。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 3 次。
- 许可：[Apache-2.0](https://api.github.com/repos/eternityspring/reelbench-skills/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/eternityspring/reelbench-skills/blob/8d8444894524c9beedbf8815dab517afb3ce3cbe/README.md#L5)。

## [Muse UGC Skills](https://github.com/Frio99/muse-ugc-skills)

用 Muse 做真人感 AI UGC 视频的引导式 Agent Skills：准备 + 7 步闭环（台词脚本 → 参考照片反推提示词 → 定妆母图 → 分镜 → 首帧 → Muse 分段生成 → 剪辑成片）。默认手动：Gemini 网页/App 的 Nano Banana Pro 生图、Muse 网页逐段生成、CapCut 等按剪辑单剪；可逐项切换自动：Gemini API、Docker + muse2api 批量生视频、Hypit Skill 剪辑。含 `photo-reverse-prompt`（照片反推 350–450 词英文提示词）、四类英文模板、避坑清单、抽帧对比审片脚本（`review_sheet.py`），并把每条用户意见沉淀为 `my-rules.md` 规则：某步连续两条片无新问题后转自审，自审被否决则退回人工确认；进度写入 `progress.md` 可续跑。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：是流程型 Skills 与轻量脚本（Python 标准库 + ffmpeg 抽帧），不是模型或视频生成服务：默认手动仍需 Gemini 网页/App 额度、Muse 账号和剪辑软件；自动需 Gemini API Key（Nano Banana Pro 按张计费）、Docker + muse2api + Muse 网页 Cookie/登录，剪辑需 Node.js 22.15+ 与 Hypit。Muse 官方未开放 API，muse2api 是逆向封装网页端；使用 Cookie、并发补丁或批量生成可能违反 Muse 条款并带来封号/额度风险，只应使用本人账号、端口限 127.0.0.1、勿把 Cookie/密钥发到对话或提交仓库。`photo-reverse-prompt` 与流程使用真人照片（README 示例建议 Pinterest/TikTok/Instagram 图片）；未经授权使用他人照片、换脸仿冒、声音/肖像/隐私和商标可能侵权，需自备授权并避免生成可识别真实人物用于误导性代言；带货/广告内容必须真实准确，遵守广告法、平台 AI 生成标识与商业披露规则；作者建议生成新脸降低相似度，但不等于取得授权。避坑清单主要覆盖室内单人手持产品手机自拍，作者自述仍在边用边改；仓库 2026-12-05 创建、仅当天 4 次提交，生成质量、人物一致性与转化效果未独立复现。仓库 MIT；Hypit 为修改版 Apache 2.0（多租户/商业再分发限制与 LOGO 保持条款，GitHub SPDX 未识别），muse2api 为 MIT；Muse/Gemini 模型、输出与平台条款另计。未安装、未实跑。
- 维护状态：近90天有提交；30 天提交 4 次，90 天提交 4 次。
- 许可：[MIT（仓库）+ 第三方依赖各自条款](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/LICENSE)；开放许可证已核验。仓库 LICENSE 为 MIT（Copyright 2026 Frio 弗里）；muse2api-patch 仅含 MIT 许可声明与补丁/部署示例，muse2api 原项目为 MIT。可选的 Hypit 为修改版 Apache 2.0：多租户托管与商业再分发受限、需保留名称/LOGO/版权信息，GitHub SPDX 为 NOASSERTION。Muse/Gemini 平台条款、账号与生成额度、真人照片/肖像/声音授权及 AI 生成内容标识与广告合规另计。
- 功能核验：2026-12-18；[来源1](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/README.md#L5) · [来源2](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/README.md#L15) · [来源3](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/README.md#L16) · [来源4](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/README.md#L17) · [来源5](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/README.md#L19) · [来源6](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/README.md#L20) · [来源7](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/README.md#L21) · [来源8](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/README.md#L23) · [来源9](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/README.md#L45) · [来源10](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/README.md#L54) · [来源11](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/README.md#L61) · [来源12](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/README.md#L76) · [来源13](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/README.md#L80) · [来源14](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/skills/muse-ugc-video/SKILL.md#L12) · [来源15](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/skills/muse-ugc-video/SKILL.md#L19) · [来源16](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/skills/muse-ugc-video/SKILL.md#L31) · [来源17](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/skills/muse-ugc-video/SKILL.md#L33) · [来源18](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/skills/muse-ugc-video/SKILL.md#L83) · [来源19](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/skills/muse-ugc-video/SKILL.md#L87) · [来源20](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/skills/muse-ugc-video/SKILL.md#L88) · [来源21](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/skills/muse-ugc-video/SKILL.md#L95) · [来源22](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/skills/muse-ugc-video/SKILL.md#L102) · [来源23](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/skills/muse-ugc-video/steps/0-setup.md#L40) · [来源24](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/skills/muse-ugc-video/steps/0-setup.md#L52) · [来源25](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/skills/muse-ugc-video/steps/0-setup.md#L66) · [来源26](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/skills/muse-ugc-video/steps/2-reference.md#L11) · [来源27](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/skills/muse-ugc-video/steps/3-master.md#L13) · [来源28](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/skills/muse-ugc-video/steps/7-edit.md#L42) · [来源29](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/muse2api-patch/README.md#L44) · [来源30](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/muse2api-patch/README.md#L45) · [来源31](https://github.com/Frio99/muse-ugc-skills/blob/fa027b648c5d445dbc4951a88fcef5d9acac90f4/LICENSE#L1)。

## [motionmaxxing](https://github.com/Tejashmakwana/motionmaxxing)

把「AI 味」动画打磨成动效设计师水准的 agent 技能：12 条实测缓动、G0–G5 闸门与 lint 脚本，用数字判定构图、节奏与转场而不是主观描述。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：渲染需 Node 22+、Chrome 与 ffmpeg；示例只用排版与矢量，不含真人照片；「实测缓动」与 mid/maxxed 前后对比是作者自测样本，不是第三方评测；闸门通过不等于成片好看，仍需人工验收。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 2 次。
- 许可：[Apache-2.0](https://github.com/Tejashmakwana/motionmaxxing/blob/8c8ec0f2a6f6c9a0da15cd24f7b1298ab298368c/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 Apache-2.0；实测缓动引用的参考影片与第三方素材不随仓库授权。
- 功能核验：2026-12-03；[来源1](https://github.com/Tejashmakwana/motionmaxxing/blob/8c8ec0f2a6f6c9a0da15cd24f7b1298ab298368c/README.md#L13) · [来源2](https://github.com/Tejashmakwana/motionmaxxing/blob/8c8ec0f2a6f6c9a0da15cd24f7b1298ab298368c/README.md#L19) · [来源3](https://github.com/Tejashmakwana/motionmaxxing/blob/8c8ec0f2a6f6c9a0da15cd24f7b1298ab298368c/README.md#L20) · [来源4](https://github.com/Tejashmakwana/motionmaxxing/blob/8c8ec0f2a6f6c9a0da15cd24f7b1298ab298368c/README.md#L22)。

## [HyperFrames Motion Library](https://github.com/nutllwhy/hyperframes-motion-library)

以 HyperFrames 为内核的本地动效模板与参数化资产库。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：是动效资产库，不包含完整脚本、素材生成和发布流程。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 2 次。
- 许可：[MIT](https://api.github.com/repos/nutllwhy/hyperframes-motion-library/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/nutllwhy/hyperframes-motion-library/blob/98c40ca18f23d7dc021a5d84308ab10599482cff/README.md#L3)。

## [Video Editing Skill](https://github.com/social-media-skills/video-editing-skill)

让 Agent 对口播、课程、访谈和 vlog 执行第一遍剪辑与字幕处理。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：针对第一遍粗剪，不代替人工终审、调色和复杂包装。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 3 次。
- 许可：[MIT](https://api.github.com/repos/social-media-skills/video-editing-skill/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/social-media-skills/video-editing-skill/blob/f94d0517d717de281ee23569094aac616d32f4ef/README.md#L1)。

## [AI UGC Ad Kit](https://github.com/flowith-ai/ai-ugc-ad-kit)

AI UGC 视频广告开源素材与后期代码包：200 个虚构 AI 人物设定板（男女各 100、F001–F100/M001–M100）、1000 条分镜就绪提示词（20 品类 × 10 钩子 × 5 机位、含首帧/图生视频提示词与口播台词）、代码驱动的字幕/AI 标识/剪辑/交叉淡化/同帧渲染/响度与 QC；支持 9:16/1:1/16:9 与中英文，Flowith 模板可直接用人物板生成广告。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：是素材与后期管线，不是自动生成服务的完整替代：视频生成仍需 Flowith/Muse 或其他图生视频模型，人物与提示词需自行换成真实产品与事实；Flowith 模板首帧+10 秒片约 708 credits，生成费用按平台计。重新渲染示例需 Node 18+、ffmpeg、Python（numpy、pillow）与本机 Chrome/Chromium。本机已核文件树：200 人(board)/1000 条(prompts)与 README 一致；成片质量、一致性与转化效果未独立复现。代码 MIT；characters/boards/personas/prompts/clips/example films 及 docs 图像为 CC BY 4.0，需署名“AI UGC Ad Kit by Flowith”；Inter/Noto Sans SC 为 SIL OFL；音乐由代码合成。发布必须保留 AI 生成标识，不得把虚构人物说成真实顾客、不得写假评测/假证言、不得做健康/功效宣称，不得模仿真人，未成年人与性内容禁止。
- 维护状态：近90天有提交；30 天提交 3 次，90 天提交 3 次。
- 许可：[MIT（代码）+ CC BY 4.0（内容）](https://github.com/flowith-ai/ai-ugc-ad-kit/blob/8bd0d34ea44a2aabaef42e0a14f503b7be45224d/LICENSE)；开放许可证已核验。代码（scripts/、motion/*.html、package.json）为 MIT（Copyright 2026 Flowith）；library/、media/、release 片与 docs 图像为 CC BY 4.0，需署名 AI UGC Ad Kit by Flowith；Inter/Noto Sans SC 为 SIL OFL 1.1；生成内容与平台条款另计。
- 功能核验：2026-12-11；[来源1](https://github.com/flowith-ai/ai-ugc-ad-kit/blob/8bd0d34ea44a2aabaef42e0a14f503b7be45224d/README.md#L5) · [来源2](https://github.com/flowith-ai/ai-ugc-ad-kit/blob/8bd0d34ea44a2aabaef42e0a14f503b7be45224d/README.md#L6) · [来源3](https://github.com/flowith-ai/ai-ugc-ad-kit/blob/8bd0d34ea44a2aabaef42e0a14f503b7be45224d/README.md#L7) · [来源4](https://github.com/flowith-ai/ai-ugc-ad-kit/blob/8bd0d34ea44a2aabaef42e0a14f503b7be45224d/README.md#L9) · [来源5](https://github.com/flowith-ai/ai-ugc-ad-kit/blob/8bd0d34ea44a2aabaef42e0a14f503b7be45224d/README.md#L11) · [来源6](https://github.com/flowith-ai/ai-ugc-ad-kit/blob/8bd0d34ea44a2aabaef42e0a14f503b7be45224d/README.md#L36) · [来源7](https://github.com/flowith-ai/ai-ugc-ad-kit/blob/8bd0d34ea44a2aabaef42e0a14f503b7be45224d/README.md#L53) · [来源8](https://github.com/flowith-ai/ai-ugc-ad-kit/blob/8bd0d34ea44a2aabaef42e0a14f503b7be45224d/README.md#L57) · [来源9](https://github.com/flowith-ai/ai-ugc-ad-kit/blob/8bd0d34ea44a2aabaef42e0a14f503b7be45224d/README.md#L84) · [来源10](https://github.com/flowith-ai/ai-ugc-ad-kit/blob/8bd0d34ea44a2aabaef42e0a14f503b7be45224d/README.md#L88) · [来源11](https://github.com/flowith-ai/ai-ugc-ad-kit/blob/8bd0d34ea44a2aabaef42e0a14f503b7be45224d/README.md#L89) · [来源12](https://github.com/flowith-ai/ai-ugc-ad-kit/blob/8bd0d34ea44a2aabaef42e0a14f503b7be45224d/README.md#L90) · [来源13](https://github.com/flowith-ai/ai-ugc-ad-kit/blob/8bd0d34ea44a2aabaef42e0a14f503b7be45224d/README.md#L95) · [来源14](https://github.com/flowith-ai/ai-ugc-ad-kit/blob/8bd0d34ea44a2aabaef42e0a14f503b7be45224d/README.md#L97) · [来源15](https://github.com/flowith-ai/ai-ugc-ad-kit/blob/8bd0d34ea44a2aabaef42e0a14f503b7be45224d/LICENSE-CONTENT.md#L3)。

## [Anatomy Reveal](https://github.com/annnguyentt/anatomy-reveal-skill)

Agent Skill（Anatomy 等距 3D 几何模板）：从实物照片或名称出发，按真实毫米尺寸重建大量小凸部件组成的等距剖面几何，产出 30fps 静音 MP4 reveal 短片和可交互拆解页；默认 9:16 1080×1920、10s，可选 4:5/1:1/16:9 与 3–60s 时长，包含翻转入场、微距细节、单一功能演示、爆炸拆解与回装，自适应运动模糊最高 40 子帧、白纸墨线风格。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：是 Agent Skill + 本地模板脚本，不是文生视频模型、通用 3D/CAD 建模器或带音频成片工具：几何由宿主模型按真实尺寸/拆解资料/假设重建，照片只作参考且禁止描摹、嵌图或像素映射；部件须为可分离凸体且不得互穿，校验覆盖几何/穿模与逐帧渲染，不保证真实结构、工程安全或商标权利。需能执行 shell/读写文件的宿主 agent、Node 20+、Chrome/Chromium/Edge（找不到设 CHROME_PATH）、FFmpeg、ImageMagick 7，脚手架会安装 puppeteer-core。作者口径 Hero 对象 100–150 部件、对象 2–4 小时 + 影片约 1 小时，渲染约每 1 秒成片需 2 分钟；影片默认无声（可另配音轨），3–60s 但 >12s 应加镜头而非仅拉伸；单次连续镜头，默认中性标注、仅要求忠实复刻时画 logo/商标；产品名归各自所有者、与厂商无关联；template/kit 来自 Anatomy（MIT）；MIT 覆盖仓库，未安装、未实跑。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 1 次。
- 许可：[MIT（含 Anatomy MIT 模板）](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/LICENSE)；开放许可证已核验。仓库 LICENSE 为 MIT（Copyright 2026 Ann Nguyen）；template/kit 来自 Anatomy（MIT，Copyright 2026 Ryan），见 THIRD_PARTY_NOTICES.md；README 请求复用/改写/学习时署名 Ann Nguyen（非额外法律条款）。Node.js、Chrome/Chromium/Edge、FFmpeg、ImageMagick 7、puppeteer-core、宿主模型/联网搜索、示例中产品名称与商标另计；用户上传照片/资料与输出权利自行核验。
- 功能核验：2026-12-25；[来源1](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/README.md#L3) · [来源2](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/README.md#L5) · [来源3](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/README.md#L6) · [来源4](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/README.md#L8) · [来源5](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/README.md#L10) · [来源6](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/README.md#L21) · [来源7](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/README.md#L22) · [来源8](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/README.md#L23) · [来源9](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/README.md#L24) · [来源10](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/README.md#L61) · [来源11](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/README.md#L63) · [来源12](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/README.md#L86) · [来源13](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/README.md#L90) · [来源14](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/SKILL.md#L3) · [来源15](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/SKILL.md#L5) · [来源16](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/SKILL.md#L31) · [来源17](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/SKILL.md#L43) · [来源18](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/SKILL.md#L47) · [来源19](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/SKILL.md#L67) · [来源20](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/SKILL.md#L72) · [来源21](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/SKILL.md#L74) · [来源22](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/SKILL.md#L76) · [来源23](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/SKILL.md#L80) · [来源24](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/SKILL.md#L82) · [来源25](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/SKILL.md#L85) · [来源26](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/LICENSE#L1) · [来源27](https://github.com/annnguyentt/anatomy-reveal-skill/blob/dd01e1c04559d79002da07862e26f8a5c2a07644/THIRD_PARTY_NOTICES.md#L3)。

## [YouTube Agent Skill](https://github.com/Jakeschincariol/youtube-agent-skill)

Jake Schincariol 的 YouTube 频道运营 Skill 包（11 个 Claude Skills + 6 个零依赖 Python 3 工具，README 称免注册、免 API Key）：/yt-script 按 21 条开头钩子公式写 5 个候选并用 hookscore.py 打分，再出带 [ON SCREEN] 节拍的完整口播脚本与 150 wpm 时长估算；/yt-package 把标题与缩略图当一对做截断/重复/空泛检查（title.py）；/yt-edit 从 SRT/VTT/Whisper JSON 转写输出剪辑决策表（死气、filler、重说，带时间码，deadair.py，不碰媒体）；/yt-retention 读 YouTube Studio 观众留存导出 CSV，用 retention.py 给 hook leak（前 30 秒流失 <25% 为健康）、cliff 与 slide；/yt-shorts 从长视频挖 20–55 秒自洽 Shorts 并为每条写新首句与循环点；/yt-viral 用 swipe.py 按相对各自频道中位数的倍数排序垂类爆款（需每频道 ≥4 条，仅公开列表）；另有 /yt-seo（描述、值得加的标签与 3 个目标搜索词）、/yt-chapters（按 YouTube 规则校验章节，chapters.py）、/yt-comment（评论四分法与口吻回复）、/yt-plan（按实际工时排一周）与 /yt-audit（全频道只给一个最优先修法）；全包读 ~/.claude/youtube/voice.md 声音档案，输出停在复制块并问 ship it, or change it?，从不发布。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：频道运营 Skill 包，不是发布器、自动剪辑器或代运营系统：所有技能 writes 后由用户自己上传发布，不登录账号、不抓取非公开数据；yt-edit 只把转写转成剪辑决策表不触碰媒体（录屏/静音 demo 会让 40% 语音删减的时长估算失真须对照素材）；yt-retention 需用户自己从 Studio 导出留存 CSV 或粘贴图表；yt-viral 只读公开列表且输入 collected.json 由用户以 yt-dlp --flat-playlist、公开页或手工清单自行收集，少于 4 条/频道会跳过；yt-shorts 的选段是转写启发式，仍需人工复核。不是爆款预测工具：hookscore.py 是启发式，作者在 5 个频道 top-8/bottom-8 共 74 条真实短视频 hooks 上校准，能区分故意做差的 hook 与真实 hook，但在同一创作者自身命中与未命中之间几乎没有区分，低分只提示复查、高分不是承诺；公式分类只针对标题文字，不是爆款归因。宿主依赖：Claude Code / 插件市场（.claude-plugin/marketplace.json）或支持 Agent Skills 的宿主；没有 Claude Code 时把单个 SKILL.md 当模式粘贴可用，但会失去 6 个 Python 工具（yt-script、yt-retention、yt-edit 的主要价值）；工具需本机 Python 3（README 称零依赖），本条目未安装未实跑，也未逐项验证 11 个技能的实际输出质量。README 要求技能不得编造数字、结果或来源，缺数据须询问；YouTube 平台规则、创作者视频与声音档案（voice.md）、以及 yt-dlp 等第三方工具的许可与条款由使用者自行核验。
- 维护状态：91–365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[MIT](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/LICENSE#L1)；开放许可证已核验。根 LICENSE 为 MIT（Copyright (c) 2026 Jake Schincariol），plugin.json 亦声明 MIT。仓库不含第三方依赖（6 个工具仅用 Python 3 标准库）；用户自有视频、声音档案 voice.md、YouTube 平台数据与规则、以及可选外部工具如 yt-dlp 的许可与条款另计。
- 功能核验：2026-12-27；[来源1](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L3) · [来源2](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L6) · [来源3](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L7) · [来源4](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L8) · [来源5](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L9) · [来源6](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L10) · [来源7](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L11) · [来源8](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L14) · [来源9](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L30) · [来源10](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L36) · [来源11](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L41) · [来源12](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L46) · [来源13](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L54) · [来源14](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L55) · [来源15](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L56) · [来源16](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L59) · [来源17](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L60) · [来源18](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L61) · [来源19](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L64) · [来源20](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L68) · [来源21](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L84) · [来源22](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L89) · [来源23](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L95) · [来源24](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L99) · [来源25](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L104) · [来源26](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/README.md#L109) · [来源27](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/skills/yt-script/hooks.json#L3) · [来源28](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/skills/yt-script/SKILL.md#L37) · [来源29](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/skills/yt-script/SKILL.md#L29) · [来源30](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/skills/yt-retention/SKILL.md#L15) · [来源31](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/skills/yt-retention/SKILL.md#L24) · [来源32](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/skills/yt-edit/SKILL.md#L12) · [来源33](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/skills/yt-edit/SKILL.md#L32) · [来源34](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/skills/yt-viral/SKILL.md#L12) · [来源35](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/skills/yt-viral/SKILL.md#L29) · [来源36](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/skills/yt-shorts/SKILL.md#L16) · [来源37](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/templates/voice.md#L3) · [来源38](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/.claude-plugin/plugin.json#L2) · [来源39](https://github.com/Jakeschincariol/youtube-agent-skill/blob/a2feb2104981a375ffd4f87ee04f4f5344ac43c6/LICENSE#L1)。

## [GSAP Skills](https://github.com/greensock/gsap-skills)

官方 Agent Skills，指导 coding agent 使用 GSAP 时间线、动效和插件。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：网页动画 Skill，需要宿主 Agent；渲染成视频需配合视频工具，GSAP 产品许可另核。
- 维护状态：91–365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[MIT](https://github.com/greensock/gsap-skills/blob/aed9cfd3277740755f6bfc1155c7aa645403b760/LICENSE)；开放许可证已核验。Skills 仓库根 LICENSE 为 MIT；GSAP 库和第三方素材按各自条款。
- 功能核验：2026-11-21；[来源1](https://github.com/greensock/gsap-skills/blob/aed9cfd3277740755f6bfc1155c7aa645403b760/README.md#L23)。

## [Narrator AI CLI Skill](https://github.com/NarratorAI-Studio/narrator-ai-cli-skill)

指导 Agent 调用 narrator-ai-cli 自动制作影视解说视频。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：是 CLI 的机器可读 Skill，不是独立渲染引擎；后端服务和模板另计。
- 维护状态：91–365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[MIT](https://api.github.com/repos/NarratorAI-Studio/narrator-ai-cli-skill/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/NarratorAI-Studio/narrator-ai-cli-skill/blob/4b17c6f2175bd532c92db778a847f8fb6bdd3177/README.md#L9)。

## [OpenClip Agent Skills](https://github.com/OpenClip-App/agent-skills)

为 Agent 提供长视频切片、转录、转换、缩略图、抠图和 UGC 创意 Skill。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：Skill 驱动托管 OpenClip MCP；视频和凭证会经过外部服务。
- 维护状态：91–365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[MIT](https://api.github.com/repos/OpenClip-App/agent-skills/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/OpenClip-App/agent-skills/blob/ea02c98db69c437616df1db4a4400cde1f4a0832/README.md#L1)。

## [MCP Video Editing](https://github.com/mfortne/mcp-video-editing)

以 MCP、Python 库和 CLI 封装 FFmpeg、HyperFrames 与本地复用流程。

- 分类：Agent Skills、MCP 与剪辑工具；核心候选。
- 适用边界：实际效果依赖外部工具版本；项目与 Kinocut 同类但并非同一仓库。
- 维护状态：91–365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[Apache-2.0](https://api.github.com/repos/mfortne/mcp-video-editing/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/mfortne/mcp-video-editing/blob/97ecab83d26c24bfe77be663784399b203b1fa55/README.md#L3)。

## [HyperFrames](https://github.com/heygen-com/hyperframes)

基于 HTML/CSS/JS 的代码视频与 Agent Skill 生态，可从 Remotion 等迁移并逐帧验证。

- 分类：Code-to-video 与动效；核心候选。
- 适用边界：项目与 HeyGen 托管生成服务是不同层级；具体模板和外部素材许可另计。
- 维护状态：近90天有提交；30 天提交 1707 次，90 天提交 5003 次。
- 许可：[Apache-2.0](https://api.github.com/repos/heygen-com/hyperframes/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/heygen-com/hyperframes/blob/234fb1aeef13f8d86b4f7f4cb1af624db3a81ec2/README.md#L5)。

## [Remotion](https://github.com/remotion-dev/remotion)

用 React/TypeScript 以代码创建和渲染视频的基础框架。

- 分类：Code-to-video 与动效；受限许可。
- 适用边界：是通用代码视频基础设施，不自带 Agent 规划或生成模型。
- 维护状态：近90天有提交；30 天提交 3833 次，90 天提交 8587 次。
- 许可：[Remotion License](https://github.com/remotion-dev/remotion/blob/51fd2b4a06a2b2ff0d4eb058dfe4db2b7275bac3/LICENSE.md)；源码可见但非 OSI 开源。个人、非营利及小型组织可免费使用；达到条件的营利组织需要公司许可，不是常规 OSI 开源
- 功能核验：2026-11-12；[来源1](https://github.com/remotion-dev/remotion/blob/51fd2b4a06a2b2ff0d4eb058dfe4db2b7275bac3/README.md#L2)。

## [cinetic](https://github.com/Leonxlnx/cinetic)

为 coding agent 设计的动效制作 Skill（Cinetic Studio 3.1）：给一段发布、演示、更新或解说简报即协助写脚本、动画画面、卡音乐、检查导出，交付成片与可改源码；默认 1920×1080 60fps，Codex/Claude Code 插件同时含既有 v2 Remotion 套件供旧项目继续使用。

- 分类：Code-to-video 与动效；核心候选。
- 适用边界：v3 本地工具需 Python 3.10+ 与 FFmpeg（libx264/ffprobe），绘图、音频与审片工具另需 numpy、scipy、skia-python、uharfbuzz、opencv-python-headless，Canvas 逐帧导出可选 Playwright 与本地 Chromium；宿主为 Codex/Claude Code 插件或 skills 目录，最终质感取决于简报、分镜描述与审美微调，仓库示例与 field tests 为作者自测、未独立复现；Studio 音效目录为外链录音按各自条款并须随片署名，发布片及第三方资产与 skill 包分离；选用 v2 Remotion 套件另需 Node 22+、ffmpeg 6+ 与首渲 headless Chromium，且 Remotion 对 3 人以上公司需公司授权；与同作者 taste-skill 属不同产品线勿混安装名。2026-12-28 按来源帖刷新至 v3.1 提交更新，此前 v2 口径证据已替换。
- 维护状态：近90天有提交；30 天提交 30 次，90 天提交 1153 次。
- 许可：[MIT](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 MIT（Copyright (c) 2026 Leonxlnx）；Studio 音效目录为外链录音按各自条款并须随片署名，发布片及第三方资产与 skill 包分离；Remotion 渲染器另有其许可（3 人以下公司免费，较大营利团队需公司授权）。
- 功能核验：2026-12-28；[来源1](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/README.md#L18) · [来源2](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/README.md#L20) · [来源3](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/README.md#L31) · [来源4](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/README.md#L36) · [来源5](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/README.md#L43) · [来源6](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/README.md#L61) · [来源7](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/README.md#L64) · [来源8](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/README.md#L67) · [来源9](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/README.md#L95) · [来源10](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/README.md#L101) · [来源11](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/README.md#L104) · [来源12](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/README.md#L106) · [来源13](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/README.md#L138) · [来源14](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/README.md#L142) · [来源15](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/CHANGELOG.md#L11) · [来源16](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/CHANGELOG.md#L41) · [来源17](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/CHANGELOG.md#L45) · [来源18](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/CHANGELOG.md#L65) · [来源19](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/skills/cinetic-studio/SKILL.md#L3) · [来源20](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/skills/cinetic-studio/SKILL.md#L9) · [来源21](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/skills/cinetic-studio/SKILL.md#L26) · [来源22](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/skills/cinetic-studio/SKILL.md#L46) · [来源23](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/skills/cinetic-studio/SKILL.md#L59) · [来源24](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/docs/setup.md#L3) · [来源25](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/docs/setup.md#L5) · [来源26](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/docs/setup.md#L78) · [来源27](https://github.com/Leonxlnx/cinetic/blob/07e41b240ad41e3831732b2257e491882b6c4ef3/LICENSE#L1)。

## [raea](https://github.com/shinyobjectz/raea)

Render Anything Engine：用 React/TypeScript 写视频、动效、3D 与游戏，在本地 GPU 渲染；桌面 app 提供聊天、时间线、3D 场景漫游、Review 与 Index，CLI 支持 render/play/check/cut/export-game，并内置 agent skills。

- 分类：Code-to-video 与动效；核心候选。
- 适用边界：实验性发布、更新频繁；Linux/Windows 尤其不稳定。支持 macOS Apple Silicon、Linux x86_64、Windows x86_64；Windows 需 DirectX 12 或 Vulkan 驱动。引擎与 app 免费，Pro 增加云存储/跨机搜索/发布，Team 最多 5 人；FSL-1.1-ALv2 禁止竞争性产品，各版本发布两年后转 Apache-2.0。示例片源、模型、纹理、声音、二进制运行时与第三方组件（Bevy、FFmpeg 等）许可另计；raea-films 代码为 Apache-2.0，但模型/贴图/声音需免费账号。
- 维护状态：近90天有提交；30 天提交 936 次，90 天提交 2595 次。
- 许可：[FSL-1.1-ALv2](https://github.com/shinyobjectz/raea/blob/53956114ad444ba7f7eff4c6cf78392fad424225/LICENSE)；源码可见但非 OSI 开源。仓库根 LICENSE 为 Functional Source License 1.1（ALv2 Future License），禁止将软件用于替代 raea 或其现有产品的商业产品/服务，各版本发布两年后转 Apache-2.0；Pro/Team 托管服务另有条款；LICENSES/ 逐项列出 Bevy、FFmpeg、QuickJS 等第三方依赖许可，示例媒体与 raea-films 资产另计。
- 功能核验：2026-12-08；[来源1](https://github.com/shinyobjectz/raea/blob/53956114ad444ba7f7eff4c6cf78392fad424225/README.md#L13) · [来源2](https://github.com/shinyobjectz/raea/blob/53956114ad444ba7f7eff4c6cf78392fad424225/README.md#L42) · [来源3](https://github.com/shinyobjectz/raea/blob/53956114ad444ba7f7eff4c6cf78392fad424225/README.md#L55) · [来源4](https://github.com/shinyobjectz/raea/blob/53956114ad444ba7f7eff4c6cf78392fad424225/README.md#L68) · [来源5](https://github.com/shinyobjectz/raea/blob/53956114ad444ba7f7eff4c6cf78392fad424225/README.md#L75) · [来源6](https://github.com/shinyobjectz/raea/blob/53956114ad444ba7f7eff4c6cf78392fad424225/README.md#L96) · [来源7](https://github.com/shinyobjectz/raea/blob/53956114ad444ba7f7eff4c6cf78392fad424225/README.md#L101) · [来源8](https://github.com/shinyobjectz/raea/blob/53956114ad444ba7f7eff4c6cf78392fad424225/README.md#L124) · [来源9](https://github.com/shinyobjectz/raea/blob/53956114ad444ba7f7eff4c6cf78392fad424225/README.md#L145)。

## [Bloodshot](https://github.com/anomalyco/bloodshot)

Anomaly（OpenCode 母公司）开源的代码优先电影引擎：用 Blood 语言把整部影片写成 t_ns -> Frame 的确定性程序，单文件编译为约 5 MB 原生二进制（Linux/Windows 另需 wgpu-native、FFmpeg 与系统媒体/字体库）、逐帧独立渲染；在同一代码库内完成 3D 程序化建模与贴图（车床/扫掠/放样/样条/SDF 布尔与雕刻、glTF/GLB 导入导出）、路径追踪与 OpenPBR 着色、流体/布料/火焰/碎裂/毛发等模拟与特效、2D 动态字与合成、剪辑时间线，以及拟音/音乐合成与 BS.1770-4 响度母带；CPU 毫秒级逐帧检查、--pick 像素检视、catalog API 搜索与 --set 免重编译调参面向 Agent 快速迭代，并附 skills/bloodshot Agent Skill 与示例长片 Celadon（2 秒 3D 路径追踪）/Copper Relay（2.5 秒 2D+音频）。

- 分类：Code-to-video 与动效；核心候选。
- 适用边界：代码成片引擎与 Agent Skill，不是生成式视频模型、云端 SaaS 或一键出片服务：影片必须由人或宿主 coding agent 用 Blood 编写并逐帧验收，效果依赖场景代码、材质与渲染设置，仓库示例与性能口径为作者自测、未独立复现。仍属极早期：README 明示 0.1.0 在 1.0 前无向后兼容、目标 Blood 0.0.23，setup 会按 scripts/BLOOD_SHA 在本地安装固定工具链。平台分叉明显：正式发行只有 macOS arm64（签名公证）与 Linux x86_64（ed25519 签名）独立 CLI（含 Homebrew/AUR），源码构建需 macOS 15+ Apple Silicon + Xcode 命令行工具或 Linux 系统包；Windows x64 仅实验性源码构建、无已发布下载与 bloodshot update、frames 命令不可用（改用 review）。路径追踪在 Apple Silicon 用硬件加速 MetalRT、Linux 无头走 CPU/WGSL，最终帧需回主存，部分效果/调色仍为 CPU 路径。帖子所称“5 MB 原生文件、跨设备跨应用协作”：README 的约 5 MB 是每部影片编译后的单文件原生二进制，且仅在 macOS 为系统框架（可选 OIDN），Linux/Windows 还需 wgpu-native、FFmpeg 与系统媒体/字体库；可跨机器的是确定性逐帧预览/校验/分段渲染（任意机器任意顺序得到相同像素与音频），换机器继续改片需带 Blood 源码工程与对应工具链，二进制不是可编辑工程。帖子所称“声音克隆”未见文档与代码：README 与仓库树只记录拟音/音乐合成、采样触发、对白闪避、BS.1770-4 响度母带与角色口型 viseme，没有语音克隆功能。第三方另计：捆绑字体为 SIL OFL 1.1、NASA Moon Kit 数据需署名、LTC sheen 表为 Apache-2.0、optional OpenImageDenoise 与 FFmpeg 编码器构建（HEVC 的 libx265 路线为 GPL 构建）各自许可；bloodshot update 只更新直装渠道，拒绝 Homebrew/AUR/Nix 安装。未安装、未实跑。
- 维护状态：近90天有提交；30 天提交 803 次，90 天提交 803 次。
- 许可：[MIT](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/LICENSE#L1)；开放许可证已核验。根仓库 LICENSE 为 MIT（Copyright (c) 2026 Anomaly）；捆绑字体为 SIL OFL 1.1、NASA Moon Kit 数据需署名、LTC sheen 查表为 Apache-2.0、Mie 散射函数为 MIT，详见 THIRD-PARTY-NOTICES.md；Blood 语言与固定工具链、OpenImageDenoise、FFmpeg 编码器构建（libx265 路线为 GPL）及示例素材各自许可另计。
- 功能核验：2026-12-28；[来源1](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/README.md#L7) · [来源2](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/README.md#L14) · [来源3](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/README.md#L17) · [来源4](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/README.md#L20) · [来源5](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/README.md#L25) · [来源6](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/README.md#L28) · [来源7](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/README.md#L32) · [来源8](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/README.md#L35) · [来源9](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/README.md#L37) · [来源10](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/README.md#L39) · [来源11](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/README.md#L41) · [来源12](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/README.md#L48) · [来源13](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/README.md#L60) · [来源14](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/README.md#L86) · [来源15](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/README.md#L100) · [来源16](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/docs/setup.md#L129) · [来源17](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/docs/setup.md#L212) · [来源18](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/docs/setup.md#L218) · [来源19](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/skills/bloodshot/SKILL.md#L3) · [来源20](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/skills/bloodshot/SKILL.md#L10) · [来源21](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/skills/bloodshot/SKILL.md#L17) · [来源22](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/docs/films.md#L10) · [来源23](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/docs/films.md#L26) · [来源24](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/LICENSE#L1) · [来源25](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/THIRD-PARTY-NOTICES.md#L7) · [来源26](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/THIRD-PARTY-NOTICES.md#L22) · [来源27](https://github.com/anomalyco/bloodshot/blob/cb8310be0143c42e8ef09e8e6b03e89f4c35a28d/THIRD-PARTY-NOTICES.md#L28)。

## [Manim Community](https://github.com/ManimCommunity/manim)

用 Python 编程制作数学与知识讲解动画的视频引擎。

- 分类：Code-to-video 与动效；核心候选。
- 适用边界：适合代码化讲解；不是自动生成内容的 AI Agent，渲染依赖和字体等另计。
- 维护状态：近90天有提交；30 天提交 29 次，90 天提交 86 次。
- 许可：[MIT](https://github.com/ManimCommunity/manim/blob/ab7f9527fa2b37893aacc367e21b723845f44ef0/LICENSE)；开放许可证已核验。已核验项目许可文件；第三方组件、素材与托管服务另计。
- 功能核验：2026-11-20；[来源1](https://github.com/ManimCommunity/manim/blob/ab7f9527fa2b37893aacc367e21b723845f44ef0/README.md#L20)。

## [Lemo Opuscar](https://github.com/lemomo-ai/lemo-opuscar)

提供电影风格、示例与 STYLE.md 指引，供 coding agent 用代码制作视频。

- 分类：Code-to-video 与动效；受限许可。
- 适用边界：项目建议使用 Claude 并提高推理强度；复用演示中的素材、人物、品牌与声音需分别核验。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 132 次。
- 许可：[MIT 代码 + CC BY-NC 文档（附加许可）](https://github.com/lemomo-ai/lemo-opuscar/blob/f9e204293930952b61ba921cd8944d05f121beee/LICENSE)；复合/条件许可。代码为 MIT；Markdown 文档为 CC BY-NC 4.0，另允许为自制或客户影片阅读、修改并随项目文件交付；超出该范围的商业使用需要许可。示例素材及部分配音另有限制。
- 功能核验：2026-11-21；[来源1](https://github.com/lemomo-ai/lemo-opuscar/blob/f9e204293930952b61ba921cd8944d05f121beee/README.md#L7)。

## [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion)

艺术动画技能：36 张风格配方卡、9 种解说语法、8 种参数化片段与口播整片参考代码，让 coding agent 先设计一帧再让它动起来。

- 分类：Code-to-video 与动效；核心候选。
- 适用边界：README 正文写 36 种风格，而样片总览与图注仍写 35 种（帖子也称 35），口径不一致，以正文与配方卡为准；35 格总览刻意复用同一构图（风格变、场景不变），不代表各风格的通用构图；完整样片需另行下载，效果取决于宿主 agent 与渲染环境。
- 维护状态：近90天有提交；30 天提交 8 次，90 天提交 37 次。
- 许可：[MIT](https://github.com/alchaincyf/huashu-art-motion/blob/9febcecee7e146cc2785beead188a5ae0e21eb65/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 MIT；风格配方引用的艺术家作品、字体与音效素材按各自条款与著作权期限核验。
- 功能核验：2026-12-03；[来源1](https://github.com/alchaincyf/huashu-art-motion/blob/9febcecee7e146cc2785beead188a5ae0e21eb65/README.md#L9) · [来源2](https://github.com/alchaincyf/huashu-art-motion/blob/9febcecee7e146cc2785beead188a5ae0e21eb65/README.md#L11) · [来源3](https://github.com/alchaincyf/huashu-art-motion/blob/9febcecee7e146cc2785beead188a5ae0e21eb65/README.md#L76)。

## [GiveMotion](https://github.com/givemotion/givemotion)

MIT 代码视频引擎：Agent 用单文件 HTML/CSS/JS 搭片，通过 check 查越界/重叠/对比度/节奏、snapshot 生成接触表、review/analyze 按节拍与参考片核对，再逐段渲染 MP4；零 npm 运行依赖，支持 12 种风格、竖屏、透明叠加与按 data 批量出多版本。

- 分类：Code-to-video 与动效；核心候选。
- 适用边界：需 Node.js 20+ 与 ffmpeg，Chrome 由本机探测或自动下载；不是生成模型，不能生成真实或照片级素材，只做代码动效、图表、UI 演示与字卡。画质与耗时取决于所用 Agent 模型（作者 12 种风格单次测试 9.8–45.4 分钟、147k–222k tokens），费用是 Agent token 成本而非引擎费用。作者对比 Remotion/HyperFrames 的结果是每题 1–2 次、单机、AI 评委的小样本，不构成最终基准。样片与实验为作者结果，未独立复现；7 款字体为 OFL，第三方依赖与素材见 THIRD_PARTY_NOTICES，生成内容中的商标与事实需自行核验。
- 维护状态：近90天有提交；30 天提交 21 次，90 天提交 276 次。
- 许可：[MIT](https://github.com/givemotion/givemotion/blob/6e0a75b434db1c039406ca979db5938e65c317c2/LICENSE)；开放许可证已核验。仓库 LICENSE 为 MIT（Copyright 2026 Leonardo Grigorio and givemotion contributors）；7 款字体为 OFL，Chrome、ffmpeg、第三方依赖与示例素材见 THIRD_PARTY_NOTICES，生成内容的商标与事实需自行核验。
- 功能核验：2026-12-08；[来源1](https://github.com/givemotion/givemotion/blob/6e0a75b434db1c039406ca979db5938e65c317c2/README.md#L8) · [来源2](https://github.com/givemotion/givemotion/blob/6e0a75b434db1c039406ca979db5938e65c317c2/README.md#L12) · [来源3](https://github.com/givemotion/givemotion/blob/6e0a75b434db1c039406ca979db5938e65c317c2/README.md#L87) · [来源4](https://github.com/givemotion/givemotion/blob/6e0a75b434db1c039406ca979db5938e65c317c2/README.md#L110) · [来源5](https://github.com/givemotion/givemotion/blob/6e0a75b434db1c039406ca979db5938e65c317c2/README.md#L121) · [来源6](https://github.com/givemotion/givemotion/blob/6e0a75b434db1c039406ca979db5938e65c317c2/README.md#L128) · [来源7](https://github.com/givemotion/givemotion/blob/6e0a75b434db1c039406ca979db5938e65c317c2/README.md#L148) · [来源8](https://github.com/givemotion/givemotion/blob/6e0a75b434db1c039406ca979db5938e65c317c2/README.md#L153) · [来源9](https://github.com/givemotion/givemotion/blob/6e0a75b434db1c039406ca979db5938e65c317c2/README.md#L186)。

## [anidoodle](https://github.com/alexgreensh/anidoodle)

用代码画手绘插画与动画：32 种笔触风格，覆盖插画、绘制延时、讲解片、互动网页艺术与配乐成片，同一份源码在任何机器、任何尺寸重绘同一画面。

- 分类：Code-to-video 与动效；核心候选。
- 适用边界：声音素材包需单独下载（约 373 MB，按哈希校验，agent 会先征求同意）；配乐由代码谱写并用 check 脚本校验调性、响度与掩蔽；77 秒发布片是作者自制示例，不代表任意输入的效果；自带图像参考需使用者自行取得授权。
- 维护状态：近90天有提交；30 天提交 1 次，90 天提交 129 次。
- 许可：[Apache-2.0](https://github.com/alexgreensh/anidoodle/blob/4ae27d2c281fcfd01bce87ab13dc5ad4df81a795/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 Apache-2.0；单独下载的声音素材包与用户自带图像按各自许可核验。
- 功能核验：2026-12-03；[来源1](https://github.com/alexgreensh/anidoodle/blob/4ae27d2c281fcfd01bce87ab13dc5ad4df81a795/README.md#L11) · [来源2](https://github.com/alexgreensh/anidoodle/blob/4ae27d2c281fcfd01bce87ab13dc5ad4df81a795/README.md#L14) · [来源3](https://github.com/alexgreensh/anidoodle/blob/4ae27d2c281fcfd01bce87ab13dc5ad4df81a795/README.md#L104)。

## [15 Motion Design Styles](https://github.com/Vincentwei1021/mg-styles-15)

15 种 MG 动态设计风格各一支 10 秒成片，全部由 Claude Opus 5.5 写代码做出，每支公开风格说明、完整提示词与全部源码。

- 分类：Code-to-video 与动效；核心候选。
- 适用边界：成片不是模型直出视频：每支片是一张按 window.renderAt(t) 绘帧的网页，再由无头浏览器逐帧抓取合成；风格与提示词是作者一次性实验的产物，换宿主 agent 或渲染环境未必复现同样效果；仓库带作者打赏入口。
- 维护状态：近90天有提交；30 天提交 20 次，90 天提交 49 次。
- 许可：[MIT](https://github.com/Vincentwei1021/mg-styles-15/blob/96dbd78980df351f416f2940513c3cb32dfff504/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 MIT；样片中的字体、音效与第三方素材按各自条款核验。
- 功能核验：2026-12-03；[来源1](https://github.com/Vincentwei1021/mg-styles-15/blob/96dbd78980df351f416f2940513c3cb32dfff504/README.md#L5) · [来源2](https://github.com/Vincentwei1021/mg-styles-15/blob/96dbd78980df351f416f2940513c3cb32dfff504/README.md#L32) · [来源3](https://github.com/Vincentwei1021/mg-styles-15/blob/96dbd78980df351f416f2940513c3cb32dfff504/README.md#L38)。

## [SenseNova Code2Video](https://github.com/OpenSenseNova/SenseNova-6.8-Code2Video)

用小型开放模型生成可执行代码并渲染短视频。

- 分类：Code-to-video 与动效；核心候选。
- 适用边界：当前聚焦纯代码短视频；模型权重、推理环境和生成工具许可需分别核验。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 3 次。
- 许可：[待核验](https://github.com/OpenSenseNova/SenseNova-6.8-Code2Video/blob/776ae79824e338ba5d63fef66167455edc94ad26/README.md)；许可待核验。未找到根目录许可证；模型权重和代码复用条件需另行确认
- 功能核验：2026-11-12；[来源1](https://github.com/OpenSenseNova/SenseNova-6.8-Code2Video/blob/776ae79824e338ba5d63fef66167455edc94ad26/README.md#L3)。

## [Manim](https://github.com/3b1b/manim)

面向数学讲解的 Python 动画引擎。

- 分类：Code-to-video 与动效；相邻基础设施。
- 适用边界：是通用动画工具且该仓库为 3Blue1Brown 版本，不是完整 AI 视频 Agent。
- 维护状态：91–365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[MIT](https://api.github.com/repos/3b1b/manim/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/3b1b/manim/blob/fafa083a4fb274bba9cabde0b6e2f50ba6da0622/README.md#L2)。

## [Motion Canvas](https://github.com/motion-canvas/motion-canvas)

用 TypeScript 和生成器函数创建动画、讲解和动态图形。

- 分类：Code-to-video 与动效；相邻基础设施。
- 适用边界：通用动画框架，Agent 能力来自上层 Skill 或宿主。
- 维护状态：91–365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[MIT](https://api.github.com/repos/motion-canvas/motion-canvas/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/motion-canvas/motion-canvas/blob/7b91435c301d530351dcf5ebb91dd139c002e405/README.md#L6)。

## [Claude Animation Base](https://github.com/JohnHeibel/ClaudeAnimationBase)

给 coding agent 的手绘卡通动画起步包：p5.js + p5.brush 的 Clawd 角色、31 种情绪与多视图、时间轴/镜头/纸纹/灯光 API、ANIMATION_GUIDE 规则与 headless 渲染器；agent 按指南先分镜、逐镜构建、渲染 contact sheet 自检，最后输出 MP4。

- 分类：Code-to-video 与动效；核心候选。
- 适用边界：需要 Node.js、Chrome 与 ffmpeg；无独显时 p5.brush 的水彩填充按秒/帧计，官方建议改用其它填充；Linux headless 会以 --no-sandbox 启动 Chrome，无 GPU 可加 --soft-gl，NVIDIA 云节点用 --gpu-angle=gl-egl 或 vulkan。它是 starter kit + 指南，不是打包 Skill，需要 coding agent 按 ANIMATION_GUIDE 写场景；内置 31 种情绪、视角、帽子与卡通水彩风格是作者资产与风格，不代表任意品牌或写实需求。帖子「效果最好」是发帖人主观，未做独立横评；仓库最后提交 2026-09-24，维护活跃度按指标判断。
- 维护状态：91–365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[MIT](https://github.com/JohnHeibel/ClaudeAnimationBase/blob/0ac8bf2b31942376cb6b8c4074715595d512acd2/LICENSE)；开放许可证已核验。仓库 LICENSE 为 MIT（版权 2026 John Heibel），package.json 写 MIT；p5.js、p5.brush、puppeteer-core、Chrome 与 ffmpeg 各自许可；生成的视频、角色设计与音乐素材的权利需使用者自行核验。
- 功能核验：2026-12-08；[来源1](https://github.com/JohnHeibel/ClaudeAnimationBase/blob/0ac8bf2b31942376cb6b8c4074715595d512acd2/README.md#L3) · [来源2](https://github.com/JohnHeibel/ClaudeAnimationBase/blob/0ac8bf2b31942376cb6b8c4074715595d512acd2/README.md#L9) · [来源3](https://github.com/JohnHeibel/ClaudeAnimationBase/blob/0ac8bf2b31942376cb6b8c4074715595d512acd2/README.md#L13) · [来源4](https://github.com/JohnHeibel/ClaudeAnimationBase/blob/0ac8bf2b31942376cb6b8c4074715595d512acd2/README.md#L17) · [来源5](https://github.com/JohnHeibel/ClaudeAnimationBase/blob/0ac8bf2b31942376cb6b8c4074715595d512acd2/README.md#L19) · [来源6](https://github.com/JohnHeibel/ClaudeAnimationBase/blob/0ac8bf2b31942376cb6b8c4074715595d512acd2/README.md#L23) · [来源7](https://github.com/JohnHeibel/ClaudeAnimationBase/blob/0ac8bf2b31942376cb6b8c4074715595d512acd2/README.md#L26) · [来源8](https://github.com/JohnHeibel/ClaudeAnimationBase/blob/0ac8bf2b31942376cb6b8c4074715595d512acd2/README.md#L28)。

## [three.js](https://github.com/mrdoob/three.js)

JavaScript 三维场景和渲染库，可为代码动效提供 3D 内容。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：通用渲染库，不自动输出视频；素材和 WebGL/WebGPU 环境需自行处理。
- 维护状态：近90天有提交；30 天提交 291 次，90 天提交 982 次。
- 许可：[MIT](https://github.com/mrdoob/three.js/blob/8b92052852735b67cfa8393f78e707b3f07a0eec/LICENSE)；开放许可证已核验。已核验项目许可文件；第三方组件、素材与托管服务另计。
- 功能核验：2026-11-20；[来源1](https://github.com/mrdoob/three.js/blob/8b92052852735b67cfa8393f78e707b3f07a0eec/README.md#L11)。

## [Godot](https://github.com/godotengine/godot)

用于构建二维和三维场景、交互及动画的开源游戏引擎。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：游戏引擎与视频自动生成系统不同，成片录制或导出需设计额外流程。
- 维护状态：近90天有提交；30 天提交 606 次，90 天提交 1812 次。
- 许可：[MIT](https://github.com/godotengine/godot/blob/73ca6be2cebd5192d8b279979d04f29ea45c266e/LICENSE.txt)；开放许可证已核验。已核验项目许可文件；第三方组件、素材与托管服务另计。
- 功能核验：2026-11-20；[来源1](https://github.com/godotengine/godot/blob/73ca6be2cebd5192d8b279979d04f29ea45c266e/README.md#L11)。

## [Motion](https://github.com/motiondivision/motion)

面向 JavaScript、React 和 Vue 的界面与布局动画库。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：通用动效组件；与视频渲染器配合使用，不直接提供视频 Agent。
- 维护状态：近90天有提交；30 天提交 294 次，90 天提交 1343 次。
- 许可：[MIT](https://github.com/motiondivision/motion/blob/cd009de7a4314e065d4d9df683057124792d5b34/LICENSE.md)；开放许可证已核验。已核验项目许可文件；第三方组件、素材与托管服务另计。
- 功能核验：2026-11-20；[来源1](https://github.com/motiondivision/motion/blob/cd009de7a4314e065d4d9df683057124792d5b34/README.md#L3)。

## [Blender](https://github.com/blender/blender)

覆盖建模、角色绑定、动画、渲染、合成和视频剪辑的 3D 创作套件。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：GitHub 仓库是官方镜像；第三方插件、模型和素材遵循各自许可。
- 维护状态：近90天有提交；30 天提交 863 次，90 天提交 3424 次。
- 许可：[GPL-2.0-or-later](https://github.com/blender/blender/blob/611d97903ad34434934f4cb1e586155c03eddd66/COPYING)；开放许可证已核验。COPYING 指向 GPL 许可正文；第三方资产和组件另计。
- 功能核验：2026-11-20；[来源1](https://github.com/blender/blender/blob/611d97903ad34434934f4cb1e586155c03eddd66/.github/README.md#L14)。

## [Babylon.js](https://github.com/BabylonJS/Babylon.js)

JavaScript 3D 场景、游戏与渲染引擎，可作为代码动效基础。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：默认是实时 3D 渲染引擎；视频编码需另接工具，官方提示演示 CDN 不用于生产。
- 维护状态：近90天有提交；30 天提交 330 次，90 天提交 599 次。
- 许可：[Apache-2.0](https://github.com/BabylonJS/Babylon.js/blob/6226e393cef4295d8509b8a83e82572b2af4c9c9/license.md)；开放许可证已核验。已核验项目许可文件；第三方组件、素材与托管服务另计。
- 功能核验：2026-11-20；[来源1](https://github.com/BabylonJS/Babylon.js/blob/6226e393cef4295d8509b8a83e82572b2af4c9c9/readme.md#L1)。

## [Humanoit](https://github.com/azakhary/humanoit)

浏览器 3D 角色编辑器（MetaHuman/Ornatrix/Marvelous Designer 工作流合一的 MIT 开源替代）：在 Chrome/Edge 中编辑人体比例与面部雕塑、表情、逐缕头发梳理/染色、2D 服装纸样缝合并模拟布料、动态肌肉/牙齿/手足/虹膜等细节，播放/保留动画帧并导出 .humanoit 项目、带骨骼 GLB、动画 rig GLB、OBJ、测量 CSV 与 PNG；通过本地 Companion（GPU/CPU 求解器）与 stdio MCP（配对、检查、面板/发色/服装染色共 5 个工具）接入 Agent。

- 分类：动画、3D 与编码基础组件；核心候选。
- 适用边界：MIT 只覆盖原创代码、文档、编辑器/Companion 与 3 张 Soft Porcelain v1 贴图；模型、数据、素材、第三方组件不含在 MIT 内（LICENSES.md）。浏览器端仅桌面 Chrome/Edge；必须安装 Humanoit Companion（首次就需，且下载约 440MB 编辑器文件/安装器/工具），源码需 Node.js 22.12+；不是纯网页开箱即用。Voice-to-face 需另备 MetaHuman Speech 许可资产（PrivateAssets/Speech/face.bin、DataDefs.h、encoder/decoder），仓库不附；布料模拟是单独 developer preview 设置（NeDO，macOS 需 uv/Xcode CLT，Windows 需 Git/uv/VS Build Tools；Intel Mac 的 pattern garment 不可用；AMD/Intel GPU 走 CPU；不保证每件布料收敛/无穿插）。可选肖像生成 3D 头发需 SAFE-Hair 权重/参考数据（约 1.2GB），仅限内部非商业研究；Stocking/After Hours 素材、Unreal/MetaHuman 角色数据、BodyParts3D CC BY 4.0、Infinite 3D Head Scan CC BY 3.0、MediaPipe、NeDO GPL-3.0/Apache-2.0 等各自条款，部分素材待权利复核/发布。Nano Banana/Tripo 在线生成会发提示与图片并可能收费。MCP 仅 5 个工具（配对/inspect/open_panel/发色/服装染色），默认 inspect-only，需在编辑器设置里开启 control；无通用脚本、选择器、截图、文件或 provider 接口，procedural grooming/garment construction via MCP 仍属未来工作；云-only 客户端无法连接，仅本地 stdio 客户端经 5 分钟一次性码与 loopback 配对（5867/15867/25867，Companion 5868）。导出 GLB/OBJ 可能含第三方资产，需逐项核对。仓库 2026-12-15 创建、637 stars/93 forks，新项目；未安装、未实跑。
- 维护状态：近90天有提交；30 天提交 624 次，90 天提交 624 次。
- 许可：[MIT（原创代码/文档 + Soft Porcelain 贴图）+ 第三方资产/模型各自条款](https://github.com/azakhary/humanoit/blob/8930d80a2d5f20c6e757915ed3e28734bcfde19c/LICENSE)；复合/条件许可。LICENSE 为 MIT（Copyright 2026 Avetis Zakharyan and Humanoit contributors）；LICENSES.md 明确 MIT 排除模型/数据/美术/媒体/第三方与待复核素材。Unreal/MetaHuman 角色数据受发布方条款、OpenRigLogic、BodyParts3D CC BY 4.0、Infinite 3D Head Scan CC BY 3.0、MediaPipe、SAFE-Hair 非商业研究、NeDO/NeDO-Metal 等各自条款。
- 功能核验：2026-12-17；[来源1](https://github.com/azakhary/humanoit/blob/8930d80a2d5f20c6e757915ed3e28734bcfde19c/README.md#L17) · [来源2](https://github.com/azakhary/humanoit/blob/8930d80a2d5f20c6e757915ed3e28734bcfde19c/README.md#L32) · [来源3](https://github.com/azakhary/humanoit/blob/8930d80a2d5f20c6e757915ed3e28734bcfde19c/README.md#L43) · [来源4](https://github.com/azakhary/humanoit/blob/8930d80a2d5f20c6e757915ed3e28734bcfde19c/README.md#L90) · [来源5](https://github.com/azakhary/humanoit/blob/8930d80a2d5f20c6e757915ed3e28734bcfde19c/README.md#L103) · [来源6](https://github.com/azakhary/humanoit/blob/8930d80a2d5f20c6e757915ed3e28734bcfde19c/README.md#L108) · [来源7](https://github.com/azakhary/humanoit/blob/8930d80a2d5f20c6e757915ed3e28734bcfde19c/docs/browser-and-mcp.md#L3) · [来源8](https://github.com/azakhary/humanoit/blob/8930d80a2d5f20c6e757915ed3e28734bcfde19c/docs/browser-and-mcp.md#L83) · [来源9](https://github.com/azakhary/humanoit/blob/8930d80a2d5f20c6e757915ed3e28734bcfde19c/docs/browser-and-mcp.md#L91) · [来源10](https://github.com/azakhary/humanoit/blob/8930d80a2d5f20c6e757915ed3e28734bcfde19c/docs/companion.md#L28) · [来源11](https://github.com/azakhary/humanoit/blob/8930d80a2d5f20c6e757915ed3e28734bcfde19c/docs/companion.md#L34) · [来源12](https://github.com/azakhary/humanoit/blob/8930d80a2d5f20c6e757915ed3e28734bcfde19c/docs/companion.md#L42) · [来源13](https://github.com/azakhary/humanoit/blob/8930d80a2d5f20c6e757915ed3e28734bcfde19c/docs/companion.md#L50) · [来源14](https://github.com/azakhary/humanoit/blob/8930d80a2d5f20c6e757915ed3e28734bcfde19c/docs/companion.md#L58) · [来源15](https://github.com/azakhary/humanoit/blob/8930d80a2d5f20c6e757915ed3e28734bcfde19c/docs/companion.md#L60) · [来源16](https://github.com/azakhary/humanoit/blob/8930d80a2d5f20c6e757915ed3e28734bcfde19c/LICENSES.md#L3) · [来源17](https://github.com/azakhary/humanoit/blob/8930d80a2d5f20c6e757915ed3e28734bcfde19c/LICENSES.md#L5) · [来源18](https://github.com/azakhary/humanoit/blob/8930d80a2d5f20c6e757915ed3e28734bcfde19c/LICENSES.md#L28) · [来源19](https://github.com/azakhary/humanoit/blob/8930d80a2d5f20c6e757915ed3e28734bcfde19c/LICENSES.md#L30) · [来源20](https://github.com/azakhary/humanoit/blob/8930d80a2d5f20c6e757915ed3e28734bcfde19c/LICENSE#L1)。

## [Tone.js](https://github.com/Tonejs/Tone.js)

浏览器 Web Audio 框架：提供全局 transport 与事件调度、合成器、采样器、效果器、信号与复杂控制，可用代码编排交互音乐、音效与节奏。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：是音频框架，不生成画面，也不替代 DAW 的混音/母带；浏览器自动播放策略要求用户手势后调用 Tone.start()，无手势离线渲染需改用 OfflineAudioContext。输出受浏览器、设备与采样率影响；MIT 覆盖代码，内置采样、示例音乐与第三方库另计；未验证与视频时间轴的帧级同步。
- 维护状态：近90天有提交；30 天提交 89 次，90 天提交 155 次。
- 许可：[MIT](https://github.com/Tonejs/Tone.js/blob/8a5f0c8db4a3c3bda1f6f5a483dbbb450d51c126/LICENSE)；开放许可证已核验。仓库 LICENSE 为 MIT；内置采样、示例音乐、字体、第三方库与生成音频的版权/肖像/平台条款另计。
- 功能核验：2026-12-10；[来源1](https://github.com/Tonejs/Tone.js/blob/8a5f0c8db4a3c3bda1f6f5a483dbbb450d51c126/README.md#L5) · [来源2](https://github.com/Tonejs/Tone.js/blob/8a5f0c8db4a3c3bda1f6f5a483dbbb450d51c126/README.md#L29) · [来源3](https://github.com/Tonejs/Tone.js/blob/8a5f0c8db4a3c3bda1f6f5a483dbbb450d51c126/README.md#L86) · [来源4](https://github.com/Tonejs/Tone.js/blob/8a5f0c8db4a3c3bda1f6f5a483dbbb450d51c126/README.md#L233) · [来源5](https://github.com/Tonejs/Tone.js/blob/8a5f0c8db4a3c3bda1f6f5a483dbbb450d51c126/README.md#L237)。

## [WaveSurfer.js](https://github.com/katspaugh/wavesurfer.js)

浏览器音频波形渲染与播放库：解码音频、绘制波形与进度，提供缩放、选区/区域、时间轴、频谱、录音等插件，可为剪辑器、字幕和音频审阅提供时间轴界面。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：是音频波形 UI/播放组件，不做视频解码、剪辑或编码；大文件在浏览器内解码可能受内存限制，官方建议预生成 peaks；跨域音频需 CORS，否则无法读取；流式播放也依赖预解码 peaks 与时长。BSD-3-Clause 覆盖代码，示例音频、字体与第三方插件另计。
- 维护状态：近90天有提交；30 天提交 112 次，90 天提交 171 次。
- 许可：[BSD-3-Clause](https://github.com/katspaugh/wavesurfer.js/blob/59a48f42cc569761f41e032cb6feaab6f7a00c24/LICENSE)；开放许可证已核验。仓库 LICENSE 为 BSD-3-Clause；示例音频、字体、第三方插件与录制的用户音频另计。
- 功能核验：2026-12-10；[来源1](https://github.com/katspaugh/wavesurfer.js/blob/59a48f42cc569761f41e032cb6feaab6f7a00c24/README.md#L5) · [来源2](https://github.com/katspaugh/wavesurfer.js/blob/59a48f42cc569761f41e032cb6feaab6f7a00c24/README.md#L86) · [来源3](https://github.com/katspaugh/wavesurfer.js/blob/59a48f42cc569761f41e032cb6feaab6f7a00c24/README.md#L173) · [来源4](https://github.com/katspaugh/wavesurfer.js/blob/59a48f42cc569761f41e032cb6feaab6f7a00c24/README.md#L178) · [来源5](https://github.com/katspaugh/wavesurfer.js/blob/59a48f42cc569761f41e032cb6feaab6f7a00c24/README.md#L183)。

## [PixiJS](https://github.com/pixijs/pixijs)

面向 Web 的 2D 渲染引擎：WebGL 与 WebGPU 双后端，提供场景图、Sprite、文本、SVG/图元绘制、遮罩、滤镜、混合模式、资源加载与多点触控，可搭建分层 2D 动效和交互画面。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：是渲染库，不是剪辑器或编码器，不直接输出 MP4；成片需自行接 Canvas 录制或逐帧导出管线。WebGPU/WebGL 可用性取决于浏览器、GPU 与驱动，旧设备和移动端要准备回退；MIT 只覆盖代码，示例素材、字体、第三方插件与品牌资源另计；未验证帧级确定性或离线批量渲染。
- 维护状态：近90天有提交；30 天提交 30 次，90 天提交 95 次。
- 许可：[MIT](https://github.com/pixijs/pixijs/blob/5e6694b9b23ba16d0449d3a7a2ff053d8ed9aaa5/LICENSE)；开放许可证已核验。仓库 LICENSE 为 MIT；示例素材、字体、第三方插件、品牌 logo 与 WebGPU/WebGL 运行环境另计。
- 功能核验：2026-12-10；[来源1](https://github.com/pixijs/pixijs/blob/5e6694b9b23ba16d0449d3a7a2ff053d8ed9aaa5/README.md#L17) · [来源2](https://github.com/pixijs/pixijs/blob/5e6694b9b23ba16d0449d3a7a2ff053d8ed9aaa5/README.md#L19) · [来源3](https://github.com/pixijs/pixijs/blob/5e6694b9b23ba16d0449d3a7a2ff053d8ed9aaa5/README.md#L22) · [来源4](https://github.com/pixijs/pixijs/blob/5e6694b9b23ba16d0449d3a7a2ff053d8ed9aaa5/README.md#L29) · [来源5](https://github.com/pixijs/pixijs/blob/5e6694b9b23ba16d0449d3a7a2ff053d8ed9aaa5/README.md#L31)。

## [Konva](https://github.com/konvajs/konva)

二维 Canvas 场景图库，支持对象交互、变换、动画和导出。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：通用画布组件；视频或音频导出需搭配其他工具。
- 维护状态：近90天有提交；30 天提交 47 次，90 天提交 111 次。
- 许可：[MIT](https://github.com/konvajs/konva/blob/bf1927c1cfec7f47eb608a470aff6ca99dd09aa9/LICENSE)；开放许可证已核验。已核验项目许可文件；第三方组件、素材与托管服务另计。
- 功能核验：2026-11-20；[来源1](https://github.com/konvajs/konva/blob/bf1927c1cfec7f47eb608a470aff6ca99dd09aa9/README.md#L16)。

## [Two.js](https://github.com/jonobr1/two.js)

通过 WebGL、Canvas 或 SVG 创建二维图形和动画场景。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：二维绘图基础库；生成音视频文件需要另接渲染与编码。
- 维护状态：近90天有提交；30 天提交 41 次，90 天提交 78 次。
- 许可：[MIT](https://github.com/jonobr1/two.js/blob/bd48e27ff8f3333ef442fb3d032cb6b5391f26dc/LICENSE)；开放许可证已核验。已核验项目许可文件；第三方组件、素材与托管服务另计。
- 功能核验：2026-11-20；[来源1](https://github.com/jonobr1/two.js/blob/bd48e27ff8f3333ef442fb3d032cb6b5391f26dc/README.md#L8)。

## [librosa](https://github.com/librosa/librosa)

Python 音频与音乐信号处理库，提供节拍、起音、频谱等基础算法，可把声音里的时间点转成卡点与切镜依据。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：是分析库不是剪辑、转码或语音识别工具；学术使用需按 README 引用对应版本 DOI 与原始方法论文；示例音频与依赖（如 numba、soundfile）各自授权。
- 维护状态：近90天有提交；30 天提交 14 次，90 天提交 132 次。
- 许可：[ISC](https://github.com/librosa/librosa/blob/c64b5a2fb02a611850226828b4655882861f4f75/LICENSE.md)；开放许可证已核验。仓库 LICENSE.md 为 ISC；示例音频、测试数据与依赖库按各自许可核验。
- 功能核验：2026-12-03；[来源1](https://github.com/librosa/librosa/blob/c64b5a2fb02a611850226828b4655882861f4f75/README.md#L5) · [来源2](https://github.com/librosa/librosa/blob/c64b5a2fb02a611850226828b4655882861f4f75/README.md#L62)。

## [FormFrame](https://github.com/sungkue/FormFrame)

面向 AI agent 与游戏/视频管线的纯 Rust 无依赖 headless 3D CLI：一个 JSON 接口提供 33 个操作，覆盖程序化建模、重拓扑与烘焙、多视图/无骨架剪影动作捕捉、120Hz 二级物理、HDR/AgX CPU 渲染、通用 VFX 与多镜头剪辑，可输出 PNG/GLB/MP4；0% GPU，Windows/macOS/Linux。

- 分类：动画、3D 与编码基础组件；核心候选。
- 适用边界：主体 MIT，但仓库内置的 Forma v0.4.4 CLI 为 GPL-3.0-or-later，作为外部子进程调用；FFmpeg/FFprobe 需自行安装，可选 Instant Meshes 另计。Windows 提供预编译 exe；macOS/Linux 需 Rust 2024 工具链离线构建。作者宣称的 token、渲染与内存对比（帖子同时出现「5–18 倍」与「约 518 倍」两种口径）未在 README 给出可复现基准，本次未实测。项目创建于 2026-12-03，单作者、14 stars，33 个 op 与 API 仍在快速变动；不替代 Blender 的完整建模、绑定、合成与插件生态。
- 维护状态：近90天有提交；30 天提交 355 次，90 天提交 355 次。
- 许可：[MIT（主体）+ GPL-3.0-or-later（内置 Forma CLI）](https://github.com/sungkue/FormFrame/blob/478b4e4689b24925679ed3606f26456fee313fc8/LICENSE)；复合/条件许可。仓库根 LICENSE 为 MIT（版权 2026 sungkue），Cargo.toml 写 MIT；THIRD_PARTY_NOTICES 说明内置 tools/forma/forma.exe 为 Forma v0.4.4（GPL-3.0-or-later），通过标准 I/O 作为独立 CLI 子进程调用；FFmpeg/FFprobe 为用户自装外部程序，可选 Instant Meshes 另计；示例素材与第三方模型授权需自行核验。
- 功能核验：2026-12-07；[来源1](https://github.com/sungkue/FormFrame/blob/478b4e4689b24925679ed3606f26456fee313fc8/README.md#L9) · [来源2](https://github.com/sungkue/FormFrame/blob/478b4e4689b24925679ed3606f26456fee313fc8/README.md#L11) · [来源3](https://github.com/sungkue/FormFrame/blob/478b4e4689b24925679ed3606f26456fee313fc8/README.md#L19) · [来源4](https://github.com/sungkue/FormFrame/blob/478b4e4689b24925679ed3606f26456fee313fc8/README.md#L21) · [来源5](https://github.com/sungkue/FormFrame/blob/478b4e4689b24925679ed3606f26456fee313fc8/README.md#L28) · [来源6](https://github.com/sungkue/FormFrame/blob/478b4e4689b24925679ed3606f26456fee313fc8/README.md#L29) · [来源7](https://github.com/sungkue/FormFrame/blob/478b4e4689b24925679ed3606f26456fee313fc8/README.md#L159) · [来源8](https://github.com/sungkue/FormFrame/blob/478b4e4689b24925679ed3606f26456fee313fc8/README.md#L160)。

## [WhisperX](https://github.com/m-bain/whisperX)

带词级时间戳与说话人分离的自动语音识别：faster-whisper 批处理推理宣称 70× 实时，wav2vec2 强制对齐给出准确词时间，适合口播字幕、关键词高亮与音画同步。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：large-v2 在 beam_size=5 时需 <8 GB 显存，GPU 加速要先装 CUDA 12.8；说话人分离需提供 Hugging Face 读令牌并接受 pyannote 模型条款；对齐模型按语言选择，默认只覆盖 en/fr/de/es/it，其他语言需自行指定；70× 实时是作者自测数字；识别结果用于字幕前仍需人工校对。
- 维护状态：近90天有提交；30 天提交 4 次，90 天提交 14 次。
- 许可：[BSD-2-Clause](https://github.com/m-bain/whisperX/blob/8d8e43bf3698dd1df4b011c0f1a8dd1d468ae365/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 BSD-2-Clause；Whisper、faster-whisper、wav2vec2 与 pyannote 模型权重各有许可与使用条款，说话人分离需先在 Hugging Face 接受模型条件。
- 功能核验：2026-12-03；[来源1](https://github.com/m-bain/whisperX/blob/8d8e43bf3698dd1df4b011c0f1a8dd1d468ae365/README.md#L36) · [来源2](https://github.com/m-bain/whisperX/blob/8d8e43bf3698dd1df4b011c0f1a8dd1d468ae365/README.md#L39) · [来源3](https://github.com/m-bain/whisperX/blob/8d8e43bf3698dd1df4b011c0f1a8dd1d468ae365/README.md#L125) · [来源4](https://github.com/m-bain/whisperX/blob/8d8e43bf3698dd1df4b011c0f1a8dd1d468ae365/README.md#L165)。

## [React Three Fiber](https://github.com/pmndrs/react-three-fiber)

Three.js 的 React 渲染器：用可复用组件声明式搭建 3D 场景，组件可参与 React 状态与指针事件，并以 useFrame 接入逐帧循环，可与 drei、postprocessing 等生态组合。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：是 React 渲染器，不是视频渲染器；输出仍是浏览器实时 3D，离线成片要另接 headless 浏览器、逐帧捕获或 Remotion 一类管线。必须与 React 主版本配对（v8→React 18，v9→React 19），Three.js 版本也需匹配；README 的“无限制/无额外开销”是作者表述，未独立基准复测。GPU、驱动与浏览器差异会影响结果；MIT 只覆盖代码，模型、贴图、字体与示例资源另计。
- 维护状态：近90天有提交；30 天提交 11 次，90 天提交 25 次。
- 许可：[MIT](https://github.com/pmndrs/react-three-fiber/blob/d23a8b4b6415ba8df3516a37d379c076c5343e28/LICENSE)；开放许可证已核验。仓库 LICENSE 为 MIT；Three.js、drei、postprocessing、模型、贴图与示例资源各自许可另计。
- 功能核验：2026-12-10；[来源1](https://github.com/pmndrs/react-three-fiber/blob/d23a8b4b6415ba8df3516a37d379c076c5343e28/readme.md#L13) · [来源2](https://github.com/pmndrs/react-three-fiber/blob/d23a8b4b6415ba8df3516a37d379c076c5343e28/readme.md#L15) · [来源3](https://github.com/pmndrs/react-three-fiber/blob/d23a8b4b6415ba8df3516a37d379c076c5343e28/readme.md#L22) · [来源4](https://github.com/pmndrs/react-three-fiber/blob/d23a8b4b6415ba8df3516a37d379c076c5343e28/readme.md#L26) · [来源5](https://github.com/pmndrs/react-three-fiber/blob/d23a8b4b6415ba8df3516a37d379c076c5343e28/readme.md#L30) · [来源6](https://github.com/pmndrs/react-three-fiber/blob/d23a8b4b6415ba8df3516a37d379c076c5343e28/readme.md#L36)。

## [react-postprocessing](https://github.com/pmndrs/react-postprocessing)

把 postprocessing 封装成 react-three-fiber 组件，用很少的代码串起景深、辉光、噪点、暗角等后期效果链。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：README 明说尚不适合复杂效果编排，只解决直白的效果链；依赖 @react-three/fiber 与 postprocessing 的版本匹配；是渲染库不是剪辑或合成工具。
- 维护状态：近90天有提交；30 天提交 5 次，90 天提交 44 次。
- 许可：[MIT](https://github.com/pmndrs/react-postprocessing/blob/e07ef9a890c8a202a3b20eac0249032cff4e7805/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 MIT；postprocessing、three.js 与 react-three-fiber 各自许可另计。
- 功能核验：2026-12-03；[来源1](https://github.com/pmndrs/react-postprocessing/blob/e07ef9a890c8a202a3b20eac0249032cff4e7805/README.md#L9) · [来源2](https://github.com/pmndrs/react-postprocessing/blob/e07ef9a890c8a202a3b20eac0249032cff4e7805/README.md#L12)。

## [Anime.js](https://github.com/juliangarnier/anime)

对 CSS、SVG、DOM 和 JavaScript 属性制作时间线动画。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：通用网页动效引擎；视频渲染和音频同步需额外工具。
- 维护状态：近90天有提交；30 天提交 2 次，90 天提交 7 次。
- 许可：[MIT](https://github.com/juliangarnier/anime/blob/01b81be1df6843ccfe0a71c0699a746bf740dd77/LICENSE.md)；开放许可证已核验。已核验项目许可文件；第三方组件、素材与托管服务另计。
- 功能核验：2026-11-20；[来源1](https://github.com/juliangarnier/anime/blob/01b81be1df6843ccfe0a71c0699a746bf740dd77/README.md#L13)。

## [Shifty](https://github.com/jeremyckahn/shifty)

TypeScript 补间动画引擎，提供缓动与播放控制。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：底层补间库，不自带视频生成或导出工作流。
- 维护状态：近90天有提交；30 天提交 2 次，90 天提交 12 次。
- 许可：[MIT](https://github.com/jeremyckahn/shifty/blob/ee4c8ed53503d5a6bf658ccdbba5af58674e3245/LICENSE-MIT)；开放许可证已核验。已核验项目许可文件；第三方组件、素材与托管服务另计。
- 功能核验：2026-11-20；[来源1](https://github.com/jeremyckahn/shifty/blob/ee4c8ed53503d5a6bf658ccdbba5af58674e3245/README.md#L7)。

## [Anime Character Studio](https://github.com/ycwdjb599-hub/anime-character-studio)

面向动画/游戏视频制作的 Codex + Blender 动漫角色 Skill（v0.1.2）：从用户有权使用的角色原画和/或 8–10 秒头部转面视频（A 现成视频 / B 用即梦等外部工具生成 / C 仅凭图片并标注推断）开始，在 Blender 中制作可编辑的动漫风人物。先拟合正/侧/斜视的头型、五官、发/耳/后脑并设色，再按需做全身比例、服装、手指、骨架与权重；测试表情、眨眼/微笑、抬臂/行走等动作；以最差视角优先迭代、比对实际 Blender 渲染，保留已认可版本并区分视觉验收、技术检查与未完成项。可选本地工具（Python 3.10+、FFmpeg/ffprobe，Blender 5.1.2 测试）提供转面视频抽帧、参数化头部起稿、正/侧/斜/背/表情与 360° 轨道渲染、HTML/MP4 轨道查看、参考叠线差异和回读审计；脚本不自动计算相似度。

- 分类：动画、3D 与编码基础组件；核心候选。
- 适用边界：仓库截至 v0.1.2 无 LICENSE/NOTICE（GitHub 许可为空），“免费下载/ZIP”不等于授权，默认保留全部权利；复用、修改、再分发或商用前须向作者取得明确许可。README 的 A笺案例经过多轮建模、人工选稿与精修，其工程、服装和原始视频不在包内；演示效果与“未用 Tripo”属作者自述，未独立复现。该 Skill 是流程指令 + 可选脚本，需要 Codex（或兼容 Agent）及本机 Blender；脚本需 Python 3.10+ 与 FFmpeg/ffprobe，Blender 版本仅测试 5.1.2；不是无 Blender 的网页服务，也不自动保证绑定/动画/相似度。质量目标百分比（正脸 95%、30–45° 90%、60–90° 85% 等）是人工看图目标与 80% 底线，脚本不计算 likeness 分数；缺失角度须标注推断，不可把样例或输入视频当成品。用户需对参考图/视频拥有授权；上传到外部视频/图像工具（如即梦）的服务条款、费用、隐私与 AI 内容标识另计，本地脚本本身不上传文件；Blender/FFmpeg/Python 等依赖各自许可，生成角色与参考素材的肖像/著作权/商用条款另计。未安装、未实跑。
- 维护状态：近90天有提交；30 天提交 10 次，90 天提交 10 次。
- 许可：[许可待核验（未发现 LICENSE）](https://github.com/ycwdjb599-hub/anime-character-studio/tree/3aa91990d03097249467a0c4fd301e08d36badee)；许可待核验。文件树只有 README、docs、skills 与 tests，未发现 LICENSE/NOTICE/COPYING，GitHub 许可字段为空；推文与 README 称免费下载/提供 ZIP，但未给出许可条款，公开可见不等于授权，默认保留全部权利。复用、修改、再分发或商用前需取得作者明确许可；A笺案例、示例图/视频与未随包提供的工程/服装/原始视频归作者或相应权利人；用户参考图/视频需自备授权；即梦等外部工具、Blender/FFmpeg/Python 依赖及生成内容另计。
- 功能核验：2026-12-18；[来源1](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/README.md#L6) · [来源2](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/README.md#L16) · [来源3](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/README.md#L26) · [来源4](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/README.md#L36) · [来源5](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/README.md#L38) · [来源6](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/README.md#L47) · [来源7](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/README.md#L49) · [来源8](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/README.md#L90) · [来源9](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/README.md#L94) · [来源10](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/README.md#L96) · [来源11](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/skills/anime-character-studio/SKILL.md#L3) · [来源12](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/skills/anime-character-studio/SKILL.md#L14) · [来源13](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/skills/anime-character-studio/SKILL.md#L16) · [来源14](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/skills/anime-character-studio/SKILL.md#L18) · [来源15](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/skills/anime-character-studio/SKILL.md#L25) · [来源16](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/skills/anime-character-studio/SKILL.md#L27) · [来源17](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/skills/anime-character-studio/SKILL.md#L28) · [来源18](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/skills/anime-character-studio/SKILL.md#L30) · [来源19](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/skills/anime-character-studio/SKILL.md#L32) · [来源20](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/skills/anime-character-studio/references/quality.md#L7) · [来源21](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/skills/anime-character-studio/references/quality.md#L19) · [来源22](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/skills/anime-character-studio/references/quality.md#L31) · [来源23](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/skills/anime-character-studio/references/inputs.md#L35) · [来源24](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/skills/anime-character-studio/references/inputs.md#L47) · [来源25](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/skills/anime-character-studio/references/body.md#L3) · [来源26](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/skills/anime-character-studio/references/body.md#L8) · [来源27](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/skills/anime-character-studio/references/body.md#L11) · [来源28](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/skills/anime-character-studio/references/tools.md#L3) · [来源29](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/skills/anime-character-studio/references/tools.md#L22) · [来源30](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/skills/anime-character-studio/references/tools.md#L37) · [来源31](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/skills/anime-character-studio/references/tools.md#L47) · [来源32](https://github.com/ycwdjb599-hub/anime-character-studio/blob/3aa91990d03097249467a0c4fd301e08d36badee/skills/anime-character-studio/agents/openai.yaml#L1)。

## [three.quarks](https://github.com/Alchemist0823/three.quarks)

three.js 的高性能粒子与视觉特效库（TypeScript），用发射器、速度、生命周期等参数做实时 VFX，并提供可视化编辑器。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：是渲染库不是成片工具，面向游戏、交互体验与 web 实时效果；要输出视频需自行接录制或离屏渲染管线；与 three.js 的版本兼容性按 release 说明核验。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 8 次。
- 许可：[MIT](https://github.com/Alchemist0823/three.quarks/blob/9d0445c5949c7da570f412ad7007efecd0357886/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 MIT；three.js 与示例纹理、模型素材按各自许可核验。
- 功能核验：2026-12-03；[来源1](https://github.com/Alchemist0823/three.quarks/blob/9d0445c5949c7da570f412ad7007efecd0357886/README.md#L9) · [来源2](https://github.com/Alchemist0823/three.quarks/blob/9d0445c5949c7da570f412ad7007efecd0357886/README.md#L11)。

## [GSAP](https://github.com/greensock/GSAP)

GreenSock/Webflow 维护的框架无关 JavaScript 动画库（v3.15.1）：时间轴、easing、stagger、interpolate/mapRange/modifiers 等核心，加 ScrollTrigger、ScrollSmoother、SplitText、MorphSVG、DrawSVG、MotionPath、Flip、Draggable、Observer 等插件；可动画 CSS、SVG、Canvas、React、Vue、WebGL 与普通对象，零依赖、ESM/UMD，供网页/设计原型与代码渲染动效使用。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：不是 AI 模型、视频渲染器或完整制作管线：只提供浏览器 JavaScript 动画 API，没有 MP4/GIF 导出、逐帧离线渲染或无头捕获；用于代码视频需自备浏览器/Canvas/Remotion/FFmpeg 等捕获与编码链路；需要可运行 DOM/浏览器（ScrollTrigger 等依赖页面），性能与兼容受浏览器/设备影响。许可为自定义 Standard 'No Charge' License（Webflow/GreenSock；README 与 package.json 声明，非 OSI SPDX）；免费商用并覆盖此前会员插件，但禁止用于与 Webflow 竞争的无代码可视化动画搭建器、禁止为竞争产品逆向工程、禁止移除专有声明；Webflow 可更新条款或终止，完整条款只在其网站。GSAP 文档/站点/Showcase/示例素材与第三方商标另计；未安装、未实跑。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 1 次。
- 许可：[Standard 'No Charge' License（Webflow/GreenSock 自定义；免费商用，非 OSI）](https://github.com/greensock/GSAP/blob/5e6c35ff8eedea12d4f229129def635277d8b0f2/README.md#L90)；复合/条件许可。仓库无单独 LICENSE 文件；README L90-92 与 package.json L66（v3.15.1）指向 Standard 'no charge' license，完整条款 https://gsap.com/community/standard-license/（Webflow；生效 2025-04-30、最后修改 2025-05-30，非 OSI SPDX）：允许在网站/网页应用/数字界面免费使用并可商用，含此前会员插件；禁止用于与 Webflow 竞争的无代码可视化动画搭建工具、禁止为竞争产品逆向工程、禁止移除专有声明；Webflow 可随时更新条款并因违约终止访问。官方 FAQ 表示 AI 工具生成 GSAP 代码不属于 Prohibited Use。GSAP 文档/站点/Showcase/示例素材与第三方商标另计；未安装、未实跑。
- 功能核验：2026-12-25；[来源1](https://github.com/greensock/GSAP/blob/5e6c35ff8eedea12d4f229129def635277d8b0f2/README.md#L5) · [来源2](https://github.com/greensock/GSAP/blob/5e6c35ff8eedea12d4f229129def635277d8b0f2/README.md#L7) · [来源3](https://github.com/greensock/GSAP/blob/5e6c35ff8eedea12d4f229129def635277d8b0f2/README.md#L9) · [来源4](https://github.com/greensock/GSAP/blob/5e6c35ff8eedea12d4f229129def635277d8b0f2/README.md#L11) · [来源5](https://github.com/greensock/GSAP/blob/5e6c35ff8eedea12d4f229129def635277d8b0f2/README.md#L15) · [来源6](https://github.com/greensock/GSAP/blob/5e6c35ff8eedea12d4f229129def635277d8b0f2/README.md#L44) · [来源7](https://github.com/greensock/GSAP/blob/5e6c35ff8eedea12d4f229129def635277d8b0f2/README.md#L62) · [来源8](https://github.com/greensock/GSAP/blob/5e6c35ff8eedea12d4f229129def635277d8b0f2/README.md#L72) · [来源9](https://github.com/greensock/GSAP/blob/5e6c35ff8eedea12d4f229129def635277d8b0f2/README.md#L90) · [来源10](https://github.com/greensock/GSAP/blob/5e6c35ff8eedea12d4f229129def635277d8b0f2/package.json#L3) · [来源11](https://github.com/greensock/GSAP/blob/5e6c35ff8eedea12d4f229129def635277d8b0f2/package.json#L66)。

## [Rapier](https://github.com/dimforge/rapier)

Rust 编写的 2D/3D 物理引擎：刚体、碰撞、约束、软体与 SIMD 批处理，提供 Rust、C/C++、JavaScript/TypeScript、Python 与 Bevy 绑定，可用于动画、游戏和机器人仿真。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：是物理引擎，不负责渲染、剪辑或视频编码；成片需另接渲染器与帧捕获。SIMD/parallel 的加速说法来自官方文档，未在目标场景复测；Python 绑定只有 3D/f32，暂无 2D/f64；Rust、C/C++、JS、Python 与 Bevy 的安装和平台限制各不相同。Apache-2.0 覆盖代码，第三方依赖与资产另计。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 4 次。
- 许可：[Apache-2.0](https://github.com/dimforge/rapier/blob/475caa3ff4646fd9a796b67d14116256f4962bc7/LICENSE)；开放许可证已核验。仓库 LICENSE 为 Apache License 2.0；Rust crates、C/C++/JS/Python 绑定、Bevy 插件与第三方依赖各自版本和许可另计。
- 功能核验：2026-12-10；[来源1](https://github.com/dimforge/rapier/blob/475caa3ff4646fd9a796b67d14116256f4962bc7/README.md#L38) · [来源2](https://github.com/dimforge/rapier/blob/475caa3ff4646fd9a796b67d14116256f4962bc7/README.md#L40) · [来源3](https://github.com/dimforge/rapier/blob/475caa3ff4646fd9a796b67d14116256f4962bc7/README.md#L66) · [来源4](https://github.com/dimforge/rapier/blob/475caa3ff4646fd9a796b67d14116256f4962bc7/README.md#L89) · [来源5](https://github.com/dimforge/rapier/blob/475caa3ff4646fd9a796b67d14116256f4962bc7/README.md#L118)。

## [Ola](https://github.com/franciscop/ola)

用于实时数值平滑插值的轻量动画库。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：仅处理数值插值，需自行提供场景、时间线与导出。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 3 次。
- 许可：[MIT](https://github.com/franciscop/ola/blob/b269059c570405421acfcc55c84b3347cbeb0674/LICENSE)；开放许可证已核验。已核验项目许可文件；第三方组件、素材与托管服务另计。
- 功能核验：2026-11-20；[来源1](https://github.com/franciscop/ola/blob/b269059c570405421acfcc55c84b3347cbeb0674/readme.md#L3)。

## [Tweakpane](https://github.com/cocopon/tweakpane)

紧凑的参数面板库：把代码里的数值、颜色与位置变成可操作控件并实时监视变化，零依赖、可扩展，灵感来自 dat.GUI。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：是调参与调试 GUI，不含动效算法也不产出视频；在创意编码里用于边看预览边调数值；插件与主题由各自仓库维护，版本兼容性需自行核验。
- 维护状态：91–365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[MIT](https://github.com/cocopon/tweakpane/blob/50a18c3dba67cb78431d7248dbe4d5a76336885a/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 MIT；官方插件与第三方主题按各自仓库许可核验。
- 功能核验：2026-12-03；[来源1](https://github.com/cocopon/tweakpane/blob/50a18c3dba67cb78431d7248dbe4d5a76336885a/README.md#L8) · [来源2](https://github.com/cocopon/tweakpane/blob/50a18c3dba67cb78431d7248dbe4d5a76336885a/README.md#L12)。

## [Proton](https://github.com/drawcall/Proton)

JavaScript 粒子动画库，可制作火焰、烟花和爆炸等粒子效果。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：特效基础库，不是独立视频渲染或剪辑工具。
- 维护状态：91–365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[MIT](https://github.com/drawcall/Proton/blob/b4fdef5e5416d70a788978bec0fb4a1be26514b4/LICENSE)；开放许可证已核验。已核验项目许可文件；第三方组件、素材与托管服务另计。
- 功能核验：2026-11-20；[来源1](https://github.com/drawcall/Proton/blob/b4fdef5e5416d70a788978bec0fb4a1be26514b4/README.md#L26)。

## [Lottie Web](https://github.com/airbnb/lottie-web)

在网页中解析和渲染导出的 Lottie 矢量动画。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：播放器不等于视频编辑器；动画资源及生成方式的许可另计。
- 维护状态：超过365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[MIT](https://github.com/airbnb/lottie-web/blob/bede03d25d232826e0c9dca1733d542d8a7754fb/LICENSE.md)；开放许可证已核验。已核验项目许可文件；第三方组件、素材与托管服务另计。
- 功能核验：2026-11-20；[来源1](https://github.com/airbnb/lottie-web/blob/bede03d25d232826e0c9dca1733d542d8a7754fb/README.md#L3)。

## [TweenJS](https://github.com/CreateJS/TweenJS)

为 JavaScript 数值和 CSS 属性提供补间及链式播放。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：补间库需要搭配渲染器和导出工具。
- 维护状态：超过365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[MIT](https://github.com/CreateJS/TweenJS/blob/6df2b9ce7e68d3d824cc490b67cab2bc3204810a/LICENSE.txt)；开放许可证已核验。已核验项目许可文件；第三方组件、素材与托管服务另计。
- 功能核验：2026-11-20；[来源1](https://github.com/CreateJS/TweenJS/blob/6df2b9ce7e68d3d824cc490b67cab2bc3204810a/README.md#L3)。

## [@react-three/rapier](https://github.com/pmndrs/react-three-rapier)

把 Rapier WASM 物理引擎封装进 react-three-fiber 的 React 物理库：Physics 根组件延迟加载 Rapier（需 Suspense），RigidBody 可自动生成 cuboid/ball/trimesh/hull 碰撞体或手工 compound colliders；支持碰撞/接触力事件、sensors、固定/球/转动/滑动/绳/弹簧 joints、碰撞过滤、手动 step、独立 requestAnimationFrame 与 on-demand 渲染、world snapshot 恢复，可用于程序化 3D 视频/动效中的刚体运动、碰撞、爆炸与镜头。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：底层物理封装库，不是 3D 渲染器、动画时间轴、AI 模型或视频导出器：画面、相机与材质由 three.js/react-three-fiber 负责，MP4 需另接浏览器渲染/录屏/Remotion/FFmpeg；当前 v2.2.0 要求 React 19、@react-three/fiber ^9.0.4、three >=0.159，React 18 须回退 v1 与 R3F v8；依赖 @dimforge/rapier3d-compat 0.19.2（Rapier 上游 Apache-2.0）、suspend-react、three-stdlib；Physics 必须放在 Suspense 内，物理默认随渲染帧步进（可手动 step / updateLoop independent / 按需渲染），snapshot 仅在对象与创建顺序相同的情况下可靠，否则 RigidBody 会乱序；物理结果受 timestep、设备与浏览器影响，不保证跨平台可重复；MIT 覆盖本项目，Rapier/Three.js/React/R3F/浏览器与用户资产另计；未安装、未实跑。
- 维护状态：超过365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[MIT](https://github.com/pmndrs/react-three-rapier/blob/ae5c3fede5ca489fd7eaa8271e9d9c5eabc88e98/LICENSE)；开放许可证已核验。根 LICENSE 为 MIT（Copyright (c) 2022 Poimandres）；根 package.json 标 MIT，子包 v2.2.0 未单列 license 字段（沿用根 LICENSE）。依赖 @dimforge/rapier3d-compat 0.19.2 来自 Rapier（上游 Apache-2.0）、suspend-react、three-stdlib、Three.js、React、@react-three/fiber 与浏览器/用户资产各自条款。
- 功能核验：2026-12-25；[来源1](https://github.com/pmndrs/react-three-rapier/blob/ae5c3fede5ca489fd7eaa8271e9d9c5eabc88e98/readme.md#L6) · [来源2](https://github.com/pmndrs/react-three-rapier/blob/ae5c3fede5ca489fd7eaa8271e9d9c5eabc88e98/readme.md#L23) · [来源3](https://github.com/pmndrs/react-three-rapier/blob/ae5c3fede5ca489fd7eaa8271e9d9c5eabc88e98/readme.md#L97) · [来源4](https://github.com/pmndrs/react-three-rapier/blob/ae5c3fede5ca489fd7eaa8271e9d9c5eabc88e98/readme.md#L131) · [来源5](https://github.com/pmndrs/react-three-rapier/blob/ae5c3fede5ca489fd7eaa8271e9d9c5eabc88e98/readme.md#L176) · [来源6](https://github.com/pmndrs/react-three-rapier/blob/ae5c3fede5ca489fd7eaa8271e9d9c5eabc88e98/readme.md#L616) · [来源7](https://github.com/pmndrs/react-three-rapier/blob/ae5c3fede5ca489fd7eaa8271e9d9c5eabc88e98/readme.md#L981) · [来源8](https://github.com/pmndrs/react-three-rapier/blob/ae5c3fede5ca489fd7eaa8271e9d9c5eabc88e98/readme.md#L991) · [来源9](https://github.com/pmndrs/react-three-rapier/blob/ae5c3fede5ca489fd7eaa8271e9d9c5eabc88e98/readme.md#L995) · [来源10](https://github.com/pmndrs/react-three-rapier/blob/ae5c3fede5ca489fd7eaa8271e9d9c5eabc88e98/readme.md#L1004) · [来源11](https://github.com/pmndrs/react-three-rapier/blob/ae5c3fede5ca489fd7eaa8271e9d9c5eabc88e98/readme.md#L1009) · [来源12](https://github.com/pmndrs/react-three-rapier/blob/ae5c3fede5ca489fd7eaa8271e9d9c5eabc88e98/packages/react-three-rapier/package.json#L3) · [来源13](https://github.com/pmndrs/react-three-rapier/blob/ae5c3fede5ca489fd7eaa8271e9d9c5eabc88e98/packages/react-three-rapier/package.json#L23) · [来源14](https://github.com/pmndrs/react-three-rapier/blob/ae5c3fede5ca489fd7eaa8271e9d9c5eabc88e98/packages/react-three-rapier/package.json#L28) · [来源15](https://github.com/pmndrs/react-three-rapier/blob/ae5c3fede5ca489fd7eaa8271e9d9c5eabc88e98/LICENSE#L1)。

## [LUME](https://github.com/lume/lume)

使用 HTML 元素构建交互式二维和三维图形场景。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：通用 3D/图形组件，不提供完整的视频生产流程。
- 维护状态：超过365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[MIT](https://github.com/lume/lume/blob/6336e365f1c02af6316017bcd6d7f79bd2efe13b/LICENSE)；开放许可证已核验。已核验项目许可文件；第三方组件、素材与托管服务另计。
- 功能核验：2026-11-20；[来源1](https://github.com/lume/lume/blob/6336e365f1c02af6316017bcd6d7f79bd2efe13b/README.md#L23)。

## [gifenc](https://github.com/mattdesl/gifenc)

在浏览器或 Node.js 中编码支持动画和透明度的 GIF。

- 分类：动画、3D 与编码基础组件；相邻基础设施。
- 适用边界：输出 GIF，不直接提供 MP4 导出、视频编辑或 AI 生成。
- 维护状态：超过365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[MIT](https://github.com/mattdesl/gifenc/blob/27db5b982dba701ca440b55ea36fad3999040973/LICENSE.md)；开放许可证已核验。已核验项目许可文件；第三方组件、素材与托管服务另计。
- 功能核验：2026-11-20；[来源1](https://github.com/mattdesl/gifenc/blob/27db5b982dba701ca440b55ea36fad3999040973/README.md#L5)。

## [VRGameDevGirl AI Video Builder](https://github.com/vrgamegirl19/comfyui-vrgamedevgirl)

在 ComfyUI 中按场景管理规划、提示、生成、节奏、审阅和最终拼接。

- 分类：ComfyUI 与开源视频生成；受限许可。
- 适用边界：部分自定义节点已拆到独立包；模型、显存和安装兼容性需按工作流核验。
- 维护状态：近90天有提交；30 天提交 8 次，90 天提交 473 次。
- 许可：[VRGameDevGirl Community and Commercial License](https://github.com/vrgamegirl19/comfyui-vrgamedevgirl/blob/b419bb5c2468432704e0339035844620f1b3ec18/LICENSE)；源码可见但非 OSI 开源。可商业化生成内容；销售/托管/商业集成软件本身需要书面商业许可
- 功能核验：2026-11-12；[来源1](https://github.com/vrgamegirl19/comfyui-vrgamedevgirl/blob/b419bb5c2468432704e0339035844620f1b3ec18/README.md#L1)。

## [LTX-Video](https://github.com/Lightricks/LTX-Video)

面向文本/图像到视频及音画生成的开放视频模型与推理工具。

- 分类：ComfyUI 与开源视频生成；核心候选。
- 适用边界：不同 LTX 版本硬件、权重和音频能力差异明显。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 2 次。
- 许可：[Apache-2.0](https://api.github.com/repos/Lightricks/LTX-Video/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/Lightricks/LTX-Video/blob/50f0aef1297574a4b29acbdb874e3a363a6d5f2e/README.md#L4)。

## [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo)

腾讯开源的大型视频生成基础模型与推理框架。

- 分类：ComfyUI 与开源视频生成；受限许可。
- 适用边界：高硬件要求；代码许可与模型权重/输出政策需分别核验。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 3 次。
- 许可：[Tencent Hunyuan Community License](https://github.com/Tencent-Hunyuan/HunyuanVideo/blob/4eda9cb44c3be82a6b9c4261897cb6bd3cfb084e/LICENSE.txt)；源码可见但非 OSI 开源。存在地域排除、使用政策和模型衍生条款，不是标准 OSI 开源许可
- 功能核验：2026-11-12；[来源1](https://github.com/Tencent-Hunyuan/HunyuanVideo/blob/4eda9cb44c3be82a6b9c4261897cb6bd3cfb084e/README.md#L1)。

## [Mochi](https://github.com/genmoai/mochi)

Genmo 的开源视频生成模型与推理代码。

- 分类：ComfyUI 与开源视频生成；核心候选。
- 适用边界：模型权重、显存、时长与分辨率限制需按版本验证。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 2 次。
- 许可：[Apache-2.0](https://api.github.com/repos/genmoai/mochi/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/genmoai/mochi/blob/15c9bad662df1fa3e7b53136423695b286484c08/README.md#L1)。

## [Wan2.2](https://github.com/Wan-Video/Wan2.2)

阿里 Wan 系列开放视频生成模型，覆盖文本/图像到视频等任务。

- 分类：ComfyUI 与开源视频生成；核心候选。
- 适用边界：不同模型尺寸、活跃参数与许可条件需按具体 checkpoint 核对。
- 维护状态：91–365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[Apache-2.0](https://api.github.com/repos/Wan-Video/Wan2.2/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/Wan-Video/Wan2.2/blob/1ea34ff48f87168174e12956e200b1d908b1c5ff/README.md#L1)。

## [Open-Sora](https://github.com/hpcaitech/Open-Sora)

开源高效视频生成训练与推理框架。

- 分类：ComfyUI 与开源视频生成；核心候选。
- 适用边界：研究框架和模型 checkpoint 不等于桌面成片工具。
- 维护状态：91–365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[Apache-2.0](https://api.github.com/repos/hpcaitech/Open-Sora/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/hpcaitech/Open-Sora/blob/7ad6a96a135feb81f755c84fb391818718f6beb2/README.md#L2)。

## [Bernini](https://github.com/bytedance/Bernini)

结合语义规划器和 DiT 渲染器的视频生成与编辑研究框架。

- 分类：ComfyUI 与开源视频生成；研究/评测。
- 适用边界：论文 benchmark 不与产品编辑器维护分混为能力结论。
- 维护状态：91–365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[Apache-2.0](https://api.github.com/repos/bytedance/Bernini/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/bytedance/Bernini/blob/e6c2cf11843470b08491745947abcba9c3c6b079/README.md#L3)。

## [HunyuanVideo-I2V](https://github.com/Tencent-Hunyuan/HunyuanVideo-I2V)

基于 HunyuanVideo 的可定制图生视频框架。

- 分类：ComfyUI 与开源视频生成；受限许可。
- 适用边界：与基础 T2V 项目分开；输入参考和权重许可需核对。
- 维护状态：91–365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[Tencent Hunyuan Community License](https://github.com/Tencent-Hunyuan/HunyuanVideo-I2V/blob/c8bba70b9517f08d770a9a2a3d1e93cc6d5b7949/LICENSE.txt)；源码可见但非 OSI 开源。存在地域排除、使用政策和模型衍生条款，不是标准 OSI 开源许可
- 功能核验：2026-11-12；[来源1](https://github.com/Tencent-Hunyuan/HunyuanVideo-I2V/blob/c8bba70b9517f08d770a9a2a3d1e93cc6d5b7949/README.md#L9)。

## [CogVideo / CogVideoX](https://github.com/zai-org/CogVideo)

开源文本/图像到视频模型与推理代码。

- 分类：ComfyUI 与开源视频生成；核心候选。
- 适用边界：模型生成器不是编辑工作台；权重、显存、分辨率和模型许可需按版本核对。
- 维护状态：超过365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[Apache-2.0](https://api.github.com/repos/zai-org/CogVideo/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/zai-org/CogVideo/blob/7a1af7154511e0ce4e4be8d62faa8c5e5a3532d2/README.md#L1)。

## [Cosmos DiffusionRenderer](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer)

基于 NVIDIA Cosmos 的视频去光照与重光照框架：先逆渲染估计 albedo、normal、depth、roughness、metallic 等 G-buffer，再用自定义 HDRI 环境图、预设环境或随机种子前向重渲染，可对已拍图片与视频更换布光、旋转环境光，并可批量生成不同光照数据。

- 分类：ComfyUI 与开源视频生成；受限许可。
- 适用边界：不是一键 App 或 GUI 编辑器，而是 Python 3.10 + CUDA 12+ CLI 管线，官方仅在 Ubuntu 20.04、A100 80GB 与 A6000 48GB 上测试；需要 NVIDIA GPU 至少 16GB 显存（推荐 48GB+）、70GB 磁盘，先用 Hugging Face token 下载约 56GB 权重，并为 nvdiffrast 与 Transformer Engine 做环境补丁。README 视频示例按 24fps、1280×704、最多 57 帧抽帧分段处理，峰值显存约 27GB，长视频需自行分段拼接且跨段一致性未验证；逆渲染的几何/材质估计误差会传到重光照结果，自定义 HDRI 质量与场景匹配决定效果。官方演示、论文指标与帖子中的电商/汽车/影视场景均为作者或发帖方说法，未独立实跑复现。代码为 Apache-2.0，模型权重为 NVIDIA Open Model License，输入视频、环境图、字体与第三方依赖另计。
- 维护状态：超过365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[Apache-2.0（代码）；NVIDIA Open Model License（模型）](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer/blob/0f3e2dc435032ecbad654c2fc2153df85384b138/README.md#L192)；源码可见但非 OSI 开源。README 明确代码为 Apache-2.0、模型为 NVIDIA Open Model License，二者分开核验；输入视频、HDRI 环境图、字体与第三方依赖许可另计。
- 功能核验：2026-12-28；[来源1](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer/blob/0f3e2dc435032ecbad654c2fc2153df85384b138/README.md#L4) · [来源2](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer/blob/0f3e2dc435032ecbad654c2fc2153df85384b138/README.md#L5) · [来源3](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer/blob/0f3e2dc435032ecbad654c2fc2153df85384b138/README.md#L6) · [来源4](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer/blob/0f3e2dc435032ecbad654c2fc2153df85384b138/README.md#L14) · [来源5](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer/blob/0f3e2dc435032ecbad654c2fc2153df85384b138/README.md#L24) · [来源6](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer/blob/0f3e2dc435032ecbad654c2fc2153df85384b138/README.md#L26) · [来源7](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer/blob/0f3e2dc435032ecbad654c2fc2153df85384b138/README.md#L59) · [来源8](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer/blob/0f3e2dc435032ecbad654c2fc2153df85384b138/README.md#L83) · [来源9](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer/blob/0f3e2dc435032ecbad654c2fc2153df85384b138/README.md#L102) · [来源10](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer/blob/0f3e2dc435032ecbad654c2fc2153df85384b138/README.md#L107) · [来源11](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer/blob/0f3e2dc435032ecbad654c2fc2153df85384b138/README.md#L116) · [来源12](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer/blob/0f3e2dc435032ecbad654c2fc2153df85384b138/README.md#L125) · [来源13](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer/blob/0f3e2dc435032ecbad654c2fc2153df85384b138/README.md#L142) · [来源14](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer/blob/0f3e2dc435032ecbad654c2fc2153df85384b138/README.md#L152) · [来源15](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer/blob/0f3e2dc435032ecbad654c2fc2153df85384b138/README.md#L157) · [来源16](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer/blob/0f3e2dc435032ecbad654c2fc2153df85384b138/README.md#L170) · [来源17](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer/blob/0f3e2dc435032ecbad654c2fc2153df85384b138/README.md#L180) · [来源18](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer/blob/0f3e2dc435032ecbad654c2fc2153df85384b138/README.md#L192) · [来源19](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer/blob/0f3e2dc435032ecbad654c2fc2153df85384b138/README.md#L193) · [来源20](https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer/blob/0f3e2dc435032ecbad654c2fc2153df85384b138/LICENSE#L1)。

## [SadTalker](https://github.com/OpenTalker/SadTalker)

从单张人像和音频生成说话头像视频。

- 分类：数字人、肖像动画与唇同步；核心候选。
- 适用边界：生成肖像涉及人物授权；模型与依赖许可需按当前仓库说明。
- 维护状态：近90天有提交；30 天提交 37 次，90 天提交 37 次。
- 许可：[Apache-2.0](https://github.com/OpenTalker/SadTalker/blob/cd4c0465ae0b54a6f85af57f5c65fec9fe23e7f8/LICENSE)；开放许可证已核验。根目录 LICENSE 人工核验；第三方组件另计
- 功能核验：2026-11-12；[来源1](https://github.com/OpenTalker/SadTalker/blob/cd4c0465ae0b54a6f85af57f5c65fec9fe23e7f8/README.md#L6)。

## [LiveTalking](https://github.com/lipku/LiveTalking)

结合多种数字人后端的实时交互式流媒体系统。

- 分类：数字人、肖像动画与唇同步；核心候选。
- 适用边界：不同后端的许可、硬件、延迟和效果差异很大。
- 维护状态：近90天有提交；30 天提交 10 次，90 天提交 22 次。
- 许可：[Apache-2.0](https://api.github.com/repos/lipku/LiveTalking/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/lipku/LiveTalking/blob/c7269433a2b6ecebcd9342445d2ecc882c98b0da/README.md#L250)。

## [MuseTalk](https://github.com/TMElyralab/MuseTalk)

面向实时高质量唇同步的音频驱动虚拟人模型。

- 分类：数字人、肖像动画与唇同步；核心候选。
- 适用边界：代码、模型权重、输入肖像与商业使用边界需分别核验。
- 维护状态：近90天有提交；30 天提交 2 次，90 天提交 4 次。
- 许可：[MIT](https://github.com/TMElyralab/MuseTalk/blob/0a89dec45a0192b824e3cf4daf96c239440c5ed8/LICENSE)；开放许可证已核验。根目录 LICENSE 人工核验；模型、数据和人物素材权利另计
- 功能核验：2026-11-12；[来源1](https://github.com/TMElyralab/MuseTalk/blob/0a89dec45a0192b824e3cf4daf96c239440c5ed8/README.md#L1)。

## [LivePortrait](https://github.com/KlingAIResearch/LivePortrait)

高效肖像动画、拼接和重定向控制框架。

- 分类：数字人、肖像动画与唇同步；核心候选。
- 适用边界：仓库已转移到 KlingAIResearch；驱动素材与人物授权由用户负责。
- 维护状态：91–365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[MIT](https://github.com/KlingAIResearch/LivePortrait/blob/9b294b3d0536135442ea73cb01e6cb3ca7029dd3/LICENSE)；开放许可证已核验。根目录 LICENSE 人工核验；模型、数据和肖像权另计
- 功能核验：2026-11-12；[来源1](https://github.com/KlingAIResearch/LivePortrait/blob/9b294b3d0536135442ea73cb01e6cb3ca7029dd3/readme.md#L1)。

## [Wav2Lip](https://github.com/Rudrabha/Wav2Lip)

经典音视频唇同步研究实现。

- 分类：数字人、肖像动画与唇同步；受限许可。
- 适用边界：开放代码/权重主要限个人、研究和非商业用途，不列入普通商用开源推荐。
- 维护状态：超过365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[个人/研究/非商业许可](https://github.com/Rudrabha/Wav2Lip/blob/bac9a81e63ecc153202353372e5724b83d9e6322/README.md#L207)；源码可见但非 OSI 开源。README 明确禁止开源模型的商业使用
- 功能核验：2026-11-12；[来源1](https://github.com/Rudrabha/Wav2Lip/blob/bac9a81e63ecc153202353372e5724b83d9e6322/README.md#L1)。

## [FFmpeg](https://github.com/FFmpeg/FFmpeg)

视频转码、滤镜、封装、合成和流处理的底层工具链。

- 分类：下载、采集、转码与素材 CLI；相邻基础设施。
- 适用边界：许可证随构建选项可能为 LGPL/GPL；大量上层项目只是对其封装。
- 维护状态：近90天有提交；30 天提交 1782 次，90 天提交 4103 次。
- 许可：[LGPL-2.1+；启用 GPL 组件后为 GPL-2.0+](https://github.com/FFmpeg/FFmpeg/blob/23c454005319dee4a5bcae5c370f75fdeb325230/LICENSE.md)；复合/条件许可。最终许可取决于编译选项和链接组件
- 功能核验：2026-11-12；[来源1](https://github.com/FFmpeg/FFmpeg/blob/23c454005319dee4a5bcae5c370f75fdeb325230/README.md#L1)。

## [yt-dlp](https://github.com/yt-dlp/yt-dlp)

支持大量站点的功能丰富命令行音视频下载器。

- 分类：下载、采集、转码与素材 CLI；核心候选。
- 适用边界：它是 Downvid/VidBee 等产品的底层解析 CLI，不提供完整编辑工作台。
- 维护状态：近90天有提交；30 天提交 66 次，90 天提交 155 次。
- 许可：[Unlicense](https://api.github.com/repos/yt-dlp/yt-dlp/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/yt-dlp/yt-dlp/blob/412e7f0a4b0588fe884a02b344ac66a06538475b/README.md#L16)。

## [Downvid](https://github.com/Downvid/downvid)

基于 yt-dlp 与 FFmpeg 的跨平台视频下载 GUI/WebUI。

- 分类：下载、采集、转码与素材 CLI；核心候选。
- 适用边界：主要是产品层封装；站点解析能力来自 yt-dlp，使用需遵守平台条款和内容授权。
- 维护状态：近90天有提交；30 天提交 116 次，90 天提交 425 次。
- 许可：[MIT](https://api.github.com/repos/Downvid/downvid/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/Downvid/downvid/blob/770bd3e3bf6157f1a2dd0ccb67ea6ce2a4b31807/README.md#L7)。

## [Streamlink](https://github.com/streamlink/streamlink)

把在线直播流解析并管道传给本地播放器的 CLI。

- 分类：下载、采集、转码与素材 CLI；核心候选。
- 适用边界：主要面向流播放/录制，不等同通用点播下载或编辑器。
- 维护状态：近90天有提交；30 天提交 19 次，90 天提交 91 次。
- 许可：[BSD-2-Clause](https://api.github.com/repos/streamlink/streamlink/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/streamlink/streamlink/blob/993f9f1b63bd7a87292e05eda98d461ddc1f62c9/README.md#L13)。

## [Openverse](https://github.com/WordPress/openverse)

开放许可素材搜索引擎的开源 monorepo：Airflow 驱动的采集编目、Django REST API 与前端，可检索 GPL 兼容的图片与音频等素材。

- 分类：下载、采集、转码与素材 CLI；相邻基础设施。
- 适用边界：帖子给的是 API 端点（api.openverse.org/v1/）而非仓库地址；本项目是搜索引擎与 API，不是下载 CLI；素材的许可与署名需逐条核对，聚合来源的许可标注可能有误；自建要跑 catalog、API 与前端整套，公开 API 另有速率与注册要求。
- 维护状态：近90天有提交；30 天提交 33 次，90 天提交 272 次。
- 许可：[MIT](https://github.com/WordPress/openverse/blob/4088559a0a0f0b1e98c22133dcda785922f9e609/LICENSE)；开放许可证已核验。仓库根 LICENSE 为 MIT，覆盖搜索引擎代码；检索到的图片、音频等素材各自适用 CC 或公共领域条款，需按条目标注核对许可与署名。
- 功能核验：2026-12-03；[来源1](https://github.com/WordPress/openverse/blob/4088559a0a0f0b1e98c22133dcda785922f9e609/README.md#L16) · [来源2](https://github.com/WordPress/openverse/blob/4088559a0a0f0b1e98c22133dcda785922f9e609/README.md#L24) · [来源3](https://github.com/WordPress/openverse/blob/4088559a0a0f0b1e98c22133dcda785922f9e609/README.md#L28) · [来源4](https://github.com/WordPress/openverse/blob/4088559a0a0f0b1e98c22133dcda785922f9e609/README.md#L63)。

## [VidBee](https://github.com/nexmoe/VidBee)

下载媒体，并在本地执行转录、说话人标注、摘要、翻译和媒体对话。

- 分类：下载、采集、转码与素材 CLI；核心候选。
- 适用边界：下载由 yt-dlp 生态提供；AI 摘要可能调用用户选择的远程模型。
- 维护状态：近90天有提交；30 天提交 16 次，90 天提交 50 次。
- 许可：[MIT](https://api.github.com/repos/nexmoe/VidBee/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/nexmoe/VidBee/blob/6082e2604f0c37d942cdb896040aa0c88b5c527f/README.md#L2)。

## [cobalt](https://github.com/imputnet/cobalt)

无广告和追踪的媒体下载 Web 应用与可自托管 API，覆盖 YouTube、TikTok、Instagram 等站点。

- 分类：下载、采集、转码与素材 CLI；核心候选。
- 适用边界：monorepo 含 api、web 与文档，没有公开预托管 API，需自行部署实例；只处理公开可访问内容，下载与再分发授权由用户负责；品牌与吉祥物为版权所有，不随代码许可。
- 维护状态：91–365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[AGPL-3.0（api 与其余部分）+ CC-BY-NC-SA-4.0（web）](https://github.com/imputnet/cobalt/blob/a636575b09de1fc55d9b8cd98cac88f5f2f16b42/README.md#L59)；复合/条件许可。api 与仓库其余部分为 AGPL-3.0，web 代码为禁止商用的 CC-BY-NC-SA-4.0；品牌和吉祥物单独版权，仅允许非商业托管未修改实例；ffmpeg/libav.js 等组件许可另计
- 功能核验：2026-11-23；[来源1](https://github.com/imputnet/cobalt/blob/a636575b09de1fc55d9b8cd98cac88f5f2f16b42/README.md#L28) · [来源2](https://github.com/imputnet/cobalt/blob/a636575b09de1fc55d9b8cd98cac88f5f2f16b42/README.md#L33) · [来源3](https://github.com/imputnet/cobalt/blob/a636575b09de1fc55d9b8cd98cac88f5f2f16b42/README.md#L45)。

## [you-get](https://github.com/soimort/you-get)

从网页下载媒体内容的 Python 命令行工具。

- 分类：下载、采集、转码与素材 CLI；核心候选。
- 适用边界：站点支持与维护活跃度需和 yt-dlp 分开比较。
- 维护状态：超过365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[MIT](https://github.com/soimort/you-get/blob/049548f3f3f35e67ba8d3181c71fdc71d11cf260/LICENSE.txt)；开放许可证已核验。根目录 LICENSE.txt 人工核验
- 功能核验：2026-11-12；[来源1](https://github.com/soimort/you-get/blob/049548f3f3f35e67ba8d3181c71fdc71d11cf260/README.md#L1)。

## [Lux](https://github.com/iawia002/lux)

Go 编写的多站点视频下载 CLI。

- 分类：下载、采集、转码与素材 CLI；核心候选。
- 适用边界：解析覆盖与站点更新频率是主要维护风险。
- 维护状态：超过365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[MIT](https://api.github.com/repos/iawia002/lux/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/iawia002/lux/blob/dd00f6d258d80b6684a0b9402d7124e5c18ef42f/README.md#L1)。

## [Awesome AI Video for Creators](https://github.com/sasateguh/awesome-ai-video-for-creators)

按创作者工作流整理开源剪辑、字幕、切片、配音和代码视频工具。

- 分类：评测、研究与外部索引；相邻基础设施。
- 适用边界：外部 star 快照会变化，最终数据回到官方仓库。
- 维护状态：近90天有提交；30 天提交 6 次，90 天提交 22 次。
- 许可：[CC0-1.0](https://api.github.com/repos/sasateguh/awesome-ai-video-for-creators/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/sasateguh/awesome-ai-video-for-creators/blob/3b88db72b425a89b751b6ea279532e3ae0a3d6f9/README.md#L1)。

## [PrevisWorld](https://github.com/PrevisWorld/PrevisWorld)

把文本、图像或视频 brief 变成可编辑 Blender 场景的分层 3D 预演基准：coding agent 构建 L1 空间白模、L2 动作预演、L3 细节预演，渲染出的 proxy 再送进 omni-reference 视频模型，评测覆盖 proxy 构建、proxy 转视频与成片三段；含 205 个任务、615 个 L1–L3 版本，论文评测 8 个 code agent 与 6 个视频模型。

- 分类：评测、研究与外部索引；研究/评测。
- 适用边界：仅限非商业学术研究与模型评测；仓库只分发评测文本、checkpoint/rubric 与公开源 URL 索引，不含原视频或音频，输入需按 SOURCES.md 用 yt-dlp 等自行下载并在本地重建，须遵守平台条款与素材授权。基础评测需 Linux、Python 3.11+、FFmpeg/FFprobe 4.4+；Harbor/Blender 路线另需 Python 3.12+、Docker、NVIDIA GPU、Blender 4.5.3 LTS 与 Harbor 0.23.0。评分调用外部 judge API（三套 base URL/key/model 环境变量），会把本地图像与视频证据发给 judge；没有密钥只能跑本地 demo 与证据预览，得不到 benchmark 分数。帖子称「3D 白模越精细，最终视频不一定越真实」，README 与 arXiv 摘要未给出该结论的数值，本次未复现实验。数据集为 CC BY-NC 4.0，代码除 tools/harbor 外未单独声明许可，不能把数据集许可推定为代码或商用授权。
- 维护状态：近90天有提交；30 天提交 2 次，90 天提交 3 次。
- 许可：[CC BY-NC 4.0（数据集）/ 代码未单独声明；tools/harbor 为 MIT](https://github.com/PrevisWorld/PrevisWorld/blob/af2eab3a96323b21496e72285002ad608291afa0/README.md#L262)；复合/条件许可。根目录无 LICENSE；README「Notice and License」声明数据集为 CC BY-NC 4.0、仅限非商业学术研究与模型评测，原素材版权归各权利人且不授予衍生权；tools/harbor/LICENSE 为 MIT（BlenderWorld contributors），其余评测代码未单独声明许可。Blender（GPL）、Harbor、RewardKit 与 judge 模型 API 各自条款另计。
- 功能核验：2026-12-04；[来源1](https://github.com/PrevisWorld/PrevisWorld/blob/af2eab3a96323b21496e72285002ad608291afa0/README.md#L21) · [来源2](https://github.com/PrevisWorld/PrevisWorld/blob/af2eab3a96323b21496e72285002ad608291afa0/README.md#L23) · [来源3](https://github.com/PrevisWorld/PrevisWorld/blob/af2eab3a96323b21496e72285002ad608291afa0/README.md#L86) · [来源4](https://github.com/PrevisWorld/PrevisWorld/blob/af2eab3a96323b21496e72285002ad608291afa0/README.md#L97) · [来源5](https://github.com/PrevisWorld/PrevisWorld/blob/af2eab3a96323b21496e72285002ad608291afa0/README.md#L103) · [来源6](https://github.com/PrevisWorld/PrevisWorld/blob/af2eab3a96323b21496e72285002ad608291afa0/README.md#L126) · [来源7](https://github.com/PrevisWorld/PrevisWorld/blob/af2eab3a96323b21496e72285002ad608291afa0/README.md#L252) · [来源8](https://github.com/PrevisWorld/PrevisWorld/blob/af2eab3a96323b21496e72285002ad608291afa0/README.md#L262)。

## [Aurora / AgentEdit-Bench](https://github.com/yeates/Aurora)

用工具使用型 Agent 统一视频编辑，并提供 AgentEdit-Bench。

- 分类：评测、研究与外部索引；研究/评测。
- 适用边界：AgentEdit-Bench 与 VEFX/EditVerse 指标不可直接横比。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 4 次。
- 许可：[MIT](https://api.github.com/repos/yeates/Aurora/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/yeates/Aurora/blob/2599b748c56b29b67b9be352dc091b8ddf72ae8f/README.md#L3)。

## [Awesome Video Editing](https://github.com/devanasolver/awesome-video-editing)

整理开源视频编辑工具、Agent Skills 与可用素材。

- 分类：评测、研究与外部索引；相邻基础设施。
- 适用边界：作为发现和覆盖基线，不参与能力判断。
- 维护状态：近90天有提交；30 天提交 0 次，90 天提交 2 次。
- 许可：[CC0-1.0](https://github.com/devanasolver/awesome-video-editing/blob/637c0b63835cccaca2c5362baa7e564fee89a6dc/LICENSE)；开放许可证已核验。目录内容采用 CC0
- 功能核验：2026-11-12；[来源1](https://github.com/devanasolver/awesome-video-editing/blob/637c0b63835cccaca2c5362baa7e564fee89a6dc/README.md#L1)。

## [CutCraft Bench](https://github.com/AlibabaResearch/cut-craft-bench)

评测多镜头音视频生成中的专业剪辑技法执行，并提供 Agent baseline。

- 分类：评测、研究与外部索引；研究/评测。
- 适用边界：生成连贯性与可编辑性是不同指标，不能只取综合分。
- 维护状态：91–365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[待核验](https://github.com/AlibabaResearch/cut-craft-bench/blob/df2b35d63822d0832679fe675a274c33c51f7f75/README.md)；许可待核验。未找到根目录许可证
- 功能核验：2026-11-12；[来源1](https://github.com/AlibabaResearch/cut-craft-bench/blob/df2b35d63822d0832679fe675a274c33c51f7f75/README.md#L6)。

## [VEFX-Bench](https://github.com/Visko-Platform/VEFX-Bench)

评测通用视频编辑和视觉特效的指令遵循与质量。

- 分类：评测、研究与外部索引；研究/评测。
- 适用边界：模型、数据、reward 和商业 API 版本必须固定后才可比较。
- 维护状态：91–365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[Apache-2.0](https://api.github.com/repos/Visko-Platform/VEFX-Bench/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/Visko-Platform/VEFX-Bench/blob/a82437764d1e2a2068e5e183075f437d5bd0568b/README.md#L9)。

## [Awesome AI Video](https://github.com/thoxakihiko/awesome-ai-video)

整理文本/图像到视频模型、工具和资源。

- 分类：评测、研究与外部索引；相邻基础设施。
- 适用边界：包含商业产品和模型，不能直接视为开源工具清单。
- 维护状态：91–365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[CC0-1.0](https://api.github.com/repos/thoxakihiko/awesome-ai-video/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/thoxakihiko/awesome-ai-video/blob/45e9e2bfb3e1e1193e4725ce94bba45d0f342c5a/README.md#L1)。

## [EditVerse](https://github.com/adobe-research/EditVerse)

图像/视频生成与编辑研究代码及 EditVerseBench。

- 分类：评测、研究与外部索引；受限许可。
- 适用边界：研究代码与数据下载依赖外部源，结果需按论文设置复现。
- 维护状态：超过365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[Adobe Research License（部分文件）](https://github.com/adobe-research/EditVerse/blob/eeca9ce9f99db2d5c90e775853735025523c9334/LICENSE.md)；源码可见但非 OSI 开源。LICENSE 仅覆盖明确列出的文件，其余文件不在该许可范围内
- 功能核验：2026-11-12；[来源1](https://github.com/adobe-research/EditVerse/blob/eeca9ce9f99db2d5c90e775853735025523c9334/README.md#L1)。

## [Video-Bench](https://github.com/Video-Bench/Video-Bench)

整理和运行视频生成模型的多维评测。

- 分类：评测、研究与外部索引；研究/评测。
- 适用边界：生成 benchmark 不等于时间线编辑器或生产系统质量。
- 维护状态：超过365天未提交；30 天提交 0 次，90 天提交 0 次。
- 许可：[Apache-2.0](https://api.github.com/repos/Video-Bench/Video-Bench/license)；开放许可证已核验。GitHub licenseInfo 识别；模型权重、素材、字体、第三方依赖和托管服务许可另计
- 功能核验：2026-11-12；[来源1](https://github.com/Video-Bench/Video-Bench/blob/d40b917c4238011aea27d24f85b1e3bf996715bd/README.md#L1)。

## [Palmier Pro](https://github.com/palmier-io/palmier-pro)

面向 AI 的视频编辑器，旧版本源码曾以 GPLv3 发布。

- 分类：历史与受限版本；历史参考。
- 适用边界：v0.7.6 后二进制为专有，当前对应源码未公开；仅把 last-gpl-source 视为历史开源版本。
- 维护状态：归档 / 历史；30 天提交 12 次，90 天提交 20 次。
- 许可：[GPL-3.0（至 v0.7.6 源码）/ 后续二进制专有](https://github.com/palmier-io/palmier-pro/blob/dfc810b561f1692947eb81bbb689e078923ebb59/README.md#L112)；复合/条件许可。last-gpl-source 及 v0.7.6 前源码为 GPLv3；后续二进制无对应公开源码
- 功能核验：2026-11-12；[来源1](https://github.com/palmier-io/palmier-pro/blob/dfc810b561f1692947eb81bbb689e078923ebb59/README.md#L2)。
