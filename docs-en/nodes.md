# NAG · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### sampling

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [KSamplerWithNAG](ports-01.md#node-1) | `KSamplerWithNAG` | 15 / 0 | `LATENT` |
| [KSamplerWithNAG (Advanced)](ports-01.md#node-2) | `KSamplerWithNAG (Advanced)` | 18 / 0 | `LATENT` |

<a name="group-2"></a>

### sampling/custom_sampling

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [SamplerCustomWithNAG](ports-01.md#node-3) | `SamplerCustomWithNAG` | 14 / 0 | `LATENT` |

<a name="group-3"></a>

### sampling/custom_sampling/guiders

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [NAGCFGGuider](ports-01.md#node-4) | `NAGCFGGuider` | 10 / 0 | `GUIDER` |
| [NAGGuider](ports-01.md#node-5) | `NAGGuider` | 8 / 0 | `GUIDER` |
