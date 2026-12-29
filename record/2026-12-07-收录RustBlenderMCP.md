# 2026-12-07 收录 Rust Blender MCP

来源：[用户提供的帖子](https://x.com/CY160909/status/2129854596751282373)（2026-12-07，@CY160909「Shlcy」），卡片指向 <https://github.com/EL4CTEO/rust-blender-mcp>。本合集 133 → 134 个项目。

- 项目：<https://github.com/EL4CTEO/rust-blender-mcp>
- 分类：Agent Skills、MCP 与剪辑工具
- 定位：Rust 重写的 Blender MCP，26 个强类型工具覆盖建模、材质、UV、烘焙、动画、渲染与导出，事务式改动、场景 diff、多角度截图
- 许可：Apache-2.0

## 构成与能力

README 的工具分组：

- 查看：`scene`、`inspect`、`look`、`measure`、`check`、`docs`
- 构建：`object`、`modifier`、`mesh_edit`、`mesh_get`、`mesh_set`、`set`
- 着色：`material`、`nodes`、`uv`、`bake`、`assets`（Poly Haven）
- 动画与渲染：`animate`、`stage`、`render`
- 文件与会话：`export`、`import`、`file`、`undo`、`session`
- 兜底：`exec`（Python，按事务执行）

另有 4 个 prompt（`game_asset`、`product_render`、`print_ready`、`review_scene`）与 3 个 resource（`blender://scene`、`blender://file`、`blender://instances`）。每次改动是一个 undo step，返回场景 diff，失败回滚；Python 默认 `guarded`，可 `--exec off`，`--read-only` 禁止改场景或写文件。

安装：`npm install -g @el4cteo/rust-blender-mcp` 或 `cargo install rust-blender-mcp`，再 `rust-blender-mcp install` 给 Blender 装扩展，最后 `claude mcp add --scope user blender -- rust-blender-mcp`；其他客户端用 `{"mcpServers":{"blender":{"command":"rust-blender-mcp"}}}`。`doctor` 检查整条链路。Blender 内按 N → MCP 侧栏可看 bridge 状态、客户端数、PID。

## 帖子说法与仓库核对

- 「26 个 Blender 专用工具」与 README 工具表一致；「Codex 接入后建模、改材质、设动画、读场景、截图检查」对应 object/material/animate/scene/look。
- 「支持 Blender 4.2+」「Rust 版」与 README 一致；平台为 Windows、Linux、macOS。
- 「读取场景 53 ms → 0.3 ms、视口截图 424 ms → 50 ms」来自 README 的 speed 图与 `docs/bench.mjs`；对照为 mcp-for-blender 2.4.1，双方在 Blender 5.3 / Windows 11 同机测试，属作者自测。README 标题的「20x faster」是汇总说法，单项倍数不同（启动 1.0 s → 15 ms、Python 一行 53 ms → 2.6 ms）。
- 帖子未提：Python 默认 guarded、`--exec off` / `--read-only` 的安全选项，以及 Blender 商标与 Poly Haven 资产边界。
- 同作者的 `EL4CTEO/blender-skills` 已在本合集 `skills_mcp`：那是 Skill 包（流程与检查），本项目是 MCP server（工具执行层），两者互补不重复。

## 边界

- 需要本机 Blender 4.2+ 并安装匹配版本的 bridge 扩展；MCP server 与 Blender 通过本地 IPC/扩展通信，不是无头渲染替代品。
- 性能数字是作者同机基准，可用 `docs/bench.mjs` 复现但本次未复跑；实际延迟受场景规模、Blender 版本、扩展与操作系统影响。
- `exec` 能执行 Python；默认 guarded 并不等于沙箱，处理不可信场景或脚本时应使用 `--read-only` 或 `--exec off`。
- Apache-2.0 只覆盖本项目；Blender 是 GPL 独立程序，Poly Haven 资产、依赖 crate 与生成内容各自授权；Blender 商标归 Blender Foundation，项目声明无关联。

功能判断固定到默认分支提交 `825d77e22de075d579319fb63bf73f35417a08cb`（2026-12-05）的 README、`Cargo.toml`、`CHANGELOG.md` 与目录树；未安装 Blender 扩展、未接入 MCP 客户端、未复跑基准。

## 校验

`python scripts/refresh_metrics.py` → 134/134；`python scripts/build.py` → 16 个生成文件、134 个项目、5 语；`python -m unittest discover -s tests` → Ran 22 tests, OK；`python scripts/build.py --check` → 16 个文件一致。四语 `locales/{en,es,hi,fr}/entries.json` 同步补齐 1 条 `name`/`description`/`boundary`/`license_label`/`license_note`；指标快照 `2026-12-07T09:16:02+00:00`（356 stars、19 forks、90 天 15 次提交）。
