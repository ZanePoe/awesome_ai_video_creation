# 2026-12-11 收录 AI UGC Ad Kit
- 来源:<https://x.com/CY160909/status/2130994729156235401>
- 项目:<https://github.com/flowith-ai/ai-ugc-ad-kit>
- 分类:Agent Skills、MCP 与剪辑工具(skills_mcp)
- 定位:AI UGC 视频广告素材与代码后期包(人物库 + 提示词库 + 字幕/剪辑/QC)
- 许可:MIT(代码)+ CC BY 4.0(内容)
- 证据提交:`8bd0d34ea44a2aabaef42e0a14f503b7be45224d`

## 分类理由
帖子卖点是“广告创意测试”的现成人物与拍摄方案，核心交付物是人物设定板、提示词库与代码后期，而非生成模型或数字人引擎；按三部分构成归入 `skills_mcp`，不按模型或数字人。

## 功能摘要
- **200 个虚构 AI 人物**(男女各 100，F001–F100/M001–M100)：每人一张 2048×1152 设定板，含三视图、半身照、真实场景，统一服装；附 `personas.json` 与逐人生成提示词。
- **1,000 条分镜就绪提示词**：20 品类 × 10 钩子 × 5 机位，每条含首帧提示词、图生视频提示词与口播台词；按品类拆成 20 个 Markdown 文件，每类 50 条。
- **代码后期**：字幕、AI 标识、剪辑、交叉淡化、响度、QC 全部代码化；`renderAt(t)` 纯函数，逐帧可复现；支持 9:16/1:1/16:9 与中英文。
- 工作流：选 prompt → 按 `persona_category` 选人物 → 用设定板+首帧提示词做首帧(可换真实产品图) → 图生视频(Muse 5–10s) → 代码加字幕与 QC。
- Flowith 社区模板可直接用人物板生成广告；示例 BENCHMILK 为虚构蛋白品牌。
- 重新渲染示例需 Node 18+、ffmpeg、Python(numpy、pillow)与本机 Chrome/Chromium。

## 边界
- **不是一键生成服务**：视频仍需 Flowith/Muse 或其他图生视频模型；Flowith 模板首帧+10 秒片约 708 credits，费用按平台计。
- 本次只核文件树：实际 **200 boards / 1,000 prompts 与 README 一致**；成片质量、跨镜一致性与转化效果未独立复现。
- 提示词为 Muse 图生视频编写；换模型需调整时长、动作数与台词口型。
- 代码 MIT；characters/boards/personas/prompts/clips/example films 及 docs 图像 CC BY 4.0，需署名 “AI UGC Ad Kit by Flowith”；Inter/Noto Sans SC 为 SIL OFL；音乐由代码合成。
- 发布合规：必须保留 AI 生成标识并使用平台标识；不得把虚构人物说成真实顾客，不得写假评测/假证言，不得做健康/功效宣称，不得模仿真人，禁止未成年人与性内容。
- 仓库 2026-12-09 创建、13 stars；未安装、未实跑生成或渲染。

## 校验
- `python scripts/refresh_metrics.py` → 155/155 仓库(1 个消失仓库沿用旧快照:genmoai/mochi)；13 stars / 2 forks / 3 commits(90d)。
- `python scripts/build.py` → 16 个生成文件、155 个项目、5 语。
- `python -m unittest discover -s tests` → Ran 22 tests, OK。
- `python scripts/build.py --check` → 16 个文件一致。
