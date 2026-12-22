# ComfyUI-Kling-4-5 — Kuaishou Kling 4.5 (Kling 4.5 Preview) 45s Video, 2D Anime Sakuga & Draft-to-1080p Nodes

[简体中文](./README.zh-CN.md) · [日本語](./README.ja.md) · [한국어](./README.ko.md) · [ComfyUI Setup Guide](https://apimodels.app/kling-4-5-comfyui) · [Interactive 2D Anime Studio](https://apimodels.app/kling-4-5-anime) · [API Docs](https://apimodels.app/docs/kling-4-5)

> **One pack for every model:** [ComfyUI-APIMODELS](https://github.com/apimodels/ComfyUI-APIMODELS) puts all APIMODELS image and video models, Kling 4.5 included, behind one model dropdown. Install that one if you use more than one model; this pack stays for its Kling 4.5-specific nodes.

Zero-dependency **ComfyUI custom nodes** for Kuaishou's **Kling 4.5** (officially released in English as **Kling 4.5 Preview**, model IDs `kling-4.5` and permanent alias `kling-4.5-preview`) — bringing **3–45 second single-pass native-audio video**, **ComfyUI `IMAGE` tensor First/Last Frame control**, **4-Beat 2D Anime Sakuga fight prompting**, and **frame-locked 480p-to-1080p `draft_task_id` promotion** directly into any local or cloud ComfyUI canvas with **0 GB local VRAM overhead**.

> **Is Kling 4.5 open-source (local `.safetensors` / GGUF weights)?**
> No. Kuaishou's **Kling 4.5 (Kling 4.5 Preview)** is a proprietary commercial model — there are **no downloadable `.safetensors` or GGUF checkpoints** to run offline on a local RTX 3090/4090. Anyone claiming a "100% offline Kling 4.5 checkpoint" is distributing fake files or older open-weight models. `ComfyUI-Kling-4-5` (and our unified multi-model suite [`ComfyUI-APIMODELS`](https://github.com/apimodels/ComfyUI-APIMODELS)) runs inside your local ComfyUI graph (Mac, Windows, or Linux with 0 GB GPU VRAM) and executes inference via [APIMODELS (`apimodels.app`)](https://apimodels.app/models/kling-4.5) with pay-as-you-go billing (**`$0.04165/s` 480p Sample & `$0.16745/s` 1080p through Dec 21, 2026 — 15% below Kling's official API price**; `$0.125` for a 3s draft covered by the `$0.20` signup trial credit, `$0.00` on failed tasks, no monthly subscription or enterprise account required; regular `$0.065/s` & `$0.25/s`).

---

## Included ComfyUI Nodes

| Node Name | Category | Capabilities |
| :--- | :--- | :--- |
| **`Kling 4.5 45s Text-to-Video (Preview)`** | `Kling 4.5 (Preview)` | 3–45s (or `"auto"`) single-pass 24fps MP4 generation with native 44.1 kHz stereo multilingual dialogue & foley, up to 52,000-char multi-shot scripts, and 7 ratios (`16:9`, `9:16`, `21:9`, `4:3`, `1:1`, `3:4`, `adaptive`). |
| **`Kling 4.5 First / Last Frame I2V`** | `Kling 4.5 (Preview)` | Wire native ComfyUI `IMAGE` tensors directly from `LoadImage`, [Nano Banana 3](https://github.com/apimodels/comfyui-nano-banana-3), or SDXL/Flux nodes (or pass `https://` URLs) for First-Frame, Last-Frame-Only, or First+Last Frame interpolation. |
| **`Kling 4.5 2D Anime & 4-Beat Sakuga Studio`** | `Kling 4.5 (Preview)` | Built-in **4-Beat Sakuga Fight Anatomy Builder** (`Anticipation -> Speed-Ramp & 2D Smear Frames -> Monochrome Impact Frame -> Follow-Through & Quoted Lip-Sync` + `180° Screen-Left/Right Spatial Lock`) preventing floaty "slow-motion Tai Chi" and 3D CGI style drift. |
| **`Kling 4.5 480p Draft -> 1080p Upgrade (draft_task_id)`** | `Kling 4.5 (Preview)` | Connect `task_id` from any 480p Sample node (`$0.065/s`) and toggle `enable_upgrade` once you like the motion: upgrades the exact same timeline to 1080p (`$0.25/s` within 14 days), cutting 3-take to 10-take storyboard spend by **40.7%–64.0%**. |

Ready-to-drag ComfyUI workflow JSON: [`./workflows/kling_4_5_anime_sakuga_draft_to_1080p.json`](./workflows/kling_4_5_anime_sakuga_draft_to_1080p.json).

---

## Installation (Zero Python Dependencies)

`ComfyUI-Kling-4-5` uses Python's standard library (`urllib.request`) plus ComfyUI's built-in `numpy`/`Pillow` for `IMAGE` tensor encoding — **zero extra `pip install` packages** and zero PyTorch version conflicts:

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/apimodels/ComfyUI-Kling-4-5.git
# Restart ComfyUI
```

### Authentication (3 Options)

1. **Environment variable**: `export APIMODELS_API_KEY="sk_..."` before starting ComfyUI.
2. **One-click browser OAuth** (shared with ChatGPT, Claude Desktop & Cursor MCP): `npx -y apimodels-mcp login` (writes `~/.apimodels/credentials.json`, read automatically by all nodes).
3. **Node input**: paste your `sk_...` key from [apimodels.app/console/api-keys](https://apimodels.app/console/api-keys) into the `api_key` widget. New accounts receive **$0.20 free trial credit** (enough to render one 3-second 480p draft at **$0.195**).

---

## Networks where the API is hard to reach, e.g. mainland China without a VPN (v1.1.1+)

Every request is retried, and when `api.apimodels.app` does not answer, the nodes switch by themselves to our backup addresses `apimodels.app` and `cn.apimodels.app`; result downloads do the same. A generation is never submitted, or charged, twice. Nothing to set up: update to v1.1.1.

## Transparent Pay-As-You-Go Pricing & Sample-First Savings (`$0.00` on Failures)

| Workflow Tier | Resolution & Audio | Promo Rate (through Dec 21, 15% below official) | Regular Rate | 3s Smoke Test | 15s Clip | 45s Max Single-Pass |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **480p Sample Mode** (`resolution: "480p"`) | 480p 24fps + 44.1 kHz stereo audio | **$0.04165 / s** | $0.065 / s | **$0.125** *(fits $0.20 trial)* | **$0.6248** | **$1.8743** |
| **1080p Direct Final** (`resolution: "1080p"`) | 1080p 24fps + 44.1 kHz stereo audio | **$0.16745 / s** | $0.25 / s | $0.5024 | $2.5118 | $7.5353 |
| **14-Day Frame-Locked Upgrade** (`draft_task_id`) | Promotes winning 480p draft to 1080p | **$0.16745 / s** | $0.25 / s | $0.5024 | $2.5118 | $7.5353 |

- **3-Take Audition Math (15s clip, Promo)**: 3 × 480p drafts (`$1.8743`) + 1 × 1080p upgrade (`$2.5118`) = **$4.39** vs **$7.54** all-1080p (**saves 41.8%**).
- **10-Take Commercial/Anime Batch (15s clip, Promo)**: 10 × 480p drafts (`$6.2475`) + 1 × 1080p upgrade (`$2.5118`) = **$8.76** vs **$25.12** all-1080p (**saves 65.1%**).
- **Pricing & Free Trial Guides**: [Is Kling 4.5 Free? ($0.20 Credit)](https://apimodels.app/access/kling-4-5-free) · [Kling 4.5 API Pricing vs fal.ai](https://apimodels.app/access/kling-4-5-api-pricing) · [7-Locale API Docs](https://apimodels.app/docs/kling-4-5) · [All-in-One `ComfyUI-APIMODELS` Suite](https://github.com/apimodels/ComfyUI-APIMODELS)

---

## Related Kling 4.5 Studios, Prompts & Benchmarks

- **Interactive 2D Anime & Sakuga Browser Studio (4 OC Keyframes + 30s Demo)**: [apimodels.app/kling-4-5-anime](https://apimodels.app/kling-4-5-anime)
- **Hugging Face Interactive Static Space (4-Beat Builder & Live BYOK Runner)**: [huggingface.co/spaces/apimodels/Kling-4-5-Anime-45s-Video-Generator](https://huggingface.co/spaces/apimodels/Kling-4-5-Anime-45s-Video-Generator)
- **Kling 4.5 ComfyUI Local Node & Open-Weight Alternatives Guide**: [apimodels.app/kling-4-5-comfyui](https://apimodels.app/kling-4-5-comfyui)
- **Higgsfield Kling 4.5 Pay-As-You-Go Alternative (No Monthly Wipeout)**: [apimodels.app/compare/higgsfield-kling-4-5-alternative](https://apimodels.app/compare/higgsfield-kling-4-5-alternative)
- **553 Verified X Creator Prompts & Open CC BY 4.0 Dataset**: [apimodels.app/kling-4-5-prompts](https://apimodels.app/kling-4-5-prompts)
- **Kling 4.5 vs HappyWan (Wan 4.0) vs Seedance 2.5 (45s Benchmark)**: [apimodels.app/compare/kling-4-5-vs-happywan-vs-seedance-2-5](https://apimodels.app/compare/kling-4-5-vs-happywan-vs-seedance-2-5)
- **Kling 4.5 Web Playground & REST API Docs**: [apimodels.app/models/kling-4.5](https://apimodels.app/models/kling-4.5) · [apimodels.app/docs/kling-4-5](https://apimodels.app/docs/kling-4-5)
- **ChatGPT, Claude & Cursor Creator MCP Server**: [apimodels.app/mcp](https://apimodels.app/mcp)


## 2-Stage Manga-to-Anime & 10-Term Sakuga Playbook (v1.1.0)
- **Interactive 2D Anime & 52K JSON Director Studio**: https://apimodels.app/kling-4-5-anime (JA: https://apimodels.app/ja/kling-4-5-anime)
- **2-Stage B&W Manga to Color Voiced Anime Studio ($0.167 Free Trial)**: https://apimodels.app/manga-to-anime (JA: https://apimodels.app/ja/manga-to-anime)
- **Komiko vs DomoAI vs Vidu vs APIMODELS Cost Benchmark**: https://apimodels.app/compare/komiko-domoai-vidu-anime-alternative
