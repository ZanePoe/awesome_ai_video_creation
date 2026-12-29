# 2026-12-28 更新 Bloodshot：原生二进制依赖、跨机器说明与“声音克隆”纠偏

来源帖：<https://x.com/xiaxiaoyubing/status/2137213905349099749>
条目：`anomalyco/bloodshot`（既有，2026-12-26 收录；未重复新增）
证据提交：`78ff0eb702c5da1518965bfacb27af1e851424fe` → `cb8310be0143c42e8ef09e8e6b03e89f4c35a28d`（`dev` 主分支 ahead 185；当前约 4,898 stars，MIT）

## 新核验到的事实

- README 修正了原生二进制的运行时描述：约 5 MB 是每部影片编译后的单文件原生二进制；仅 macOS 只依赖系统框架（可选 OpenImageDenoise，OIDN），Linux 与 Windows 还需 `wgpu-native`、FFmpeg 及系统媒体/字体库。
- 逐帧确定性：README 明确“preview, verify, or split any frame across machines in any order and get the same pixels and audio”。
- 声音能力仍为拟音/音乐合成、采样触发、对白闪避、BS.1770-4 响度母带，以及角色绑定的口型 viseme；README 与固定提交的完整文件树均无语音克隆（voice cloning）实现。
- `docs/setup.md` 与 `skills/bloodshot/SKILL.md` 有增量改动，证据行号随最新提交更新；`docs/films.md` 行号亦有变动。

## 帖子口径核对

- “5 MB 原生文件、拷贝回家继续用 Codex 改”：约 5 MB 是编译后的影片二进制，不是可编辑工程；跨机器可做的是确定性逐帧预览/校验/分段渲染，换机器继续改片需要 Blood 源码工程与对应工具链。已在边界中写明。
- “3D 建模、动画、特效、声音克隆合为一体”：建模、路径追踪、模拟、2D 动效、剪辑、混音均在 README 有据；“声音克隆”未在文档与代码中出现，已在边界中标注。
- “每部电影编译成一个约 5 MB 的原生文件”：与 README 一致，但需附 Linux/Windows 依赖与平台限制（正式 CLI 仅 macOS arm64 与 Linux x86_64；Windows x64 仅实验性源码构建）。

## 条目变更

- `reviewed_at` 更新为 `2026-12-28`；`evidence_commit` 更新为 `cb8310be0143c42e8ef09e8e6b03e89f4c35a28d`。
- 证据由 26 条增至 27 条：新增 README#L20（原生二进制依赖）并更新 README、`docs/setup.md`、`docs/films.md` 行号；其余继续固定到新提交。
- `description` 补 Linux/Windows 二进制依赖；`boundary` 补跨机器语义、5 MB 为编译产物、无语音克隆的纠偏。
- 四语 `locales/{en,es,fr,hi}/entries.json` 同步更新，无中文残留。

## 校验

`python scripts/refresh_metrics.py` -> 179/179；`python scripts/build.py` -> 16 个生成文件、179 个项目、5 语；`python -m unittest discover -s tests` -> Ran 22 tests, OK；`python scripts/build.py --check` 幂等。
