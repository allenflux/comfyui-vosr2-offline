# Packaging & Hardening Summary — `comfyui-vosr2-offline`

| Field | Value |
| --- | --- |
| Package Name | `comfyui-vosr2-offline` |
| Version | `0.4.4` |
| PublisherId | `thirdparty` |
| Upstream Source | `https://github.com/ylchen333/ComfyUI-VOSR2.git` (`unknown`) |
| Python Files Modified | `1` / `13` |
| OOM Preflight Call Sites Guarded | `0` |
| HuggingFace Calls Hardened (`local_files_only=True`) | `4` |
| Runtime `pip` Calls Neutralized | `0` |
| `torch.cuda.empty_cache()` Guarded | `0` |
| Top-Level `PromptServer.instance` Guarded | `0` |
| Remote Web Assets Localized | `all local / no remote runtime assets` |
| Built-in Offline Fallbacks | `none required` |
| Non-Runtime Bloat / Cache Files Stripped | `1` |
| Syntax Check (`compile` all `.py`) | **PASS** (`0` compiled, `0` pre-existing upstream non-Py3 skipped) |
| Public Safety Scan | **PASS** (0 internal paths/domains/tokens) |
| Live ComfyUI Acceptance | Deferred to batch real-GPU-host verification |

## 本轮复核（2026-12-12）

- Hugging Face 本地模型缺失时提示配置路径、文件、缓存与修复步骤，保留原异常类型。
- ZIP 候选版本为 `0.4.4`。包内有目标镜像生成的节点清单。完整工作流、GPU 和 OOM 验收等待实测。
