# 2026-12-18 收录 Muse UGC Skills

- 来源：<https://x.com/dbnnvvsh/status/2133446080729841996>
- 项目：<https://github.com/Frio99/muse-ugc-skills>
- 分类：`skills_mcp` / `core`
- 证据提交：`fa027b648c5d445dbc4951a88fcef5d9acac90f4`
- 许可：仓库 MIT（可选的 Hypit 为修改版 Apache 2.0，muse2api 为 MIT）

## 核验结论

- 定位：用 Muse 做真人感 AI UGC 视频的引导式 Agent Skills，准备 + 7 步：台词脚本 → 参考照片反推提示词 → 定妆母图 → 分镜 → 首帧 → Muse 分段生成 → 剪辑成片。
- 手动为默认路径：Gemini 网页/App 的 Nano Banana Pro 生图、Muse 网页逐段生成、CapCut 等按剪辑单剪；可逐项切换自动：Gemini API、Docker + muse2api 批量生视频、Hypit Skill 剪辑。
- 附带 `photo-reverse-prompt`（照片反推 350–450 词英文提示词）、四类英文模板、避坑清单、`review_sheet.py` 抽帧对比审片、`gen_image.py`/`gen_video.py`（仅 Python 标准库）。
- 审片校准：每条用户意见整理进 `my-rules.md`；某步连续两条片无新问题后转为自审；一次自审被否决退回人工确认；`progress.md` 记录步骤与确认，可中断续跑。

## 边界与风险

- 流程型 Skills + 轻量脚本，不是模型或生成服务；默认手动仍要 Gemini 额度、Muse 账号与剪辑软件；自动需 Gemini API Key（按张计费）、Docker + muse2api + Muse Cookie、Node.js 22.15+ 与 Hypit。
- Muse 官方未开放 API，muse2api 是逆向封装网页端；Cookie、并发补丁或批量生成可能违反平台条款导致封号/额度风险；仅用本人账号、端口只绑 `127.0.0.1`、Cookie/密钥勿发对话或提交仓库。
- 参考照片示例推荐 Pinterest/TikTok/Instagram 等真人图；未经授权的照片、换脸仿冒、声音/肖像/隐私与商标可能侵权；作者建议生成新脸以降低相似度，但不等于授权。带货/广告内容需真实准确，遵守广告法、平台 AI 生成标识与披露规则。
- 避坑清单主要覆盖室内单人持产品手机自拍；作者自述仍在边用边改；仓库 2026-12-05 创建且仅当天 4 次提交；生成质量、人物一致性与转化效果未独立复现。
- 许可：仓库 LICENSE 为 MIT（Copyright 2026 Frio）；`muse2api-patch` 只含 MIT 声明和补丁/部署示例，上游 muse2api 为 MIT；可选 Hypit 为修改版 Apache 2.0：多租户托管与商业再分发受限、需保留名称/LOGO/版权信息，GitHub SPDX 未识别；Muse/Gemini 平台条款与生成额度另计。

## 校验

- `python scripts/refresh_metrics.py`
- `python scripts/build.py`
- `python -m unittest discover -s tests -v`
- `python scripts/build.py --check`
