# 2026-12-28 收录 Cosmos DiffusionRenderer
- 项目：<https://github.com/nv-tlabs/cosmos-transfer1-diffusion-renderer>
- 分类：生成模型（generation_models），scope `restricted`
- 来源帖：<https://x.com/EeAkkzdtv/status/2137083498947371404>
- 固定提交：`0f3e2dc435032ecbad654c2fc2153df85384b138`
- 许可：代码 Apache-2.0；模型 NVIDIA Open Model License（分开核验）

## 定位与能力
基于 NVIDIA Cosmos 的视频去光照/重光照框架（逆渲染 + 前向渲染）。逆渲染从输入图像/视频估计 albedo、normal、depth、roughness、metallic 等 G-buffer；前向渲染用自定义 HDRI 环境图、按索引选择的预设环境或随机种子重新布光，支持旋转环境光（`--rotate_light`）、一次输出多套光照版本，并可批量生成不同光照条件下的合成数据。

管线为两步 CLI：先抽帧（示例 24fps、1280×704、最多 57 帧），再分别运行逆渲染与前向渲染脚本（`inference_inverse_renderer.py`、`inference_forward_renderer.py`）；图片模式以单帧处理并可选择只输出部分 G-buffer。

## 边界
- 不是一键 App/GUI：Python 3.10 + CUDA 12+ CLI，官方仅在 Ubuntu 20.04 + A100 80GB / A6000 48GB 测试；需为 nvdiffrast 与 Transformer Engine 做符号链接等环境补丁。
- 硬件门槛：最低 16GB 显存（推荐 48GB+）、70GB 磁盘；权重约 56GB，需 Hugging Face token 下载；视频示例峰值显存约 27GB，可用 `--offload_*` 降占用。
- 分段处理：视频示例按最多 57 帧分段，长视频需自行分段拼接，跨段一致性未验证；逆渲染的几何/材质估计误差会传到重光照结果，HDRI 与场景匹配决定效果上限。
- 帖子中的最低 16GB/推荐 48GB、权重约 56GB、Apache-2.0 代码 + NVIDIA Open Model License 模型与 README 一致；电商、汽车广告、影视后期、虚拟摄影棚等场景为发帖方推演，未独立实跑复现。

## 校验
新增 20 条 README/LICENSE 证据；同步 `locales/{en,es,fr,hi}/entries.json`。运行 `refresh_metrics.py`、`build.py`、单元测试与 `build.py --check`（结果见合集提交记录）。
