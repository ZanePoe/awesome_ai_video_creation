# 2026-12-23 收录 Nanolize nano-code2video

- 来源：<https://x.com/JamesDa55049936/status/2135571109789778247>
- 项目：<https://github.com/NVlabs/nanolize>
- 入口：`nano-skill/nano-code2video/SKILL.md` 与 `docs/product-mode.md`
- 分类：`skills_mcp` / `core`
- 证据提交：`b184db3dbd47c0a0b7ee6bf2fb9164c314239319`
- 许可：Apache-2.0（Copyright 2026 NVIDIA CORPORATION & AFFILIATES）
- 快照：1,858 stars / 123 forks；仓库 2026-12-04 创建，2026-12-22 推送

## 核验结论

- 帖子核心属实但需收窄：`nano-code2video` 是仓库 `nano-skill/` 下的零守护进程 Skill，让宿主 coding agent 写代码生成程序化视频，而不是文生视频模型或渲染器；支持 Python 2D、Matplotlib/Manim、moderngl/GLSL、Blender、Three.js/Canvas、C++17+FFmpeg 与程序化音频，产物是 `render.sh` 加源码工程，可用 Git 管理与迭代修改。Blender 路径为 `blender -b` 渲帧序列后 FFmpeg 编码，不是 Blender 插件。
- 工作流：硬编码 `W/H/FPS/DUR`、声明式镜头表、共享 helper、固定种子、单条直接渲染路径；默认禁止 CLI/env 开关、配置层、README/requirements 等外围脚手架及 vendoring，临时预览放 `/tmp`；1–2 轮接触表看图迭代，最后一次 `ffprobe` 终检分辨率、帧数、音画时长与音频电平。本合集条目仅收视频相关部分，通用仓库重写（`nanolize` 主命令）与 `nano-coding` 不在此列。
- 厂商数据边界：README 的 23 组对照（平均代码小 51.4%、会话 token 少 68.7%、成本低 53.2%）是作者自测口径，不同模型/基线/任务不可直接外推，本条目未独立复现、未实跑；帖子所称用 Claude Code/Codex 制作「宇宙飞船飞向地球」镜头是能力示意，非本条目的实机验证结果。帖子称团队计划在圣诞另开源完整 AI 电影 Agent 系统，截至固定提交仅见该 Skill 与 `product=video`，未见几十至上百 Agent 的电影系统实现，不应写成已交付能力。
- 运行条件：需宿主 coding agent（Claude Code、Codex、Gemini/Antigravity、Cursor 等）加所选栈本地环境（FFmpeg、Python 与 numpy/Pillow/scipy、已装 three/playwright-core 与 Chromium、Blender、C++ 编译器），GPU/WebGL 影响速度，字体与素材不随包附带。`product=video` 默认 `accept=visual`、`sizes=one` 只验一条命令一个尺寸，未声明的命令/尺寸/help 等可丢失，容差模式为概率声明；运行需 Python 3.11+、Git，Linux 需 bwrap。
- 许可：根 LICENSE 为 Apache-2.0；`docs/design/fonts` 与 src 主题字体各有 LICENSE.txt；Blender、FFmpeg、Three.js、playwright-core、Chromium、Python/C++ 工具链与宿主模型服务、示例工程、字体/素材与生成内容权利另计。

## 校验

- `python scripts/refresh_metrics.py`
- `python scripts/build.py`
- `python -m unittest discover -s tests -v`
- `python scripts/build.py --check`
