# API Tools

[简体中文](README.md) · English

## About

Expose model lists, image data and runtime metrics to external applications. Split generation requests into inputs for ComfyUI nodes.

**Features**

- Expose model listings, images and runtime metrics through API endpoints
- Expose prompts, dimensions and sampling settings as separate outputs
- Decode a Base64 input into an image and mask

<details>
<summary>Supported options for common parameters</summary>

- [Simple Gen Image Interface](#node-1) · `scheduler`  
  `simple` · `sgm_uniform` · `karras` · `exponential` · `ddim_uniform` · `beta` · `normal` · `linear_quadratic` · `kl_optimal`

</details>

<a name="catalog"></a>

[View parameters and wiring diagram](#ports)

## Examples

<details>
<summary>Parse an image-to-image request</summary>

Nodes · [Simple Gen Image Interface](#node-1)

![Parse an image-to-image request (Chinese diagram)](docs-cn/art/workflow.svg)

![Simple Gen Image Interface wiring diagram](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

Start with [Simple Gen Image Interface](#node-1).

1. Enter the generation settings.
2. Attach a Base64 source image.
3. Separate image and prompt.
4. Route both into image-to-image generation.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-api-tools-offline@1.1.8 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Simple Gen Image Interface`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>Simple Gen Image Interface</summary>

Workflow ID `SimpleGenImageInterface` · Menu `extrapi`

![Simple Gen Image Interface · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `COMBO` | Dropdown |
| Required | `prompt` | `STRING` | Text |
| Required | `negative_prompt` | `STRING` | Text |
| Required | `width` | `INT` | 64 to 4096 |
| Required | `height` | `INT` | 64 to 4096 |
| Required | `seed` | `INT` | Integer |
| Required | `steps` | `INT` | 1 to 10000 |
| Required | `cfg` | `FLOAT` | 0.0 to 100.0 |
| Required | `sampler_name` | `COMBO` | Dropdown |
| Required | `scheduler` | `COMBO` | Dropdown |
| Required | `denoise` | `FLOAT` | 0.0 to 1.0 |
| Required | `img2img_base64` | `STRING` | Text |
| Output 1 | `model` | `STRING` | Text |
| Output 2 | `prompt` | `STRING` | Text |
| Output 3 | `negative_prompt` | `STRING` | Text |
| Output 4 | `width` | `INT` | Integer |
| Output 5 | `height` | `INT` | Integer |
| Output 6 | `seed` | `INT` | Integer |
| Output 7 | `steps` | `INT` | Integer |
| Output 8 | `cfg` | `FLOAT` | Float |
| Output 9 | `sampler_name` | `STRING` | Text |
| Output 10 | `scheduler` | `STRING` | Text |
| Output 11 | `denoise` | `FLOAT` | Float |
| Output 12 | `image` | `IMAGE` | Image batch |
| Output 13 | `mask` | `MASK` | Mask |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
