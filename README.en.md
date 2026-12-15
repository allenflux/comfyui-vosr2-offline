# VOSR2

[简体中文](README.md) · English

## About

Upscale still images in one step with VOSR 2.0. A separate loader lets several images share the same model weights.

**Features**

- Single-step video super-resolution
- Color matching to the source with `color_alignment`
- Separate tile overlap controls for the VAE and upscaler

<a name="catalog"></a>

[Browse all 2 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Upscale a still image in tiles</summary>

Nodes · [VOSR 2.0 Model Loader](#node-1) · [VOSR 2.0 Upscale](#node-2)

![Upscale a still image in tiles (Chinese diagram)](docs-cn/art/workflow.svg)

![VOSR 2.0 Model Loader wiring diagram](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

Start with [VOSR 2.0 Model Loader](#node-1).

1. Choose a model and precision.
2. Connect the source image.
3. Set the scale and tile overlap.
4. Compare details after upscaling.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-vosr2-offline@0.4.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `VOSR 2.0 Upscale`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>VOSR 2.0 Model Loader</summary>

Workflow ID `VOSR2ModelLoader` · Menu `image/upscaling/VOSR2`

![VOSR 2.0 Model Loader · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `dtype` | `COMBO` | Dropdown |
| Required | `model` | `COMBO` | Dropdown |
| Output 1 | `model` | `VOSR2_MODEL` | — |

</details>

<a name="node-2"></a>

<details>
<summary>VOSR 2.0 Upscale</summary>

Workflow ID `VOSR2Upscale` · Menu `image/upscaling/VOSR2`

![VOSR 2.0 Upscale · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `color_alignment` | `COMBO` | Dropdown |
| Required | `image` | `IMAGE` | Image batch |
| Required | `model` | `VOSR2_MODEL` | — |
| Required | `seed` | `INT` | Integer |
| Required | `tile_overlap` | `INT` | 0 to 512 |
| Required | `tile_size` | `INT` | 0 to 4096 |
| Required | `upscale` | `INT` | Integer |
| Required | `vae_tile_overlap` | `INT` | 0 to 512 |
| Required | `vae_tile_size` | `INT` | 0 to 8192 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
