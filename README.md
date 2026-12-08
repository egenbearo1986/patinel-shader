<p align="center"><img src="docs/banner.png" alt="Patinel banner" width="100%"></p>

<h1 align="center">Patinel</h1>

<p align="center"><b>Patinel Shader: procedural PBR materials, smart wear masks and one-click texture baking for Blender.</b><br>
A Blender procedural materials add-on that puts a browsable PBR material library, ready shader node presets, an edge wear shader, a height-based dirt mask and a bake to textures tool into one sidebar tab. Pick a material, drop it on your objects, add believable chipped paint and grime that follow the shape of the model, then bake procedural textures in Blender to clean PBR maps for game engines, viewers and other 3D tools. Works with Cycles and EEVEE.</p>

<p align="center">
<img src="docs/badges/blender.svg" alt="Blender 4.2+">
<img src="docs/badges/platform.svg" alt="Windows x64">
<img src="docs/badges/license.svg" alt="License">
<img src="docs/badges/built-by.svg" alt="Built by Patinel">
<img src="docs/badges/materials.svg" alt="124 procedural materials">
<img src="docs/badges/bake.svg" alt="Bake to textures">
</p>

<p align="center"><a href="../../releases/latest"><img src="docs/badges/download.svg" alt="Download" height="56"></a></p>

<p align="center">
<a href="#install-and-create">Install</a> ·
<a href="#what-patinel-does">What it does</a> ·
<a href="#features">Features</a> ·
<a href="#screenshots">Screenshots</a> ·
<a href="#your-first-worn-material">First material</a> ·
<a href="#panel-reference">Panel reference</a> ·
<a href="#faq">FAQ</a> ·
<a href="#how-it-works-inside">How it works</a>
</p>

---

## Install and create

1. Download `patinel.zip` from [Releases](../../releases/latest).
2. In Blender, open **Edit → Preferences → Get Extensions → menu (˅) → Install from Disk**.
3. Select the ZIP (do not unzip it), enable **Patinel**, then open **3D Viewport → N → Patinel**.
4. Select one or more objects, click **Open Library** and pick a material, for example **Chipped Safety Orange**.
5. Click **Apply Material**, then open **Wear and Grime** and drag **Amount** until the edges look right.

The release bundle targets Windows x64 with Blender 4.2 or later. Baking uses Cycles, so switch the render engine to Cycles before you press **Bake to Textures**; you can switch back to EEVEE afterwards.

---

## What Patinel does

Good materials usually take longer than the model. You build a base, then a noise for color variation, then a second noise for roughness, then you try to fake worn edges, then dirt in the corners, and finally you discover that none of it exports, because a game engine or a viewer cannot read Blender shader nodes.

Patinel turns that routine into a few clicks inside Blender:

- **Browse** a library of 124 procedural PBR materials with real rendered thumbnails, grouped into paint, metal, wood, stone, ceramic, fabric, organic, plastic and ground.
- **Apply** any material to every selected object at once, with box (triplanar) mapping so it looks right even on models without UVs.
- **Tweak** scale, hue, saturation, value, roughness, clear coat, bump and per-object color variation from one panel instead of digging through the node tree.
- **Insert node presets** such as edge wear, height grime, box map blending, fine scratches, dust and water streaks into any existing material.
- **Weather** objects with a bevel-based edge wear shader that exposes bare steel, primer or wood on sharp edges, and with a gravity-style dirt mask that collects grime near the bottom of each object.
- **Bake** everything to Base Color, Roughness, Metallic and Normal textures, plus optional edge, grime and AO masks, with automatic UVs when the object has none.

Every material stays fully procedural and editable. Patinel only builds normal Blender node trees, so you can open the Shader Editor at any time and change whatever you like.

### Who it is for

- **Game artists** who want fast, believable props and need PBR textures at the end.
- **Hard surface and prop modelers** who want worn paint and chipped edges without hand painting.
- **Archviz artists** who need wood, stone, terrazzo, concrete and fabric that tile cleanly and look different on every object.
- **Motion designers and illustrators** who like quick stylized looks and a library they can browse visually.
- **Students and hobbyists** who want to learn how procedural shaders are built by opening presets and reading the nodes.

---

## Features

### Patinel Library

- 124 procedural PBR materials in 12 categories, plus **Favorites** and **My Materials** for your own saved looks.
- Large browser window with search, sort by name or recently used, and a choice of thumbnail object (rounded cube, sphere or cloth patch).
- Every thumbnail is a real render of the material, so what you see in the browser is what you get in the viewport.
- Materials are resolution independent: no image files, no texture folders, no missing links when you move the .blend file.
- Save any material from your scene into **My Materials** with a name, category and thumbnail.

### Apply and Tweak

- Apply to the active object or all selected objects, with an option to make each copy unique.
- Mapping modes: **UV**, **Object** and **Box** (triplanar) with adjustable blend, rotation and a scale lock that keeps texel size consistent across differently sized objects.
- Surface controls: scale, hue shift, saturation, value, roughness, clear coat, bump strength.
- Per-object color variation driven by object name or random seed, so a row of crates or tiles never looks copy-pasted.
- Reset to library defaults at any time.

### Node Presets

- 24 ready-made node setups: Edge Wear (bevel), Height Grime, Box Map Blend, Per-Object Color Variation, Fine Scratches, Dust Layer, Water Streaks, Macro Variation, Roughness Breakup, Layered Paint and more.
- Presets connect themselves to the active Principled BSDF, or can be wrapped as a node group with exposed inputs.
- Optional frame around inserted nodes so your node tree stays readable.

### Edge Wear shader

- Detects sharp edges from the shape of the model itself, so no manual masks or vertex painting are required.
- Controls for edge width, amount, chip scale, chip contrast and breakup to go from light scuffs to heavy chipped paint.
- Exposed layer choice: bare steel, dark primer, raw wood, aluminium or any library material.
- The exposed layer gets its own roughness and a small bump step, so chipped paint reads correctly in close-ups.

### Height Grime and dust

- Gravity-style dirt mask that builds up from the bottom of each object, with falloff, power, noise scale and detail.
- Grime color presets (dry soil, oily soot, rust stain, mud) and a roughness boost for dirty areas.
- Optional dust layer on top-facing surfaces.

### Mask Preview

- Show **Edge**, **Grime** or **Both** masks directly in the viewport with high-contrast colors while you tune values.
- One click back to the final material.

### Bake to Textures

- Bake procedural textures in Blender to Base Color, Roughness, Metallic and Normal (OpenGL), plus optional Edge Mask, Grime Mask and Ambient Occlusion.
- Automatic Smart UV unwrap when the object has no UV map, with adjustable island margin.
- Resolutions from 1K to 4K, PNG 8 or 16-bit, configurable output folder and name pattern.
- Batch bake all selected objects in a queue, each to its own texture set.
- Creates an image-based copy of the material that uses the baked maps, while keeping the procedural original.

---

## Screenshots

**Patinel Library:** 124 procedural materials with rendered thumbnails, categories and search.

<p align="center"><img src="docs/01-material-library.png" alt="Patinel Library browser with procedural PBR material thumbnails" width="100%"></p>

**Apply and Tweak:** box mapping, roughness, bump and per-object color variation from the sidebar.

<p align="center"><img src="docs/02-apply-and-tweak.png" alt="Apply and tweak a procedural material on selected objects" width="100%"></p>

**Node Presets:** an edge wear and grime setup inserted and wired into the active material.

<p align="center"><img src="docs/03-node-presets.png" alt="Shader node presets inserted into the Shader Editor" width="100%"></p>

**Edge Wear mask preview:** chipped edges detected from the shape of the model.

<p align="center"><img src="docs/04-edge-wear-mask.png" alt="Edge wear shader mask preview in the viewport" width="100%"></p>

**Height Grime mask preview:** dirt that builds up from the bottom of each object.

<p align="center"><img src="docs/05-height-grime-mask.png" alt="Height based dirt mask preview in the viewport" width="100%"></p>

**Bake to Textures:** Base Color, Roughness, Metallic and Normal maps baked from a procedural material.

<p align="center"><img src="docs/06-bake-to-textures.png" alt="Bake procedural materials to PBR textures" width="100%"></p>

---

## Your first worn material

This short walkthrough turns three plain objects into a weathered prop set and exports textures.

1. **Prepare the scene.** Add a few simple objects, for example a box, a cylinder and a small cube. A Bevel modifier with 2 to 4 segments helps edge wear look natural, but it is not required.
2. **Open the library.** Press **N** in the 3D Viewport, go to the **Patinel** tab and click **Open Library**.
3. **Pick a base material.** Choose **Paint** in the category list and click **Worn Teal Enamel**. Select the objects and click **Apply Material**. Set **Mapping** to **Box** so the paint wraps cleanly without UVs.
4. **Give each object its own color.** Apply **Chipped Safety Orange** to the cylinder and **Scuffed Cream Paint** to the small cube, or keep one material and raise **Color Variation** for subtle differences.
5. **Add edge wear.** Open **Wear and Grime**, switch **Mask Preview** to **Edge** and raise **Amount** until the outlines start to break up. Use **Chip Scale** for bigger or smaller chips and **Breakup** to keep long edges from looking uniform.
6. **Add grime.** Switch the preview to **Grime**, enable **Height Grime** and set **Height Falloff** so the dirt stays in the lower third of each object. Choose **Dry Soil** or **Oily Soot** as the grime color.
7. **Check the result.** Set the preview back to **Off** and orbit around the objects in Material Preview or Rendered mode.
8. **Bake.** Switch the render engine to Cycles, open **Bake**, choose the **Game Asset 2K** preset and click **Bake to Textures**. Patinel unwraps objects without UVs, bakes each map and creates a `_baked` material that uses the new images.

You now have a weathered, fully procedural setup in Blender and a ready texture set for any other tool.

---

## Panel reference

All controls live in **3D Viewport → N → Patinel**.

| Panel | What it controls |
| --- | --- |
| **Library** | Material collection, preview object, Open Library, favorites first |
| **Selected Material** | Apply target, mapping mode, keep UVs, make unique, Apply Material, Add Favorite |
| **Recent** | Last used materials for one-click reapply |
| **Surface** | Scale, hue shift, saturation, value, roughness, clear coat, bump, color variation, seed |
| **Mapping** | UV, Object or Box mapping, box blend, rotation, scale lock |
| **Mask Preview** | Off, Edge, Grime or Both, preview colors |
| **Edge Wear** | Width, amount, chip scale, chip contrast, breakup, bevel samples, exposed layer, exposed roughness, chip depth |
| **Height Grime** | Direction, falloff, power, amount, noise scale and detail, grime color, roughness boost, opacity |
| **Dust Layer** | Dust on top faces and amount |
| **Node Presets** | Preset list, Insert Preset, Wrap as Group, connect and frame options |
| **Bake** | Bake preset, selected only, separate objects, maps, resolution, margin, samples, format, output folder, name pattern |

### Bake presets

| Preset | Resolution | Maps |
| --- | --- | --- |
| Game Asset 2K | 2048 | Base Color, Roughness, Metallic, Normal |
| Hero Prop 4K | 4096 | Base Color, Roughness, Metallic, Normal, AO |
| Mobile 1K | 1024 | Base Color, Roughness, Normal |
| Masks Only | 2048 | Edge Mask, Grime Mask, AO |

---

## FAQ

**Do I need UVs to use the materials?**
No. Box (triplanar) and Object mapping work on any mesh. UVs are only needed for baking, and Patinel can create them automatically.

**Do the materials work in EEVEE?**
Yes, the materials and presets render in both Cycles and EEVEE. Edge wear uses a bevel-based mask that looks best in Cycles; in EEVEE you can bake the edge mask once and use it as an image.

**Can I edit the materials by hand?**
Yes. Patinel creates ordinary Blender node trees. Open the Shader Editor and change anything; the Surface panel keeps working as long as the main Patinel nodes are present.

**Will my .blend file depend on the add-on?**
No. Applied materials are regular node trees and stay in the file even if the add-on is disabled.

**Which normal map format does the bake use?**
OpenGL (Y+) by default, which is what Blender and many engines expect. A DirectX (Y-) option is available in the bake settings.

**Can I add my own materials to the library?**
Yes. Use **Save to My Materials** in the Selected Material panel. Patinel renders a thumbnail and stores the material in your personal library.

**Does the edge wear need a Bevel modifier?**
No, but a small bevel gives smoother, more natural chips. Very low poly objects with no bevel still get worn edges from the shader.

---

## How it works inside

- **Library.** Each library entry is a small node graph stored in a library .blend file together with a rendered thumbnail. When you apply a material, Patinel appends the node tree, connects a shared mapping block (UV, Object or Box) and exposes the main values in the Surface panel.
- **Edge Wear.** The edge mask compares the shading normal with a rounded normal from the Bevel shader node. The difference is strongest on sharp edges; it is scaled by width and amount, multiplied by a high-detail noise passed through a map range for chipping, then thresholded with a color ramp. The same mask drives base color, metallic, roughness and a small bump step.
- **Height Grime.** The grime mask uses the generated Z coordinate of each object, inverted and shaped with a power curve, then multiplied by noise. Because generated coordinates are per object, every object gets dirt at its own bottom edge, wherever it sits in the scene.
- **Node Presets.** Presets are node groups with a known interface. Inserting a preset finds the active Principled BSDF, connects the relevant sockets and optionally frames the new nodes.
- **Bake.** For each requested map, Patinel temporarily routes the matching socket into an Emission shader and runs a Cycles Emit bake into a new image; normals use a regular Normal bake. After baking, the original node links are restored and an image-based material copy is created.

---

## Compatibility and limits

- Blender 4.2 or later, installed as an extension from ZIP via Install from Disk.
- Windows x64.
- Materials and presets work in Cycles and EEVEE; baking requires Cycles.
- Bevel-based edge wear is calculated at render time, so very dense scenes render slightly slower with it enabled. Bake the edge mask for heavy scenes.
- Box mapping on very stretched objects may need a higher box blend value to hide seams.
- Bake resolution above 4K is possible but needs plenty of memory.

---

SEO keywords: blender procedural materials, blender pbr material library, blender edge wear shader, blender dirt mask, blender grime shader, bake procedural textures blender, blender bake to textures, blender shader node presets, blender material browser, blender weathering shader, blender extension materials, blender texture baking addon
