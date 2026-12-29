# 2026-12-08 收录 Guiji Wedding MV

- 项目:<https://github.com/10291124jcjc-dotcom/guiji-wedding-mv>
- 来源:<https://x.com/DDJCXX/status/2130089976541139034>
- 分类:Agent Skills、MCP 与剪辑工具(`skills_mcp`),core
- 定位:从新人照片与恋爱故事出婚礼 MV 剧本,用 ImageGen 做定妆/空景、MAGI-2 一次生成约 30 秒横屏成片,再配乐
- 许可:未发现 LICENSE,默认保留全部权利(GitHub `license_spdx: null`,状态 `unverified`)
- 证据提交:`253002334f013094b2b0719ce823de9bf2fd3341`

## 收录理由

Codex Skill,入口为 `SKILL.md`,另有 `agents/openai.yaml`、`references/coastal-example.md`(样片逐镜切点)、`references/script-and-prompts.md`(剧本与提示词模板)、`assets/` 一条 30.16 秒 1920×1080 25fps 样片。流程从两位新人的照片和一段回忆出发,按秒写起止时间、机位、动作起点/落点和切法,再用 ImageGen 做定妆三视图与无人空景,在一条 MAGI-2 提示词里绑素材、写分段动作,生成后逐帧核对人物、切点与关键动作,片名/字幕/配乐留给剪辑。

归入 Skills 而非生成模型或工作台:交付物是给 Codex 调用的规则、模板与参考图清单,视频生成由外部 MAGI-2 渠道完成。

## 边界与风险

- 不是独立生成器,实际出片依赖可用的 ImageGen、MAGI-2 与 Renoise 渠道;时长、画幅、参考图数量、声音与价格随渠道变化并可能付费。
- 仓库无 LICENSE,默认保留全部权利。复用/再分发代码、Skill 文本、提示词、样片或新人肖像前需取得授权;真人定制需新人同意使用照片。
- 样片是作者一次生成加剪辑配乐的结果,未独立复现;约 30 秒横屏、无对白,长片或誓词需另行分镜。
- 推文中的报价(40 元/秒、30 秒 1,200 元)是作者商业案例,不构成定价或收入证明。

## 指标

47 stars、9 forks、30 天 3 次提交,最后提交 2026-12-07;维护分 46.0。仓库创建于 2026-12-07,数据样本很短。

## 校验

`python scripts/refresh_metrics.py` → 140/140;`python scripts/build.py` → 16 个生成文件、140 个项目、5 语;`python -m unittest discover -s tests` → Ran 22 tests, OK;`python scripts/build.py --check` → 16 个文件一致。四语 `locales/{en,es,hi,fr}/entries.json` 已补齐。
