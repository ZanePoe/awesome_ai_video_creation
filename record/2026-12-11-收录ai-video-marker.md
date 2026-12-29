# 2026-12-11 收录 ai-video-marker
- 来源:<https://x.com/fngly343149/status/2130975655340933304>
- 项目:<https://github.com/Lanqiao-Luca/ai-video-marker>
- 分类:Agent Skills、MCP 与剪辑工具(skills_mcp)
- 定位:中文 AI 视频制作工作流与 Agent Skill 包,不是自动成片系统
- 许可:MIT(代码与明确注明的原创素材)+ 用户题材图除外
- 证据提交:`1be88688fb5a2f1faf7e92ca5867f23bd0418ba5`

## 分类理由
仓库以 `SKILL.md`、角色职责、10 项技能、流程/标准/模板与本地 Python 工具为核心；Loop/Graph 是给宿主助手读的文档合同,没有自动执行器或调度。因此归 `skills_mcp`,不按 `agent_production` 的“自主多步执行系统”处理。

## 功能摘要
- 9 条内容流程(6 正式、3 候选)+ 2 条辅助流程:通用故事、古诗词、定格、像素节奏、参考音轨+AI漫画剪映、Blender 分层角色、情绪诗词、歌词 MV、绘画世界穿行。
- 9 项角色职责、10 项技能、六层方法(Graph → Loop → Workflow → Agent → Skill → Standards)。
- 3 个可运行像素场景:36 秒机器人海港默认片、44 秒《屋顶晒太阳》、可选月光风铃;默认无需 API Key。
- 18 个文字案例、409 个媒体文件、10 组 73 张精选 PNG、原创配乐与生成源码。
- Python 工具:项目初始化、渲染、接音轨、抽帧/联系表、视频检查、素材身份核验、包检查、像素基线回归。
- Blender 分层动画与剪映方法、AI 漫画成片展示。

## 边界
- **不是自动成片**:文档不创建多 Agent、不装全局技能、不启动后台调度；生图、语音、图生视频与剪映由宿主助手和本机环境提供。
- 3 个像素场景只支持声明参数,不是任意故事生成器；Blender 路线只有方法与空表,未附 `.blend`/构建脚本/插件；AI 漫画是剪映混合制作,未附原生工程。
- 需 Python 3.9+、Pillow、imageio-ffmpeg；macOS 已实跑,Windows/Linux 未实测。
- 仓库约 836 MB/409 媒体；**276 张用户提供题材图不自动继承 MIT**,角色设定与图片再利用许可未单独声明；MIT 只覆盖代码与明确注明的原创素材。
- 未安装、未实跑；帖子中的流程数量与仓库 README 一致,效果与“照着改就能出片”仍取决于宿主模型、素材与制作能力。

## 校验
- `python scripts/refresh_metrics.py` → 154/154 仓库(1 个消失仓库沿用旧快照:genmoai/mochi)；652 stars / 18 forks / 69 commits(90d)。
- `python scripts/build.py` → 16 个生成文件、154 个项目、5 语。
- `python -m unittest discover -s tests` → Ran 22 tests, OK。
- `python scripts/build.py --check` → 16 个文件一致。
