# NAG · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [KSamplerWithNAG](#node-1) | `KSamplerWithNAG` | 15 / 0 | `LATENT` |
| [KSamplerWithNAG (Advanced)](#node-2) | `KSamplerWithNAG (Advanced)` | 18 / 0 | `LATENT` |
| [SamplerCustomWithNAG](#node-3) | `SamplerCustomWithNAG` | 14 / 0 | `LATENT` |
| [NAGCFGGuider](#node-4) | `NAGCFGGuider` | 10 / 0 | `GUIDER` |
| [NAGGuider](#node-5) | `NAGGuider` | 8 / 0 | `GUIDER` |

<a name="node-1"></a>

### KSamplerWithNAG

Workflow ID `KSamplerWithNAG` · Menu `sampling`

![KSamplerWithNAG · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `seed` | `INT` | Integer |
| Required | `steps` | `INT` | 1 to 10000 |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `nag_scale` | `FLOAT` | 0.0 to 100.0 |
| Required | `nag_tau` | `FLOAT` | 1.0 to 10.0 |
| Required | `nag_alpha` | `FLOAT` | 0.0 to 1.0 |
| Required | `nag_sigma_end` | `FLOAT` | 0.0 to 20.0 |
| Required | `sampler_name` | `COMBO` | Dropdown |
| Required | `scheduler` | `COMBO` | Dropdown |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `nag_negative` | `CONDITIONING` | Conditioning |
| Required | `latent_image` | `LATENT` | Latent samples |
| Required | `denoise` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-2"></a>

### KSamplerWithNAG (Advanced)

Workflow ID `KSamplerWithNAG (Advanced)` · Menu `sampling`

![KSamplerWithNAG (Advanced) · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `add_noise` | `COMBO` | Dropdown |
| Required | `noise_seed` | `INT` | Integer |
| Required | `steps` | `INT` | 1 to 10000 |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `nag_scale` | `FLOAT` | 0.0 to 100.0 |
| Required | `nag_tau` | `FLOAT` | 1.0 to 10.0 |
| Required | `nag_alpha` | `FLOAT` | 0.0 to 1.0 |
| Required | `nag_sigma_end` | `FLOAT` | 0.0 to 20.0 |
| Required | `sampler_name` | `COMBO` | Dropdown |
| Required | `scheduler` | `COMBO` | Dropdown |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `nag_negative` | `CONDITIONING` | Conditioning |
| Required | `latent_image` | `LATENT` | Latent samples |
| Required | `start_at_step` | `INT` | 0 to 10000 |
| Required | `end_at_step` | `INT` | 0 to 10000 |
| Required | `return_with_leftover_noise` | `COMBO` | Dropdown |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-3"></a>

### SamplerCustomWithNAG

Workflow ID `SamplerCustomWithNAG` · Menu `sampling/custom_sampling`

![SamplerCustomWithNAG · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `add_noise` | `BOOLEAN` | Boolean |
| Required | `noise_seed` | `INT` | Integer |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `nag_scale` | `FLOAT` | 0.0 to 100.0 |
| Required | `nag_tau` | `FLOAT` | 1.0 to 10.0 |
| Required | `nag_alpha` | `FLOAT` | 0.0 to 1.0 |
| Required | `nag_sigma_end` | `FLOAT` | 0.0 to 20.0 |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `nag_negative` | `CONDITIONING` | Conditioning |
| Required | `sampler` | `SAMPLER` | Sampler |
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `latent_image` | `LATENT` | Latent samples |
| Output 1 | `output` | `LATENT` | Latent samples |
| Output 2 | `denoised_output` | `LATENT` | Latent samples |

<a name="node-4"></a>

### NAGCFGGuider

Workflow ID `NAGCFGGuider` · Menu `sampling/custom_sampling/guiders`

![NAGCFGGuider · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `nag_negative` | `CONDITIONING` | Conditioning |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `nag_scale` | `FLOAT` | 0.0 to 100.0 |
| Required | `nag_tau` | `FLOAT` | 1.0 to 10.0 |
| Required | `nag_alpha` | `FLOAT` | 0.0 to 1.0 |
| Required | `nag_sigma_end` | `FLOAT` | 0.0 to 20.0 |
| Required | `latent_image` | `LATENT` | Latent samples |
| Output 1 | `GUIDER` | `GUIDER` | — |

<a name="node-5"></a>

### NAGGuider

Workflow ID `NAGGuider` · Menu `sampling/custom_sampling/guiders`

![NAGGuider · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `conditioning` | `CONDITIONING` | Conditioning |
| Required | `nag_negative` | `CONDITIONING` | Conditioning |
| Required | `nag_scale` | `FLOAT` | 0.0 to 100.0 |
| Required | `nag_tau` | `FLOAT` | 1.0 to 10.0 |
| Required | `nag_alpha` | `FLOAT` | 0.0 to 1.0 |
| Required | `nag_sigma_end` | `FLOAT` | 0.0 to 20.0 |
| Required | `latent_image` | `LATENT` | Latent samples |
| Output 1 | `GUIDER` | `GUIDER` | — |

[Node index](nodes.md)
