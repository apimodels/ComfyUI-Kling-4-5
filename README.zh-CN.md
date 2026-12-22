# ComfyUI-Kling-4-5 — 可灵 Kling 4.5（Kling 4.5 Preview）零显存本地节点：45 秒有声长视频、2D 动漫四拍作画与 480p 锁帧升 1080p

[English](./README.md) · [日本語](./README.ja.md) · [한국어](./README.ko.md) · [ComfyUI 完整指南](https://apimodels.app/zh/kling-4-5-comfyui) · [二次元动漫在线工作台](https://apimodels.app/zh/kling-4-5-anime) · [API 文档](https://apimodels.app/zh/docs/kling-4-5)

> **想一个包用上全部模型？** 安装 [ComfyUI-APIMODELS](https://github.com/apimodels/ComfyUI-APIMODELS)：APIMODELS 的全部图片和视频模型（包括 Kling 4.5）都在一个下拉框里。本包继续保留，提供 Kling 4.5 的专用节点。

零第三方 Python 依赖的 **可灵 Kling 4.5（海外官方名 Kling 4.5 Preview）ComfyUI 自定义节点**——支持在 Mac / Windows / Linux 本地 **0 GB 显存开销** 直接把 ComfyUI 画布里的 `IMAGE` 张量连入 **3–45 秒一镜到底有声视频**、**二次元四拍打斗 Sakuga 生成器**，以及 **480p 草稿（$0.065/秒）一键原帧升格 1080p 正片（`draft_task_id`）**。

> **Kling 4.5 开源了吗？有本地 `.safetensors` 权重吗？**
> 没有。快手可灵 Kling 4.5 属于闭源商业大模型，官方未发布任何离线 `.safetensors` 或 GGUF 权重。`ComfyUI-Kling-4-5` 让你在本地 ComfyUI 节点流中直接串联生图/蒙版节点并通过 [APIMODELS (`apimodels.app`)](https://apimodels.app/zh/models/kling-4.5) 按秒结算：新账号注册赠送 **$0.20 体验金**（刚好免费跑完 1 条 **$0.195** 的 3 秒 480p 草稿），免月费订阅、免企业认证，失败任务严格 **$0.00** 不扣费。

## 内置四大节点

1. **`Kling 4.5 45s Text-to-Video (Preview)`**：3–45 秒（或 `"auto"`）24fps + 44.1kHz 原生立体声对白与环境音直出，支持最高 52,000 字符分镜脚本与 7 种画幅（含 `21:9`、`9:16`、`adaptive`）。
2. **`Kling 4.5 First / Last Frame I2V`**：支持直接连入 ComfyUI 原生 `IMAGE` 连线（如 `LoadImage`、[Nano Banana 3](https://github.com/apimodels/comfyui-nano-banana-3) 或 Flux/SDXL 输出）或图片 URL，支持单首帧、单尾帧倒推、首尾双帧控制。
3. **`Kling 4.5 2D Anime & 4-Beat Sakuga Studio`**：内置**二次元四拍打斗解剖公式**（蓄力预备 → 变速突进与 2D 残影帧 → 黑白高反差冲击帧 → 收势定格与引号口型念白 + 180° 左右站位锁），告别慢动作太极拳与 3D 塑料漂移。
4. **`Kling 4.5 480p Draft -> 1080p Upgrade (draft_task_id)`**：将 480p 草稿节点的 `task_id` 连入后，挑中满意动作再开启 `enable_upgrade`，14 天内原分镜原口型升格 1080p（10 抽 1 综合成本从 $37.50 降至 $13.50，立省 **64.0%**）。

可直接拖入 ComfyUI 的工作流文件：[`./workflows/kling_4_5_anime_sakuga_draft_to_1080p.json`](./workflows/kling_4_5_anime_sakuga_draft_to_1080p.json)。

## 安装方式（零额外 `pip` 依赖）

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/apimodels/ComfyUI-Kling-4-5.git
# 重启 ComfyUI 即可在 Kling 4.5 (Preview) 分类下找到节点
```

## 网络说明：国内不开代理也能用（v1.1.1 起）

每个请求都会自动重试；主线路 `api.apimodels.app` 没有回应时，节点会自己改走备用线路 `apimodels.app` 和 `cn.apimodels.app`，下载结果文件也一样。同一个任务不会被重复提交，也不会重复扣费。不需要任何设置，升级到 v1.1.1 即可。

## 相关资源

- **Kling 4.5 二次元动漫在线工作台（内置 4 大原创 OC 首帧）**：[apimodels.app/zh/kling-4-5-anime](https://apimodels.app/zh/kling-4-5-anime)
- **Kling 4.5 ComfyUI 本地节点与开源替代对比指南**：[apimodels.app/zh/kling-4-5-comfyui](https://apimodels.app/zh/kling-4-5-comfyui)
- **Higgsfield 免月费按量替代对比**：[apimodels.app/zh/compare/higgsfield-kling-4-5-alternative](https://apimodels.app/zh/compare/higgsfield-kling-4-5-alternative)
- **553 条 X 实测提示词与案例总库**：[apimodels.app/zh/kling-4-5-prompts](https://apimodels.app/zh/kling-4-5-prompts)
- **Kling 4.5 vs HappyWan vs Seedance 2.5（45 秒横评）**：[apimodels.app/zh/compare/kling-4-5-vs-happywan-vs-seedance-2-5](https://apimodels.app/zh/compare/kling-4-5-vs-happywan-vs-seedance-2-5)


## 2-Stage Manga-to-Anime & 10-Term Sakuga Playbook (v1.1.0)
- **Interactive 2D Anime & 52K JSON Director Studio**: https://apimodels.app/kling-4-5-anime (JA: https://apimodels.app/ja/kling-4-5-anime)
- **2-Stage B&W Manga to Color Voiced Anime Studio ($0.167 Free Trial)**: https://apimodels.app/manga-to-anime (JA: https://apimodels.app/ja/manga-to-anime)
- **Komiko vs DomoAI vs Vidu vs APIMODELS Cost Benchmark**: https://apimodels.app/compare/komiko-domoai-vidu-anime-alternative
