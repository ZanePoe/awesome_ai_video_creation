# 2026-12-04 收录 videoRemake（min-skill）

来源：[用户提供的帖子](https://x.com/lxfater/status/2128702744810713347)（2026-12-04，@lxfater「铁锤人」），转述并引用 [@MinLiBuilds 的原帖](https://x.com/MinLiBuilds/status/2128279983638679763)（2026-12-03）。两帖的短链都指向 <https://github.com/limin112/min-skill>，对应子目录 `skills/video-remake`。本合集 128 → 129 个项目。

- 项目：<https://github.com/limin112/min-skill>（`skills/video-remake`）
- 分类：Agent Skills、MCP 与剪辑工具
- 定位：保留原片运镜、节奏与每个节拍时间点、整体替换内容的 Claude Code Skill；逐节拍重绘关键帧，相邻段共用接缝帧，可选深度白模锁动作，再按自选模型或平台生成、对齐帧数后拼接
- 许可：仓库主体声明 MIT（无根 LICENSE）/ `tools/deep-live-cam-web` 为 AGPL-3.0；`video-remake` 目录自带 MIT

## 流程与实现

README 的流程是：拆片、看节拍 → 与用户确认节拍对照表 → 定妆图 → 逐张重绘关键帧（先把原片里的人换成灰模）→ 逐段生成 → 对齐、拼接、配原片声音；深度白模可选，供吃控制视频的模型锁定段内动作。每个节拍照原帧重绘一张关键帧，相邻两段共用同一张，所以接缝处是同一张图；每段生成后对齐到它在原片里的帧数，节拍因此落在原片同一帧上。

脚本分工：`prep` 拆片，`art` 定妆图与关键帧，`control` 深度白模与抠人，`gen` 按 `engine` 转给 `gen_any`/`gen_h3`/`gen_od`，`finish` 成片、对照与检验图，`board` 生成节点图管理页（`board.html`，逐节点写意见、只重做那几处），`doctor`/`configure` 检查环境与写配置（`~/.config/video-remake/config.json`，权限 600）。仓库不含机器地址与密钥。

生成后端由用户选：

- `manual`：给每段导出首帧、尾帧、提示词与说明的包，去任意网页或 App 生成后放回；
- 任意平台接口或本地模型：用 `configure.py --command` 登记一条「生成一段」的命令；
- `h3`：自部署 MiniMax H3，吃深度白模与段内锚点；
- `opendesign`：Open Design 媒体接口，按秒计费。

控制端要求 macOS/Linux、Python ≥3.10、FFmpeg（libx264）；出图用 Codex CLI，也可手工放图；深度白模与抠人可选，需要装了 Depth Anything 3 与 SAM3 的 ComfyUI。

## 帖子说法与仓库核对

- 帖子的四步（深度白模灰模、定妆图后逐帧重绘、相邻段共用关键帧、每段对齐卡点后配音）与 README 一致；「不绑定平台」也与 `references/engines.md` 与 `engine` 字段一致。
- 「30 秒原片」的实测数字来自作者：关键帧出图约 10 分钟；双 48G 4090 跑本地 H3 切 5 段约 20 分钟；只吃首尾帧、单次最长 5 秒的在线模型切 10 段，每段 3–6 分钟排队。本次未安装、未出片，这些不是独立评测。
- 帖子称「开源 Skill」，实际不是一个独立仓库，而是 `min-skill` 合集里的一个子目录；同仓库还有 explain-video、digital-human-koubo、hdr-video、copyKakasi 等视频 Skill、一个免费模型路由 Skill、一个公众号排版 Skill，以及两个独立命令行工具。本条只覆盖 `video-remake`。
- 帖子未提的代价：自部署 H3 的社区许可授权地区不含欧盟、英国、韩国、美国；Open Design 按秒计费；用外部平台时，重绘关键帧与提示词会上传并按平台条款审核、计费；公开发布需标注机器生成。

## 使用边界

- 原片：只处理有权使用的视频；他人作品无授权时只做个人学习研究，成片不公开发布或商用；不去水印、不绕过平台下载限制。
- 人：新角色只能是 AI 虚构角色、本人或明确同意的成年人；不做公众人物，不做未成年真人；原片人脸默认换灰模后再重绘。
- 模型与平台：各有地区、商用与标注条款，内容审核与计费由平台决定。

## 自部署 ComfyUI H3（补充核验，2026-12-04）

`engine: "h3"` 是内置后端，但它是 H3 专用适配，不是通用 ComfyUI 工作流加载器：`scripts/gen_h3.py` 自行拼 `UNETLoader`、`CLIPLoader`（type `minimax`）、两个 `VAELoader`、`MiniMaxH3ImageToVideo`、`MiniMaxH3AddGuide`、`MiniMaxH3FunControlNetApply`、`MiniMaxH3TurboLoRA`/`MiniMaxH3TurboSampler` 等节点，经 SSH 在 GPU 机器上用 `curl` 调 `/prompt`、`/history`、`/queue`。要用别的本地模型或自定义工作流，走 `configure.py --engine <名字> --command '...'`，命令里带 `{control}` 才会按控制视频模型处理。

要求（`references/h3-setup.md`）：

- ComfyUI ≥ 0.38，需带 `MiniMaxH3FunControlNetApply`、`DA3Inference`、`SAM3_Detect` 等节点；文中升级示例为 v0.47.0。
- 必须用动态显存模式启动（不要 `--disable-dynamic-vram`），否则带 ControlNet 的任务会爆显存。作者实测 48G 显存、动态显存、1024×768×141 帧约占 34G；24G 卡要降 `size`（如 768×576），作者未实测。
- 模型放置（`ComfyUI/models/` 下）：H3 首尾帧底模 `minimax_h3_fl2va_pruned_int8_convrot.safetensors`（21G）→ `diffusion_models/`；`qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors`（16G）→ `text_encoders/`；视频/音频 VAE → `vae/`；Fun ControlNet Union 2.0（4.5G）→ `model_patches/`；Turbo LoRA → `loras/` 并装 `ComfyUI-MiniMax-H3-Turbo` 节点；Depth Anything 3（1.3G）→ `geometry_estimation/`；SAM 3.1（1.7G）→ `checkpoints/`。文件名不同时改用户配置 `h3.models` 的 `fl2va`/`text_encoder`/`video_vae`/`audio_vae`/`control`/`depth`/`sam3` 键。
- 来源为 HuggingFace 的 `Comfy-Org/MiniMax-H3`、`Comfy-Org/Depth-Anything-3`、`Comfy-Org/sam3.1`（ModelScope 同名仓库）。

配置与运行（`references/h3-setup.md`、`references/engines.md`、`templates/start_comfy.sh`）：

```bash
S=~/.claude/skills/video-remake/scripts
python3 $S/configure.py --host local --comfy-root /path/to/ComfyUI --ports 8188
python3 $S/configure.py --host my-gpu --comfy-root /path/to/ComfyUI --ports 8188,8190
python3 $S/configure.py --comfy-host 10.0.0.5
python3 $S/configure.py --start-command 'GPU={gpu} PORT={port} DYNVRAM=1 COMFY=/path/to/ComfyUI PY=/path/to/python bash /path/to/start_comfy.sh'
python3 $S/doctor.py --h3
python3 $S/gen.py which
python3 $S/gen.py run --only A,B --steps 8
```

工程里把 `project.json` 的 `"engine"` 写成 `"h3"` 即走这条路径；`plan.json` 的段长必须是 `17k+5` 且在 124–362 帧之间（124/141/158/175/192…）。`h3` 同时支持首帧+尾帧、控制视频与段内锚点，所以段可以到 5–15 秒；实测 6 秒一段在 48G 4090、Turbo 8 步、1024×768 下约 5–8 分钟。

参考示例只有 `examples/minimal/` 三个 JSON，且默认 `engine: "manual"`，仓库没有单独的 h3 工程；改成 `"engine": "h3"` 并完成上述配置即可。`tests/test_pipeline.py` 会用 `engine: "h3"` 的项目构建工作流（含 `keep_scene` 与关闭 control 的分支），但不连真实 ComfyUI。以上仅核对文档与脚本，未部署 H3、未安装模型、未实机出片。

## 许可

仓库没有根 `LICENSE`，GitHub 识别为无许可；根 README 声明仓库为 MIT、`tools/deep-live-cam-web` 例外为 AGPL-3.0（与上游 Deep-Live-Cam 一致）。`skills/video-remake/LICENSE` 为 MIT，版权行同时署 limin112 与上游 Berryxia（digital-human-koubo，H3 驱动血统）。`skills/video-remake/NOTICE.md` 列出可选第三方：MiniMax H3 社区许可（授权地区不含欧盟、英国、韩国、美国）、H3-Fun-Controlnet-Union、ComfyUI-MiniMax-H3-Turbo（节点 Apache-2.0）与 Turbo LoRA、Depth Anything 3、SAM 3.1、ComfyUI（GPL-3.0）、Pillow/NumPy/FFmpeg、Codex CLI 与 Open Design 付费接口；模型权重与平台均不随仓库分发。MIT 只覆盖仓库代码与文档，不覆盖模型、平台与你处理的视频。

## 校验

`python scripts/refresh_metrics.py` → 129/129；`python scripts/build.py` → 16 个生成文件、129 个项目、5 语；`python -m unittest discover -s tests` → Ran 22 tests, OK；`python scripts/build.py --check` → 16 个文件一致。四语 `locales/{en,es,hi,fr}/entries.json` 同步补齐 1 条 `name`/`description`/`boundary`/`license_label`/`license_note`；指标快照 `2026-12-04T10:44:00+00:00`（776 stars、125 forks、90 天 36 次提交，Licence caution 标记来自 `custom` 许可状态）。
