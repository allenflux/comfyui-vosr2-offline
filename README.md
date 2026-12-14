<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="VOSR2 · 一步放大单张图像并重建细节"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a></p>

使用 VOSR 2.0 对单张图像执行一步超分辨率重建。将模型加载与放大操作分开，方便多张输入共用同一套模型权重。

## 使用示例

![选择超分模型和精度 → 接入待放大图像 → 设置倍率与图块重叠量 → 对比放大后的细节](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **0.4.6**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-vosr2-offline@0.4.6 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **VOSR 2.0 Model Loader**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [VOSR 2.0 Model Loader](#node-1) | `VOSR2ModelLoader` | 2 / 0 | `VOSR2_MODEL` |
| [VOSR 2.0 Upscale](#node-2) | `VOSR2Upscale` | 9 / 0 | `IMAGE` |

<a name="node-1"></a>

### VOSR 2.0 Model Loader

工作流标识 `VOSR2ModelLoader`　·　菜单 `image/upscaling/VOSR2`

![VOSR 2.0 Model Loader · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `dtype` | `COMBO` | 下拉选项 |
| 必填 | `model` | `COMBO` | 下拉选项 |
| 输出 1 | `model` | `VOSR2_MODEL` | — |

<a name="node-2"></a>

### VOSR 2.0 Upscale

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

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
