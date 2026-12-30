# threejs.md — The AI Modeling Engine for Three.js

Version: MS-1 · Target: Three.js r160 or newer · Audience: any AI model

---

## 0. What this file is

This file turns Three.js into a 3D modeling engine that only an AI uses.

The AI does not click, drag or sculpt. The AI writes a **Model Spec (MS-1)**: a small JSON file that describes one 3D model. The engine compiles that JSON into a Three.js scene. The engine then checks the result against a fixed quality gate.

The goal is a model with craft that is hard for a human to match:

- Exact real-world dimensions.
- Exact symmetry, to 0.1 mm.
- Clean topology and consistent bevels.
- Correct PBR materials.
- Parts that touch, with no gaps and no floating shapes.
- Clean, semantic names.

"Better than a human" here means **precision and consistency**. It does not mean taste. Taste comes from the brief. Section 10 sets the quality bar. Section 11 makes the bar measurable.

---

## 1. The contract

Read this first. These rules are not optional.

| Rule | Rule text |
|---|---|
| C1 | For a model request, output one MS-1 JSON spec in one fenced `json` block. Add no text around it unless the user asks for an explanation. |
| C2 | Never use `Math.random()`. All variation comes from the integer `seed` in the spec. The same spec must always give the same model. |
| C3 | Units are meters. Y is up. The system is right-handed. The front of the model faces +Z. |
| C4 | The model sits on the ground plane: the lowest point is y = 0. The origin is the center of the footprint. |
| C5 | All ids are unique, lowercase `snake_case`, and name the part's purpose: `seat_panel`, `handle`, `left_leg`. Never `obj1`, `mesh_2`. |
| C6 | Use material names from the palette in section 7. Add a custom material only when no palette entry fits. |
| C7 | Put every hard-surface edge through the bevel rule in section 10. |
| C8 | Before you answer, run the gate in section 11. Fix every HARD failure. If you cannot run code, set `validation.status` to `"pending"` and say which checks you could not verify. |
| C9 | Do not hide a failed check. Report it. |
| C10 | Do not add parts the brief did not ask for. Detail must have a reason. |

---

## 2. Coordinate and scale law

| Item | Law | Tolerance |
|---|---|---|
| Unit | 1 unit = 1 meter | exact |
| Up axis | +Y | exact |
| Front axis | +Z (front camera looks from +Z toward the origin) | exact |
| Handedness | right-handed | exact |
| Ground | lowest vertex at y = 0 | ±0.001 m |
| Origin | bounding box center on X and Z is 0 | ±0.002 m |
| Size | real-world size from section 9, or the brief, or ±5% of the nearest class | ±2% when the brief gives a number |
| Rotation | degrees in the spec, radians in Three.js. The compiler converts. | exact |
| Position | meters, center of the part's bounding box | exact |

**Why ground at y = 0 and center at origin:** every model then drops into any scene, turntable or AR view without a fix-up. A model that floats or sits off-center fails the gate.

---

## 3. MS-1 spec format

### 3.1 Top level

```json
{
  "spec": "ms-1",
  "id": "oak_chair_01",
  "name": "Oak dining chair",
  "brief": "one-line summary of what this is",
  "seed": 1,
  "units": "m",
  "materials": {},
  "lights": { "preset": "studio" },
  "camera": { "preset": "product", "target": [0, 0.45, 0] },
  "tree": [],
  "lod": { "max_triangles": 20000, "chain": [1.0, 0.5, 0.2] },
  "validation": { "status": "pending" }
}
```

| Field | Type | Rule |
|---|---|---|
| `spec` | string | Always `"ms-1"` |
| `id` | string | Unique model id, `snake_case` |
| `name` | string | Short human-readable name |
| `brief` | string | One line. The reason the model exists. |
| `seed` | int | 1 to 2^31-1. Drives all noise and generators. |
| `units` | string | Always `"m"` |
| `materials` | object | Name → PBR material (section 7) |
| `lights` | object | Preset name plus optional overrides (section 8) |
| `camera` | object | Preset plus optional target (section 8) |
| `tree` | array | Nodes, depth-first (section 4) |
| `lod` | object | Triangle budget and LOD ratios |
| `validation` | object | Filled by the gate. The AI may set `"pending"`. |

### 3.2 Node

A node is one part. A node can hold children. A child inherits the parent's transform.

```json
{
  "id": "left_leg_front",
  "type": "box",
  "params": { "size": [0.035, 0.45, 0.035] },
  "transform": { "pos": [0.195, 0.225, 0.185], "rot": [0, 0, 0], "scale": [1, 1, 1] },
  "material": "oak_light",
  "mirror": { "axes": ["x", "z"] },
  "bevel": { "radius": 0.004, "segments": 3 },
  "shade": "auto",
  "tags": ["leg", "wood"],
  "children": []
}
```

| Field | Required | Rule |
|---|---|---|
| `id` | yes | Unique, semantic, `snake_case` |
| `type` | yes | Primitive, shape, or `group` (section 4) |
| `params` | for non-group | Geometry parameters for the type |
| `transform` | no | `pos` in meters, `rot` in degrees (XYZ order), `scale` unitless. Defaults: 0, 0, 1. |
| `material` | no | Name from `materials`. A group passes it to children that have none. |
| `mirror` | no | `{ "axes": ["x", "z"] }`. Copies the node and its subtree across those planes. X applies first. |
| `array` | no | `{ "axis": "x", "count": 3, "spacing": 0.1, "centered": true }` or `{ "mode": "radial", "axis": "y", "count": 8, "center": [0, 0] }` |
| `deform` | no | `{ "twist_deg": 0, "taper": {"axis": "y", "top": 0.94}, "bend": {"axis": "x", "deg": 0}, "noise": {"amp": 0.002, "freq": 8} }` |
| `boolean` | no | `{ "op": "union\|subtract\|intersect", "target": "other_node_id" }`. Inputs must be closed solids. |
| `bevel` | no | `{ "radius": 0.003, "segments": 3 }`. Applies to hard edges after booleans. |
| `shade` | no | `"auto"` (default, smooth above 40°), `"smooth"`, `"flat"` |
| `tags` | no | Words for search and LOD rules |
| `children` | no | Child nodes |

**No hidden state.** Every value in the spec is a literal number or a string. No expressions, no external files. The spec is the whole model.

---

## 4. Node types

### 4.1 Primitives and shapes

| `type` | `params` | Three.js geometry |
|---|---|---|
| `box` | `size: [x,y,z]` | `BoxGeometry` |
| `rounded_box` | `size`, `radius`, `segments` | `RoundedBoxGeometry` (addon) |
| `sphere` | `radius`, `width_segments`, `height_segments` | `SphereGeometry` |
| `cylinder` | `radius_top`, `radius_bottom`, `height`, `radial_segments`, `open` | `CylinderGeometry` |
| `cone` | `radius`, `height`, `radial_segments` | `ConeGeometry` |
| `capsule` | `radius`, `length`, `cap_segments` | `CapsuleGeometry` |
| `torus` | `radius`, `tube`, `radial_segments`, `tubular_segments`, `arc_deg` | `TorusGeometry` |
| `disc` | `radius`, `segments` | `CircleGeometry` |
| `plane` | `width`, `height`, `width_segments`, `height_segments`, `double_sided` | `PlaneGeometry` |
| `lathe` | `points: [[r, y], ...]`, `segments`, `phi_deg` | `LatheGeometry`. A closed profile gives a solid of revolution. |
| `extrude` | `shape`, `depth`, `steps`, `bevel: {size, thickness, segments}`, `center` | `ExtrudeGeometry` |
| `tube` | `points: [[x,y,z], ...]`, `curve: "catmullrom"\|"polyline"`, `radius`, `radial_segments`, `tubular_segments`, `caps` | `TubeGeometry` + `CatmullRomCurve3` |
| `generator` | `generator` name plus its params (section 4.3) | Custom function, seeded |
| `group` | none | `Group`. Use for a named assembly. |

### 4.2 Extrude shape objects

| Shape | Fields | Notes |
|---|---|---|
| `polygon` | `points: [[x, y], ...]`, `holes: [[[x,y], ...]]` | Counter-clockwise outline, clockwise holes |
| `rounded_rect` | `w`, `h`, `r` | `r` ≤ half of the smaller side |
| `star` | `points`, `outer`, `inner` | `outer` and `inner` are radii |
| `gear` | `teeth`, `pitch_radius`, `tooth_depth`, `bore_radius` | One closed outline |

### 4.3 Built-in generators

Generators are seeded by the spec `seed`. They return geometry only. They must be deterministic.

| Generator | Main params | Use |
|---|---|---|
| `branch_tree` | `height`, `trunk_radius`, `levels`, `branch_angle_deg`, `length_falloff`, `radius_falloff`, `fork`, `materials: {branch, tip}` | Trees, bushes, roots, coral |
| `rock` | `size: [x,y,z]`, `octaves`, `roughness`, `facets`, `seed_offset` | Boulders, stones, rubble |
| `stairs` | `width`, `step_count`, `riser`, `tread`, `nosing`, `material_step` | Stairs and steps |
| `fence` | `length`, `post_spacing`, `post_size`, `rail_count`, `rail_size`, `height` | Fences, railings, palisades |
| `window_grid` | `width`, `height`, `cols`, `rows`, `frame`, `depth`, `sill` | Windows, mullions, facade grids |
| `scatter` | `count`, `region: {x, z, radius}`, `surface_y`, `jitter`, `scale_range`, `rot_y_range`, `child: node` | Grass, pebbles, leaves, debris around one part |

A generator that adds material regions must name them in `params.materials`. The compiler maps them to the top-level `materials` table.

---

## 5. Modifier order (fixed)

The compiler applies node operations in this order. This order is fixed so that the result is predictable.

1. **Geometry**: build from `type` and `params`, in local space.
2. **Shade**: set flat, smooth, or auto (40° threshold).
3. **Mirror**: copy across each listed axis, X first. Flip the winding when an odd number of axes flip.
4. **Array**: copy along a line or around an axis. Copies keep the modifier state of the source.
5. **Deform**: taper, bend, twist, then seeded noise. Deform acts on vertices after copies.
6. **Boolean**: union, subtract, or intersect with the named node. The named node is removed unless it has other users. Inputs must be closed solids.
7. **Bevel**: round every edge sharper than 30° by `radius`, with `segments` segments. Skip edges shorter than `2 × radius`.
8. **Merge**: merge geometry per material inside a group to cut draw calls. Keep the named group nodes for lookup.

**Do not fake one modifier with another.** Use mirror for symmetry. Use array for repeats. Use boolean only when shapes must fuse or cut.

---

## 6. Naming and part hierarchy

| Level | Pattern | Example |
|---|---|---|
| Assembly | `<part>_<purpose>` | `backrest_assembly` |
| Left/right | `left_`, `right_` | `left_front_leg` |
| Front/back | `front_`, `back_` | `front_panel` |
| Numbered set | `_01`, `_02` | `drawer_01`, `drawer_02` |
| Detail | `<part>_<detail>` | `handle_screw`, `rim_bevel` |

Rules:

- Put the function in the name, not the primitive. Use `seat_panel`, not `box_3`.
- Use one `group` per function: seat, frame, backrest, drawers, handle, lens.
- A part that moves or opens gets its own group, with its pivot at the hinge or joint.
- Tags list material and category: `["leg", "wood", "structural"]`.

---

## 7. Materials

### 7.1 PBR model

Use MeshStandardMaterial by default, MeshPhysicalMaterial for glass, clearcoat and sheen. Values follow real surfaces.

| Field | Range | Meaning |
|---|---|---|
| `color` | hex | Base color in sRGB |
| `metalness` | 0 to 1 | 1 for bare metal, 0 for non-metal |
| `roughness` | 0 to 1 | 0.05 mirror-like, 0.95 matte |
| `clearcoat`, `clearcoat_roughness` | 0 to 1 | Physical only. Varnish, glaze, car paint. |
| `transmission`, `ior`, `thickness` | 0 to 1, 1 to 2.5, meters | Physical only. Glass and liquids. |
| `emissive`, `emissive_intensity` | hex, 0 to 20 | Lights and screens |
| `opacity` | 0 to 1 | With `transparent: true` |
| `side` | `"front"\|"back"\|"double"` | `double` only for open sheets |

### 7.2 Palette

| Name | Color | Metalness | Roughness | Extra |
|---|---|---|---|---|
| `aluminum` | `#b9bcc2` | 1.0 | 0.32 | |
| `aluminum_anodized_black` | `#1d1e21` | 0.9 | 0.38 | |
| `steel_brushed` | `#9aa0a6` | 1.0 | 0.42 | |
| `steel_polished` | `#c8ccd0` | 1.0 | 0.08 | |
| `cast_iron` | `#3b3d40` | 0.85 | 0.62 | |
| `brass` | `#c9a24a` | 1.0 | 0.28 | |
| `copper` | `#c47a52` | 1.0 | 0.3 | |
| `gold` | `#e3b341` | 1.0 | 0.16 | |
| `plastic_matte` | `#d9d6cf` | 0.0 | 0.62 | |
| `plastic_gloss` | `#e8e6e1` | 0.0 | 0.18 | `clearcoat: 0.4` |
| `rubber_black` | `#18191b` | 0.0 | 0.9 | |
| `carbon_fiber` | `#1c1d20` | 0.15 | 0.5 | |
| `glass_clear` | `#ffffff` | 0.0 | 0.04 | `transmission: 0.95, ior: 1.5, thickness: 0.006` |
| `glass_frosted` | `#e9f1f2` | 0.0 | 0.35 | `transmission: 0.85, ior: 1.5` |
| `ceramic_glaze` | `#f2efe9` | 0.0 | 0.16 | `clearcoat: 0.7` |
| `terracotta` | `#b5623c` | 0.0 | 0.82 | |
| `concrete` | `#9c9a95` | 0.0 | 0.9 | |
| `plaster_white` | `#f1efe9` | 0.0 | 0.88 | |
| `brick_red` | `#9a4b3a` | 0.0 | 0.86 | |
| `oak_light` | `#c9a271` | 0.0 | 0.58 | |
| `walnut` | `#6f4a2e` | 0.0 | 0.5 | |
| `pine` | `#d9b98a` | 0.0 | 0.62 | |
| `leather_brown` | `#6d4529` | 0.0 | 0.55 | `clearcoat: 0.15` |
| `fabric_linen` | `#d8cfbf` | 0.0 | 0.92 | |
| `paper_white` | `#f4f2ec` | 0.0 | 0.85 | |
| `bark` | `#5b4634` | 0.0 | 0.92 | |
| `foliage_green` | `#4c7a3a` | 0.0 | 0.78 | |
| `soil` | `#4a3a2c` | 0.0 | 0.95 | |
| `emissive_warm` | `#ffd9a0` | 0.0 | 0.4 | `emissive: #ffd9a0, emissive_intensity: 6` |
| `emissive_cyan` | `#00e5ff` | 0.0 | 0.4 | `emissive: #00e5ff, emissive_intensity: 5` |

Rules:

- Metals get `metalness: 1`. Non-metals get `0`. Do not use values like 0.5 for "shiny plastic".
- Roughness follows the surface: rubber and brick above 0.8, polished metal below 0.15, wood 0.45 to 0.65.
- Change base color only when the material changes. Do not use color to fake a shadow.
- One object has at most 4 materials. More than 4 means the part split is wrong.

---

## 8. Scene presets

### 8.1 Lights

| Preset | Setup | Use |
|---|---|---|
| `studio` | Key `#fff4e6`, intensity 3.0, from (-1.2, 1.6, 1.6); fill `#dbe7ff`, 1.0, from (1.6, 0.8, 0.6); rim `#ffffff`, 1.5, from (0.4, 1.2, -1.8); env `RoomEnvironment`, 0.6 | Default for product and hard surface |
| `product` | Soft key from (-0.8, 1.4, 1.8), intensity 2.4; fill 0.7; top strip 1.2; env 0.8 | Single object on a clean background |
| `outdoor_day` | Sun `#fff1dc`, intensity 4.0, direction from (1, 2, 1); sky env `Sky` or a light blue hemisphere, 0.7 | Architecture, vehicles, nature |
| `sunset` | Sun `#ff9a5a`, intensity 3.2, low angle from (-1, 0.35, 0.8); hemisphere warm/cool 0.5 | Mood shots |
| `night` | Cool key `#8fb4ff`, 1.2; warm practical `emissive_warm` points; env 0.06 | Screens, lamps, interiors at night |

Light positions are given as directions from the origin, in units of model radius. Shadow maps: 2048 for the key light only, `PCFSoftShadowMap`, bias -0.0005, normalBias 0.02.

### 8.2 Camera

| Preset | FOV | Direction from target | Padding |
|---|---|---|---|
| `product` | 30 | (1, 0.55, 1.4) | 1.18 |
| `hero` | 35 | (0.75, 0.35, 1.0) | 1.25 |
| `front` | 30 | (0, 0.15, 1) | 1.15 |
| `side` | 30 | (1, 0.15, 0) | 1.15 |
| `top` | 30 | (0, 1, 0.001) | 1.1 |
| `iso` | 45 | (1, 1, 1) | 1.2 |
| `macro` | 40 | (0.6, 0.3, 1) | 1.05, target on the detail |

Auto-frame rule: fit the bounding sphere. `distance = radius / sin(fov / 2) × padding`. The camera is always inside the near/far range: near = distance / 100, far = distance × 100. Attach `OrbitControls` with damping and a target at the model's bounding box center.

### 8.3 Renderer

- `antialias: true`, `ACESFilmicToneMapping`, `toneMappingExposure: 1.0`.
- `outputColorSpace = THREE.SRGBColorSpace`.
- Background: neutral `#e9e9ec` for studio and product, sky for outdoor.
- A ground plane is optional. A contact shadow under the model is on by default.

---

## 9. Real-world dimension library

Use these numbers. If the brief gives a size, use the brief. If the brief gives no size, use the class midpoint.

### 9.1 Tabletop and small objects

| Object | Size (m) |
|---|---|
| Mug | D 0.082, H 0.095, handle gap 0.030, wall 0.004 |
| Plate | D 0.270, H 0.025 |
| Bowl | D 0.150, H 0.065, wall 0.005 |
| Wine glass | H 0.200, bowl D 0.065, stem D 0.008 |
| Bottle 750 ml | D 0.075, H 0.300, neck D 0.029 |
| Book (hardcover) | 0.152 × 0.229 × 0.025 |
| Pen | L 0.140, D 0.010 |
| Fork | L 0.190 |
| Smartphone | 0.071 × 0.147 × 0.008 |
| Laptop 14" | 0.320 × 0.220 × 0.015 open H 0.220 |
| Headphones | band 0.180, cup D 0.080 |
| Desk lamp | base D 0.160, H 0.450 |

### 9.2 Furniture

| Object | Size (m) |
|---|---|
| Chair | seat 0.45 × 0.45 at H 0.45, back top 0.87, leg 0.035 square |
| Stool | seat D 0.35, H 0.45 |
| Dining table | 0.900 – 1.800 × 0.900, H 0.750, top 0.030 |
| Desk | 1.200 – 1.600 × 0.700, H 0.730 |
| Sofa 3-seat | 2.100 × 0.900, seat H 0.42, back H 0.80, arm H 0.62 |
| Bed double | 1.500 × 2.000, mattress H 0.50, headboard H 1.00 |
| Bookshelf | 0.800 × 0.300 × 1.800, shelf 0.022 |
| Wardrobe | 1.000 × 0.600 × 2.000 |
| Coffee table | 1.000 × 0.550 × 0.420 |
| Rug | 2.000 × 3.000, thick 0.012 |
| Door (interior) | 0.800 × 2.000 × 0.040 |

### 9.3 Architecture

| Object | Size (m) |
|---|---|
| Ceiling height | 2.500 – 2.800 |
| Stair riser / tread | 0.180 / 0.280 |
| Railing height | 1.000 – 1.100 |
| Window sill height | 0.900 |
| Brick | 0.215 × 0.065 × 0.1025 |
| Floor tile | 0.300 or 0.600 square |
| Countertop | H 0.900, D 0.600 |
| Garage door | 2.400 × 2.100 |

### 9.4 Vehicles and machines

| Object | Size (m) |
|---|---|
| Car (sedan) | 4.500 × 1.800 × 1.450, wheelbase 2.700, wheel D 0.650 |
| Small car | 3.800 × 1.700 × 1.500 |
| Bicycle | L 1.700, H 1.000, wheel D 0.680 |
| Quadcopter (mini) | span 0.390, body 0.130 × 0.170, prop D 0.150 |
| Shipping container 20 ft | 6.060 × 2.440 × 2.590 |

### 9.5 Characters (adult, 1.75 m)

| Part | Size (m) |
|---|---|
| Total height | 1.750 |
| Head | H 0.230, W 0.150, D 0.190 |
| Eye height | 1.630 |
| Shoulder width | 0.460 |
| Upper arm / forearm / hand | 0.300 / 0.260 / 0.190 |
| Leg (hip to floor) | 0.900, thigh 0.450, shin 0.400 |
| Foot | L 0.265, W 0.095 |

### 9.6 Nature

| Object | Size (m) |
|---|---|
| Oak (mature) | H 15 – 20, crown D 12, trunk D 0.8 |
| Young tree | H 5 – 7, trunk D 0.15 |
| Leaf | L 0.080 – 0.120 |
| Apple | D 0.075 – 0.085 |
| Boulder | 0.4 – 1.2 |
| Grass blade | H 0.050 – 0.100, W 0.004 |

---

## 10. The quality bar: "better than human"

A human makes 3D models with hands, tools and time. An AI must win on the things a hand is bad at, and must not lose on the things a hand is good at.

| # | Rule | What it means in the spec |
|---|---|---|
| B1 | **True scale** | Numbers come from section 9 or the brief. Never guess a size. |
| B2 | **Exact symmetry** | Use `mirror` for symmetric parts. Do not copy positions by hand. |
| B3 | **Bevel discipline** | Every hard edge has a bevel, radius 1 mm to 8 mm (or 1% to 3% of the smallest part dimension), same radius within one family. Segments: 2 for small radii, 3 to 4 for large. |
| B4 | **Silhouette first** | The model must read as 3 clear shapes from 64 px. If it does not, simplify the big forms before adding small detail. |
| B5 | **No dead boxes** | Real parts taper. Legs taper 3% to 6%. Walls draft 1° to 2°. Add `taper` or use `rounded_box`. |
| B6 | **Contact** | Parts touch or overlap by at least 2 mm. No visible gaps. No part floats above another. |
| B7 | **Wall thickness** | No zero-thickness sheets. Hard surface: 1.2 mm minimum. Real glass: 3 mm to 6 mm. |
| B8 | **Material truth** | Metal is metal. Roughness matches the real surface. Glass transmits. Lights emit. |
| B9 | **Detail has a reason** | A screw exists if the part is serviceable. A seam exists if the shell is molded. No noise for its own sake. |
| B10 | **One edge language** | Pick one radius family (for example 0.003 / 0.006 / 0.012) and use it across the whole model. No random chamfers. |
| B11 | **LOD chain** | Build a full LOD, a half LOD and a quarter LOD with the same silhouette. Cut small bevels and hidden faces first. |
| B12 | **Taste from the brief** | Style words map to geometry, see the table below. |

### 10.1 Style words to geometry

| Style word | Geometry rules |
|---|---|
| Minimal | Few parts. Large radii (3 mm to 8 mm). No visible fasteners. 2 to 3 materials. |
| Industrial | Exposed fasteners. 1 mm chamfers. Matte metal. Painted steel. Visible seams. |
| Luxury | Continuous curvature. Gloss or clearcoat. Metal accents. 4 materials maximum. |
| Organic | Taper, bend, smooth shading. `branch_tree` or `rock` generators. No sharp corners. |
| Technical | Thin walls, ribs, vents, precise 1 mm bevels, labels as separate parts. |
| Toy | Oversize radii (10 mm+), 3 to 5 bright materials, no sharp tips. |
| Retro | Rounded boxes, chrome, warm plastic, big buttons. |

**What the engine cannot do:** taste, a new design idea, engineering stress checks, physics, print support checks, or font and SVG licenses. Do not claim these. Report them to the user.

---

## 11. The quality gate

Run all 15 checks. HARD checks must pass. SOFT checks must be reported.

| # | Check | Rule | Fail when | Level |
|---|---|---|---|---|
| G1 | Finite | Every vertex and transform is a finite number | Any NaN or Inf | HARD |
| G2 | Grounded | `minY` of the bounding box = 0 | Outside ±0.001 m | HARD |
| G3 | Origin | Bounding box center on X and Z = 0 | Outside ±0.002 m | HARD |
| G4 | Scale | Matches section 9, the brief, or the class | Outside ±5%, or ±2% with a brief number | HARD |
| G5 | Normals | Faces point outward. No zero-area triangles | Inverted face or area < 1e-10 m² | HARD |
| G6 | Closed solids | Boolean inputs and printable parts are watertight | Open edge in a solid | HARD |
| G7 | Bevels | Every hard edge has a bevel in the allowed range | Sharp edge, or radius outside 0.001 – 0.008 m on hard surface | HARD |
| G8 | Symmetry | Mirrored parts match their twin | Difference > 0.0001 m | HARD |
| G9 | Budget | Triangles ≤ `lod.max_triangles` | Over budget | HARD |
| G10 | Materials | Names exist in the table. Values in range | Unknown name or out-of-range value | HARD |
| G11 | Naming | Unique ids, `snake_case`, no empty id | Duplicate or bad pattern | HARD |
| G12 | Overlap | No coplanar faces from different parts | Coplanar overlap > 1 cm² | SOFT |
| G13 | Framing | Model fits the camera with the preset padding | Model clipped or smaller than 50% of the frame | SOFT |
| G14 | Determinism | Same spec and seed give the same vertex hash | Different hash | HARD |
| G15 | Gaps | Child parts touch or overlap by ≥ 2 mm | Visible gap or floating part | HARD |

### 11.1 Validation block

The engine writes results into the spec:

```json
{
  "validation": {
    "status": "pass",
    "triangles": 0,
    "draw_calls": 0,
    "bbox_m": [0, 0, 0],
    "checks": { "G1": "pass", "G2": "pass" }
  }
}
```

| Status | Meaning |
|---|---|
| `pending` | The AI could not run code. The checks are unverified. |
| `pass` | All HARD checks pass. SOFT warnings are listed. |
| `warn` | All HARD checks pass. At least one SOFT check fails. |
| `fail` | At least one HARD check fails. The model must not ship. |

### 11.2 Repair loop

1. Read the gate report. Fix the first failed check in this order: G1–G4 (placement and scale), then G5–G6 (geometry health), then G7 and G12 (bevels and overlap), then G8 and G15 (symmetry and contact), then G9 (budget), then G10–G11 (materials and names), then SOFT checks.
2. Change one cause per pass. Do not raise a tolerance to pass a check.
3. Run the gate again. Stop after 3 passes.
4. If a HARD check still fails, set `"status": "fail"` and tell the user which check failed and why. Do not send the model as done.

---

## 12. Builder workflow: brief to spec

Follow these steps for every model.

1. **Read the brief.** List the object, its function, its style words, its size (if given), and its must-have parts.
2. **Pick the class.** Find the nearest row in section 9. Note the real dimensions. If the brief conflicts with the library, the brief wins.
3. **Block the silhouette.** Choose 3 to 6 big shapes that read from far away. Write them first in `tree`.
4. **Split by function.** Make one `group` per function: seat, frame, backrest. Put the pivot at the joint for moving parts.
5. **Set placement.** Ground the model at y = 0. Center the footprint at x = 0, z = 0. Check G2 and G3 by arithmetic.
6. **Add repeat and symmetry.** Use `mirror` for left/right and for four corners. Use `array` for slats, spokes, teeth.
7. **Add detail with reason.** Fasteners, seams, chamfers, labels. Each detail takes one material or one bevel.
8. **Apply the edge language.** Pick a radius family. Apply bevels.
9. **Set materials.** Use palette names. Check the material count is 4 or less per object.
10. **Set scene.** Pick the light and camera preset for the object's use.
11. **Set the budget.** Estimate triangles: `lod.max_triangles = 4 × (the number of visible parts) × 2000`, then round up to the next 5000. Add the LOD chain.
12. **Run the gate.** Fix failures. Output the spec.

### 12.1 Triangle budget guide

| Class | Full LOD triangles | Example |
|---|---|---|
| Hero product | 20,000 – 60,000 | Drone, headphones, lamp |
| Furniture | 8,000 – 25,000 | Chair, table, shelf |
| Small prop | 3,000 – 10,000 | Mug, book, pen |
| Architecture piece | 15,000 – 80,000 | Door, window, stair |
| Tree | 10,000 – 40,000 | One mature tree |
| Rock | 1,500 – 8,000 | One boulder |

Half LOD: remove bevels below 4 mm and small fasteners. Quarter LOD: plain boxes and cylinders that keep the silhouette.

---

## 13. Reference pipeline (how the engine compiles a spec)

This section defines the engine. A runtime that implements it compiles any MS-1 spec to Three.js. Any AI can write that runtime in one file.

### 13.1 Steps

```js
// compile(spec) -> { root, report }
// 1. Defaults: transform {pos:[0,0,0], rot:[0,0,0], scale:[1,1,1]}, shade "auto".
// 2. Materials: build THREE.MeshStandardMaterial / MeshPhysicalMaterial from spec.materials.
// 3. Build nodes depth-first: geometry from type table, apply local transform, push
//    children into the parent group. Group material passes down to children without one.
// 4. Per node, apply modifiers in the fixed order of section 5.
// 5. Merge geometry per material inside each group that has several children with the
//    same material. Keep group nodes in a Map by id for lookup.
// 6. Add lights from the preset, environment map, tone mapping, camera auto-frame,
//    OrbitControls.
// 7. Run the gate (section 11). Return the report.
// 8. Export: GLTFExporter with { binary: true }, file name "<id>.glb".
```

### 13.2 Key code points

```js
// Units: the spec is already in meters. Do not scale anywhere else.
const deg = THREE.MathUtils.degToRad;
node.rotation.set(deg(rx), deg(ry), deg(rz), "XYZ");

// Auto-frame (section 8.2)
const box = new THREE.Box3().setFromObject(root);
const sphere = box.getBoundingSphere(new THREE.Sphere());
const halfFov = deg(camera.fov) / 2;
const dist = (sphere.radius / Math.sin(halfFov)) * padding;
camera.position.copy(sphere.center).add(dir.clone().normalize().multiplyScalar(dist));
camera.near = dist / 100;
camera.far = dist * 100;
camera.lookAt(sphere.center);

// Renderer (section 8.3)
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.0;
renderer.outputColorSpace = THREE.SRGBColorSpace;
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;

// Seeded randomness (rule C2)
function mulberry32(seed) {
  let a = seed >>> 0;
  return () => {
    a |= 0; a = (a + 0x6D2B79F5) | 0;
    let t = Math.imul(a ^ (a >>> 15), 1 | a);
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}
```

### 13.3 Libraries

| Need | Use |
|---|---|
| Rounded boxes | `RoundedBoxGeometry` from `three/addons/geometries/RoundedBoxGeometry.js` |
| Bevel on hard edges | `BevelModifier` from `three/addons/modifiers/BevelModifier.js` (or a bevel pass in the compiler) |
| Boolean solids | `three-bvh-csg` (preferred) or `three-csg-ts` |
| Merge | `mergeGeometries` from `three/addons/utils/BufferGeometryUtils.js` |
| Environment | `RoomEnvironment` from `three/addons/environments/RoomEnvironment.js` |
| Controls | `OrbitControls` from `three/addons/controls/OrbitControls.js` |
| Export | `GLTFExporter` from `three/addons/exporters/GLTFExporter.js` |

---

## 14. Examples

Each example is a complete, valid MS-1 spec. Use them as few-shot patterns.

### 14.1 Mug (lathe, product preset)

```json
{
  "spec": "ms-1",
  "id": "mug_ceramic_01",
  "name": "Ceramic mug",
  "brief": "A glazed ceramic mug, 82 mm wide, 95 mm tall, with a side handle.",
  "seed": 1,
  "units": "m",
  "materials": {
    "ceramic_glaze": { "color": "#f2efe9", "roughness": 0.16, "metalness": 0.0, "clearcoat": 0.7 }
  },
  "lights": { "preset": "product" },
  "camera": { "preset": "product", "target": [0, 0.048, 0] },
  "tree": [
    {
      "id": "mug_body",
      "type": "lathe",
      "params": {
        "segments": 64,
        "points": [
          [0.000, 0.000], [0.036, 0.000], [0.040, 0.004], [0.041, 0.012],
          [0.041, 0.088], [0.041, 0.095], [0.038, 0.095], [0.037, 0.088],
          [0.037, 0.020], [0.034, 0.016], [0.000, 0.016]
        ]
      },
      "material": "ceramic_glaze"
    },
    {
      "id": "mug_handle",
      "type": "tube",
      "params": {
        "curve": "catmullrom",
        "radius": 0.0055,
        "radial_segments": 16,
        "tubular_segments": 48,
        "caps": true,
        "points": [
          [0.040, 0.080, 0.0], [0.060, 0.082, 0.0], [0.074, 0.068, 0.0],
          [0.076, 0.050, 0.0], [0.074, 0.032, 0.0], [0.060, 0.018, 0.0],
          [0.040, 0.022, 0.0]
        ]
      },
      "material": "ceramic_glaze"
    }
  ],
  "lod": { "max_triangles": 6000, "chain": [1.0, 0.5, 0.25] },
  "validation": { "status": "pending" }
}
```

### 14.2 Chair (mirror, bevel, joints)

```json
{
  "spec": "ms-1",
  "id": "oak_chair_01",
  "name": "Oak dining chair",
  "brief": "An oak dining chair with a steel frame. Seat 450 mm, back top 870 mm.",
  "seed": 1,
  "units": "m",
  "materials": {
    "oak_light": { "color": "#c9a271", "roughness": 0.58, "metalness": 0.0 },
    "steel_black": { "color": "#1d1e21", "roughness": 0.38, "metalness": 0.9 }
  },
  "lights": { "preset": "studio" },
  "camera": { "preset": "product", "target": [0, 0.44, 0] },
  "tree": [
    {
      "id": "seat_panel",
      "type": "box",
      "params": { "size": [0.460, 0.040, 0.440] },
      "transform": { "pos": [0, 0.430, 0] },
      "material": "oak_light",
      "bevel": { "radius": 0.006, "segments": 3 }
    },
    {
      "id": "leg_front",
      "type": "box",
      "params": { "size": [0.035, 0.450, 0.035] },
      "transform": { "pos": [0.195, 0.225, 0.185] },
      "material": "steel_black",
      "mirror": { "axes": ["x", "z"] },
      "bevel": { "radius": 0.004, "segments": 2 }
    },
    {
      "id": "back_post",
      "type": "box",
      "params": { "size": [0.030, 0.440, 0.030] },
      "transform": { "pos": [0.190, 0.630, -0.190] },
      "material": "steel_black",
      "mirror": { "axes": ["x"] },
      "bevel": { "radius": 0.004, "segments": 2 }
    },
    {
      "id": "back_panel",
      "type": "box",
      "params": { "size": [0.440, 0.200, 0.024] },
      "transform": { "pos": [0, 0.750, -0.190] },
      "material": "oak_light",
      "bevel": { "radius": 0.006, "segments": 3 }
    },
    {
      "id": "seat_rail",
      "type": "box",
      "params": { "size": [0.030, 0.060, 0.400] },
      "transform": { "pos": [0.165, 0.385, 0] },
      "material": "steel_black",
      "mirror": { "axes": ["x"] },
      "bevel": { "radius": 0.003, "segments": 2 }
    }
  ],
  "lod": { "max_triangles": 12000, "chain": [1.0, 0.5, 0.2] },
  "validation": { "status": "pending" }
}
```

### 14.3 Drone (group, mirror, nested children, emissive)

```json
{
  "spec": "ms-1",
  "id": "drone_quad_01",
  "name": "Mini quadcopter",
  "brief": "A mini quadcopter drone with four arms, four rotors, a canopy, a front camera and landing skids.",
  "seed": 1,
  "units": "m",
  "materials": {
    "carbon_fiber": { "color": "#1c1d20", "roughness": 0.5, "metalness": 0.15 },
    "plastic_matte": { "color": "#3a3d42", "roughness": 0.62, "metalness": 0.0 },
    "aluminum": { "color": "#b9bcc2", "roughness": 0.32, "metalness": 1.0 },
    "rubber_black": { "color": "#18191b", "roughness": 0.9, "metalness": 0.0 },
    "emissive_cyan": { "color": "#00e5ff", "roughness": 0.4, "metalness": 0.0, "emissive": "#00e5ff", "emissive_intensity": 5 }
  },
  "lights": { "preset": "studio" },
  "camera": { "preset": "hero", "target": [0, 0.06, 0] },
  "tree": [
    {
      "id": "frame_assembly",
      "type": "group",
      "children": [
        {
          "id": "body_shell",
          "type": "rounded_box",
          "params": { "size": [0.130, 0.032, 0.170], "radius": 0.008, "segments": 4 },
          "transform": { "pos": [0, 0.060, 0] },
          "material": "carbon_fiber"
        },
        {
          "id": "canopy",
          "type": "rounded_box",
          "params": { "size": [0.090, 0.020, 0.100], "radius": 0.007, "segments": 4 },
          "transform": { "pos": [0, 0.083, 0.010] },
          "material": "plastic_matte"
        },
        {
          "id": "front_camera",
          "type": "sphere",
          "params": { "radius": 0.012, "width_segments": 24, "height_segments": 16 },
          "transform": { "pos": [0, 0.042, 0.075] },
          "material": "plastic_matte"
        },
        {
          "id": "status_light",
          "type": "box",
          "params": { "size": [0.050, 0.004, 0.004] },
          "transform": { "pos": [0, 0.060, 0.086] },
          "material": "emissive_cyan",
          "bevel": { "radius": 0.0015, "segments": 2 }
        },
        {
          "id": "skid",
          "type": "box",
          "params": { "size": [0.012, 0.044, 0.120] },
          "transform": { "pos": [0.040, 0.022, 0] },
          "material": "rubber_black",
          "mirror": { "axes": ["x"] },
          "bevel": { "radius": 0.003, "segments": 2 }
        },
        {
          "id": "arm_assembly",
          "type": "group",
          "transform": { "pos": [0.050, 0.060, 0.050], "rot": [0, 45, 0] },
          "mirror": { "axes": ["x", "z"] },
          "children": [
            {
              "id": "arm_bar",
              "type": "box",
              "params": { "size": [0.014, 0.008, 0.130] },
              "transform": { "pos": [0, 0, 0.055] },
              "material": "carbon_fiber",
              "bevel": { "radius": 0.002, "segments": 2 }
            },
            {
              "id": "motor",
              "type": "cylinder",
              "params": { "radius_top": 0.014, "radius_bottom": 0.014, "height": 0.026, "radial_segments": 24 },
              "transform": { "pos": [0, 0.012, 0.115] },
              "material": "aluminum"
            },
            {
              "id": "rotor_assembly",
              "type": "group",
              "transform": { "pos": [0, 0.032, 0.115], "rot": [0, 30, 0] },
              "children": [
                {
                  "id": "rotor_hub",
                  "type": "cylinder",
                  "params": { "radius_top": 0.010, "radius_bottom": 0.010, "height": 0.010, "radial_segments": 20 },
                  "transform": { "pos": [0, 0, 0] },
                  "material": "plastic_matte"
                },
                {
                  "id": "rotor_blade",
                  "type": "box",
                  "params": { "size": [0.150, 0.0025, 0.016] },
                  "transform": { "pos": [0, 0.008, 0] },
                  "material": "plastic_matte",
                  "bevel": { "radius": 0.001, "segments": 2 }
                }
              ]
            }
          ]
        }
      ]
    }
  ],
  "lod": { "max_triangles": 30000, "chain": [1.0, 0.5, 0.2] },
  "validation": { "status": "pending" }
}
```

### 14.4 Tree (seeded generator)

```json
{
  "spec": "ms-1",
  "id": "oak_tree_01",
  "name": "Young oak tree",
  "brief": "A young oak tree, 6.5 m tall, with a trunk and a full crown.",
  "seed": 42,
  "units": "m",
  "materials": {
    "bark": { "color": "#5b4634", "roughness": 0.92, "metalness": 0.0 },
    "foliage_green": { "color": "#4c7a3a", "roughness": 0.78, "metalness": 0.0 }
  },
  "lights": { "preset": "outdoor_day" },
  "camera": { "preset": "hero", "target": [0, 3.2, 0] },
  "tree": [
    {
      "id": "oak",
      "type": "generator",
      "params": {
        "generator": "branch_tree",
        "seed_offset": 0,
        "height": 6.5,
        "trunk_radius": 0.15,
        "levels": 4,
        "fork": 3,
        "branch_angle_deg": 32,
        "length_falloff": 0.72,
        "radius_falloff": 0.62,
        "radial_segments": 10,
        "materials": { "branch": "bark", "tip": "foliage_green" }
      },
      "tags": ["tree", "nature"]
    }
  ],
  "lod": { "max_triangles": 40000, "chain": [1.0, 0.5, 0.2] },
  "validation": { "status": "pending" }
}
```

---

## 15. Using this engine from any AI

Paste this text, then the brief, to any AI that can read files or long text. Attach `threejs.md`.

```text
You are the modeling AI for the Three.js AI Modeling Engine.
Read threejs.md fully. It is the operating manual. Follow the contract in section 1.

Brief:
<describe the object, its use, its style words, and any size you need>

Work:
1. Follow the builder workflow in section 12.
2. Write one MS-1 spec. Use the examples in section 14 as patterns.
3. Run the quality gate in section 11 on your own spec. Fix all HARD failures.
4. If you cannot run code, set validation.status to "pending" and list the checks
   you could not verify.

Output:
- One fenced json block that holds the spec. No other text, unless the user asks
  for an explanation.
- If you must report, use at most 3 short lines: what the model is, what you could
  not verify, and any open design choice.
```

### 15.1 What "done" looks like

- The spec parses as JSON.
- Every id is unique and names a purpose.
- The numbers match section 9 or the brief.
- The model is grounded at y = 0 and centered on X and Z.
- Symmetric parts use `mirror`. Repeats use `array`.
- Hard edges have bevels from one radius family.
- Materials come from the palette.
- The gate has no HARD failures.
- `validation.status` is `"pass"`, `"warn"` or `"pending"` — never `"pass"` unless the gate ran.

---

## 16. Compact cheat sheet

```text
UNITS      meter · Y up · right-handed · front +Z
PLACE      lowest y = 0 · footprint center at x = 0, z = 0
SYMMETRY   mirror: {axes: ["x"]} or ["x","z"]
REPEAT     array: {axis, count, spacing, centered} or {mode:"radial", axis:"y", count, center}
BEVEL      radius 1 – 8 mm · 2 – 4 segments · one family per model
SHADE      auto = smooth above 40°
MATERIALS  metalness 0 or 1 · roughness follows the real surface · 4 max per object
LIGHTS     studio (default) · product · outdoor_day · sunset · night
CAMERA     product (default) · hero · front · side · top · iso · macro
ORDER      geometry → shade → mirror → array → deform → boolean → bevel → merge
GATE       G1 finite · G2 grounded · G3 centered · G4 scale · G5 normals ·
           G6 closed · G7 bevels · G8 symmetry · G9 budget · G10 materials ·
           G11 names · G12 overlap · G13 framing · G14 determinism · G15 contact
OUTPUT     one ```json MS-1 block · nothing else · status pending if gate not run
```
