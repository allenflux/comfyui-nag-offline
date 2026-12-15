# NAG · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<a name="group-1"></a>

### sampling

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [KSamplerWithNAG](ports-01.md#node-1) | `KSamplerWithNAG` | 15 / 0 | `LATENT` |
| [KSamplerWithNAG (Advanced)](ports-01.md#node-2) | `KSamplerWithNAG (Advanced)` | 18 / 0 | `LATENT` |

<a name="group-2"></a>

### sampling/custom_sampling

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [SamplerCustomWithNAG](ports-01.md#node-3) | `SamplerCustomWithNAG` | 14 / 0 | `LATENT` |

<a name="group-3"></a>

### sampling/custom_sampling/guiders

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [NAGCFGGuider](ports-01.md#node-4) | `NAGCFGGuider` | 10 / 0 | `GUIDER` |
| [NAGGuider](ports-01.md#node-5) | `NAGGuider` | 8 / 0 | `GUIDER` |
