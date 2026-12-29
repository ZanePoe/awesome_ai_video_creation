# 2026-12-08 复核 Wallstreet Explainer（已在合集内）

用户提供 <https://github.com/HeyChengC/wallstreet-explainer>。该项目已在 `skills_mcp` 分类、scope `core`，2026-11-23 收录；本次按最新 README 复核更新，不重复添加。项目总数仍为 139。

## 上游变化

固定提交由 `b79bc057`（v2.7.1）变为 `e225c03c`，中间仅 3 个文档提交：README 新增明暗 banner/徽章/导航、移除 banner、改写开头一句。功能、脚本、模板、许可条款未变。

## 本次更新

- 描述补上横屏 16:9 / 竖屏 9:16 各分真人口播与无人出镜四种模式。
- 边界改为明确版本要求：Claude Code / Codex 等宿主、Python 3.10+、Node.js 18+、PATH 中的 ffmpeg、Playwright Chromium、五种字体自行下载；素材与再分发边界不变。
- 证据从 3 条扩到 6 条并重定位到新 README：定位 L6、四种模式 L51、出片流程与 `render.mjs --check` L68、版本要求 L82、字体 L91、代码/素材许可分离 L137。
- `reviewed_at` → 2026-12-08；分类、scope、baseline 不变。
- 四语 `locales/{en,es,hi,fr}/entries.json` 同步更新 description/boundary。

## 指标

1,520 stars、246 forks、30 天 6 次提交、90 天 19 次提交，最后提交 2026-12-02；维护分 65.9。GitHub 许可识别仍为 `NOASSERTION`，人工核验为 MIT 加样片第三方素材排除条款。

## 未验证

未安装、未实机出片；能力与平台要求来自固定提交 README，样片质量不代表本地可复现结果。

## 校验

`python scripts/refresh_metrics.py` → 139/139；`python scripts/build.py` → 16 个生成文件、139 个项目、5 语；`python -m unittest discover -s tests` → Ran 22 tests, OK；`python scripts/build.py --check` → 16 个文件一致。
