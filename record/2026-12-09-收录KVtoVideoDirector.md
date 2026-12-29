# 2026-12-09 收录 KV-to-Video Director

- 项目:<https://github.com/mwddmmde12-del/kv-to-video-director-clean>
- 来源:<https://x.com/CY160909/status/2130645604099330545>
- 分类:Agent Skills、MCP 与剪辑工具(`skills_mcp`),core
- 定位:把已确认广告 KV 转成低成本、低抽卡的 AIGC 广告视频导演方案
- 许可:MIT(Copyright 2026 MA WEN DUO)
- 证据提交:`64bd71fa2a5755ee8002da18877a70bcc4df8efb`

## 收录理由

Skill 不把 KV 当第一帧机械动画化,而是把主视觉当美术方向、人物关系与商业信息依据:拆 KV(角色、关系、场景、卖点层级、可继承/需重构部分)→ 规划最小角色参考资产 → 自主写 3–7 秒剧情节拍、表演、景别、机位、运镜与声音 → 输出带完整时间轴、参考上传顺序、负面约束的导演提示词 → 后期与 QC。提供 A/B/C 预算链路:低成本短片 + 剪辑、角色参考 + 参考条件视频、可选 HappyWan 长镜头。

## 边界与风险

- 只承载分析、决策、提示词与交付规范;**不包含可直接调用图像/视频模型的执行层**,无人值守需另配 MCP/CLI/API 与任务处理。
- 实际验证路径是 GPT Image 2 角色参考 + Seedance 2.5 参考条件多镜头;不保证其他模型、时长或参考数量兼容。HappyWan 45 秒等平台能力需按官方核对。
- 大规模批量稳定性、跨品类/跨模型成功率、单条合格视频的平均抽卡成本尚无标准化统计;案例来自制作方反馈,未独立复现。
- 适合效果广告、社媒信息流,不以精修 TVC、短剧、长片为目标。
- 生成内容中的事实、活动权益、品牌、CTA 与广告监管需人工审核;精确 UI/文案/免责声明建议用后期资产。
- 仓库创建于 2026-12-08,仅 6 stars,属早期项目;MIT 覆盖仓库,模型/平台/素材另计。

## 指标

6 stars、0 forks、30/90 天各 23 次提交,最后提交 2026-12-08;维护分 49.3。

## 校验

`python scripts/refresh_metrics.py` → 146/146;`python scripts/build.py` → 16 个生成文件、146 个项目、5 语;`python -m unittest discover -s tests` → Ran 22 tests, OK;`python scripts/build.py --check` → 16 个文件一致。四语 `locales/{en,es,hi,fr}/entries.json` 已同步。
