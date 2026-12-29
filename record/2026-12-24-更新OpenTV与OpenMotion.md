# 2026-12-24 更新 OpenTV 与 OpenMotion（OpenDesign 产品线）

来源帖：<https://x.com/tngtng192073/status/2135990103944376520> 称 OpenTV 与 OpenMotion、OpenGame 一起加入 OpenDesign 的 Apache-2.0 产品线。两项目此前已收录于本合集，本次按最新默认分支提交刷新证据，未重复新增。

## OpenTV（nexu-io/opentv）

- 证据提交：`eb2ae8f0eb63f2d586cc5bc6f14281b4243f7b1d`；审核日期更新为 2026-12-24。
- MCP 工具由 41 增至 50 个 headless 工具，新增 Interactive Film-Game 8 工具（互动影游创作/校验/模拟/导出）。
- README 新增 Seedance 2.6 上线与桌面最高 85.7% off 的订阅营销口径，按营销声明记录、未独立复现。
- NOTICE 中桌面 `@powerformer/vela-cli` 由 0.1.14 更至 0.1.15，仍为 UNLICENSED；FFmpeg/ffprobe LGPL/OpenH264 与 Windows GCC runtime 边界不变。
- Shipped Today 仍为 4 个内置模板 + Save Any Canvas、TOP 100 模板与一键本地 MiniMax H3/ComfyUI 仍在 Roadmap，口径冲突保留在边界中。

## OpenMotion（nexu-io/openmotion）

- 证据提交：`ce1962a7ffdfd0d911e898508786a9c339bd5499`；审核日期更新为 2026-12-24。
- 新增可导入 HyperFrames 工程 ZIP 继续编辑；公开 MCP 扩至 23 个名称（含 OpenGame 只读模板目录与 Design Studio HTML 工具）。
- 本地源码仍需 Node 26.11.1、Chrome/Chromium 与 FFmpeg/FFprobe；发布/排期/平台连接仍为 planned。

## 校验

- `python scripts/refresh_metrics.py` → 164/164（1 个消失仓库沿用旧快照：`genmoai/mochi`）
- `python scripts/build.py` → 16 个生成文件、164 个项目、5 语
- `python -m unittest discover -s tests -v` → Ran 22 tests, OK
- `python scripts/build.py --check` → Checked 16 files; 164 projects; 5 locales
