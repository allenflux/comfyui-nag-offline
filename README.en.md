# NAG

[简体中文](README.md) · English

## About

Supply separate negative conditioning for NAG and control its strength during sampling. Use the integrated sampler or a standalone guider.

**Features**

- Pass NAG its own negative conditioning through `nag_negative`
- Tune `nag_scale`, `nag_tau`, and `nag_alpha` separately
- Choose an integrated sampler or a standalone guider

<details>
<summary>Supported options for common parameters</summary>

- [KSamplerWithNAG](docs-en/ports-01.md#node-1) · `scheduler`  
  `simple` · `sgm_uniform` · `karras` · `exponential` · `ddim_uniform` · `beta` · `normal` · `linear_quadratic` · `kl_optimal`

</details>

<a name="catalog"></a>

[Browse all 5 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Adjust negative guidance independently</summary>

Nodes · [KSamplerWithNAG](docs-en/ports-01.md#node-1)

![Adjust negative guidance independently (Chinese diagram)](docs-cn/art/workflow.svg)

![KSamplerWithNAG wiring diagram](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Compare how negative guidance shapes the subject</summary>

![Compare how negative guidance shapes the subject](workflow.png)

</details>

## ComfyUI workflow

Start with [KSamplerWithNAG](docs-en/ports-01.md#node-1).

1. Prepare positive and negative conditioning.
2. Connect separate NAG conditioning.
3. Adjust guidance strength and range.
4. Sample and decode the latent.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-nag-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `KSamplerWithNAG`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
