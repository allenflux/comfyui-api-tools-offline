<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="API Tools · 将外部生图请求拆成可接线的参数"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a></p>

为外部应用提供模型目录、输入输出图像和运行指标接口。工作流内的 SimpleGenImageInterface 将提示词、采样设置和可选的 Base64 图像拆成可直接接线的参数。

## 使用示例

![输入生图参数 → 接入编码后的原图 → 拆分图像与提示词 → 交给图生图流程](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.1.8**　·　**1** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-api-tools-offline@1.1.8 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Simple Gen Image Interface**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Simple Gen Image Interface](#node-1) | `SimpleGenImageInterface` | 12 / 0 | `STRING` · `INT` · `FLOAT` … |

<a name="node-1"></a>

### Simple Gen Image Interface

工作流标识 `SimpleGenImageInterface`　·　菜单 `extrapi`

![Simple Gen Image Interface · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `COMBO` | 下拉选项 |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `negative_prompt` | `STRING` | 文本 |
| 必填 | `width` | `INT` | 64 ～ 4096 |
| 必填 | `height` | `INT` | 64 ～ 4096 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `steps` | `INT` | 1 ～ 10000 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `sampler_name` | `COMBO` | 下拉选项 |
| 必填 | `scheduler` | `COMBO` | 下拉选项 |
| 必填 | `denoise` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `img2img_base64` | `STRING` | 文本 |
| 输出 1 | `model` | `STRING` | 文本 |
| 输出 2 | `prompt` | `STRING` | 文本 |
| 输出 3 | `negative_prompt` | `STRING` | 文本 |
| 输出 4 | `width` | `INT` | 整数 |
| 输出 5 | `height` | `INT` | 整数 |
| 输出 6 | `seed` | `INT` | 整数 |
| 输出 7 | `steps` | `INT` | 整数 |
| 输出 8 | `cfg` | `FLOAT` | 浮点数 |
| 输出 9 | `sampler_name` | `STRING` | 文本 |
| 输出 10 | `scheduler` | `STRING` | 文本 |
| 输出 11 | `denoise` | `FLOAT` | 浮点数 |
| 输出 12 | `image` | `IMAGE` | 图像批次 |
| 输出 13 | `mask` | `MASK` | 遮罩 |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-api-tools-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-api-tools](https://github.com/brantje/ComfyUI-api-tools) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`3` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
