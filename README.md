# sts2tres — Godot atlas sprite extraction

This repository holds **game art and Godot-related assets** under `images/`, plus a small **Python tool** that turns **AtlasTexture** `.tres` definitions into standalone **PNG** files.

## Repository layout

| Path | Description |
|------|-------------|
| **`extract_tres_images.py`** | Walks `.tres` files, reads `AtlasTexture` data, crops regions from atlas PNGs, writes PNGs next to each `.tres`. |
| **`images/`** | Root for exported or mirrored Godot `res://images/...` content: textures, atlases, UI, VFX, etc. |
| **`images/atlases/`** | Packed atlas **PNG** sheets (e.g. `card_atlas_0.png`, `ui_atlas_0.png`), optional **TexturePacker** `.tpsheet` metadata, and **`*.sprites/`** folders containing one `.tres` per sprite. |
| **`images/<category>/`** | Themed folders such as `ui`, `monsters`, `vfx`, `debug`, `relics`, `potions`, `characters`, `map`, and others — may contain `.tres`, `.png`, and Godot **`.import`** sidecars. |
| **`*.import`** | Godot importer metadata (e.g. `source_file`, imported `.ctex` paths). The script can use these when the raw PNG path from the `.tres` is missing but a `.png.import` exists. |
| **`atlases/`** *(optional)* | Legacy/alternate location; used only if `images/` is absent. The script prefers **`images/`** when both exist. |

## `extract_tres_images.py`

**What it does**

- Chooses a scan root: **`images/`** if present, otherwise **`atlases/`**.
- Recursively finds **`*.tres`** under that root (so subfolders like `ui`, `vfx`, `monsters`, `debug` are included).
- For each file, it expects Godot **`AtlasTexture`**-style content:
  - `[ext_resource ... path="res://..."]` pointing at a texture (usually a PNG under `images/...`).
  - `region = Rect2(x, y, w, h)` for the crop rectangle.
  - Optional `margin = Rect2(left, top, right, bottom)` — restored as transparent padding around the crop.
- Resolves `res://` paths relative to the **project folder** (the directory containing the script).
- Saves **`basename(tres).png`** in the **same directory** as the `.tres`.

**Requirements**

- Python 3.10+ (uses `tuple[...]` type hints).
- [Pillow](https://python-pillow.org/) (`pip install pillow`).

**Run**

```bash
python extract_tres_images.py
```

**Exit code**

- `0` — all scanned `.tres` files were processed successfully.
- `2` — at least one file failed (e.g. missing atlas image, invalid region).
- `1` — neither `images/` nor `atlases/` exists.

**Limitations**

- Only resources that expose an `ext_resource` texture path and a `region` are supported. Other `.tres` types (e.g. shaders, materials, curves) will **fail** the run if present under the scan root; remove them from the tree, move them outside `images/`, or extend the script to skip non-atlas types.

---

# sts2tres — Godot 图集精灵导出说明

本仓库在 **`images/`** 下存放**游戏美术与 Godot 相关资源**，并提供 **`extract_tres_images.py`**，用于把 **`AtlasTexture`** 类型的 `.tres` 批量裁成独立 **PNG**。

## 目录说明

| 路径 | 说明 |
|------|------|
| **`extract_tres_images.py`** | 遍历 `.tres`，读取图集路径与 `region`，从大图中裁切（可选还原 `margin`），在同目录写出同名 PNG。 |
| **`images/`** | 对应 Godot 工程中 `res://images/...` 的导出或镜像：贴图、图集、UI、特效等。 |
| **`images/atlases/`** | 合图后的 **PNG**（如 `card_atlas_0.png`、`ui_atlas_0.png`）、可选的 TexturePacker **`.tpsheet`**，以及 **`*.sprites/`** 下每个精灵一个 `.tres`。 |
| **`images/<分类>/`** | 按内容分的子目录，例如 `ui`、`monsters`、`vfx`、`debug`、`relics`、`potions`、`characters`、`map` 等，内含 `.tres`、`.png` 及 Godot 的 **`.import`** 文件。 |
| **`*.import`** | Godot 导入器元数据。当 `.tres` 指向的 PNG 暂缺但存在 **`.png.import`** 时，脚本会尝试根据其中的 `source_file` 解析源图路径。 |
| **`atlases/`**（可选） | 旧版或备用目录；仅当没有 **`images/`** 时才会作为扫描根目录。若两者都存在，**优先使用 `images/`**。 |

## `extract_tres_images.py` 行为摘要

- 扫描根目录：**优先 `images/`**，否则 **`atlases/`**。
- 递归处理其下所有 **`*.tres`**（因此 `ui`、`vfx`、`monsters`、`debug` 等子文件夹都会被扫到）。
- 每个文件需符合 **`AtlasTexture`** 常见写法：`ext_resource` 中的 `res://` 贴图路径、`region = Rect2(...)`，以及可选的 `margin = Rect2(...)`（透明边距补回）。
- 将 `res://` 解析为**脚本所在目录**下的相对路径。
- 输出：与 `.tres` **同目录**、**同名**的 `.png`。

**依赖**：Python 3.10+、Pillow（`pip install pillow`）。

**运行**：`python extract_tres_images.py`

**退出码**：`0` 全部成功；`2` 有失败项；`1` 未找到 `images/` 与 `atlases/`。

**限制**：非图集裁切类 `.tres`（如着色器、材质等）若也在扫描根下，会因缺少 `region` 或贴图 `ext_resource` 而**报错失败**；需要时可把这些资源移出扫描范围，或在脚本中增加“跳过非 AtlasTexture”的逻辑。
