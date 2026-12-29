# 2026-12-18 收录 YUZU Creator Studio

- 来源：<https://x.com/uzuki425/status/2133520042063286509>
- 项目：<https://github.com/animede/h3-creator-studio>
- 名称：YUZU Creator Studio（仓库名仍为 `h3-creator-studio`）
- 分类：`workbenches` / `core`
- 证据提交：`df4c3e838f63c009c5a87b81e55f26e5f4d6f17f`
- 指标快照：315 stars / 35 forks；2026-12-17 发布 v3.3.0

## 核验结论

- 本地 AI 创作浏览器工作台：6 个标签页覆盖图片、带声视频、音乐、MV、故事短片、剪辑，无需连接节点；引擎包括 MiniMax-H3 / MiniMax-H3-Image、ACE-Step、AivisSpeech，以及配套 Gemma 4 本地 LLM（E4B/12B/26B A4B，按 setup 下载）。
- 视频支持 T2VA、首尾帧、图/视频/音频 Ref2VA；MV 用 Ref2VA + Vocal Lock 对口型，Demucs 分离人声并按小节/呼吸切场景；故事短片支持朗读、烧录字幕与 SRT；剪辑非破坏、预览不需 GPU，可选 Real-ESRGAN / RTX Video Super Resolution / SeedVR2 放大。
- 可选制作 Agent（`creator_agent/`）通过 MCP 工具操作 Studio，生成/修改/删除需经过确认卡，完成后做质量检查；外部 Claude Code 等也可通过 MCP 操作。
- VRAM/RAM 管理：<40GB 显存逐引擎自动换载，≥40GB 按预算并行；6GB VRAM 可跑、推荐 12GB+，系统内存以 32GB 为基准。
- v3.3.0（2026-12-17）变化：
  - 新增 `[llm] resident`，可把配套 LLM 常驻 GPU；`auto` 按显存档选 LLM（12GB 级约 4GB 无缓存运行 26B A4B，16GB 级约 7GB；26B A4B 需 32GB+ RAM）；默认 `off`，开启会占用显存并让生成稍慢。
  - 自动补齐视频提示词强化所需的 MiniMax-H3 官方 `h3-prompt-writing` skill 三文件，修复新装机器提示找不到 reference 的问题。
- 帖子称“8G 级生成快 15%”：README v3.2.0 条目记录 8GB RTX 4060 Laptop 的 MV 第 2 场起 228→193 秒（约 15.4%），系作者实测；README 同时标注 `resident` 的 12GB/16GB 实机当时未测，48/80GB 卡亦未完整验证，本文/条目未独立实测。
- 许可边界：
  - 应用代码 Apache-2.0（© 2026 YUZUKI），保留 LICENSE/NOTICE；基于其代码的新应用需保留版权与 Based on credit。
  - MiniMax-H3/H3-Image 模型权重为 MiniMax Community License：非商用免费，商用限年营收低于 $20M 且需署名，以官方模型卡为准；Diffusers_minimax-h3 Apache-2.0，minimax-h3-image-server MIT。
  - ACE-Step / ACE-Step-1.5-fast MIT；AivisSpeech-Engine LGPL-3.0（独立 HTTP 进程），aivm 声库按作者条款；Gemma 4 按 Gemma Terms / Prohibited Use；Demucs MIT、librosa ISC、ffmpeg LGPL/GPL；RTX Video Super Resolution 为 NVIDIA 专有且不随包附带。
  - 样片素材 CC0（README L595），生成内容权利另计。
- 运行要求与边界：仅 Windows 10/11 x64 与 Linux x64，需 NVIDIA GPU 与 CUDA 13 对应驱动（580+）；首次模型下载可达数小时，磁盘约 104–191GB+（依配置）；应用默认本地、不上传素材，但安装/更新、模型与部分工具需联网；制作 Agent 支持外部 OpenAI 兼容 API（需自备密钥），会把相应内容发往外部服务。肖像、声音/克隆、版权、AI 标识、投稿与商用合规另计。未安装、未实跑。

## 校验

- `python scripts/refresh_metrics.py`
- `python scripts/build.py`
- `python -m unittest discover -s tests -v`
- `python scripts/build.py --check`
