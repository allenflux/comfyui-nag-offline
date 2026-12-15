# NAG

简体中文 · [English](README.en.md)

## 简介

在采样时单独传入 NAG 负向条件，调整引导强度和生效范围。

**主要功能**

- 为 NAG 提供独立于常规负向条件的 `nag_negative` 输入
- 分别调整 `nag_scale`、`nag_tau` 和 `nag_alpha`
- 同时提供集成采样器和独立引导器

<details>
<summary>常用参数的可选值</summary>

- [KSamplerWithNAG](docs-cn/ports-01.md#node-1) · `scheduler`  
  `simple` · `sgm_uniform` · `karras` · `exponential` · `ddim_uniform` · `beta` · `normal` · `linear_quadratic` · `kl_optimal`

</details>

<a name="catalog"></a>

[查看全部 5 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>单独调整负向引导强度</summary>

相关节点　[KSamplerWithNAG](docs-cn/ports-01.md#node-1)

![单独调整负向引导强度](docs-cn/art/workflow.svg)

![KSamplerWithNAG 接线图](docs-cn/art/node-001.svg)

</details>

<details>
<summary>对比负向引导对主体造型的影响</summary>

![对比负向引导对主体造型的影响](workflow.png)

</details>

## ComfyUI 工作流

在画布上添加 [KSamplerWithNAG](docs-cn/ports-01.md#node-1)。

单独接入负向引导条件，调整引导强度和生效范围。可以直接使用集成采样器，也可以将引导器接入已有的自定义采样流程。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-nag-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `KSamplerWithNAG`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-nag-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-NAG](https://github.com/ChenDarYen/ComfyUI-NAG) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
