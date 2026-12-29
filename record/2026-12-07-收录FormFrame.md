# 2026-12-07 收录 FormFrame

来源：[用户提供的帖子](https://x.com/OhChadol/status/2129803905307672672)（2026-12-07，@OhChadol）。帖子没有直接给出仓库卡片，按项目名与描述在 GitHub 定位到 <https://github.com/sungkue/FormFrame>（描述、33 个 op、MIT、Forma CLI 与帖子一致）。本合集 132 → 133 个项目。

- 项目：<https://github.com/sungkue/FormFrame>
- 分类：动画、3D 与编码基础组件
- 定位：面向 AI agent 与游戏/视频管线的纯 Rust headless 3D CLI，一个 JSON 接口覆盖建模、动作捕捉、物理、CPU 渲染、VFX 与多镜头剪辑
- 许可：MIT（主体）+ GPL-3.0-or-later（内置 Forma v0.4.4 CLI）

## 构成

README 声明 33 个 JSON 操作，分四组：

- 建模/重拓扑/装配：`forma`（bundled Forma v0.4.4）、`retopo`、`bake-maps`、`assemble`。
- 动作与音频：`sync-check`、`triangulate`、`contact-detect`、`mirror-fix`、`game-timing`、`beat-detect`、`retarget`、`align`、`root-motion`、`clip-edit`、`calibrate-camera`、`silhouette-fit`（从多视图视频无骨架拟合 3D 动作）。
- 渲染/VFX/剪辑：`start`（正交三视图参考图与 cameras.json）、`shot`（透视/正交机位、120Hz 二级物理、局部 HDR 灯、程序化材质、SSR/SSGI、AgX/ACES、VFX、AOV）、`edit`（多段 MP4 + xfade + 多轨音频）、`compare`、`sheet`、`trails`、`reference`、`overlay`。
- 检查与批量：`inspect`、`sample`、`score`、`diff`、`batch`（DAG + SHA-256 缓存）、`job-status/wait/cancel/list`。

运行方式：Windows 仓库自带 `bin/formframe.exe`；macOS/Linux 用 `cargo build --release --offline`。需要 `ffmpeg`/`ffprobe` 在 PATH；可选 `Instant Meshes`。JSON 可 `submit` 单任务、`batch` 批量，或通过 Windows Named Pipe / Unix socket 常驻守护进程调用。`examples/quickstart-forma-shot.json` 与 `examples/cutscene-vfx-batch.json` 是自带示例。

## 帖子说法与仓库核对

- 「Rust 基 모션·3D·VFX 开源工具」「0% GPU」「MIT 本체」：README 与 LICENSE 一致；Rust 2024、零外部 Cargo crate、CPU 渲染。
- 「Forma CLI 作为外部命令」：仓库实际内置 `tools/forma/forma.exe`（Forma v0.4.4，GPL-3.0-or-later），README 与 `THIRD_PARTY_NOTICES.md` 都说明以独立 CLI 子进程调用，不是链接。
- 「Windows용」：仓库同时支持 Windows、macOS（Apple Silicon/Intel）与 Linux；Windows 有预编译 exe。
- 性能与 token 数字：帖子开头写「AI 토큰 5~18배 절감」，后文又写 240,396 → 16~83 token（约 518 倍）；README 没有这些基准的表格或复现脚本。210 张渲染 19.4 秒 → 1.6 秒、4 个并发 11 倍、内存 89%、EEVEE 37 倍等均为作者自述，本次未实测。帖子写程序 4.6MB，README 写 5.18 MiB，可能是不同构建。
- 「Blender 替代不了」与 README 定位一致：它面向 headless、agent 与 CI，不覆盖 Blender 的完整建模、绑定、合成与插件生态。

## 边界

- 项目创建于 2026-12-03，单作者，收录时 14 stars、2 forks、90 天 11 次提交，33 个 op 与 API 仍在快速变化；生产使用需锁定版本并自建回归测试。
- 纯 CPU 渲染意味着速度取决于核心数与内存；作者用 12.5 万面角色做对比，复杂场景、毛发、体积与大分辨率仍需实测。
- `forma` 操作依赖内置 GPL 二进制；再分发或把它与闭源产品打包时需按 GPL-3.0-or-later 处理 Forma 部分。FFmpeg 构建的许可（LGPL/GPL）也需按实际分发包核验。
- 示例素材为合成内容；引入第三方模型、贴图与音频时授权另计。

功能判断固定到默认分支提交 `478b4e4689b24925679ed3606f26456fee313fc8`（2026-12-07）的 README、`Cargo.toml`、`THIRD_PARTY_NOTICES.md` 与目录树；未下载预编译 exe、未运行 33 个操作或渲染。

## 校验

`python scripts/refresh_metrics.py` → 133/133；`python scripts/build.py` → 16 个生成文件、133 个项目、5 语；`python -m unittest discover -s tests` → Ran 22 tests, OK；`python scripts/build.py --check` → 16 个文件一致。四语 `locales/{en,es,hi,fr}/entries.json` 同步补齐 1 条 `name`/`description`/`boundary`/`license_label`/`license_note`；指标快照 `2026-12-07T09:12:49+00:00`（14 stars、2 forks、90 天 11 次提交，License caution 来自 `custom` 许可状态）。
