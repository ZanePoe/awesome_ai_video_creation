# 2026-12-14 收录 GPT-code-video-skills
- 来源:<https://x.com/guochen622/status/2131927585131204769>
- 项目:<https://github.com/zhenbai123/GPT-code-video-skills>
- 分类:Agent Skills、MCP 与剪辑工具(skills_mcp)
- 定位:中文 AI 纯代码视频技能包 + 参考视频逆向拆解/提示词反推 Skill
- 许可:MIT(本项目)+ 第三方技能各自许可;逆向方法含 rea-video Apache-2.0
- 证据提交:`ef323efe68a14e215307f067cc45782fcab9a279`

## 分类理由
核心交付是 `SKILL.md`、13 份分类手册、662 条技能索引与两个本地 Python 脚本,不是独立生成模型或工作台；归 `skills_mcp`。

## 功能摘要
- **662 条开源视频技能索引**,10 大类:通用 122、宣传 123、讲解 116、剪辑 76、短视频 93、数字人 11、故事动画 44、动效 45、剧本 10、MV 22。
- 13 份 references,含逆向拆解、11 类画面分类、7 类 AI 加工检测、12 组易混对照、转场/声音判别与 VIDEO.md 模板。
- `scripts/query_skills.py`:按分类、关键词、星数、语言、实测/安全标签检索；本次实跑 `--stats` 得到 662 / SAFE 640 / CAUTION 22。
- `scripts/reverse_video_probe.py`:对参考视频做元数据检测、切镜、逐镜首中尾抽帧、故事板、响度/静音检测与 VIDEO.md 骨架；需系统 Python 3 + ffmpeg/ffprobe。
- 反推三类产物:AI 文生图/图生视频中英提示词、精确到帧号的纯代码复刻规格、换主体二创 `intent.yaml`。
- 6 步纯代码成片 SOP:参数契约、Canvas/Remotion/Manim/Three.js 选型、分镜、关键帧自检、NumPy 配乐/音效、ffmpeg 封装与 ffprobe 终验。
- 兼容 Codex/Claude Code/Gemini/Antigravity/Cursor 等 Agent 目录；也支持豆包/千问/MiniMax 导入 SKILL.md。

## 边界
- **662 是索引,不是 662 个本项目实现的技能**:快照自 `zhuyansen/awesome-claude-video-skills` 与 Agent Skills Hub(2026-12-11);每个第三方项目的许可、可执行性与安全都要单独核验。
- **SAFE/CAUTION 是作者分类,不是安全审计**;主指令禁止未经确认自动执行 CAUTION 脚本,但仍需人工审查。
- 逆向脚本只生成切镜、抽帧、音轨与 `VIDEO.md` 骨架；提示词反推、换主体、代码复刻由宿主 LLM 与人工完成,不保证正确、可商用或跨模型一致。
- 16 项基准为作者自测,未独立复现；“GPT/Claude/Gemini/Muse/豆包/千问/MiniMax 全平台适用”未逐一验证。
- MIT 覆盖本项目；NOTICE 声明 references/11–13 与探针脚本改编自 rea-video(Apache-2.0),662 目录与基准整理自 awesome-claude-video-skills/Agent Skills Hub；第三方技能、素材、字体、商标与生成内容各自条款。
- 仓库 2026-12-12 创建、505 stars；已 clone 并跑 `query_skills --stats`,未跑 `reverse_video_probe`、未出片。

## 校验
- `python scripts/refresh_metrics.py` → 156/156 仓库(2 个消失仓库沿用旧快照:genmoai/mochi、openfilm/openfilm)；505 stars / 66 forks / 10 commits(90d)。
- `python scripts/build.py` → 16 个生成文件、156 个项目、5 语。
- `python -m unittest discover -s tests` → Ran 22 tests, OK。
- `python scripts/build.py --check` → 16 个文件一致。
