# ComfyUI-NAG · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [KSamplerWithNAG](#node-1) | `KSamplerWithNAG` | 15 / 0 | `LATENT` |
| [KSamplerWithNAG (Advanced)](#node-2) | `KSamplerWithNAG (Advanced)` | 18 / 0 | `LATENT` |
| [SamplerCustomWithNAG](#node-3) | `SamplerCustomWithNAG` | 14 / 0 | `LATENT` |
| [NAGCFGGuider](#node-4) | `NAGCFGGuider` | 10 / 0 | `GUIDER` |
| [NAGGuider](#node-5) | `NAGGuider` | 8 / 0 | `GUIDER` |

<a name="node-1"></a>

### KSamplerWithNAG

工作流标识 `KSamplerWithNAG`　·　菜单 `sampling`

```mermaid
flowchart LR
    N["KSamplerWithNAG"]
    A["model · MODEL<br/>seed · INT<br/>steps · INT<br/>cfg · FLOAT<br/>另有 11 项"] -->|必填| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `steps` | `INT` | 1 ～ 10000 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `nag_scale` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `nag_tau` | `FLOAT` | 1.0 ～ 10.0 |
| 必填 | `nag_alpha` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `nag_sigma_end` | `FLOAT` | 0.0 ～ 20.0 |
| 必填 | `sampler_name` | `COMBO` | 下拉选项 |
| 必填 | `scheduler` | `COMBO` | 下拉选项 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `nag_negative` | `CONDITIONING` | 条件数据 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 必填 | `denoise` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-2"></a>

### KSamplerWithNAG (Advanced)

工作流标识 `KSamplerWithNAG (Advanced)`　·　菜单 `sampling`

```mermaid
flowchart LR
    N["KSamplerWithNAG (Advanced)"]
    A["model · MODEL<br/>add_noise · COMBO<br/>noise_seed · INT<br/>steps · INT<br/>另有 14 项"] -->|必填| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `add_noise` | `COMBO` | 下拉选项 |
| 必填 | `noise_seed` | `INT` | 整数 |
| 必填 | `steps` | `INT` | 1 ～ 10000 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `nag_scale` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `nag_tau` | `FLOAT` | 1.0 ～ 10.0 |
| 必填 | `nag_alpha` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `nag_sigma_end` | `FLOAT` | 0.0 ～ 20.0 |
| 必填 | `sampler_name` | `COMBO` | 下拉选项 |
| 必填 | `scheduler` | `COMBO` | 下拉选项 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `nag_negative` | `CONDITIONING` | 条件数据 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 必填 | `start_at_step` | `INT` | 0 ～ 10000 |
| 必填 | `end_at_step` | `INT` | 0 ～ 10000 |
| 必填 | `return_with_leftover_noise` | `COMBO` | 下拉选项 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-3"></a>

### SamplerCustomWithNAG

工作流标识 `SamplerCustomWithNAG`　·　菜单 `sampling/custom_sampling`

```mermaid
flowchart LR
    N["SamplerCustomWithNAG"]
    A["model · MODEL<br/>add_noise · BOOLEAN<br/>noise_seed · INT<br/>cfg · FLOAT<br/>另有 10 项"] -->|必填| N
    N -->|输出| Z["output · LATENT<br/>denoised_output · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `add_noise` | `BOOLEAN` | 布尔值 |
| 必填 | `noise_seed` | `INT` | 整数 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `nag_scale` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `nag_tau` | `FLOAT` | 1.0 ～ 10.0 |
| 必填 | `nag_alpha` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `nag_sigma_end` | `FLOAT` | 0.0 ～ 20.0 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `nag_negative` | `CONDITIONING` | 条件数据 |
| 必填 | `sampler` | `SAMPLER` | 采样器 |
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 输出 1 | `output` | `LATENT` | 潜空间样本 |
| 输出 2 | `denoised_output` | `LATENT` | 潜空间样本 |

<a name="node-4"></a>

### NAGCFGGuider

工作流标识 `NAGCFGGuider`　·　菜单 `sampling/custom_sampling/guiders`

```mermaid
flowchart LR
    N["NAGCFGGuider"]
    A["model · MODEL<br/>positive · CONDITIONING<br/>negative · CONDITIONING<br/>nag_negative · CONDITIONING<br/>另有 6 项"] -->|必填| N
    N -->|输出| Z["GUIDER"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `nag_negative` | `CONDITIONING` | 条件数据 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `nag_scale` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `nag_tau` | `FLOAT` | 1.0 ～ 10.0 |
| 必填 | `nag_alpha` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `nag_sigma_end` | `FLOAT` | 0.0 ～ 20.0 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 输出 1 | `GUIDER` | `GUIDER` | — |

<a name="node-5"></a>

### NAGGuider

工作流标识 `NAGGuider`　·　菜单 `sampling/custom_sampling/guiders`

```mermaid
flowchart LR
    N["NAGGuider"]
    A["model · MODEL<br/>conditioning · CONDITIONING<br/>nag_negative · CONDITIONING<br/>nag_scale · FLOAT<br/>另有 4 项"] -->|必填| N
    N -->|输出| Z["GUIDER"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `nag_negative` | `CONDITIONING` | 条件数据 |
| 必填 | `nag_scale` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `nag_tau` | `FLOAT` | 1.0 ～ 10.0 |
| 必填 | `nag_alpha` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `nag_sigma_end` | `FLOAT` | 0.0 ～ 20.0 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 输出 1 | `GUIDER` | `GUIDER` | — |

[返回节点索引](../README.md#catalog)
