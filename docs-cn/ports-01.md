# NAG · 接线图册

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

![KSamplerWithNAG · 接线图](art/node-001.svg)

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

![KSamplerWithNAG (Advanced) · 接线图](art/node-002.svg)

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

![SamplerCustomWithNAG · 接线图](art/node-003.svg)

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

![NAGCFGGuider · 接线图](art/node-004.svg)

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

![NAGGuider · 接线图](art/node-005.svg)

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
