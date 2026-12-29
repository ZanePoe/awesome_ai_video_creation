# 2026-12-25 收录 AI UGC Realism Skill

- 帖子:<https://x.com/esrhengwu/status/2136156518479503655>
- 项目:<https://github.com/ESRHENG/ai-ugc-realism-skill>
- 分类:Agent Skills、MCP 与剪辑工具（`skills_mcp`）/`core`
- 证据提交:`93c4bb1b5cdbc2df5a365abe8fff885483013f47`（仓库 2026-12-24 创建，约 15 stars / 4 forks）
- 许可:MIT（Copyright (c) 2026 Keane @esrhengwu）

## 核验
- 帖子核心属实：仓库为纯文档型 Agent Skill，`SKILL.md` 定义 6 条真实感规则、角色设定图与产品参考图流程、十段式提示词结构；附 `skill.yaml`（Muse 风格 loader 描述符，category `Work and knowledge`，`include_in_prompt: false`）、角色图模板与十段式模板/完整示例。
- 六条规则：不镜头前表演；手持具体错误（跟焦/变焦/构图滞后微抖）；具体生活化外貌（禁用美颜词）；真实凌乱背景（leave the background alive）；房间声与双人自然对话（不靠旁白/配乐）；角色设定图锁身份。
- 角色图：16:9 无缝中灰底四视图（头肩身份锚 + 正/侧/背全身），同款服装；生成两版挑年龄匹配（图像模型偏年轻）；关掉 prompt enhancement/beautification；在视频提示词里必须声明仅作 identity only，忽略灰底与多视图，否则可能复制灰底或出现两个人物。
- 产品参考：每个需保留细节一张参考图（合着/打开/刻字等），声明每张图保留什么；小字/刻字视频分辨率下可能不可读，需另拍特写或后期叠层。
- 十段式：documentary opening → 具体地点时间 → 人物 → 摄像机操作者/关系 → 产品参考 → 生活化场景 → 镜头瑕疵与不表演禁令 → 房间声与双人台词 → 三拍时间（15 秒示例 0-4/4-9/9-15s）→ 未完成结尾。默认 9:16、720p、约 15 秒、原生音频、全部参考图。
- 模型无关，但依赖模型同时支持参考图与原生音频（Muse Video、Kling、Seedance、Veo、Runway 等），付费前须核对平台真实字段名/参考图语法。作者建议生成随机，预留 2–3 次尝试，每次只改一个 block。
- 帖子/README 所称“已完整优化并实测跑通”只有 README L40 作者自述（真实 6 秒生成）；固定提交仅有 README、SKILL.md、skill.yaml、两份 references、LICENSE，共 6 个文件，无脚本、无示例成片、无独立评测，未独立复现。
- 成本口径：角色图 <$0.01；带音频与参考图的 15 秒片预算路线约 $0.04/秒（约 $0.60），高端聚合器约 $0.10/秒（README 写约 $1.50）——作者写时价格，平台会变；提示词不能拯救弱创意。
- 伦理/合规：文档明确要求产品推广须在 caption 及平台要求处披露 AI 生成，不得用来伪造真人证言或评价；逼真合成 UGC 可能误导观众。生成人物、产品/品牌素材、字体、模型与平台条款另计；仓库 MIT；未安装、未实跑。

## 校验
`python scripts/refresh_metrics.py`、`python scripts/build.py`、`python -m unittest discover -s tests -v`、`python scripts/build.py --check`；四语 `locales/{en,es,fr,hi}/entries.json` 同步补齐 description/boundary/license_label/license_note。
