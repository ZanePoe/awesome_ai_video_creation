# 2026-12-24 收录 AI Video Workflow

- 项目：<https://github.com/mizunoreisuke/AI-Video-Workflow>
- 分类：Agent Skills、MCP 与剪辑工具
- 定位：提示词驱动 AI 视频制作流程包（通用创作包 / 私有仓库 Actions 生成任务 ZIP）+ v3.4.0《宫门独行》V09 单镜头 C++ 参考工程
- 许可：许可待核验（仓库与文件树未发现 LICENSE）
- 证据提交：`b5fc193b41b2a8e94881a8ba0eaa6a40518ba666`
- 指标（2026-12-24 API）：9 stars / 0 forks / 23 commits

## 核验结论

仓库固定提交只有 `README.md`、2 张 SVG 与 `.github/workflows/generate-package.yml`。工作流名为 AI Video Package Generator；仅在私有副本（`github.event.repository.private == true`）输入创意并生成 10 个文件的任务 ZIP（`START_HERE.md`、`TASK.md`、`PROJECT` 相关规范、`tiles.csv`、`timeline.csv`、`reference_steps.csv` 等），Artifact 保留 7 天；公开仓库跳过打包。

通用创作包 ZIP（`AI-Video-Creator.zip`，6,212 bytes）实际包含 8 个文件：`START_HERE.md`、`ENGLISH.md`、`PROMPTS.md`、`PRODUCTION.md`、`CHARACTER.md`、`QUALITY.md`、`defaults.json`、`tiles.csv`。模板要求 10 秒、4K60、固定镜头实拍感，分步确认先用 100–150 字场景描述和静帧确认；工作流禁止视频生成模型、AI 补帧和三维建模，要求在云端做 8K 空镜（分块）、二维逐帧合成与编码。工作流本身只打包任务，不直接生成视频。

v3.4.0 参考包 ZIP（`Palace-Gate-V09-Reference.zip`，约 47 MB）实际包含 `Original-4K60.mp4`（30,877,613 bytes）与 `Gate-V09/` 工程：C++17 源码（`src/film.cpp`、`figure.h`、`drape.h`、`storm.h` 等）、预编译 `bin/gate.exe`、`assets/courtyard.png` 与 `emperor.png`、三条 WAV、C3D 动捕与 `motion/` 脚本、`data/rig.bin`/`contacts.txt`、`run.sh`、`RUN-Windows.cmd`、`START.html` 与 `licenses/`。`run.sh main` 用 g++ C++17 编译并调用 FFmpeg 重渲染 3840×2160 60fps 600 帧 10 秒视频；Windows 普通渲染由包内 `gate.exe` + `RUN-Windows.cmd` 驱动，动作重建需 Python 3.12 + NumPy/SciPy，重编 Windows 需 Zig 0.14.1。参考工程是单人固定镜头的专用程序化合成器，不是 AE/PR/Blender 时间线工程，也不含 8K 母版。

## 帖子与仓库不一致处

发帖称把参考视频丢给 AI 可“自动切镜、抽帧、分析运镜、生成提示词和复刻方案、换主角换产品二创”，并称仓库整理了覆盖 10 大类的视频 Skills。固定提交、v3.4.0 Creator ZIP 与 Reference ZIP 均未发现这些功能、10 类 Skills 目录或镜头分析脚本；实际可验证的只有提示词视频制作包、私有 Actions 打包工作流和《宫门独行》V09 单镜头参考工程。条目已按实际仓库记录，并在边界中明确不能当作通用视频分析、复刻或二创工具。

## 许可与素材

- 仓库与文件树未发现根 LICENSE；GitHub license 为 null。README 第 262 行说明展示影片与海报仅供观看、未授予额外再分发权，超出适用许可复用需联系仓库 owner。
- Creator ZIP 无许可文件。
- Reference ZIP 中动捕 `Walk B3 - Walk` 来自 ACCAD / The Ohio State University，为 CC BY 3.0；`Gate-V09/licenses/` 提供 LLVM libc++/libc++abi/libunwind、MinGW-w64、Zig 等第三方运行时/工具链许可。
- FFmpeg 不随包附带，`INSTALL.cmd` 可选下载 imageio-ffmpeg 0.6.0 的 FFmpeg 7.1；模型、字体、图像/视频与生成内容权利另计。

## 校验

- `python scripts/refresh_metrics.py` → 164/164 仓库（1 个消失仓库沿用旧快照：`genmoai/mochi`）
- `python scripts/build.py` → 16 个生成文件、164 个项目、5 语
- `python -m unittest discover -s tests -v` → Ran 22 tests, OK
- `python scripts/build.py --check` → Checked 16 files; 164 projects; 5 locales
