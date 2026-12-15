# VOSR2

简体中文 · [English](README.en.md)

## 简介

使用 VOSR 2.0 对单张图像执行一步超分辨率重建。

**主要功能**

- 单步视频超分辨率重建
- 用 `color_alignment` 调整放大画面与原片的色彩匹配
- 独立设置 VAE 和超分模型的分块重叠范围

<a name="catalog"></a>

[查看全部 2 个节点及接线图](#ports)

## 示例

<details>
<summary>分块放大单张图片</summary>

相关节点　[VOSR 2.0 Model Loader](#node-1) · [VOSR 2.0 Upscale](#node-2)

![分块放大单张图片](docs-cn/art/workflow.svg)

![VOSR 2.0 Model Loader 接线图](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

在画布上添加 [VOSR 2.0 Model Loader](#node-1)。

将模型加载与图像放大分开，处理一组照片时可以共用同一套权重。大图分块放大后，在交界处放大预览，按纹理衔接情况调整重叠量。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-vosr2-offline@0.4.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `VOSR 2.0 Upscale`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>VOSR 2.0 Model Loader</summary>

工作流标识 `VOSR2ModelLoader`　·　菜单 `image/upscaling/VOSR2`

![VOSR 2.0 Model Loader · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `dtype` | `COMBO` | 下拉选项 |
| 必填 | `model` | `COMBO` | 下拉选项 |
| 输出 1 | `model` | `VOSR2_MODEL` | — |

</details>

<a name="node-2"></a>

<details>
<summary>VOSR 2.0 Upscale</summary>

工作流标识 `VOSR2Upscale`　·　菜单 `image/upscaling/VOSR2`

![VOSR 2.0 Upscale · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `color_alignment` | `COMBO` | 下拉选项 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `model` | `VOSR2_MODEL` | — |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `tile_overlap` | `INT` | 0 ～ 512 |
| 必填 | `tile_size` | `INT` | 0 ～ 4096 |
| 必填 | `upscale` | `INT` | 整数 |
| 必填 | `vae_tile_overlap` | `INT` | 0 ～ 512 |
| 必填 | `vae_tile_size` | `INT` | 0 ～ 8192 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-vosr2-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-VOSR2](https://github.com/ylchen333/ComfyUI-VOSR2.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `4` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
