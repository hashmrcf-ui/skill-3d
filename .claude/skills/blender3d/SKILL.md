---
name: blender3d
description: Create, generate, and assemble 3D models in Blender. Covers procedural modeling via Python, AI generation (Hunyuan3D / Hyper3D), asset import (Sketchfab / PolyHaven), materials, lighting, and rendering. Triggers on "/blender3d", "/3d", "build a 3D model", "create in Blender", "model this in 3D", "make a 3D scene".
---

# Blender3D: Create 3D Models in Blender

## What This Does

Build 3D models and scenes in Blender from a text description. The skill picks the right approach based on what the user wants — procedural Python code for precise geometry, AI generation for organic/complex assets, or library imports for ready-made models. Handles the full pipeline: modeling, materials, lighting, camera, and render.

## When To Use

- `/blender3d [description]` or `/3d [description]`
- "build a 3D model of X"
- "create X in Blender"
- "model this in 3D"
- "make a 3D scene with X"
- "design X in Blender"

## Available Tools

The skill has access to these Blender MCP tools:

| Tool | Purpose |
|---|---|
| `execute_blender_code` | Run Python code directly in Blender — the main workhorse |
| `get_scene_info` | Read current scene state (objects, materials, lights) |
| `get_object_info` | Inspect a specific object (dimensions, location, materials) |
| `get_viewport_screenshot` | Capture the 3D viewport to verify progress visually |
| `generate_hunyuan3d_model` | AI-generate a model from text or image (Hunyuan3D) |
| `generate_hyper3d_model_via_text` | AI-generate a model from text (Hyper3D Rodin) |
| `generate_hyper3d_model_via_images` | AI-generate a model from reference images (Hyper3D Rodin) |
| `poll_hunyuan_job_status` | Check Hunyuan3D generation progress |
| `poll_rodin_job_status` | Check Hyper3D generation progress |
| `import_generated_asset` | Import a completed Hyper3D model into the scene |
| `import_generated_asset_hunyuan` | Import a completed Hunyuan3D model into the scene |
| `search_sketchfab_models` | Search Sketchfab for downloadable models |
| `get_sketchfab_model_preview` | Preview a Sketchfab model before downloading |
| `download_sketchfab_model` | Download and import a Sketchfab model |
| `search_polyhaven_assets` | Search PolyHaven for models, textures, HDRIs |
| `get_polyhaven_categories` | Browse PolyHaven asset categories |
| `download_polyhaven_asset` | Download a PolyHaven asset into Blender |
| `set_texture` | Apply a PolyHaven texture to an object |

## Process

### Step 1: Understand The Request

Parse what the user wants:
- **Subject** — what to model (chair, building, character, landscape, etc.)
- **Style** — realistic, stylized, low-poly, architectural, cartoon
- **Purpose** — visualization, game asset, animation, render, 3D print
- **Details** — dimensions, colors, materials, specific features

If the request is vague, ask 1-2 quick questions. Don't over-ask — make reasonable assumptions and show progress fast.

### Step 2: Pick The Approach

Choose based on what fits the subject best:

| Approach | When to use | Tools |
|---|---|---|
| **Procedural Python** | Geometric/architectural shapes, precise dimensions, parametric objects, furniture, buildings, mechanical parts | `execute_blender_code` |
| **AI Generation** | Organic forms, characters, animals, complex objects hard to code, artistic/sculpted pieces | `generate_hunyuan3d_model` or `generate_hyper3d_model_via_text` |
| **Library Import** | Need a realistic ready-made asset fast, common objects (trees, rocks, vehicles) | `search_sketchfab_models` + `download_sketchfab_model` |
| **Hybrid** | Complex scenes — code the layout, AI-generate hero pieces, import supporting assets | Mix of all |

**Default to procedural Python** when the shape can be described mathematically. It gives the most control and is instant.

**Use AI generation** when the user says "realistic", "organic", "sculpted", or when coding the shape would be impractical (a dragon, a human face, a tree trunk with bark detail).

**Use library import** when the user wants speed and says "grab a model of X" or "find me a X".

### Step 3: Scene Setup

Before building, always start with a clean foundation:

```python
import bpy

# Clear default scene
bpy.ops.object.select_all(action='SELECT')
bpy.ops.object.delete()

# Set units if architectural
bpy.context.scene.unit_settings.system = 'METRIC'
bpy.context.scene.unit_settings.length_unit = 'METERS'
```

Only clear the scene if starting fresh. If the user says "add X to the scene", keep existing objects.

### Step 4: Build The Model

#### Procedural Python Path

Break complex models into steps. Execute code in chunks — don't send 200 lines at once.

Order:
1. **Base geometry** — create meshes, set dimensions
2. **Modifiers** — subdivision, bevel, mirror, array, boolean
3. **Materials** — create and assign materials with proper nodes
4. **Positioning** — arrange objects in the scene

Material setup pattern:
```python
mat = bpy.data.materials.new(name="MaterialName")
mat.use_nodes = True
nodes = mat.node_tree.nodes
bsdf = nodes.get("Principled BSDF")
bsdf.inputs["Base Color"].default_value = (R, G, B, 1.0)
bsdf.inputs["Roughness"].default_value = 0.5
bsdf.inputs["Metallic"].default_value = 0.0
obj.data.materials.append(mat)
```

#### AI Generation Path

1. Check availability first:
   - Call `get_hunyuan3d_status` or `get_hyper3d_status`
   - If unavailable, fall back to the other service or procedural

2. Generate:
   - Text-only: `generate_hunyuan3d_model(text_prompt="...")` or `generate_hyper3d_model_via_text(text_prompt="...")`
   - With reference image: `generate_hunyuan3d_model(text_prompt="...", input_image_url="...")` or `generate_hyper3d_model_via_images(input_image_urls=[...])`

3. Poll until done:
   - Hunyuan: `poll_hunyuan_job_status(job_id="...")` — wait for status `"DONE"`
   - Hyper3D: `poll_rodin_job_status(subscription_key="...")` — wait for all `"Done"`

4. Import:
   - Hunyuan: `import_generated_asset_hunyuan(name="...", zip_file_url="...")`
   - Hyper3D: `import_generated_asset(name="...", task_uuid="...")`

5. Post-import: scale, position, and adjust materials as needed.

**Prompt writing for AI generation:**
- Write in English, be specific and visual
- Include material/surface descriptions: "glossy ceramic", "weathered wood", "brushed steel"
- Include scale context: "a small coffee cup", "a large oak tree"
- Avoid abstract concepts — describe what it looks like, not what it means

#### Library Import Path

1. Search: `search_sketchfab_models(query="...", downloadable=true, count=5)`
2. Preview the top result: `get_sketchfab_model_preview(uid="...")`
3. Show preview to user, confirm before downloading
4. Download: `download_sketchfab_model(uid="...", target_size=X)` — set target_size to real-world meters
5. For textures: search PolyHaven, download, apply with `set_texture`

### Step 5: Lighting & Environment

After the model is built, set up lighting unless the user only wants the model:

```python
# Three-point lighting setup
import bpy, mathutils

# Key light
bpy.ops.object.light_add(type='AREA', location=(4, -3, 5))
key = bpy.context.active_object
key.data.energy = 500
key.data.size = 2
key.name = "Key_Light"

# Fill light
bpy.ops.object.light_add(type='AREA', location=(-3, -2, 3))
fill = bpy.context.active_object
fill.data.energy = 200
fill.data.size = 3
fill.name = "Fill_Light"

# Rim light
bpy.ops.object.light_add(type='AREA', location=(0, 4, 4))
rim = bpy.context.active_object
rim.data.energy = 300
rim.data.size = 1
rim.name = "Rim_Light"
```

For outdoor/environment scenes, use an HDRI from PolyHaven:
1. `search_polyhaven_assets(asset_type="hdris", categories="outdoor")`
2. `download_polyhaven_asset(asset_id="...", asset_type="hdris", resolution="2k")`

### Step 6: Camera

```python
import bpy, math

bpy.ops.object.camera_add(location=(X, Y, Z))
cam = bpy.context.active_object
cam.name = "Camera"

# Point at subject
direction = mathutils.Vector((tx, ty, tz)) - cam.location
rot = direction.to_track_quat('-Z', 'Y')
cam.rotation_euler = rot.to_euler()

bpy.context.scene.camera = cam
```

### Step 7: Verify & Screenshot

After each major step, take a viewport screenshot to verify:

`get_viewport_screenshot(max_size=1000)`

Show the screenshot to the user. Ask if adjustments are needed before proceeding.

### Step 8: Render (if requested)

Only render when the user asks. Set up render settings:

```python
scene = bpy.context.scene
scene.render.engine = 'CYCLES'  # or 'BLENDER_EEVEE_NEXT'
scene.render.resolution_x = 1920
scene.render.resolution_y = 1080
scene.render.filepath = "//render_output"
scene.cycles.samples = 128

bpy.ops.render.render(write_still=True)
```

Use EEVEE for fast previews, Cycles for final quality.

## Rules

1. **Break code into chunks.** Never send more than 40-50 lines of Python in one `execute_blender_code` call. Build incrementally.
2. **Screenshot after each major step.** Don't build blind. Verify geometry, materials, and lighting visually.
3. **Real-world scale.** Use meters. A chair seat is ~0.45m high. A door is ~2.1m tall. A cup is ~0.1m. Don't guess — use real dimensions.
4. **Materials matter.** Never leave objects with default gray material unless specifically asked for a clay render. Always assign appropriate materials.
5. **Name everything.** Every object, material, and light gets a descriptive name. No "Cube.001" clutter.
6. **Don't clear the scene without asking** if there are existing objects the user might want to keep.
7. **AI generation costs time.** Warn the user that AI model generation takes 30-120 seconds. Poll patiently — don't spam the poll endpoint.
8. **Poll interval for AI generation:** wait 5-8 seconds between status checks. Don't hammer the API.
9. **Confirm before downloading** from Sketchfab — show the preview image first so the user can approve.
10. **Handle failures gracefully.** If Hunyuan3D is down, try Hyper3D. If both are down, fall back to procedural. If Sketchfab has no results, try PolyHaven. Always have a fallback path.

## What NOT To Do

- Don't dump 200 lines of Python in one go — chunk it
- Don't render without being asked — rendering is expensive
- Don't use AI generation for simple geometric shapes (cubes, cylinders, basic furniture) — Python is faster and more precise
- Don't import 20 Sketchfab models without user approval — each download takes time
- Don't skip the screenshot step — visual verification catches mistakes early
- Don't leave unnamed objects in the scene
- Don't assume HDRI or texture availability — search first, then download

## Example Workflows

### Simple object: `/3d a wooden desk`

```
1. execute_blender_code → clear scene, create desk top (box), 4 legs (cylinders)
2. execute_blender_code → add bevel modifier, set dimensions (1.2m x 0.6m x 0.75m)
3. execute_blender_code → create wood material (brown base color, roughness 0.7)
4. get_viewport_screenshot → verify shape
5. execute_blender_code → add lighting
6. get_viewport_screenshot → show final result
```

### Complex organic: `/3d a realistic dragon`

```
1. get_hunyuan3d_status → check availability
2. generate_hunyuan3d_model(text_prompt="a detailed fantasy dragon with scales, wings spread, sitting pose")
3. poll_hunyuan_job_status → wait for completion
4. import_generated_asset_hunyuan → bring into scene
5. execute_blender_code → scale and position
6. get_viewport_screenshot → verify
7. execute_blender_code → add dramatic lighting
8. get_viewport_screenshot → show final result
```

### Scene assembly: `/3d a cozy living room`

```
1. execute_blender_code → create room shell (floor, walls)
2. search_sketchfab_models(query="sofa modern") → find a sofa
3. get_sketchfab_model_preview → show preview, confirm
4. download_sketchfab_model → import sofa
5. execute_blender_code → create coffee table procedurally
6. search_polyhaven_assets(asset_type="textures", categories="wood") → find wood texture
7. download_polyhaven_asset + set_texture → apply to table
8. search_polyhaven_assets(asset_type="hdris", categories="interior") → environment lighting
9. download_polyhaven_asset → apply HDRI
10. get_viewport_screenshot → verify full scene
```
