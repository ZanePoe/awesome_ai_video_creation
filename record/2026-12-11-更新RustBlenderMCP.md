# 2026-12-11 更新 Rust Blender MCP
- 来源:<https://x.com/servasyy/status/2131194436042600679>
- 项目:<https://github.com/EL4CTEO/rust-blender-mcp>
- 既有位置:本合集 `skills_mcp`(2026-12-07 收录)
- 本次:按当前 README 更新条目,并同步设计合集
- 证据提交:`a54655ba1d94d91bd741008cbd6c3bf3ae7f8e13`

## 与旧条目的差异
- 工具数:README 当前写 **21 个强类型工具**,旧条目按上一版写 26 个。
- 加速:README 标题当前写 **30x**,X 帖子写 20x;旧条目按当时 README 写 20x。
- 新增能力:`batch` 一次最多 200 个调用且全成全败；后台多相机/多 pass 渲染、进度与取消；带标注的多角度看图与诊断视图；远程 TCP。
- 事务与安全边界不变:每次改动一个 undo 事务、场景 diff、失败回滚；Python 默认 guarded、可 `--exec off`、`--read-only` 禁止改场景/写文件。
- 远程 TCP 只靠 token 且不加密,README 建议只绑回环并通过 SSH 隧道访问。

## 边界
- 需本机 Blender 4.2+ 与匹配 bridge 扩展；不是无头 Blender 替代品。
- 性能对比是作者在 Blender 5.3 / Windows 11 上对 mcp-for-blender 2.4.1 的同机自测,截图与 Python server 行来自较早一轮；本次未复跑。
- Apache-2.0 只覆盖本项目；Blender 为 GPL 独立程序,Poly Haven 资产、依赖 crate 与生成内容各自授权；Blender 商标归 Blender Foundation。
- 未安装、未接入 MCP、未实机调用。

## 校验
- `python scripts/refresh_metrics.py` → 153/153 仓库(1 个消失仓库沿用旧快照:genmoai/mochi)。
- `python scripts/build.py` → 16 个生成文件、153 个项目、5 语。
- `python -m unittest discover -s tests` → Ran 22 tests, OK。
- `python scripts/build.py --check` → 16 个文件一致。
