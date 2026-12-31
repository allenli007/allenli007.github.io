---
layout:     post
title:      "2026-12-30 工作回顾"
subtitle:   "每日更新 · 2026-12-30"
date:       2026-12-30
author:     allenli007
header-img: img/post-bg-github-cup.jpg
catalog: true
tags:
    - 每日更新
---

> 围绕 RTX 4070 SUPER 12GB 显存约束，从硬件评估收敛出本地音视频模型组合，完成 ComfyUI Desktop 与 Wan 2.2 5B 落地，并实跑 1280×704/121 帧出片。

## 一、先量边界：12GB 显存能做什么、不能做什么

一天的工作从硬件盘点开始：i7-12700K（12C/20T）、RTX 4070 SUPER 12GB（Compute 8.9，驱动 617.14，CUDA UMD 13.4，空闲约 9.1GB）、31.75GiB 内存、全 SSD 且空闲超过 1TB、Python 3.13，Ollama 已装，uv 已安装但不在 PATH。

据此对两个热门方案做了可行性判断：

| 方案 | 结论 | 代价 / 条件 |
|---|---|---|
| Qwen4-35B-A3B | 勉强可装、体验受限 | 仅 2-bit GGUF（UD-IQ2_XXS / AD-IQ2_XS，约 11.9GB）+ 专家卸载到内存 + KV 量化 |
| LTX-2.5 | 仅低显存档可行 | LTX Desktop 门槛 12GB / 9GiB 检查；官方 Python pipeline 需 32GB 显存 |

两者无法同时运行，只能分时切换。若想认真跑 Qwen4，显存至少 24GB（推荐 32GB）；认真跑 LTX-2.5 需要 RTX 5090 32GB；LoRA 训练则要 80GB 级别。与其在 12GB 上硬扛大模型，不如换一套原生适配的模型和流程——这是当天最重要的判断。

## 二、收敛选型：以 Wan 2.2 5B 为核心的组合

按「音视频理解 / 音频生成 / 视频生成」三条线重新筛选，形成一套可分时切换的本地组合，合计约 35~45GB 磁盘：

- **音视频理解**：Qwen3-VL-8B Q4_K_M（约 6.2GB，8K 上下文约 8.19GiB，原生视频理解，Ollama 一行命令启动）；语音识别用 Fun-ASR-Nano Q4（约 955MB，中文 CER 8.06%~8.3%）或 SenseVoiceSmall Q8（254MB，27 倍实时），LFM3-Omni-2B 可兼顾视频音轨。Qwen3-Omni-30B-A3B / Qwen3.5-Omni 需 24GB 以上，排除。
- **音频生成**：Qwen3-TTS-12Hz-1.7B（FP16 3.9GB / Q8 1.9GB / Q4 1.1GB，3 秒声音克隆，Apache 2.0）；CosyVoice 3 0.5B 亦可经 ComfyUI 的 FL CosyVoice3 节点使用，建议 8GB 以上显存。
- **视频生成**：首选 Wan 2.2 TI2V-5B（fp8 / GGUF Q4~Q5 + ComfyUI 官方模板 + umt5-xxl fp8 + 4 步蒸馏 LoRA，Apache 2.0，480p~720p / 5 秒可做到分钟级）。备选 MiniMax H3 Q4_0（约 11.5GB，带立体声，但 7.5 秒耗时 12~21 分钟）、Wan 2.1 1.3B Q4_K_M 兜底。

运行环境方面，ComfyUI 选 Desktop 版或 Python 3.12 环境更稳（本机 Python 3.13 部分依赖尚未跟上），装包统一用 uv。

## 三、脚本落地与模型归位

产出分阶段安装脚本 `F:\workbuddy_SESSIONS\local-ai-setup\setup-local-ai.ps1`，支持 `-Target Check/Desktop/Wan22/QwenTTS/All`，内置 curl 断点续传、SHA-256 校验、uv 装包与 ComfyUI 安装目录自动探测。前期探测确认所有下载源均 200 可达、无需 VPN，hf-mirror 与 ModelScope 可用；Comfy Desktop Setup 1.4.0 x64 已下至 `F:\AI\LocalAI\Installers\Comfy Desktop Setup - x64.exe`（201318856 字节，Drip Artificial Inc 数字签名 Valid），脚本语法与 `-Target Check` 体检通过。

随后下载 Comfy-Org/Wan_2.2_ComfyUI_Repackaged 的官方三件套到缓存目录 `F:\AI\LocalAI\Models\Wan2.2\`（共 16.9 GiB / 18.1 GB），大小与 SHA-256 全部校验通过：

| 文件 | 大小 | SHA-256（首尾片段） |
|---|---|---|
| `wan2.2_ti2v_5B_fp16.safetensors` | 9.31 GiB | `456f9013...feca1e` |
| `umt5_xxl_fp8_e4m3fn_scaled.safetensors` | 6.27 GiB | `c3355d30...204f68` |
| `wan2.2_vae.safetensors` | 1.31 GiB | `e40321bd...fed156` |

下载过程中踩了几个坑，也顺手补强了脚本：hf-mirror 的 HTTP ETag 并不是文件 SHA-256，曾误把 ETag 当成哈希改错，实测确认脚本里的官方值才正确；镜像单连接约 6~7 MB/s，8 线程并发反而降到 5.3 MB/s，瓶颈在总带宽；偶发 502 / curl 56 连接重置，已在下载器加入 12 次外层自动续传重试。由于后台命令单次上限 10 分钟，长下载需分多轮续传。

Comfy Desktop 的 NSIS 安装包 `/S` 静默安装返回退出码 2，最终通过交互向导完成安装：ComfyUI Desktop v0.50.0，内置 Python 3.13.12，安装在 `F:\Comfy-Desktop\ComfyUI-Installs\ComfyUI`（实际引擎目录为其下的 `ComfyUI\`）。脚本新增了「找不到 ComfyUI 目录先下到缓存」与按 `-ComfyRoot` 自动归位的流程，三件套归位到 `models\diffusion_models`、`models\text_encoders`、`models\vae`，归位前后各做一次 SHA-256 校验，避免重复下载。

21:44 复查时，ComfyUI v0.50.0 已监听 `127.0.0.1:8188`，`/system_stats` 返回 Python 3.13.12、PyTorch 2.12.1+cu130、CUDA RTX 4070 SUPER 12.0 GiB（空闲 10.8 GiB），环境就绪。

## 四、实跑出片与元旦起始图

22:00~22:36 进入出片验证：将官方 `video_wan2_2_5B_ti2v.json` 放入 `user\default\workflows\`，并衍生出 `Wan2.2_5B_TI2V_12GB.json`（832×480/49 帧）与 `Wan2.2_5B_TI2V_Test1.json`（含首条测试提示词）。实际跑通 1280×704/121 帧，GPU 利用率 100%、显存占用 7.54/12.0 GiB、单条约 458 秒——12GB 显存跑 Wan 2.2 5B 确实可行。

22:39 用 ImageGen 生成无文字的元旦起始图 `ComfyUI\input\newyear_2027.png`（缩放至 832×480，原图备份为 `newyear_2027_hires.png`），并配套工作流 `Wan2.2_5B_TI2V_NewYear2027.json`（含升镜、烟花、雪花提示词与负向词，832×480/49 帧）。

## 五、经验沉淀

1. **选型优先于硬扛**：12GB 显存下「量化 + 专家卸载 + KV 量化」能跑大模型但体验受限；选原生适配 12GB 的模型组合并分时切换，性价比高得多。
2. **校验只认官方 SHA-256**：镜像的 HTTP ETag 不能替代文件哈希，切勿据此覆盖脚本校验值。
3. **下载策略**：瓶颈在总带宽而非并发数，curl 断点续传配合外层自动重试是应对 502 / curl 56 的有效办法；长下载按后台命令时限分批续传。
4. **安装与归位解耦**：NSIS `/S` 静默安装不可靠时可走交互向导；先下载到缓存目录、装好后再按 `-ComfyRoot` 归位，归位前后各校验一次。
5. **本机工具链**：pip 网络损坏，装包统一用 uv（位于 `C:\Users\Administrator\.local\bin\uv.exe`，仅未在 PATH）；`/system_stats` 是快速核验 ComfyUI 环境与显存空闲的入口。

## 六、遗留待办

- 执行 `Wan2.2_5B_TI2V_NewYear2027.json`（832×480/49 帧）生成元旦视频成片并验收效果。
- 按 `-Target QwenTTS` 落地 Qwen3-TTS-1.7B（ModelScope 下载 + `qwen-tts-demo` WebUI），并补齐 Fun-ASR-Nano / SenseVoice、Qwen3-VL-8B 的组合部署。
- 待决策：是否升级显存以认真运行 Qwen4-35B-A3B（≥24GB，推荐 32GB）、LTX-2.5（RTX 5090 32GB）或 LoRA 训练（80GB）。

## 小结

这一天的核心不是「装上了什么」，而是先在 12GB 显存的硬约束下把可行性边界算清楚，再用可校验、可续传、可归位的脚本把选型稳稳落地，最终以一次 1280×704/121 帧的实跑验证了整条链路。下一步就是让元旦视频成片与语音链路接上，把本地 AI 工作流用起来。
