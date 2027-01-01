# threejs.md — FORGE-2

## The AI-only 3D modeling engine for Three.js

**Version 2.0** · tested with three r188 · one HTML file per model · no external assets · deterministic

> An AI does not sculpt. An AI writes one HTML file: the engine, a short exact program, and a viewer that renders the result.
>
> This file is the complete engine: the idea, the rules, the API, the design knowledge, the quality gate, the working code, and six finished models with their test results.
>
> Companion files in this repository: `demo/html/` (six one-file models), `demo/` (engine source, model sources, multi-file demo app) and `shots/` (renders made with it).

---

## How to read this file

| You are | Read | Time |
|---|---|---|
| A human who wants to see the result | Section 0, then open `demo/html/chair.html` | 2 min |
| An AI that must build a model now | Sections 0, 3, 5, 6, 7, then the operator protocol in section 18 and the prompt in section 18.2 | 10 min |
| An AI that must build a model *well* | All of Part III, and the repair playbook in section 20 | 25 min |
| Someone who will extend the engine | Part II, section 9, and Appendix A | 30 min |

**The shortest possible version:** output one HTML file built from the skeleton in section 5.2. Paste the engine from Appendix A into the script tag (remove the leading `export ` on each line). Write the model as `const MODEL = { … }` with a `build(m)` function. Open the file. Read the gate line, fix every HARD failure, look at the model.

---

# Part I — Why

## 0. The thesis

Three facts shape this engine.

1. **A language model is poor at producing vertices and excellent at producing programs.** A mesh with 20,000 triangles is noise to an LLM. Fifty lines of calls like `m.lathe(...)`, `m.mirror(...)`, `m.csg(...)` are easy for an LLM to write, read and repair.
2. **Most quality defects in procedural 3D are not creative defects. They are bookkeeping defects.** A model floats 2 cm above the floor. The left leg is not the mirror of the right leg. An edge is razor sharp while its neighbours are rounded. A part pokes 3 mm through a surface. The declared size is 30 cm and the model is 43 cm. A program cannot make these mistakes if the engine owns the bookkeeping.
3. **A model is finished only when two different witnesses agree.** The numbers (a gate that measures the built geometry) and the eyes (a six-view contact sheet, in clay as well as in material) catch different failures. A beautiful render can hide inverted normals, open shells and parts that pass through each other. A clean gate cannot see that the silhouette is boring.

FORGE-2 is built on these three facts. The AI writes a compact model program against a small, fixed API. The engine turns it into geometry, grounds it, centres it, textures it, frames it, lights it, checks it and renders it. The AI looks at the numbers and the pictures, and fixes what is wrong.

The result is a modeling workflow that is **fast, exact, repeatable and inspectable**. Models built this way are better than hand-built models at the things hands are bad at: real-world scale, symmetry to the bit, consistency across hundreds of parts, zero-drift placement, and rebuilding after a change. See section 1.

---

## 1. What "better than a human" means here

This phrase must be defined, or it is marketing. FORGE-2 compares itself to a **good human modeler with a deadline**, and it competes on measurable craft only.

| Dimension | A good human modeler | FORGE-2 | How it is shown |
|---|---|---|---|
| Real-world size | Measures, or estimates from memory. Furniture is often off by 1–3 cm. | Takes values from the dimension library or the brief. Rejects the model if the built bounding box misses the declared size by more than 2%. | Gate check `dims` (HARD) |
| Symmetry | Uses a mirror modifier, or copies carefully. Small drift is common. | Mirrors by matrix. Twins are identical to floating-point precision. | `m.mirror`, `m.array`, `m.radial` |
| Position and pivot | Manual. Off-centre and floating models are the most common import bugs. | The engine moves every finished model so `min y = 0` and the bounding-box centre on X and Z is 0. | Guaranteed in `forgeModel` |
| Consistency of edges | Each part gets its own radius. The family of radii drifts. | Every primitive has a sensible default bevel. The model uses one radius family. | Defaults + rubric B3 / section 10 |
| Speed | Hours per finished model. | 63–187 ms per model in the final recorded run of the six models, including gate and texture generation. | `stats.buildMs` |
| Revision cost | Re-model, or edit a brittle feature history. | Change a number. Reload. | The model is a 30–110 line block inside one HTML file. |
| Stamina | The 200th detail is worse than the first. | The same rule applies at part 1 and part 200. | Code |
| Reproducibility | None. "The final_final_v3.blend" is a joke for a reason. | Same file, same seed, same vertices, every time. | Seeded PRNG only |
| Clean part names | Usually some `Cube.042`. | Every mesh has a unique `snake_case` name. | Gate check `names` |
| Measurement | Eyeballs it in the viewport. | Report gives triangle count, part count, draw calls, materials, bounding box and build time. | `report.stats` |

### 1.1 What FORGE-2 does not claim

A human master still does things FORGE-2 cannot. Do not pretend otherwise.

- **Taste and intent.** The engine can enforce the *craft* of a chair. It cannot decide that the chair should feel calm. Taste comes from the brief, and the author of the brief.
- **Novel form invention.** The engine composes what the API can express. It will not invent a new typology.
- **Characters, creatures, faces, cloth.** SDF and lofting go far, but this engine is aimed at products, furniture, props, architecture elements, plants and machines — the objects people need most.
- **Hand-painted texture art and UV layout for hero assets.** Surfaces are PBR palette materials plus subtle procedural maps.
- **Engineering proof.** No stress analysis, no thermal check, no print-support generation. The gate checks geometry facts, not physics.

So: **FORGE-2 beats the hand at everything measured. A human master beats FORGE-2 at judgment.** Use both. The AI gets the model 90% of the way with perfect craft. A human says yes or no, and why.

---

## 2. What AI is bad at, and how the engine removes each weakness

| Known AI failure mode in 3D | How FORGE-2 removes it |
|---|---|
| Free-form vertex or mesh-token output is noisy and hard to edit | The AI writes a program with named primitives and operations (section 7). The engine builds the mesh. |
| Coordinate drift and weak spatial reasoning: parts miss each other by a few millimetres | Symmetry is `m.mirror`, repeats are `m.array` / `m.radial`, the engine grounds and centres the result. The AI places a few parts against a dimension table, not 2,000 vertices by hand. |
| Hallucinated APIs and silent misuse | The API is closed and small: every function, parameter and default is listed in this file. An unknown material or a bad CSG operation throws a clear error at build time. |
| Pretty renders hide broken geometry (inside-out shells, open solids, parts inside each other) | The gate measures the actual built geometry (section 9). The contact sheet shows the model from six views and in clay, where these defects are visible. |
| Inconsistent real-world scale | The dimension library (section 14) gives numbers. `def.dims` declares the expected size. The gate fails the model when the built size is off by more than 2%. |
| Nonsense from raw random numbers | Every generator is a proven construction: branching trees, rounded-box-minus-noise rocks, stacked stairs. Randomness only varies parameters, seeded and repeatable. |
| Bad booleans: open inputs, coplanar faces, garbage result | `m.csg` runs on the `three-bvh-csg` library and requires closed solid inputs. Section 7.4 states the three rules. |
| A large idea collapses into 40 rushed parts | The parts library (screws, handles, knobs, wheels, frames, leaves) and the pattern recipes (section 16) carry the detail. |
| The model looks like a programmer's model: grey boxes, sharp edges, flat plastic | Defaults are on the modeler's side: every box is rounded, every cylinder is turned, every lathe profile can be filleted, 23 palette materials carry procedural colour and bump maps, and the viewer supplies an environment, soft shadows, a contact shadow and framing. |
| No idea what it looks like | The one HTML file renders the model the moment it opens; `contactSheet()` renders hero, front, side, back, top and isometric views in one image, in clay and in material. |

### 2.1 What the research field shows

Short pointers. Links are in Appendix C. These were collected as background; the engine was then tested directly, and the numbers in this file come from those tests, not from papers.

- **Programs beat mesh tokens when editability and constraints matter.** DeepCAD learns sequences of CAD operations, not surfaces. Text2CAD generates CAD construction sequences from text. The lesson is not "copy DeepCAD"; it is that *a model as a sequence of construction steps* is a natural representation for an LLM.
- **LLM-plus-tools workflows work, but they are only as good as the tools and the feedback.** 3D-GPT drives procedural functions from an LLM. Blender-MCP exposes Blender as tools. The lesson: the tool API must be small, documented and forgiving, and the loop must be closed.
- **Generative text-to-3D systems (Hunyuan3D 2.0, TRELLIS and others) are strong at appearance and ideation.** They do not give you a CAD-style size guarantee, parametric edit history, or clean named parts. FORGE-2 is the other half: exact, parametric and verifiable.
- **Iterative self-critique helps, but perception is not proof.** Self-Refine-style loops improve output when the feedback is specific. For 3D, a VLM's comment on a render is a *hint*, not a measurement. Hence two witnesses: gate numbers and renders.

---

## 3. The five laws

Every rule in this file follows from five laws. When in doubt, return to them.

### Law 1 — Program, not mesh
The model is a short, readable program. Nothing is stored as raw vertex data. The AI edits numbers, never triangles.

- *In practice:* `build(m)` calls the API and returns one `Object3D`.
- *Without it:* you get an opaque mesh that no one can repair or resize.

### Law 2 — Quality by construction
What the engine can guarantee, the AI never has to check. Grounding, centring, uniqueness of names, valid materials, rounded edges by default, seeded randomness, camera framing — all owned by the engine.

- *In practice:* the gate does not check "is it grounded?" It cannot fail that check because `forgeModel` grounds every model itself. The gate spends its checks on what construction cannot guarantee: triangle budget, names, dimensions.
- *Without it:* the AI spends its attention on bookkeeping it is bad at.

### Law 3 — One truth for each number
A real dimension comes from the brief or from the library (section 14), not from imagination. If the brief says 450 mm, the code says `0.45`. If a value is reused, it is a variable, not a copy.

- *In practice:* declare `dims` and let the gate compare it to the built model. In the chair, the seat height `0.45` appears once as a variable and the leg height is derived from it.
- *Without it:* the declared size drifts away from the model, and scale errors ship.

### Law 4 — Two witnesses
A model is finished when a *measurement* and a *look* both say yes.

- *In practice:* run the gate. Then render the contact sheet, clay and material. Fix the HARD failures first, then what looks wrong.
- *Without it:* a passing gate with a dull silhouette, or a pretty render with an open shell.

### Law 5 — Small palette, strong hierarchy
Three to six materials. One or two accent colours. Three levels of detail: big forms, medium features, small accents. Every part exists for a reason.

- *In practice:* primary forms (the seat, the body) are large and calm. Secondary forms (legs, shade, arms) support them. Tertiary details (a knob, a seam, a fastener) are few and deliberate.
- *Without it:* the model reads as noise at thumbnail size.

---

## 4. Architecture at a glance

```
  brief (text)
     │
     ▼
  model HTML  ──►  forgeModel(MODEL) ──►  build(m)  ──►  THREE.Group + report
     │                    │                                   │
     │                    │  engine guarantees:               ├─► gate (numbers)
     │                    │   · units, grounding, centring     ├─► show(): lights, camera, floor
     │                    │   · unique names, valid materials  │      ├─► contactSheet()  (eyes)
     │                    │   · seeded randomness               │      ├─► exportGLB() / exportSTL()
     │                    │   · procedural textures             │      └─► OrbitControls viewer
     │                    ▼                                   ▼
     └──── fix ◄──── read report + look at the sheet ◄────────┘
```

| Piece | Where | Role |
|---|---|---|
| Engine | Appendix A, `demo/engine.js` | Build, normalize, gate, view, export |
| Presets | Engine sections 3 and 7 | Light setups, camera setups, material palette |
| Model block | Section 6, examples in section 19 | Inside the one HTML file; the only part the AI writes |
| Gate | Section 9 | Machine-checkable quality |
| Knowledge | Part III | What "good" looks like, with numbers |

---

# Part II — The engine

## 5. Quick start — one HTML file per model

**The output of every modeling job is one HTML file.** It holds the engine, the model, the viewer and the styles. Open it in any modern browser. There is no build step, no server, no second file and no folder.

### 5.1 The one-file rule

An AI that answers a modeling brief produces exactly one file:

| Part of the file | Where it comes from | Size |
|---|---|---|
| `<head>` — viewport, styles, import map | Section 5.2, copied as shown | 20 lines |
| Engine | Appendix A, copied unchanged except the word `export` | 1,344 lines |
| Model | Written by the AI: `const MODEL = { … }` | 30–110 lines |
| Run block | Section 5.2, copied as shown | 12 lines |

The finished file is 65–75 KB of text. It has no dependency except four public CDN URLs (three.js and its two boolean libraries) and it draws its own textures, so it needs no image files either.

Why inline and not a second `engine.js` file:

- **One answer, one file.** The user saves the reply as `model.html` and opens it. Nothing to assemble, nothing to break.
- **The engine cannot drift.** Each answer carries the full engine it was tested with. A version mismatch between engine and model is impossible.
- **The model is the only creative text.** Everything above `const MODEL` is fixed boilerplate that must not be edited. All of the AI's decisions live in the model block.

### 5.2 The skeleton

Start every answer from this skeleton. Paste the engine (Appendix A) at marker 1. Delete the word `export ` at the start of each engine line: an inline module script cannot export. Write the model at marker 2. Markers 3 stays as shown.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>MODEL NAME · FORGE-2</title>
<style>
  * { box-sizing: border-box; }
  html, body { margin: 0; height: 100%; background: #e7e8eb; font-family: ui-sans-serif, system-ui, sans-serif; }
  #stage { position: fixed; inset: 0; }
  #cap { position: fixed; left: 20px; bottom: 18px; max-width: min(380px, calc(100vw - 40px)); padding: 10px 14px;
         border-radius: 12px; background: rgba(255,255,255,0.82); backdrop-filter: blur(8px);
         border: 1px solid rgba(0,0,0,0.08); color: #1b1c1f; font-size: 12px; line-height: 1.5; pointer-events: none; }
  #cap b { display: block; font-size: 14px; margin-bottom: 2px; }
  #cap span { color: #5a5d64; }
  #err { position: fixed; inset: 0; display: none; padding: 28px; overflow: auto; background: #fff; color: #a3241a;
         font: 13px/1.5 ui-monospace, Menlo, Consolas, monospace; white-space: pre-wrap; }
</style>
<script type="importmap">
{
  "imports": {
    "three": "https://unpkg.com/three@0.188.0/build/three.module.js",
    "three/addons/": "https://unpkg.com/three@0.188.0/examples/jsm/",
    "three-mesh-bvh": "https://unpkg.com/three-mesh-bvh@0.10.1/build/index.module.js",
    "three-bvh-csg": "https://unpkg.com/three-bvh-csg@0.0.19/build/index.module.js"
  }
}
</script>
</head>
<body>
<div id="stage"></div>
<div id="cap"></div>
<div id="err"></div>
<script type="module">
/* ---- 1. ENGINE: paste Appendix A here, with each leading "export " removed ---- */
/* ---- 2. MODEL: the only part you write ---- */
const MODEL = { /* id, name, brief, seed, lights, camera, dims, budget, materials, build(m) */ };
/* ---- 3. RUN: do not change ---- */
try {
  const result = forgeModel(MODEL);
  const view = show(result, { container: document.getElementById('stage') });
  const r = result.report, s = r.stats;
  document.getElementById('cap').innerHTML =
    `<b>${MODEL.name}</b><span>${MODEL.brief}</span><br>` +
    `<span>gate ${r.status} · ${s.triangles.toLocaleString()} tris · ${s.parts} parts · ${s.bbox.w} × ${s.bbox.h} × ${s.bbox.d} m</span>`;
  window.__forge = { result, view };
} catch (err) {
  const el = document.getElementById('err');
  el.style.display = 'block';
  el.textContent = 'Build error\n\n' + ((err && err.stack) || err);
  window.__forge = { error: String((err && err.message) || err) };
  throw err;
}
</script>
</body>
</html>
```

The engine's `import` lines stay at the top of the module script. Only `export` is removed. Everything the engine exports (`forgeModel`, `show`, `PALETTE`, `LIGHT_PRESETS`, `CAMERA_PRESETS`, `mulberry32`) becomes an ordinary top-level name in the same script.

If JavaScript throws, the error text replaces the page in red (`#err`). If the model loads, a small caption at the bottom left shows the name and the gate line.

### 5.3 Tested examples in this repository

| File | What it is |
|---|---|
| `demo/html/mug.html` … `demo/html/rock.html` | Six finished **one-file** models, 65–75 KB each. Built from `demo/template.html` + `demo/engine.js` + `demo/models/<name>.js` by `python3 tools/splice.py` |
| `demo/index.html?model=chair` | The same engine as a multi-file demo app with a control panel: view switcher, clay contact sheet, GLB/STL buttons |
| `demo/engine.js`, `demo/models/*.js`, `shots/*.png` | Source and renders used to write this file |

Run them:

```bash
python3 -m http.server 3000 --bind 0.0.0.0
# open http://localhost:3000/demo/html/chair.html
# or    http://localhost:3000/demo/index.html?model=chair
```

Served over HTTP, all six one-file models were opened in Chromium, passed the gate and were inspected (section 19, Appendix E). Opening a one-file model directly with `file://` was blocked by the test browser's policy and was not verified; if your browser refuses it, serve the folder as above.

The four CDN URLs were checked and return HTTP 200. Versions are pinned: the engine is tested against exactly these versions.

### 5.4 Your first model — six lines of build

All of this goes at marker 2 of the skeleton:

```js
const MODEL = {
  id: 'coaster_oak_01',
  name: 'Oak coaster',
  brief: 'A round oak coaster, 95 mm across, 8 mm thick, softened edges.',
  seed: 1,
  lights: 'product',
  camera: { preset: 'product' },
  dims: { w: 0.095, h: 0.008, d: 0.095 },
  budget: 4000,
  build(m) {
    return m.cyl(0.0475, 0.0475, 0.008, { r: 0.0025, seg: 64, material: 'oak_light', name: 'coaster' });
  },
};
```

What happens when you open the file:

- `forgeModel` builds the disc (a turned solid with rounded top and bottom edges), attaches the wood grain texture and its bump map, grounds it and centres it.
- The console prints a report line: `[FORGE] coaster_oak_01: PASS · … tris · 1 parts · 1 materials · bbox 0.095×0.008×0.095 m · … ms`. The gate line in the caption shows the same facts.
- `show` puts the coaster on a seamless studio backdrop, lights it with the image-based studio environment plus key, fill and rim lights, adds a soft contact shadow, and frames it with a three-quarter camera you can orbit.

---

## 6. The model definition

A model is one plain JavaScript object: the **model definition**. In the one-file HTML it is the `const MODEL = { … }` block at marker 2 (section 5.2). In the multi-file demo it is the default export of `demo/models/<name>.js`. The fields below are the same in both.

### 6.1 Definition fields

| Field | Type | Required | Rule |
|---|---|---|---|
| `id` | string | yes | Unique `snake_case`. Becomes the export file name and the root name. |
| `name` | string | yes | Short human title. |
| `brief` | string | yes | One sentence: what the object is, its size, its style. |
| `seed` | integer | yes | 1 – 2^31−1. Drives all noise and generators. Same seed, same model. |
| `lights` | preset name | no | `studio` (default), `product`, `outdoor_day`, `sunset`, `night`. |
| `camera` | object | no | `{ preset, target }`. Preset from section 8.2. Target is a world point; default is the model centre. |
| `dims` | object | **yes in practice** | `{ w, h, d }` in metres: the intended bounding box. Checked against the built model to ±2% (min ±2 mm). |
| `budget` | integer | no | Triangle budget. Default 60000. The gate fails the model above it. |
| `materials` | object | no | Custom materials by name (section 7.8). Overrides a palette name or adds a new one. |
| `build(m)` | function | yes | Returns one `THREE.Object3D` — usually `m.group(...)`. The context `m` is the API. |

### 6.2 Placement rules the engine enforces

- **Units are metres.** 45 cm is `0.45`.
- **+Y is up. The front of the model faces +Z.** The `front` camera sits on +Z.
- **Rotation is in degrees** in every call, XYZ order. The engine converts to radians.
- **After build:** the engine sets `min y = 0` and the bounding-box centre on X and Z to 0. You do not need to ground or centre anything. Design in whatever coordinates are natural; declare `dims`, not a position.
- **Positions are part centres** unless a primitive's table says otherwise (see 6.3).

### 6.3 Where each primitive's origin is

| Primitive | Origin | Notes |
|---|---|---|
| `box`, `cylinder`, `sphere`, `ellipsoid`, `capsule`, `torus`, `disc`, `plane` | Centre | `capsule` total height = `length + 2·radius` |
| `torus` | Centre, ring lies in the XY plane | `rot: [90, 0, 0]` lays it flat |
| `lathe` | As drawn: profile `[r, y]`, axis Y | Put `y = 0` at the base of the profile |
| `extrude` | Shape drawn in XY, extruded along Z, centred on Z | Shape coordinates are as drawn |
| `loft` | Sections are in the part's local space, as given | Build rings at increasing `y` |
| `tube` | Along the given points | Ends are capped by default |
| `sdf` | As given by the function and bounds | `m.rock` is centred and fitted to `size` |
| `parts.screw` | Seating surface: head above (+Y), shank below | Place on the surface the screw sits on |
| `parts.knob`, `knobSkirted` | Bottom face at `y = 0` | Stand it on a panel |
| `parts.handle` | Centre of the mounting surface; bar at `+standoff` on Y | `rot` to lay it on a side panel |
| `parts.wheel` | Centre; axis along X (rolls along Z) | |
| `parts.leaf` | Base at origin, blade extends along +X | |
| `parts.frame` | Centred, lies in the XY plane, depth along Z | |

---

## 7. API reference — the `m` object

Conventions used by every function:

- **Options object** (last argument): `material`, `name`, `pos: [x,y,z]`, `rot: [rx,ry,rz]` in **degrees**, `scale: number | [sx,sy,sz]`.
- **`material`** is a palette name (section 7.8) or a material object. Default: `plastic_matte`.
- **`name`** is a `snake_case` id. If you omit it, the engine makes one (`box_01`) and adds a warning: name the parts that matter.
- Every mesh casts and receives shadows.
- Every function returns a `THREE.Mesh` or `THREE.Group`. Add groups to groups, or return one group from `build`.

### 7.1 Primitives

| Call | Defaults and notes |
|---|---|
| `m.box(w, h, d, opts)` | Rounded by default: `r = 0.004` (4 mm), clamped to 48% of the smallest side. `r: 0` gives a razor cube. `seg` 2 (r ≤ 3 mm) or 3. |
| `m.cyl(rTop, rBot, h, opts)` | Axis Y, centred. With `r > 0` (default 3 mm) the top and bottom edges are turned round on a lathe. `seg` 48. A cone is `m.cyl(0, r, h)`. `open: true` gives an open pipe. |
| `m.sphere(radius, opts)` | `seg` 48, `seg2` 24. |
| `m.ellipsoid(rx, ry, rz, opts)` | A scaled sphere, baked into the geometry. |
| `m.capsule(radius, length, opts)` | `seg` 32, `capSeg` 10. Total height `length + 2·radius`. |
| `m.torus(R, tube, opts)` | `seg` 24, `seg2` 64, `arc` in degrees. Ring in the XY plane. |
| `m.disc(radius, opts)` | Short solid cylinder: `thickness` default 0.002, `seg` 48, sharp edges unless `r` is given. |
| `m.plane(w, h, opts)` | `PlaneGeometry`; does not cast shadows. For a visible two-sided sheet, use a material with `side: 'double'`. |
| `m.lathe(profile, opts)` | `profile: [[r, y], ...]`, axis Y. `fillet` rounds every corner of the profile with a smooth arc (`filletSteps` 5). `seg` 72, `phi` degrees for partial revolves. The profile is a cross-section; go counter-clockwise (out along the bottom, up the outside, in along the top) for outward normals. |
| `m.extrude(shape, depth, opts)` | `shape`: a `THREE.Shape` from `m.shape.*`, or `[[x,y],...]` points. Extruded along Z and centred on Z. `bevel` default 0.002 (same amount in Z and in the outline); `bevelSegments` 3; `curveSegments` 24. |
| `m.tube(points, radius, opts)` | Smooth curve through `[[x,y,z],...]` (`tension` 0.5, `seg` 64, `radial` 16). Spherical `caps` are on by default and merge into one mesh. |

### 7.2 Shapes and lofts

| Call | Result |
|---|---|
| `m.shape.rect(w, h, r)` | Rounded rectangle (r = 0: sharp). Centred. |
| `m.shape.circle(r)` | Circle, centred. |
| `m.shape.poly(points, holes)` | Any polygon with optional holes. Counter-clockwise outline; clockwise holes. |
| `m.shape.star(points, outer, inner)` | Star with `points` tips. |
| `m.shape.gear({ teeth, radius, toothDepth, bore })` | Gear outline with a round bore. |
| `m.ring(count, rx, rz, { exp, y })` | A closed ring of `count` points at height `y`. `exp: 2` is an ellipse; `4` is a squircle (the soft "modern product" section); `8` is nearly a rounded rectangle. |
| `m.loft(sections, opts)` | Skins a surface through the sections (each an array of points, all the same length). `closed` (true), `cap` (true, closes both ends), `flip` (reverses winding if the surface is inside-out). Sections must stack along +Y with rings counter-clockwise seen from +Y. |

**Squircle loft** is the most useful soft-form tool in the engine. Change `rx`, `rz` and `y` from section to section to make bottles, speakers, mice, lamp shades, handles and bodies:

```js
const body = m.loft([
  m.ring(48, 0.045, 0.038, { exp: 4, y: 0.000 }),
  m.ring(48, 0.052, 0.044, { exp: 4, y: 0.030 }),
  m.ring(48, 0.052, 0.044, { exp: 4, y: 0.100 }),
  m.ring(48, 0.046, 0.039, { exp: 4, y: 0.128 }),
], { material: 'fabric_linen', name: 'speaker_body' });
```

### 7.3 Signed distance fields (SDF)

For organic and sculpted forms. You give a function `f(x, y, z)` that returns a distance: **negative inside, positive outside**. The engine samples it on a grid and builds a closed mesh with naive surface nets, with normals taken from the exact gradient.

```js
m.sdf(fn, { center: [0, 0.25, 0], size: [0.5, 0.6, 0.5], res: 48, material: 'ceramic_glaze', name: 'form' })
```

- `size` + `center` (or `min` / `max`): the sampling box. It must contain the whole shape with margin; the surface must not touch the box.
- `res`: samples along the longest side. 32 is fast and chunky; 48 is balanced; 64+ is smooth; each step costs roughly `res³` function calls. 48³ ≈ 110k calls — a few milliseconds.
- The mesh is closed by construction and is usually 3k–15k triangles at `res` 40–52.
- `vertexColors: true` switches the mesh to per-vertex colour: add a `color` attribute (`Float32BufferAttribute`, one RGB triple per vertex) after building. `m.rock` uses this for mottled stone.

**SDF primitives** (`m.sd.*`) return functions:

| Call | Shape |
|---|---|
| `m.sd.sphere(cx, cy, cz, r)` | Sphere |
| `m.sd.box(cx, cy, cz, hx, hy, hz, r)` | Box with half-sizes `hx, hy, hz`, rounded by `r` |
| `m.sd.cylinder(cx, cy, cz, r, halfH)` | Upright cylinder |
| `m.sd.capsule(a, b, r)` | Capsule from point `a` to point `b` |
| `m.sd.torus(cx, cy, cz, R, r)` | Torus lying flat (hole along Y) |

**SDF operators** (combine functions):

| Call | Effect |
|---|---|
| `m.sd.union(f1, f2, ...)` | Sharp union |
| `m.sd.intersect(f1, f2, ...)` | Sharp intersection |
| `m.sd.subtract(a, b)` | `a` minus `b` |
| `m.sd.smoothUnion(a, b, k)` | Union with a melted joint of size `k` metres — the "sculpted" look |
| `m.sd.smoothSubtract(a, b, k)` | Soft subtraction (finger holes, scoops) |
| `m.sd.displace(f, amp, freq, octaves)` | Adds fractal noise to the distance: lumps, erosion, hand-made feel |
| `m.sd.shell(f, thickness)` | Hollows a shape to a wall of `thickness` |

Noise helpers: `m.noise(x, y, z)` (Perlin, about −1..1) and `m.fbm(x, y, z, octaves)` (fractal sum). Both are seeded by `def.seed`.

```js
// A smooth, triple-lobed soap dish: three spheres melted together, then a scoop cut out.
const body = m.sd.union(
  m.sd.sphere(-0.055, 0.030, 0, 0.042),
  m.sd.sphere( 0.000, 0.028, 0, 0.048),
  m.sd.sphere( 0.055, 0.030, 0, 0.042),
);
const melted = m.sd.displace(body, 0.004, 14, 3);
const scooped = m.sd.smoothSubtract(melted, m.sd.sphere(0, 0.085, 0, 0.052), 0.02);
return m.sdf(scooped, { center: [0, 0.035, 0], size: [0.24, 0.11, 0.14], res: 56, material: 'ceramic_terracotta', name: 'soap_dish' });
```

### 7.4 Booleans — `m.csg(op, a, b, opts)`

`op` is `'union'`, `'subtract'` (`a` minus `b`) or `'intersect'`. `a` and `b` are meshes. The result is a new mesh with `a`'s material, at `a`'s transform. Use `opts.name`.

Three rules. All three come from how solid booleans work, and all three are easy to break:

1. **Both inputs must be closed solids.** Closed by construction: `m.box`, `m.cyl` (default), `m.sphere`, `m.ellipsoid`, `m.capsule`, `m.torus`, `m.disc`, `m.extrude`, `m.lathe` with a closed profile, `m.sdf`, and every generator. Not closed: `m.plane`, `m.cyl(..., { open: true })`, `m.tube` (its caps are not merged cleanly), and a lathe whose profile does not close. Do not feed open shells to CSG.
2. **Do not make faces coplanar.** A cutter that ends exactly on a face of the target makes the boolean's intersection curves degenerate. Extend the cutter 2–5 mm past the surface it cuts. (The drone's battery bay cutter does this: the cutter is 5 mm longer than the body at the rear.)
3. **Boolean result edges are sharp.** Booleans are for *features* — a bay, a slot, a recess, a hole through a plate — not for rounding. If you need the whole shape rounded, round the inputs before the cut, or place a rounded part inside the opening.

```js
const plate = m.box(0.30, 0.02, 0.20, { r: 0.004, material: 'aluminum', name: 'plate' });
const slot  = m.box(0.08, 0.04, 0.03, { r: 0.010, material: 'aluminum', pos: [0.05, 0, 0], name: 'slot_cutter' }); // 10 mm taller than the plate: sticks out both sides
const slotted = m.csg('subtract', plate, slot, { name: 'plate_slotted' });
```

### 7.5 Composition

| Call | Result |
|---|---|
| `m.group(name, children, opts)` | A named `Group`. `opts` adds `pos`, `rot`, `scale`. |
| `m.place(obj, pos, rot, scale)` | Sets transform in degrees; returns the object. |
| `m.center(obj)` | Moves the object so its bounding box is centred on its own origin. Call before placing. |
| `m.rest(obj, y)` | Moves the object so its lowest point is at height `y` (default 0). Call before placing. |
| `m.mirror(obj, axes)` | Returns a group holding the original and its copies mirrored across the given world planes: `'x'`, `'y'`, `'z'`, or arrays like `['x', 'z']` (four copies). Call on a top-level part, before adding it to a parent. |
| `m.array(obj, { count, spacing, axis, centered })` | Linear repeat. `count` 2, `spacing` 0.1 m, `axis` `'x'`, `centered` true. Returns a group of copies; the original is not included. |
| `m.radial(obj, { count, axis, pivot })` | Repeat around an axis. `count` 6, `axis` `'y'`, `pivot` `[x, z]` (for Y) — the point to rotate around. Copies only. |
| `m.scatter(template, { count, extent, y, scaleMin, scaleMax, rotY })` | Deterministic random copies of `template` inside `x ∈ ±extent[0]`, `z ∈ ±extent[1]` at height `y`. For pebbles, grass, petals, scattered screws. |

`m.mirror` keeps the original and adds copies; `m.array` and `m.radial` return only the copies. This difference is deliberate: you almost always want a mirrored pair but almost never want the seed copy counted twice in a row.

### 7.6 Generators

| Call | Parameters (defaults) | Notes |
|---|---|---|
| `m.tree(o)` | `height` 6, `trunkR` 0.15, `levels` 4, `fork` 3, `angle` 32 (deg), `spread` 0.72, `taper` 0.62, `leafScale` 1, `leafDensity` 1, `material` `'bark'`, `leafMaterial` `'foliage_green'`, `leafMaterial2` `'foliage_light'`, `name` | Returns a group with 2–3 merged meshes: `…_wood`, `…_crown`, `…_crown_b`. Leaning trunk with root flare, then seeded branches for `levels`; lumpy leaf clumps in two greens sit on the outer two branch levels. `levels` 4 at `leafDensity` 1.1–1.3 gives 30k–40k triangles; `levels` 3 gives roughly half and a sparser crown. The tree is taller than `height` because branches and clumps add to the trunk: read the bbox. |
| `m.rock(o)` | `size` `[0.6, 0.4, 0.5]`, `rough` 0.35, `freq` 2.4, `res` 52, `material` `'stone_gray'`, `name` | SDF rounded box + fractal displacement + ridged noise for facets, flattened bottom, mottled vertex colours. **The result is fitted to exactly `size`.** `res` 48–56 for a hero boulder; 24–32 for pebbles. |
| `m.stairs(o)` | `width` 0.9, `steps` 8, `riser` 0.18, `tread` 0.28, `material` `'oak_light'`, `r` 0.004 | Solid stacked steps, merged into one rounded mesh. Starts at the floor and runs along +Z. |
| `m.scatter(template, o)` | see 7.5 | Deterministic random placement. |

### 7.7 Parts library

Battle-tested parameterised details. Prefer these to redrawing a screw or a handle by hand.

| Call | Parameters (defaults) | Geometry |
|---|---|---|
| `m.parts.screw(o)` | `d` 0.004, `len` 0.012, `material` `'steel_brushed'` | Cap head + shank, origin at the seating surface |
| `m.parts.knob(o)` | `r` 0.02, `h` 0.02, `material` `'aluminum'`, `fillet` | Turned knob with a rounded shoulder, base at y = 0 |
| `m.parts.knobSkirted(o)` | `r` 0.03, `h` 0.026, `material` | Skirt ring + domed cap: audio-style control knob |
| `m.parts.handle(o)` | `span` 0.12, `r` 0.006, `standoff` 0.03, `material` | Bar + two legs, for drawers, doors, cases |
| `m.parts.wheel(o)` | `r` 0.03, `width` 0.012, `material` `'rubber_black'`, `rimMaterial` `'aluminum'` | Torus tyre + rim; axis X |
| `m.parts.leaf(o)` | `len` 0.09, `width` 0.05, `material` `'foliage_green'` | Thin extruded leaf, base at origin, +X |
| `m.parts.frame(o)` | `w` 0.4, `h` 0.3, `t` 0.025, `d` 0.025, `r` 0.003, `material` `'oak_light'` | Four merged rounded bars: window, mirror or picture frames |

### 7.8 Materials

`material` names resolve in this order: `def.materials[name]` (custom), then the palette below. An unknown name throws an error that lists the palette problem.

**Palette — 39 materials, all PBR, all asset-free.** `tex` adds two seeded procedural maps drawn at load time: a grey albedo map (0.80–1.00) and a height map for bump shading (brushed streaks, wood grain, linen weave, fine grain). Colour, metalness and roughness come from the palette row, not from the map.

| Name | Colour | Metal | Rough | Extra |
|---|---|---|---|---|
| `aluminum` | `#b9bcc2` | 1.0 | 0.32 | tex: brushed |
| `aluminum_anodized_black` | `#1d1e21` | 0.9 | 0.38 | tex: brushed |
| `steel_brushed` | `#9aa0a6` | 1.0 | 0.42 | tex: brushed |
| `steel_polished` | `#c8ccd0` | 1.0 | 0.08 | |
| `cast_iron` | `#3b3d40` | 0.85 | 0.62 | tex: grain |
| `brass` | `#c9a24a` | 1.0 | 0.28 | tex: brushed |
| `copper` | `#c47a52` | 1.0 | 0.30 | tex: brushed |
| `gold` | `#e3b341` | 1.0 | 0.16 | |
| `plastic_matte` | `#d9d6cf` | 0.0 | 0.62 | |
| `plastic_gloss` | `#e8e6e1` | 0.0 | 0.18 | clearcoat 0.4 |
| `plastic_dark` | `#2b2d31` | 0.0 | 0.55 | |
| `plastic_orange` | `#e8622c` | 0.0 | 0.45 | |
| `rubber_black` | `#18191b` | 0.0 | 0.90 | tex: grain |
| `carbon_fiber` | `#1c1d20` | 0.15 | 0.50 | |
| `glass_clear` | `#ffffff` | 0.0 | 0.04 | transmission 0.95, ior 1.5, thickness 0.006 |
| `glass_frosted` | `#e9f1f2` | 0.0 | 0.35 | transmission 0.85, ior 1.5 |
| `ceramic_glaze` | `#f2efe9` | 0.0 | 0.16 | clearcoat 0.7 |
| `ceramic_sage` | `#86a58f` | 0.0 | 0.22 | clearcoat 0.6 |
| `ceramic_cream` | `#f3efe6` | 0.0 | 0.18 | clearcoat 0.6 |
| `ceramic_terracotta` | `#b5623c` | 0.0 | 0.78 | tex: grain |
| `concrete` | `#9c9a95` | 0.0 | 0.90 | tex: grain |
| `stone_gray` | `#6a6a64` | 0.0 | 0.94 | tex: grain |
| `plaster_white` | `#f1efe9` | 0.0 | 0.88 | tex: grain |
| `brick_red` | `#9a4b3a` | 0.0 | 0.86 | tex: grain |
| `oak_light` | `#c9a271` | 0.0 | 0.58 | tex: wood |
| `walnut` | `#6f4a2e` | 0.0 | 0.50 | tex: wood |
| `pine` | `#d9b98a` | 0.0 | 0.62 | tex: wood |
| `leather_brown` | `#6d4529` | 0.0 | 0.55 | clearcoat 0.15, tex: grain |
| `fabric_linen` | `#d8cfbf` | 0.0 | 0.92 | tex: weave |
| `fabric_charcoal` | `#3a3c40` | 0.0 | 0.94 | tex: weave |
| `paper_white` | `#f4f2ec` | 0.0 | 0.85 | |
| `bark` | `#5b4634` | 0.0 | 0.92 | tex: grain |
| `foliage_green` | `#4c7a3a` | 0.0 | 0.78 | tex: grain |
| `foliage_light` | `#6f9a4d` | 0.0 | 0.80 | tex: grain |
| `foliage_deep` | `#3d6a36` | 0.0 | 0.84 | tex: grain |
| `soil` | `#4a3a2c` | 0.0 | 0.95 | tex: grain |
| `emissive_warm` | `#ffd9a0` | 0.0 | 0.40 | emissive `#ffd9a0`, intensity 6 |
| `emissive_cyan` | `#00e5ff` | 0.0 | 0.40 | emissive `#00e5ff`, intensity 5 |
| `emissive_red` | `#ff3b30` | 0.0 | 0.40 | emissive `#ff3b30`, intensity 4 |

**Custom material.** Add to `def.materials`, or pass an object inline as `material`:

```js
materials: {
  paint_sage: { color: '#7f9c86', roughness: 0.42, metalness: 0.0, clearcoat: 0.3 },
  screen_glass: { color: '#0b0d10', roughness: 0.06, metalness: 0.0, clearcoat: 0.8 },
  window_sheet: { color: '#dfe9ee', roughness: 0.05, metalness: 0.0, opacity: 0.25, side: 'double' },
}
```

Custom materials are validated at creation: `metalness`, `roughness`, `opacity`, `clearcoat` and `transmission` must be between 0 and 1, or the build throws. Supported keys: `color`, `metalness`, `roughness`, `clearcoat`, `clearcoat_roughness`, `transmission`, `ior`, `thickness`, `emissive`, `emissive_intensity`, `opacity`, `side` (`'double'`), `tex` (`'brushed'`, `'wood'`, `'weave'`, `'grain'`) and `bump` (bump scale: brushed 0.0012, wood 0.0030, weave 0.0032, grain 0.0024 by default). Any key that needs `MeshPhysicalMaterial` (`transmission`, `clearcoat`, `ior`) switches the material automatically. A double-sided matte material is the usual way to show the inside of a shell, such as a lamp shade reflector.

### 7.9 API mistakes to avoid

| Mistake | Symptom | Correct call |
|---|---|---|
| Leading `export` left in the inline engine | `SyntaxError: Unexpected token 'export'` | In the one-file HTML, remove `export ` from every engine line (section 5.2) |
| `m.box(45, 90, 45)` "centimetres" | A 45-metre box, camera at a strange distance | `m.box(0.45, 0.90, 0.45)` |
| `rot: [90, 0, 0]` written in radians | Wrong tilt | Degrees: `rot: [90, 0, 0]` is a quarter turn |
| Copying a position instead of `m.mirror` | Left and right differ by a typo | Build the +X part, then `m.mirror(part, 'x')` |
| Lathe profile drawn top-down | Inside-out shading | Draw bottom → out → up → in → top |
| A cutter flush with the face it cuts | Missing faces or flicker around the cut | Extend the cutter 2–5 mm past |
| Boolean on an open shell (`open: true`, plane) | Broken or empty result | Use closed solids only |
| `m.array` expecting the original inside | One copy missing or doubled | `array` returns copies only; `mirror` keeps the original |
| `m.mirror` on a part that already has a transformed parent | Copy in the wrong place | Mirror top-level parts, before adding them |
| Loose `type: 'module'` file opened over `file://` | Blank page | Serve over HTTP |
| Forgetting `dims` | Warning; scale unverified | Declare `{ w, h, d }` from the library |
| Reaching for `Math.random()` | Non-repeatable models | Use the seed; `m.fbm` and generators are seeded |

---

## 8. Scene and viewer — `show(result, opts)`

`show` does not just display the model. It produces the **hero render** that the rubric in section 17 judges. A good model in a bad render looks bad, so the viewer is part of the quality system.

```js
const view = show(result, { container: document.getElementById('stage'), lights: 'studio', floor: true });
```

`opts.lights` overrides `def.lights`. `opts.floor: false` hides the floor and the contact shadow (for cut-out renders). `opts.container` defaults to `document.body`.

| Member | What it does |
|---|---|
| `view.setView(name)` | Switch to a camera preset (section 8.2) |
| `view.contactSheet(opts)` | Returns a `<canvas>` with the six-view sheet. `opts`: `clay` (bool), `views` (array), `cols` (3), `cellW` (560), `cellH` (420), `hideFloor` (bool) |
| `view.exportGLB()` | Downloads `<id>.glb` via `GLTFExporter` |
| `view.exportSTL()` | Downloads `<id>.stl` via `STLExporter` (binary) |
| `view.scene`, `view.camera`, `view.renderer`, `view.controls`, `view.root` | Direct access |
| `view.dispose()` | Stops the loop and frees the renderer |

### 8.1 What makes the render look real

Six things are always on. Learn them so you do not fight them:

1. **A seamless backdrop.** The background is a vertical gradient texture (`preset.top` → `preset.bottom`): light above, slightly darker below. There is no horizon line in `studio` and `product`.
2. **A shadow-only floor.** In the studio presets the floor is a `ShadowMaterial`: it receives the key light's shadow and is otherwise invisible. In the outdoor presets the floor is a real coloured ground with distance fog that fades it into the sky colour, so the horizon is soft.
3. **A contact shadow.** A soft dark ellipse sits under the model's footprint. This is the single biggest difference between "a mesh floating in a void" and "an object on a table". The real shadow map adds the cast shadow; the contact pool adds the dark seam where the object meets the floor.
4. **Image-based lighting.** `RoomEnvironment` through `PMREMGenerator` supplies the environment map; `preset.env` sets its strength (0.85–0.95 for studio, 0.25 for night). This is what makes metal reflect a room instead of a black hole, and what gives glaze and glass their soft highlights.
5. **A three-light rig.** Key (defines form, casts the shadow), fill (lifts the shadow side), rim (separates the silhouette from the backdrop). Ratios are in section 12.
6. **Tone mapping.** ACES filmic, exposure 1.0 (0.95–1.02 by preset), sRGB output. Highlights roll off instead of clipping. Shadows are soft: `PCFShadowMap` with a 2048² map fitted tightly to the model, `radius` 6, `normalBias` proportional to model radius.

Renderer facts: pixel ratio capped at 2, `antialias: true`, `preserveDrawingBuffer: true` (needed by the contact sheet and exports). `PCFSoftShadowMap` was removed in three r187; the engine uses `PCFShadowMap`, which is the soft variant in r188.

### 8.2 Light presets

| Preset | Mode | Backdrop (top → bottom) | Ground / fog | Env | Exposure | Key (colour · intensity · direction) | Fill | Rim | Use for |
|---|---|---|---|---|---|---|---|---|---|
| `studio` | sweep | `#f7f7f8` → `#d6d8dd` | — | 0.85 | 1.00 | `#fff3e2` · 2.6 · (−1.1, 1.7, 1.5) | `#dbe6ff` · 0.55 · (1.7, 0.7, 0.7) | `#fff` · 2.0 · (0.3, 1.1, −1.9) | Furniture, hard-surface, metal |
| `product` | sweep | `#f1f2f4` → `#c8ccd3` | — | 0.95 | 1.02 | `#fff` · 2.4 · (−0.8, 1.5, 1.9) | `#e6efff` · 0.5 · (1.6, 0.55, 0.8) | `#fff` · 1.6 · (0.2, 1.0, −1.7) | Single hero objects, soft and bright |
| `outdoor_day` | ground | `#7fb4e8` → `#dce9f4` | `#7f8e76` / `#dce9f4` | 0.70 | 0.95 | `#fff0d8` · 3.0 · (1.0, 2.0, 0.9) | `#cfe4ff` · 0.5 · (−1.0, 0.5, −0.4) | `#fff` · 0.7 · (−0.6, 0.7, −1.3) | Trees, rocks, architecture |
| `sunset` | ground | `#4f639c` → `#f6b98e` | `#7d7368` / `#f6b98e` | 0.55 | 1.00 | `#ff9a5a` · 2.8 · (−1.0, 0.45, 0.9) | `#8fa8ff` · 0.7 · (1.0, 0.6, 0.5) | `#ffd2a1` · 1.4 · (0.2, 0.4, −1.2) | Mood shots |
| `night` | ground | `#070b14` → `#1a2436` | `#111827` / `#1a2436` | 0.25 | 1.00 | `#8fb4ff` · 1.8 · (−0.6, 1.3, 1.0) | `#5a6ea8` · 0.6 · (1.0, 0.5, 0.5) | `#ffd9a0` · 2.0 · (0.4, 0.8, −1.2) | Screens, lamps, night scenes |

Directions are from the model centre. `contact` (0.38–0.6) is the contact-shadow opacity; `shadow` (0.24–0.35) is the opacity of the shadow-only floor. A custom preset passed to `show(result, { lights: myPreset })` needs the same keys (section 12.3).

### 8.3 Camera presets

| Preset | Vertical FOV | ≈ full-frame lens | Direction from target | Padding | Use |
|---|---|---|---|---|---|
| `product` | 30° | 45 mm | (1, 0.5, 1.4) | 1.18 | Default. Slight high three-quarter view |
| `hero` | 35° | 38 mm | (0.75, 0.35, 1.0) | 1.25 | Lower, more dramatic three-quarter |
| `front` | 30° | 45 mm | (0, 0.15, 1) | 1.15 | Front elevation |
| `side` | 30° | 45 mm | (1, 0.15, 0) | 1.15 | Side elevation |
| `back` | 30° | 45 mm | (0, 0.15, −1) | 1.15 | Back |
| `top` | 30° | 45 mm | (0, 1, 0.001) | 1.10 | Plan view |
| `iso` | 45° | 29 mm | (1, 1, 1) | 1.20 | Isometric-style three-quarter |
| `macro` | 40° | 33 mm | (0.6, 0.3, 1) | 1.05 | Close detail; set `camera.target` |

Framing rule: `distance = radius / sin(fov / 2) × padding`, where `radius` is the bounding sphere of the whole model (including handles, cords and rotor blades). `controls.maxPolarAngle` stops the camera at the floor, so you never see under the studio floor.

`def.camera.target` is the point the camera orbits. Set it when the visual centre is not the bounding-box centre: a lamp with a cord on the floor, a chair with a tall back, a tree crown.

### 8.4 Reading the contact sheet

`contactSheet()` renders six views (`hero`, `front`, `side`, `back`, `top`, `iso`) into one image. Call it twice: once with `{ clay: true }` and once with `{}`.

| Sheet | Shows you | Hides from you |
|---|---|---|
| Clay (`clay: true`) | Form, silhouette, proportions, overlaps, gaps, intersections, bevels | Materials, colour balance, texture |
| Material (`clay: false`) | Palette, value grouping, highlights, reflections, emissive parts | Form errors that a dark material hides |

In the clay sheet, look for: a boring silhouette (fix the big forms, not the small ones), parts that vanish in one view (they are hidden inside or too small), a lopsided crown (tree), a cone-shaped tree or blob-shaped rock (generator parameters), and dark slivers at junctions (a part passing through another). In the material sheet, look for: washed-out whites, a material that reads as plastic when it should be metal, more than one loud accent, flat untextured surfaces where wood or fabric should be, and a model that does not separate from its background.

---

## 9. The gate — what the engine proves, and what it checks

The gate is split in two halves on purpose. **Construction** guarantees what it can. **Checks** test the rest.

### 9.1 Guaranteed by the engine (cannot fail)

| Property | How | Evidence |
|---|---|---|
| Grounded: `min y = 0` | `forgeModel` measures the built bounding box and shifts the model | Check `grounded` is reported as *ensured* |
| Centred: bounding-box centre on X, Z = 0 | Same shift | Check `centered` is reported as *ensured* |
| Units in metres, degrees converted | API contract | — |
| Unique `snake_case` names | Every mesh passes through `uniqueName` | Duplicates are auto-renamed and flagged by check `names` |
| Valid materials | Palette lookup; custom values range-checked; unknown names throw | — |
| Deterministic builds | Only seeded PRNG and seeded Perlin noise; no `Math.random` anywhere in the engine | Same file, same seed → same geometry |
| Framing | Camera auto-frames the bounding sphere | — |
| Textures | Procedural and seeded; no external files | — |

### 9.2 Checked by the gate

Reported by `forgeModel` in `result.report` and printed to the console:

| Check | Level | Passes when | Detail on failure |
|---|---|---|---|
| `finite` | HARD | Every vertex coordinate is a finite number | NaN or Infinity in vertex data |
| `triangles` | HARD | At least one triangle | 0 triangles |
| `budget` | HARD | `triangles ≤ def.budget` (default 60000) | `n / budget triangles` |
| `names` | HARD | No duplicate ids; every name matches `^[a-z][a-z0-9_]*$` | Count of auto-renamed duplicates |
| `grounded` | ensured | Always | "ensured by engine (min y = 0)" |
| `centered` | ensured | Always | "ensured by engine (bbox center x,z = 0)" |
| `dims` | HARD if `dims` declared, else SOFT | Built `w, h, d` within ±max(2 mm, 2%) of `def.dims` | Axis-by-axis expected vs built |

**Warnings** (do not fail the model, but must be read):

- `No dims declared…` — scale is unverified. Declare `dims`.
- `N part(s) have automatic names…` — name the parts that matter.
- `N draw calls` over 150 — merge or instance repeated parts.
- `N materials used` over 8 — tighten the palette.
- `N part(s) are smaller than 1.5 mm…` — probably invisible or a mistake.

### 9.3 Report shape

```js
{
  id: 'oak_chair_01',
  name: 'Upholstered oak chair',
  status: 'pass' | 'warn' | 'fail',
  hardFailures: [],                      // ids of HARD checks that failed
  checks: [{ id: 'dims', ok: true, detail: 'within 2% of declared 0.46 × 0.904 × 0.44 m' }, ...],
  warnings: [],
  stats: {
    triangles: 15456, vertices: 18134, parts: 19, drawCalls: 19,
    materials: ['oak_light', 'aluminum_anodized_black', 'fabric_charcoal'],
    bbox: { w: 0.46, h: 0.904, d: 0.44 },
    buildMs: 182
  }
}
```

Status rules: `fail` if any HARD check fails; `warn` if HARD checks pass and warnings exist; `pass` otherwise.

### 9.4 What the gate cannot see — say so

- **Hidden intersections.** Two parts crossing inside the model are fine (and normal at joints). The gate does not ray-cast pairs.
- **Watertightness of arbitrary CSG output.** Inputs are closed by construction and `three-bvh-csg` is reliable, but the gate does not run a manifold test on booleans. Check the clay sheet for holes.
- **Taste.** A dull model passes. A masterful one passes too. The rubric in section 17 is the only judge of that.
- **Physics and printability.** No stress, no fit tolerances, no overhang or support check. Use a slicer for print checks.
- **Texture art.** Procedural maps are subtle by design.

Never write `validation.status = 'pass'` in prose unless the gate ran. In a chat answer, say `pending` and name the checks you could not verify.

---

# Part III — The knowledge

The engine makes a model *correct*. This part makes it *good*. Every rule below has a number or a check, so an AI can apply it without taste.

## 10. Form — nineteen rules

| # | Rule | The number or the check |
|---|---|---|
| F1 | **Silhouette first.** If the model is not readable as three clear shapes at 64 px tall, stop and simplify the big forms. | Look at the clay sheet scaled down to thumbnail size. If you cannot name the object in one second, redesign the primary forms. |
| F2 | **Three levels of detail, 60 / 30 / 10.** Primary forms (body, seat, shade) carry about 60% of the visual weight. Secondary forms (legs, arms, handle) 30%. Tertiary details (a knob, a seam, a fastener) 10%. | Count parts per level. More than ~8 tertiary parts on a 1 m object is clutter. |
| F3 | **Big forms are calm.** The largest surfaces carry no detail. | No fasteners, grooves or logos on the largest uninterrupted face. |
| F4 | **Bevel family.** One set of radii for the whole model: for a 1 m object, `{ 2 mm, 4 mm, 8 mm }`. Small parts 1–2 mm, big panels 4–8 mm. | Radii within one family. A 12 mm bevel next to a 1 mm bevel looks like a mistake. |
| F5 | **Radius scales with the object.** | Use 0.5%–3% of the smallest dimension of the part, clamped to 1–8 mm. Engine defaults (4 mm box, 3 mm cylinder) are in this range for objects 20 cm – 2 m. |
| F6 | **Round what the hand touches, chamfer what the eye reads.** A fillet (round) on a grip, a chamfer or small radius on a technical edge. | Fingers: 3–8 mm round. Machine edges: 1–2 mm. |
| F7 | **Truth to material.** A part in wood looks like wood (straight members, 20–40 mm sections). Sheet metal is thin (1–3 mm) with bends. Plastic is thicker (2–5 mm) with radii. | Choose the palette material first, then size the part. |
| F8 | **Truth to function.** Every part has a job: it carries, joins, covers, grips, glows. | For each part, finish the sentence "this exists to ___". If you cannot, delete it. |
| F9 | **Joints show.** Where two parts meet, give the eye a line: a small recess, a step, a change of material, or a deliberate overlap. | Engine contact rule: parts overlap by ≥ 2 mm, or touch face to face. |
| F10 | **No coplanar faces from different parts.** Two faces on the same plane flicker. | Offset by ≥ 1 mm, or recess one part by 2–5 mm. (Chair: the back panel is recessed 3 mm from the posts.) |
| F11 | **Taper and lean.** Real structure gets thinner toward the end and rarely stands perfectly parallel. | Taper legs 3–6%; incline a backrest 5–12° from vertical when the brief allows. (Use `m.loft` or `rot`.) |
| F12 | **Negative space is a material.** The gap under a chair, inside a handle, under a shade carries the design. | The handle loop, the shade mouth and the space under the seat are as large as they need to be to read. |
| F13 | **Asymmetry needs a reason.** Handles, knobs, spouts, cords are asymmetric by function. Everything else mirrors. | If only one side differs: that is where the handle, button or spout goes. |
| F14 | **One idea per object.** One dominant shape, one accent material, one gesture. | You should be able to describe it in one sentence ("a cone on a brass arc over a black disc"). |
| F15 | **Edge language matches the style.** Minimal: big radii, few parts. Industrial: small radii, fasteners, seams. Luxury: continuous curves, gloss, metal accents. | See the style codex, section 15. |
| F16 | **Ground contact is honest.** Feet sit flat on y = 0. A flat base disc, four legs, or skids — not one point. | In the `front` view the base touches the floor line along a visible width or at clear feet. |
| F17 | **Details are features.** Every tertiary detail has a job: liner, foot ring, rolled lip, collar, ferrule, clamp, dial, lens, plug, LED. | Finish the sentence "it exists to ___". If you cannot, delete it. Three to six per hero model. |
| F18 | **Rims and thickness show.** A vessel has a visible wall and lip; a shade has a rolled edge; a panel shows thickness at its edge. | Rim roll ≥ 1.5 mm on lathed vessels. Add an inner surface wherever the inside can be seen (mug liner, lamp `shade_inner`). |
| F19 | **Joints are designed.** Where a leg meets a seat, a stem meets a shade, an arm meets a body, add the real joint part: ferrule, collar, clamp, tab, apron, clamp block. | Two to five joints per hero model; each is one mirrored or repeated part. Look at the six examples in section 19. |

### 10.1 Bevel cheat sheet

| Situation | Radius | Engine call |
|---|---|---|
| Wood panel, seat, table top | 6–8 mm | `m.box(..., { r: 0.008 })` |
| Metal frame, leg, post | 3–5 mm | `m.box(..., { r: 0.004 })` |
| Small plastic part, button | 1–2 mm | `m.box(..., { r: 0.0015 })` |
| Handle, grip, ring | 3–6 mm | `m.tube` is always round; `m.parts.handle` |
| Turned vessel (mug, bowl) | 2–4 mm on rim and base | `m.lathe(profile, { fillet: 0.0025 })` |
| Disc, puck, lid | 2–3 mm | `m.cyl(r, r, h, { r: 0.003 })` |
| Cutter hole / slot | 1–2 mm on the cutting tool itself | bevel the cutter: `m.box(..., { r: 0.010 })` |

### 10.2 Proportion anchors

- **Chairs:** seat height 0.43–0.46 m; seat depth 0.40–0.46 m; back top 0.80–0.90 m; backrest gap above the seat 0.15–0.25 m for a dining chair.
- **Tables:** height 0.72–0.76 m; top overhang 0.02–0.05 m past the frame; top thickness 0.02–0.04 m.
- **Lamp:** base diameter ≥ 0.35 × shade diameter (it must not tip); shade mouth diameter 0.10–0.18 m; bulb 3–6 cm inside the shade.
- **Vessel (mug, cup):** height ≈ 1.0–1.2 × diameter; wall 3–5 mm; handle gap 25–35 mm wide, 60–80 mm tall.
- **Devices:** aspect (width : height) 1 : 1.2 to 1 : 2 for handheld; thickness 8–20 mm; corner radius 8–12% of width.
- **Drone-like machines:** rotor diameter ≈ 0.45–0.55 × arm span; body length ≈ 0.35 × span; prop clearance to body ≥ 1 cm.

---

## 11. Material and colour

### 11.1 PBR in eight lines

1. **Metalness is 0 or 1** (or close). Bare metal 1.0; paint, plastic, wood, stone, fabric, glass 0. The engine's palette already obeys this.
2. **Roughness is the surface.** Mirror-polished 0.02–0.10; satin/brushed 0.25–0.45; matte plastic 0.5–0.65; wood 0.5–0.65; stone, concrete, fabric, rubber 0.8–0.95.
3. **Glass transmits.** Use `glass_clear` or `glass_frosted` (transmission + IOR 1.5), not a transparent grey solid.
4. **Lights emit.** `emissive_warm`, `emissive_cyan`, `emissive_red` carry `emissiveIntensity` 4–6. A bulb, a screen, an LED strip. Never a whole body.
5. **Clearcoat is a coat, not a material.** Glaze, varnish, car paint: `clearcoat` 0.3–0.8 with low `clearcoat_roughness`.
6. **Value first, hue second.** At a glance the model should still read if converted to greyscale: light object on mid background, or mid on light.
7. **Three to six materials per model, one accent.** Wood + black metal is two. Add one metal accent (brass), one light (emissive), one dark rubber. That is five.
8. **Textures carry the surface, not the colour.** Each textured palette material gets a grey albedo map (0.80–1.00) and a bump map (brushed 0.0012, wood 0.0030, weave 0.0032, grain 0.0024). The map adds micro-detail — grain, brush lines, weave — while colour stays in the palette. A texture cannot fix a dull form.
9. **Large surfaces get a textured material.** Wood, metal, cloth, stone and bark carry texture; plain plastic and ceramic rely on shape and highlights. If one face is a third of the model, give it grain, brushing or weave.

### 11.2 Common material mistakes

| Mistake | Why it looks wrong | Do this instead |
|---|---|---|
| `metalness: 0.5`, `roughness: 0.2` "shiny plastic" | Half-metal reflects the environment but does not behave like a metal | `metalness: 0, roughness: 0.2, clearcoat: 0.4` (`plastic_gloss`) |
| Everything `roughness: 0.15` | Everything looks wet and identical | Vary roughness by material: wood 0.55, metal 0.3, rubber 0.9 |
| White ceramic under a bright key | Blown-out highlights, no form | Use a tinted glaze (`ceramic_sage`), or a softer preset (`studio`) |
| Black plastic with `#000000` | No shading detail | `plastic_dark` is `#2b2d31` — keep dark values at 8–20% |
| Emissive on a large surface | Glows like a lamp | Emissive only on the bulb / strip / LED |
| One flat colour on the largest surface | Reads as plastic or clay, however good the shape | Use a textured palette material (wood, brushed metal, weave, grain); let geometry and reflections do the rest |
| Six competing colours | No focal point | 60% dominant, 30% secondary, 10% accent |

### 11.3 Palette pairings that always work

| Family | Pairing | Accent |
|---|---|---|
| Warm minimal | `oak_light` + `aluminum_anodized_black` | `brass` |
| Dark premium | `walnut` + `aluminum_anodized_black` | `gold`, `emissive_warm` |
| Soft home | `fabric_linen` + `oak_light` | `ceramic_terracotta` |
| Kitchen / product | `ceramic_glaze` or `ceramic_sage` + `steel_brushed` | `rubber_black` |
| Industrial | `concrete` + `cast_iron` + `steel_brushed` | `emissive_red` (one LED) |
| Tech | `plastic_dark` + `carbon_fiber` + `aluminum` | `emissive_cyan` |
| Outdoor | `stone_gray` / `bark` / `foliage_green` + `foliage_light` | `soil` |
| Upholstered oak | `oak_light` + `fabric_charcoal` | `aluminum_anodized_black` |
| Glazed stoneware | `ceramic_sage` + `ceramic_cream` | unglazed `ceramic_terracotta` foot |
| Black and brass | `aluminum_anodized_black` + `brass` | `emissive_warm` (bulb) |
| Toy | `plastic_gloss` + one saturated custom colour | one more saturated colour, nothing else |

### 11.4 Colour rules in numbers

- **60 / 30 / 10:** dominant colour 60% of the visible surface, secondary 30%, accent 10% or less.
- **Value contrast:** object vs background ≥ 15% lightness difference. Dark object → light background (`studio`), light object → use `ceramic_sage`, `oak_light`, or a mid background.
- **Saturation budget:** at most one saturated colour (saturation > 60%) per model. Everything else stays under about 40%.

---

## 12. Light

### 12.1 What the presets are doing

- **Key light:** the sun. It defines the form and casts the only shadow. It comes from about 45° to the side and 35–50° above the front.
- **Fill:** a weaker light from the other side. It lifts the shadow side so form stays readable. Key : fill around 3 : 1 is the product default here.
- **Rim (back) light:** separates the object from the background. A thin bright edge on the top/back silhouette.
- **Environment:** the room. `RoomEnvironment` through the engine gives soft sky-like fill and believable reflections on metal, glass and glaze. Studio presets use 0.85–0.95 because metal needs it to read as metal; outdoor uses 0.70; sunset 0.55; night 0.25.
- **Contact shadow:** a soft dark ellipse under the model's footprint. Without it the model floats, however good the shadow map is.
- **Floor:** in `studio` and `product` it is invisible except for the shadow it catches, so there is no horizon line. In outdoor presets it is a real ground that fades into the sky colour by distance fog.

### 12.2 Colour temperature (approximate)

| Source | Kelvin | ≈ sRGB | Use |
|---|---|---|---|
| Candle / fire | 1800 K | `#ff8a4c` | Mood, night accents |
| Tungsten lamp | 2700 K | `#ffb46b` | Warm interior, `emissive_warm` |
| Warm white LED | 3000 K | `#ffc38a` | Home products |
| Neutral white | 4000 K | `#ffe0c2` | Retail, office |
| Daylight | 5500 K | `#fff5e8` | `key` in studio and outdoor presets |
| Overcast / noon | 6500 K | `#ffffff` | Neutral reference |
| Shade / blue sky | 8000–10000 K | `#d5e2ff` → `#bcd0ff` | Fill and rim in `product` and `studio` |

Rule: **warm key, cool fill** reads as natural. Warm key + warm fill reads as sunset. Cool key + warm rim (the `night` preset) reads as night.

### 12.3 Contrast recipes

| Look | Key : fill | Environment | Preset |
|---|---|---|---|
| Clean product | 3 : 1 – 4 : 1 | 0.95 | `product` |
| Soft furniture | 3 : 1 | 0.85 | `studio` |
| Bright outdoor | 5 : 1 | 0.70 + ground and sky | `outdoor_day` |
| Dramatic | 6 : 1 – 8 : 1 | 0.55 | `sunset` (add a custom `rim` if needed) |
| Night | 2 : 1 | 0.25 | `night` |

To add a custom preset, pass a full preset object to `show(result, { lights: myPreset })` with the same shape as `LIGHT_PRESETS`: `{ mode: 'sweep' | 'ground', top, bottom, exposure, env, contact, shadow, key, fill, rim }`, plus `floor` and `fog` for `ground`. The engine ships the five presets in section 8.2; use them unless the brief asks for a mood they cannot give.

---

## 13. Camera and composition

### 13.1 Focal length ↔ field of view (full-frame 36 × 24 mm)

Three.js `fov` is the **vertical** field of view. Formula: `fov = 2 · atan(12 / f)` degrees.

| Lens | Vertical FOV | What it does | Engine preset |
|---|---|---|---|
| 24 mm | 53.1° | Exaggerated perspective, big foreground, dramatic | — |
| 28 mm | 46.4° | Loose, environment shows | `iso` (45°) |
| 33 mm | 40.0° | Close detail with context | `macro` (40°) |
| 38 mm | 35.2° | Natural, slightly dramatic hero | `hero` (35°) |
| 45 mm | 29.9° | Calm product look, least distortion | `product`, `front`, `side`, `top` (30°) |
| 50 mm | 27.0° | Neutral, "as the eye sees" | — |
| 85 mm | 16.1° | Compressed, flat product shot | — |

Product shots live in the 35–50 mm band. Wide lenses distort straight edges; long lenses flatten form. The presets stay in the safe band.

### 13.2 Composition rules

1. **Three-quarter view first.** The default `product` and `hero` cameras sit 35–60° off the front axis and slightly above. Both the front and one side read at once.
2. **Eye level for furniture.** A seated or standing eye is 0.9–1.5 m above the floor. `product` and `studio` look slightly down on the object, which shows seat and table tops well. For a true eye-level elevation, use `front` or `side` with `camera.target` at about `[0, 1.1, 0]`, or add a custom entry to `CAMERA_PRESETS` in the engine.
3. **Padding 15–25%.** The engine frames with 1.18–1.25 padding. Objects clipped by the frame edge look accidental.
4. **Ground line below centre.** The horizon/floor line sits in the lower half or at mid-height, never cutting the object in half.
5. **One subject.** No props unless the brief asks for a scene. The floor's only job is the contact shadow.
6. **The contact sheet is the real test.** A model that reads from all six views is composed well in form. A model that only reads from the hero view has a hidden-face problem.

### 13.3 Reading each contact-sheet view

| View | Ask yourself |
|---|---|
| `hero` | Does it look like what it is? Is the focal detail visible? |
| `front` | Is it symmetric? Does it sit flat on the floor? Are heights right? |
| `side` | Do depth and lean read correctly? Does the silhouette differ from the front (not a rectangle)? |
| `back` | Is the back deliberately finished, or an unfinished afterthought? (The drone's battery bay and the chair's recessed back panel live here.) |
| `top` | Is the plan view clean and symmetric? Do parts collide or leave gaps? |
| `iso` | Do all three axes read? Are there parts floating or intersecting? |

---

## 14. Dimension library

Use these numbers. If the brief gives a size, the brief wins. If it gives none, use the midpoint of the class range. All values in metres. These are the values behind **Law 3 (one truth per number)**.

### 14.1 Tabletop and small objects

| Object | Size (m) | Notes |
|---|---|---|
| Mug | D 0.082, H 0.095, wall 0.004, handle gap 0.030 | Handle stands 0.032–0.036 off the body |
| Cup / tumbler | D 0.075, H 0.100 | |
| Plate | D 0.270, H 0.025 | Rim 0.012 high, well 0.008 deep |
| Bowl | D 0.150, H 0.065, wall 0.005 | |
| Wine glass | H 0.200, bowl D 0.065, stem D 0.008, foot D 0.075 | |
| Bottle 750 ml | D 0.075, H 0.300, neck D 0.029 | |
| Coaster | D 0.095, thick 0.008 | |
| Book (hardcover) | 0.152 × 0.229 × 0.025 | A5-ish |
| Pen | L 0.140, D 0.010 | |
| Fork / spoon | L 0.190 | |
| Smartphone | 0.071 × 0.147 × 0.008 | Corner radius 0.009 |
| Laptop 14" | 0.320 × 0.220 × 0.015 closed; open H 0.220 | |
| Headphones | band arc 0.180, cup D 0.080 | |
| Desk lamp | base D 0.156, H 0.400, shade D 0.140 | See section 19.3 |
| Speaker (bookshelf) | 0.180 × 0.300 × 0.230 | |
| Vase | H 0.250, D 0.130, mouth 0.060 | |
| Candle | D 0.070, H 0.090 | |
| Teapot | body D 0.150, H 0.140, spout +0.060 | |
| A4 sheet | 0.210 × 0.297 | A3 0.297 × 0.420, A5 0.148 × 0.210 |
| Credit card | 0.0856 × 0.0540 × 0.0008 | |

### 14.2 Furniture

| Object | Size (m) |
|---|---|
| Dining chair | seat 0.45 × 0.45 at H 0.45; back top 0.87; leg 0.035–0.040 square |
| Armchair | 0.750 × 0.800, seat H 0.42, arm H 0.62, back H 0.85 |
| Stool | seat D 0.35, H 0.45 |
| Dining table (4–6 seats) | 1.400 × 0.900, H 0.750, top 0.030 |
| Dining table (6–8 seats) | 1.800 × 0.950, H 0.750 |
| Desk | 1.200–1.600 × 0.700, H 0.730 |
| Coffee table | 1.000 × 0.550, H 0.420 |
| Side table | 0.450 × 0.450, H 0.550 |
| Sofa (3-seat) | 2.100 × 0.900, seat H 0.42, arm H 0.62, back H 0.80 |
| Bed (double) | mattress 1.500 × 2.000, H 0.50; headboard H 1.00 |
| Bedside cabinet | 0.450 × 0.400, H 0.550 |
| Bookshelf | 0.800 × 0.300 × 1.800, shelf 0.022 |
| Wardrobe | 1.000 × 0.600 × 2.000 |
| Drawer front | 0.600 wide × 0.180 high × 0.020 |
| Rug | 2.000 × 3.000, thick 0.012 |

### 14.3 Architecture

| Object | Size (m) |
|---|---|
| Interior door | 0.800–0.900 × 2.000–2.100, thick 0.040 |
| Front door | 0.900–1.000 × 2.100, thick 0.050 |
| Ceiling height | 2.500–2.800 |
| Window sill height | 0.900; window head 2.100 |
| Stair riser / tread | 0.180 / 0.280 (comfort: 2·riser + tread ≈ 0.63) |
| Stair width | 0.900–1.000 |
| Railing height | 1.000–1.100; baluster spacing ≤ 0.100 |
| Countertop | H 0.900, D 0.600, thick 0.030 |
| Kitchen upper cabinets | bottom at H 1.400, D 0.350 |
| Brick | 0.215 × 0.065 × 0.1025 (with 10 mm mortar: module 0.225 × 0.075) |
| Floor tile | 0.300 or 0.600 square, thick 0.010 |
| Garage door | 2.400 × 2.100 |
| Shipping container 20 ft | 6.060 × 2.440 × 2.590 |

### 14.4 Vehicles and machines

| Object | Size (m) |
|---|---|
| Car (sedan) | 4.500 × 1.800 × 1.450, wheelbase 2.700, wheel D 0.650 |
| Small car | 3.800 × 1.700 × 1.500 |
| Bicycle | L 1.700, H 1.000, wheel D 0.680, tyre width 0.035 |
| Kick scooter | L 1.000, H 1.050, wheel D 0.120 |
| Mini quadcopter | span 0.390, body 0.130 × 0.170, prop D 0.150, height 0.100 |
| Camera (mirrorless) | body 0.130 × 0.090 × 0.070, lens D 0.070 × L 0.080 |
| Power drill | L 0.200, H 0.250, chuck D 0.045 |
| Wheelchair wheel | D 0.600, push rim D 0.520 |

### 14.5 People — for scale only (adult, 1.75 m)

| Part | Size (m) |
|---|---|
| Total height | 1.750 |
| Head | H 0.230, W 0.150, D 0.190 |
| Eye height | 1.630 |
| Shoulder width | 0.460 |
| Upper arm / forearm / hand | 0.300 / 0.260 / 0.190 |
| Foot | L 0.265, W 0.095 |
| Hip to floor | 0.900; thigh 0.450; shin 0.400 |

Hand reach (for handle placement): comfortable grip zone 0.85–1.15 m above the floor, 0.45–0.65 m in front of the body. Door handle height 1.000–1.050.

### 14.6 Nature

| Object | Size (m) |
|---|---|
| Mature oak | H 15–20, crown D 12, trunk D 0.8 |
| Young oak | H 5–7, trunk D 0.25–0.35, crown D 4–7 |
| Leaf | L 0.080–0.120, W 0.050–0.070 |
| Apple | D 0.075–0.085 |
| Boulder | 0.4–1.2 |
| Pebble | 0.02–0.08 |
| Grass blade | H 0.050–0.100, W 0.004 |
| Pine | H 20–25, crown D 5 |
| Bush | H 0.8–1.4, D 1.0–1.5 |

### 14.7 Standard hardware (for fasteners, holes, cut-outs)

| Item | Size (m) | Notes |
|---|---|---|
| M3 screw | shaft 0.003, head 0.0055, pitch 0.0005 | `m.parts.screw({ d: 0.003 })` |
| M4 screw | shaft 0.004, head 0.007, pitch 0.0007 | Default `parts.screw` |
| M5 screw | shaft 0.005, head 0.0085, pitch 0.0008 | |
| M6 screw | shaft 0.006, head 0.010, pitch 0.0010 | |
| M8 screw | shaft 0.008, head 0.013, pitch 0.00125 | |
| USB-C | 0.0084 × 0.0026 | |
| USB-A | 0.012 × 0.0045 | |
| AA battery | D 0.0145, L 0.0505 | |
| SD card | 0.024 × 0.032 × 0.0021 | |
| Shoelace eyelet | D 0.005 | |
| Door hinge | 0.080 × 0.012 | |

**Wall thickness minimums:** hard-surface modelled shell 1.2 mm; FDM printing 1.2–2 mm (3 perimeters); injection-moulded look 2–4 mm; ceramic 3–6 mm; real glass 3–6 mm; sheet metal 1–3 mm.

---

## 15. The style codex

Style words in a brief are not decoration. They map to concrete geometry, material, light and camera choices.

| Style word | Geometry | Materials | Light / camera |
|---|---|---|---|
| **Minimal** | Few parts (≤ 8 for a 1 m object). Large radii (4–8 mm). No visible fasteners. Flat calm faces. | 2–3: one body colour, one metal or wood, one neutral | `studio`, `product`; hero 3/4 |
| **Industrial** | Exposed fasteners (`parts.screw`), 1–2 mm chamfers, visible seams, ribs, vents | `cast_iron`, `steel_brushed`, `concrete`, `aluminum_anodized_black` | `studio`; lower camera (`hero`) |
| **Luxury** | Continuous curvature (lathe with fillets, loft with smooth sections), thin metal accents, precise 1 mm reveals | `walnut`, `leather_brown`, `brass`, `gold`, `glass_clear` | `night` or `studio`; `hero`; fewer highlights, softer |
| **Organic** | Taper, bend, SDF with `smoothUnion`, few straight lines | `ceramic_glaze`, `ceramic_terracotta`, `oak_light`, `stone_gray` | `product` soft; `hero` |
| **Technical** | Thin walls, ribs, vents, precise 1 mm bevels, labels as separate parts, exact dimensions | `aluminum`, `plastic_dark`, `steel_brushed`, `rubber_black` | `studio`; `iso` or `front` |
| **Toy** | Oversize radii (10 mm+), chunky proportions, no sharp tips, simple silhouettes | `plastic_gloss` + 2 saturated custom colours | `product` bright; `hero` |
| **Retro** | Rounded boxes and turned forms, chrome, big buttons, slotted details | `plastic_gloss`, `steel_polished`, `leather_brown`, warm custom colours | `sunset` or warm `studio`; `product` |
| **Scandi** | Light wood, thin legs that splay slightly, soft rectangular panels, honest joints | `oak_light`, `pine`, `fabric_linen`, `aluminum_anodized_black` (small) | `studio` bright; `product` |
| **Brutalist** | Heavy blocks, deep bevels (8–12 mm), visible mass, recessed panels | `concrete`, `stone_gray`, `cast_iron` | `outdoor_day` or hard `studio`; low camera |
| **Futuristic** | Smooth squircle lofts, floating parts with hidden joins, thin light strips | `plastic_dark`, `aluminum_anodized_black`, `emissive_cyan` | `night`; `hero`; dark background |
| **Rustic** | Slightly irregular (`m.scatter`, `m.rock`), thick sections, visible grain | `walnut`, `bark`, `cast_iron`, `brass` (aged) | `outdoor_day` or `sunset` |
| **Playful** | Asymmetric accent (one handle, one knob), mixed but calm colours, big radii | 3 pastel custom colours + `oak_light` | `product`; `hero` |

---

## 16. Pattern recipes

Each recipe is a construction that is known to work. Start from the closest one instead of building from zero.

### 16.1 Vessel — lathe + fillet + swept handle

*Use for:* mugs, cups, vases, bowls, planters, lamp bases, knobs, bottle silhouettes.

```js
const body = m.lathe([
  [0.000, 0.000], [0.035, 0.000], [0.041, 0.006], [0.041, 0.088], [0.040, 0.095],
  [0.038, 0.095], [0.037, 0.088], [0.037, 0.020], [0.032, 0.014], [0.000, 0.014],
], { fillet: 0.0022, seg: 64, material: 'ceramic_sage', name: 'mug_body' });
```

- *Numbers:* wall 3–5 mm; rim lip 2–3 mm wide; foot ring 3–6 mm; height ≈ 1.0–1.2 × diameter.
- *Pitfalls:* profile drawn top-down (inside-out); `fillet` larger than half the shortest profile segment; handle ends not buried at least one handle-radius into the body.

### 16.2 Furniture — frame, panels, mirror

*Use for:* chairs, tables, shelves, stools, benches, cabinets.

```js
const seatY = 0.45;                                   // one truth for the seat height
const seat = m.box(0.46, 0.036, 0.44, { r: 0.008, material: 'oak_light', pos: [0, seatY - 0.018, 0], name: 'seat_panel' });
const leg  = m.box(0.036, seatY, 0.036, { r: 0.005, material: 'aluminum_anodized_black', pos: [0.195, seatY / 2, 0.185], name: 'leg' });
const legs = m.mirror(leg, ['x', 'z']);
```

- *Numbers:* see section 14.2. Seat top = `seatY`; leg height = `seatY`; back top 0.85–0.87 for dining.
- *Pitfalls:* legs crossing a seat top (surface at the same height) → put posts on the seat or beside it; coplanar back panel → recess it 3 mm; a full-height leg that sits flush with a rounded seat edge exposes a dark sliver of its face.

### 16.3 Soft product — squircle loft with part lines

*Use for:* speakers, mice, earbuds cases, power banks, bottles, soap dishes, modern lamps.

```js
const body = m.loft([
  m.ring(56, 0.046, 0.038, { exp: 4, y: 0.000 }),
  m.ring(56, 0.054, 0.045, { exp: 4, y: 0.022 }),
  m.ring(56, 0.054, 0.045, { exp: 4, y: 0.118 }),
  m.ring(56, 0.049, 0.041, { exp: 4, y: 0.140 }),
], { material: 'fabric_charcoal', name: 'speaker_body' });
const topPlate = m.cyl(0.046, 0.048, 0.012, { r: 0.004, seg: 56, material: 'aluminum_anodized_black', pos: [0, 0.143, 0], name: 'top_plate' });
const dial = m.parts.knobSkirted({ r: 0.022, h: 0.016, pos: [0, 0.149, 0], name: 'volume_dial' });
const base = m.cyl(0.047, 0.049, 0.008, { r: 0.003, seg: 56, material: 'aluminum_anodized_black', pos: [0, 0.004, 0], name: 'base_ring' });
return m.group('speaker', [body, base, topPlate, dial]);
```

- *Numbers:* `exp` 4 for a soft modern section, 6–8 for a boxier one; taper 3–8 mm per section; a 2–4 mm dark or metal "part line" (a slightly smaller or larger ring) makes two shells read as a designed object.
- *Pitfalls:* rings of different point counts (must match); a section below the cap that is wider than the cap (produces an overhang the cap cannot close); forgetting `flip: true` if the loft shades inside-out.

### 16.4 Mechanical — CSG features and a gear

*Use for:* enclosures with bays or vents, plates with holes, brackets, anything with a toothed wheel.

```js
const plate = m.box(0.24, 0.06, 0.16, { r: 0.006, material: 'aluminum', name: 'housing' });
const bay = m.box(0.08, 0.09, 0.07, { r: 0, material: 'aluminum', pos: [0.060, 0, 0], name: 'bay_cutter' }); // 30 mm taller than the plate: sticks out both sides
const housing = m.csg('subtract', plate, bay, { name: 'housing_bayed' });
const gear = m.extrude(m.shape.gear({ teeth: 24, radius: 0.050, toothDepth: 0.007, bore: 0.012 }), 0.012, { bevel: 0.0015, material: 'brass', pos: [0.060, 0, 0], rot: [0, 0, 0], name: 'gear' });
```

- *Numbers:* gear teeth 12–40; tooth depth 8–15% of radius; bore 20–30% of radius; extrusion thickness 3–6 mm for small gears.
- *Pitfalls:* coplanar cutters (see 7.4); cutting a shape whose bevel is bigger than the feature; assuming the boolean output is beveled.

### 16.5 Organic form — SDF with smooth unions

*Use for:* soap, stones, handles, sculpted ceramics, cushions, blobs melted onto a body.

```js
const lobe = (x, y, r) => m.sd.sphere(x, y, 0, r);
const body = m.sd.smoothUnion(m.sd.smoothUnion(lobe(-0.050, 0.040, 0.036), lobe(0, 0.045, 0.042), 0.022), lobe(0.050, 0.040, 0.036), 0.022);
const formed = m.sd.displace(body, 0.0025, 22, 3);
const cut = m.sd.smoothSubtract(formed, m.sd.sphere(0, 0.105, 0, 0.046), 0.018);
return m.sdf(cut, { center: [0, 0.045, 0], size: [0.21, 0.12, 0.12], res: 56, material: 'ceramic_glaze', name: 'soap_dish' });
```

- *Numbers:* `k` (blend size) 5–30 mm for hand-sized objects — bigger `k` means a softer melt; `res` 40–64; noise amplitude 1–2% of the main dimension. The sampling box must be 10–20% larger than the shape on every side.
- *Pitfalls:* a box that clips the shape (flat cut faces); `res` too low (lumpy); forgetting the gradient normals are already smooth (do not recompute flat normals).

### 16.6 Rock, cliff pieces, rubble — `m.rock`

```js
const boulder = m.rock({ size: [0.70, 0.45, 0.55], rough: 0.38, res: 44, material: 'stone_gray', name: 'boulder' });
const pebbles = m.scatter(m.rock({ size: [0.05, 0.03, 0.04], rough: 0.5, res: 20, material: 'stone_gray', name: 'pebble_seed' }),
  { count: 14, extent: [0.5, 0.35], y: 0, scaleMin: 0.6, scaleMax: 1.5, name: 'pebbles' });
```

- *Numbers:* `rough` 0.25–0.5; `res` 20–28 for pebbles, 36–48 for boulders. The result always fits `size` exactly.
- *Pitfalls:* `rough` above 0.7 turns the rock into noise soup; pebbles larger than 8 cm stop reading as debris.

### 16.7 Plant — `m.tree` and `m.scatter`

```js
const oak = m.tree({ height: 6.5, trunkR: 0.15, levels: 4, fork: 3, angle: 32, lengthFalloff: 0.72, radiusFalloff: 0.62, leafScale: 1.0, name: 'oak' });
```

- *Numbers:* `levels` 3 = ~6k triangles and an open crown; `levels` 4 = ~16k–25k and a full crown. `fork` 3 gives a wide oak; 2 gives a slimmer, taller tree. `height` 5–7 for a young tree.
- *Pitfalls:* budget overruns at `levels` 5 (roughly ×4 triangles); `angle` above 50° makes branches droop into the ground.

### 16.8 Architecture element — frame, sheet, module

```js
const frame = m.parts.frame({ w: 1.000, h: 1.200, t: 0.050, d: 0.090, r: 0.004, material: 'oak_light', name: 'window_frame' });
const glass = m.plane(0.900, 1.100, { material: { color: '#dfe9ee', roughness: 0.05, metalness: 0, opacity: 0.22, side: 'double' }, pos: [0, 0, 0.010], name: 'window_glass' });
const sill  = m.box(1.080, 0.030, 0.140, { r: 0.004, material: 'oak_light', pos: [0, -0.615, 0.025], name: 'window_sill' });
return m.group('window', [frame, glass, sill]);
```

- *Numbers:* window 1.0 × 1.2 m above a 0.9 m sill; frame member 40–60 mm wide, 70–100 mm deep; glass 2–5 mm behind the frame's front face.
- *Pitfalls:* glass using `transparent` without `side: 'double'` disappears from the back; a plane's zero thickness is acceptable only for glass and paper-decals; do not boolean a plane.

### 16.9 Where the recipes end

These nine cover most briefs: vessels, furniture, soft products, mechanisms, organic sculpted forms, natural rock, plants, architecture. For anything else, **compose**: a lamp is a vessel (base) + a tube (stem) + a vessel (shade) + parts (bulb). A drone is a rounded box + a boolean + mirrored groups + a part (rotor blade). Composition is the engine's native mode of thought.

---

## 17. Critique and the loop

### 17.1 The three-pass loop

1. **Pass 1 — numbers.** Run `forgeModel`. If `status` is `fail`, fix the HARD checks. Priority: `finite` → `triangles` → `dims` → `budget` → `names`. Re-run.
2. **Pass 2 — eyes.** Call `contactSheet({ clay: true })` and `contactSheet()`. Read each view with the table in 13.3 and the rubric in 17.2. Note at most three defects. Fix them in the code. Re-run both witnesses.
3. **Pass 3 — polish.** Only if the model already passes and reads: add the *one* detail that tells the story (the accent material, the knob, the seam, the light), then re-run both witnesses once more.

**Stop rules.** Stop when the gate passes and the three most visible defects from pass 2 are fixed. Do not polish a model that still fails the gate. Do not run more than three passes without a change of plan: if the same defect survives two fixes, the construction is wrong, not the parameter.

### 17.2 The rubric — what to check in the render

| # | Question | Fail if |
|---|---|---|
| R1 | At thumbnail size, can I name the object in one second? | No |
| R2 | Does the silhouette differ between front, side and top views? | Two views look like the same rectangle |
| R3 | Is there one clear primary form? | Three forms of equal weight compete |
| R4 | Are the largest surfaces calm? | More than 2 small details on the largest face |
| R5 | Is the detail hierarchy 60 / 30 / 10? | Hundreds of tiny parts; or none |
| R6 | Do the bevels belong to one family? | A 12 mm radius on a 2 mm part, or a sharp edge on a soft object |
| R7 | Do parts visibly meet? | A visible gap or a floating part |
| R8 | Any dark slivers or flicker lines at junctions? | A part crossing a surface, or coplanar faces |
| R9 | Does the object touch the floor with a believable base? | Single point contact; shadow detached |
| R10 | Is the palette 3–6 materials with one accent? | More than 8 materials; or two equal accents |
| R11 | Do materials look like what they are (metal, wood, glass, cloth)? | Grey plastic everywhere; glass that is not transparent |
| R12 | Is the value separation from the background clear? | Object and background merge in the material sheet |
| R13 | Is the back view a designed view? | The back is an open shell or a flat afterthought |
| R14 | Is there exactly one detail a person would notice first and like? | Nothing stands out; or several things fight |
| R15 | Is the render grounded: contact shadow under the base, soft cast shadow? | The model floats; a hard black shadow; no shadow at all |
| R16 | Do the largest surfaces carry texture where the material should (wood, cloth, stone, bark, brushed metal)? | The big faces read as flat colour |

### 17.3 About AI eyes

If you are a multimodal model, you can look at the contact sheet directly. Treat what you see as a **hint**: "the left side looks darker" may be a shadow, not a material error. Verify any visual suspicion in the geometry (check the numbers in the code) before you "fix" it — most wrong fixes come from misreading lighting as geometry. If you cannot view images, rely on the gate, the stats and your own arithmetic (compute the bounding boxes of key parts from the code), and say in your answer that the visual check was not done.

---

# Part IV — Practice

## 18. Operator protocol — how an AI fulfils a request

### 18.1 The twelve steps

1. **Parse the brief.** Extract: the object, its function, its style words, any explicit size, must-have parts, and forbidden things. If a size is given, write it down in metres. If a size is missing, pick the midpoint of the class range from section 14 and say so in a comment.
2. **Choose the class and the dims.** Write `dims` before you write geometry. This is your target; the gate checks it.
3. **Pick the recipe, the palette, the lights and the camera.** Closest pattern in section 16; palette pairing in 11.3 (3–6 materials); presets from section 8.
4. **Lay out the single HTML file.** Start from the skeleton in section 5.2. Paste the engine from Appendix A and remove the leading `export ` on each line. The model goes at marker 2 as `const MODEL = { … }`. You never edit anything above marker 2.
5. **Block the primary forms.** Write the 3–6 large parts first (`seat_frame`, `body_shell`, `shade_outer`, `mug_body`). Check in your head: do their bounding boxes touch or overlap by ≥ 2 mm? Put shared numbers in variables (`const seatTop = 0.44`).
6. **Add secondary forms.** Legs, arms, handle, stem, canopy, arms, back posts. Use `m.mirror` / `m.array` for every repeated part. Keep the point of symmetry at x = 0 (and z = 0 where it makes sense).
7. **Add tertiary details that are real.** Not decoration: a liner, a foot ring, a rolled lip, a ferrule, a collar, a dial, a lens, a plug, a ferrule cap, an LED, a clamp. Three to six per hero model. Each takes one material or one cut. Stop there.
8. **Apply the edge family.** Pass `r` from one family (2 / 4 / 8 mm). Boolean cutters get their own radius and run 2–5 mm past the surface.
9. **Set the palette.** 3–6 materials from section 7.8. Check: one accent, one emissive at most. Textured materials (wood, metal, fabric, stone, bark) are free realism — prefer them for large surfaces.
10. **Run the gate.** In a browser or in a headless run: `forgeModel(MODEL)`. Fix every HARD failure (`finite` → `triangles` → `dims` → `budget` → `names`). When `dims` fails, copy the built `bbox` back into `dims` only if the built size is the intended one; otherwise fix the geometry.
11. **Run both witnesses.** Clay sheet, then material sheet. Fix the three most visible defects in the priority order of section 17. Re-run.
12. **Deliver.** One fenced `html` block with the complete file (skeleton + engine + model). Then at most three short lines: the design idea; the gate status with real numbers (or `pending`); what you could not verify.

### 18.2 The prompt — paste to any AI, with this file attached

```text
You are the modeling AI for FORGE-2, the AI-only 3D modeling engine defined in threejs.md.
Read threejs.md before you answer. It is the operating manual: the API (section 7),
the presets (section 8), the gate (section 9), the design rules (Part III) and the
worked examples (section 19).

Brief:
<one paragraph: object, function, style words, size if you know it>

Deliverable: ONE HTML file that opens in a browser and shows the finished model.
- Use the skeleton in section 5.2 exactly: import map, styles, #stage, #cap, #err.
- Paste the engine from Appendix A into the module script, unchanged except that the
  leading "export " is removed from every line. Do not edit the engine.
- Put your model at marker 2 as: const MODEL = { id, name, brief, seed, lights, camera,
  dims, materials, budget, build(m) { ... } };  Keep the run block unchanged.

Do this:
1. Follow the operator protocol in section 18.1.
2. Build the closest pattern from section 16. Use the dimension library (section 14)
   for every real-world number. Declare dims { w, h, d } in metres.
3. Aim for hero quality: every large surface has a textured palette material; every
   junction is designed (liner, collar, ferrule, clamp, tab, plug); every part has a
   job. Compare with the six worked examples in section 19 — match their level.
4. Check your own code against the API tables in section 7 — parameter names and
   defaults must match exactly. Do not invent API calls.
5. If you can run code: open the HTML in a browser (or run forgeModel and show in a
   test page), fix every HARD failure, look at the clay and material views, and fix
   the three most visible defects. Report the real report line (status, triangles,
   parts, bbox, buildMs).
6. If you cannot run code: verify dims and grounding by arithmetic, and say so.

Answer format:
- One fenced html block with the complete file. No other code, no extra files.
- Then at most three short lines: the design idea in one line; the gate status
  (pass / warn / fail / pending) with the numbers you know; what you could not verify.

Never claim the gate passed if you did not run it. Never hide a failure.
```

### 18.3 What a good answer looks like

- The file opens by itself. Title, caption, orbit viewer, working shadows. No console errors, no missing file.
- **The engine is byte-for-byte Appendix A** (minus `export`). The run block is unchanged. Only the model block differs between two good answers.
- The model block is ≤ 110 lines of JavaScript, ≤ 19 kB. If it is longer, the model is overbuilt or the parts are not mirrored.
- Every number is explainable: from section 14, from the brief, or a named variable in the file.
- `dims` matches the geometry within 2% (the gate proves it).
- Parts have purpose names: `seat_frame`, `mug_liner`, `battery_pack`, `shade_outer`, `front_arm_bell`, never `mesh_3`.
- The report line is copied from the real run: `pass · 15,456 tris · 19 parts · bbox 0.46 × 0.904 × 0.44 m · 182 ms`.
- The honesty line names what was not checked (for example: "not run in a browser; dims verified by arithmetic").

---

## 19. Worked examples

Six finished models. Every one is a **one-file HTML** in `demo/html/<name>.html` (65–75 KB), built from the same skeleton, the same engine (Appendix A) and the model block below. All six passed the gate in a real Chromium run, and the render shown for each was inspected. The numbers are copied from the final recorded run; build times vary from run to run.

| # | Model | Recipe | Tris | Parts | Materials | Build | HTML |
|---|---|---|---|---|---|---|---|
| 19.1 | Stoneware mug | Lathe body + inner liner + foot ring + swept handle | 18,304 | 4 | 3 | 63 ms | `demo/html/mug.html` |
| 19.2 | Upholstered oak chair | Turned frame + panels + cushion + mirrored sets | 15,456 | 19 | 3 | 182 ms | `demo/html/chair.html` |
| 19.3 | Arc desk lamp | Turned base + tube + double-wall lathe + emissive bulb + plug | 39,732 | 16 | 6 | 134 ms | `demo/html/lamp.html` |
| 19.4 | Mini camera quadcopter | Rounded body + CSG bay + mirrored arm assemblies | 31,280 | 47 | 8 | 146 ms | `demo/html/drone.html` |
| 19.5 | Young oak tree | Seeded generator: trunk, roots, branches, leaf clumps | 39,400 | 3 | 3 | 187 ms | `demo/html/tree.html` |
| 19.6 | Field boulder | SDF + surface nets, three bodies | 14,812 | 3 | 1 | 170 ms | `demo/html/rock.html` |

Each code block is the model exactly as it appears in the HTML file: `export default` is replaced by `const MODEL =`. The engine above it and the run block below it are the same in every file.

### 19.1 Stoneware mug

![Ceramic mug rendered with the one-file viewer](shots/mug.png)

**Brief:** A sage-glazed stoneware mug with a cream glazed interior and an unglazed foot. 95 mm tall, thick rounded handle.

**Gate:** `PASS · 18,304 tris · 4 parts · 3 materials · bbox 0.1262 × 0.0955 × 0.0824 m · 63 ms`

Four parts, three materials. The body is one closed lathe that rolls over the rim and down the inside; a second lathe, 1 mm inside, gives the cream glaze line; a third, in unglazed terracotta, makes the foot ring; the handle is one swept tube whose ends stop inside the wall.

```js
// Stoneware mug — sage glazed body, cream glazed interior, unglazed foot ring, thick pulled handle.
const MODEL = {
  id: 'mug_stoneware_01',
  name: 'Stoneware mug',
  brief: 'A sage-glazed stoneware mug with a cream glazed interior and an unglazed foot. 95 mm tall, thick rounded handle.',
  seed: 1,
  lights: 'product',
  camera: { preset: 'product', target: [0, 0.048, 0] },
  dims: { w: 0.126, h: 0.096, d: 0.082 },
  budget: 20000,

  build(m) {
    // Body: outer wall, rolled rim, inner wall one surface.
    const body = m.lathe([
      [0.000, 0.006], [0.033, 0.006], [0.0395, 0.012], [0.0412, 0.050], [0.0412, 0.086],
      [0.0407, 0.092], [0.0395, 0.0955], [0.0382, 0.0955], [0.0374, 0.092], [0.0372, 0.030],
      [0.0320, 0.016], [0.000, 0.014],
    ], { fillet: 0.0016, seg: 72, material: 'ceramic_sage', name: 'mug_body' });

    // Cream liner: 1 mm inside the wall, up to 1 mm under the rim. This is the dipped glaze line.
    const liner = m.lathe([
      [0.000, 0.0150], [0.0300, 0.0168], [0.0357, 0.022], [0.0362, 0.060], [0.0366, 0.088],
      [0.0374, 0.0928], [0.0380, 0.0948],
    ], { fillet: 0.0010, seg: 72, material: 'ceramic_cream', name: 'mug_liner' });

    // Unglazed clay foot ring: the bottom edge and the first 10 mm of the wall.
    const foot = m.lathe([
      [0.000, 0.000], [0.033, 0.000], [0.0395, 0.0006], [0.0406, 0.004], [0.0406, 0.010], [0.0400, 0.0115],
    ], { fillet: 0.0010, seg: 72, material: 'ceramic_terracotta', name: 'mug_foot' });

    // Handle: pulled, round section, both ends buried in the wall.
    const handle = m.tube([
      [0.040, 0.078, 0], [0.056, 0.084, 0], [0.071, 0.074, 0], [0.079, 0.054, 0],
      [0.075, 0.032, 0], [0.060, 0.019, 0], [0.036, 0.021, 0],
    ], 0.0058, { seg: 64, radial: 20, material: 'ceramic_sage', name: 'mug_handle' });

    return m.group('mug', [foot, body, liner, handle]);
  },
};
```

Copy: the visible interior is its own surface, not a flipped outer shell. Every material is a real ceramic state (glaze, glaze, raw clay).

---

### 19.2 Upholstered oak chair

![Upholstered oak chair rendered with the one-file viewer](shots/chair.png)

**Brief:** A dining chair in solid oak with a charcoal fabric seat pad. Seat 440 mm, back top 904 mm.

**Gate:** `PASS · 15,456 tris · 19 parts · 3 materials · bbox 0.46 × 0.904 × 0.44 m · 182 ms`

Nineteen parts, three materials. Turned and tapered legs carry black ferrules; the back posts stand on the flat rear strip of the seat frame, 4 mm into it, clear of the frame's 9 mm round-over, so no dark squares show on the seat. A woven charcoal cushion sits on the frame, and round stretchers tie the legs.

```js
// Upholstered oak chair — turned oak frame, charcoal cushion, round back posts, mirrored sets.
const MODEL = {
  id: 'oak_chair_01',
  name: 'Upholstered oak chair',
  brief: 'A dining chair in solid oak with a charcoal fabric seat pad. Seat 440 mm, back top 904 mm.',
  seed: 1,
  lights: 'studio',
  camera: { preset: 'product', target: [0, 0.46, 0] },
  dims: { w: 0.460, h: 0.904, d: 0.440 },
  budget: 22000,

  build(m) {
    const oak = 'oak_light', cloth = 'fabric_charcoal', steel = 'aluminum_anodized_black';

    // Seat: wooden frame with a rounded fabric cushion sitting on it.
    const seatFrame = m.box(0.460, 0.036, 0.440, { r: 0.009, material: oak, pos: [0, 0.422, 0], name: 'seat_frame' });
    const cushion = m.box(0.420, 0.050, 0.380, { r: 0.018, seg: 4, material: cloth, pos: [0, 0.465, 0.020], name: 'seat_cushion' });

    // Front legs: turned, tapered, with a black ferrule. One corner, mirrored in x.
    const frontLeg = m.cyl(0.021, 0.015, 0.406, { r: 0.0025, seg: 36, material: oak, pos: [0.195, 0.203, 0.185], name: 'front_leg' });
    const frontFerrule = m.cyl(0.0158, 0.0148, 0.022, { r: 0.002, seg: 36, material: steel, pos: [0.195, 0.011, 0.185], name: 'front_ferrule' });
    const frontLegs = m.mirror(m.group('front_leg_set', [frontLeg, frontFerrule]), 'x');

    // Rear legs sit under the back posts (same axis, z = -0.190).
    const rearLeg = m.cyl(0.021, 0.015, 0.406, { r: 0.0025, seg: 36, material: oak, pos: [0.192, 0.203, -0.190], name: 'rear_leg' });
    const rearFerrule = m.cyl(0.0158, 0.0148, 0.022, { r: 0.002, seg: 36, material: steel, pos: [0.192, 0.011, -0.190], name: 'rear_ferrule' });
    const rearLegs = m.mirror(m.group('rear_leg_set', [rearLeg, rearFerrule]), 'x');

    // Back posts stand on the flat rear strip of the seat frame (clear of its rounded edge),
    // 4 mm into the frame so there is no gap.
    const backPost = m.cyl(0.017, 0.019, 0.458, { r: 0.002, seg: 36, material: oak, pos: [0.192, 0.665, -0.190], name: 'back_post' });
    const backPosts = m.mirror(backPost, 'x');

    // Top rail caps the posts; back panel spans between them.
    const topRail = m.box(0.430, 0.040, 0.036, { r: 0.012, material: oak, pos: [0, 0.884, -0.190], name: 'top_rail' });
    const backPanel = m.box(0.344, 0.200, 0.020, { r: 0.008, material: oak, pos: [0, 0.760, -0.190], name: 'back_panel' });

    // Aprons tie the legs under the seat (top sunk 2 mm into the frame).
    const apronFront = m.box(0.350, 0.034, 0.022, { r: 0.004, material: oak, pos: [0, 0.389, 0.185], name: 'apron_front' });
    const apronBack = m.box(0.350, 0.034, 0.022, { r: 0.004, material: oak, pos: [0, 0.389, -0.190], name: 'apron_back' });
    const apronSide = m.box(0.022, 0.034, 0.375, { r: 0.004, material: oak, pos: [0.192, 0.389, -0.0025], name: 'apron_side' });
    const aprons = m.mirror(apronSide, 'x');

    // Round stretchers: two sides and a front rail.
    const sideStretcher = m.cyl(0.011, 0.011, 0.352, { r: 0.002, seg: 28, material: oak, rot: [90, 0, 0], pos: [0.194, 0.145, -0.0025], name: 'side_stretcher' });
    const sideStretchers = m.mirror(sideStretcher, 'x');
    const frontStretcher = m.cyl(0.011, 0.011, 0.348, { r: 0.002, seg: 28, material: oak, rot: [0, 0, 90], pos: [0, 0.145, 0.185], name: 'front_stretcher' });

    return m.group('chair', [frontLegs, rearLegs, aprons, sideStretchers, frontStretcher, seatFrame, cushion, backPosts, backPanel, topRail]);
  },
};
```

Copy: posts start on a flat area of the surface they meet; the ferrule is its own mirrored part; every radius belongs to one family (2 / 4 / 8 / 9 mm).

---

### 19.3 Arc desk lamp

![Desk lamp rendered with the one-file viewer](shots/lamp.png)

**Brief:** A compact arc lamp: weighted black base with brass trim, brass stem, black spun shade with a warm reflector, dimmer dial, cord and plug.

**Gate:** `PASS · 39,732 tris · 16 parts · 6 materials · bbox 0.3869 × 0.423 × 0.2416 m · 134 ms`

A weighted base with a brass ring inlay and a dimmer knob; one swept brass stem ends in a collar on the shade; the shade is a double-walled lathe with a rolled lip, and a second lathe with a `side: 'double'` material forms the warm inner reflector around an emissive bulb. A cord lies on the floor with an inline switch and a two-pin plug.

```js
// Arc desk lamp — weighted black base with brass trim, swept brass stem, spun shade with a warm inner cone.
const MODEL = {
  id: 'desk_lamp_01',
  name: 'Arc desk lamp',
  brief: 'A compact arc lamp: weighted black base with brass trim, brass stem, black spun shade with a warm reflector, dimmer dial, cord and plug.',
  seed: 1,
  lights: 'studio',
  camera: { preset: 'hero', target: [0.03, 0.21, 0.02] },
  dims: { w: 0.387, h: 0.423, d: 0.242 },
  budget: 42000,
  materials: {
    shade_inner: { color: '#f2e7d5', metalness: 0.0, roughness: 0.55, side: 'double' },
  },

  build(m) {
    const black = 'aluminum_anodized_black';

    // Base: weighted disc, edge fillet 4 mm; brass ring inlay; knurled dimmer dial.
    const base = m.lathe([
      [0.000, 0.000], [0.074, 0.000], [0.083, 0.003], [0.085, 0.010], [0.082, 0.020],
      [0.062, 0.025], [0.026, 0.027], [0.000, 0.027],
    ], { fillet: 0.004, seg: 96, material: black, name: 'base' });
    const trim = m.torus(0.0795, 0.0022, { seg: 20, seg2: 96, material: 'brass', rot: [90, 0, 0], pos: [0, 0.0155, 0], name: 'base_trim' });
    const dial = m.parts.knob({ r: 0.013, h: 0.010, material: 'brass', pos: [0.040, 0.026, 0.040], name: 'dimmer_dial' });
    const hub = m.lathe([
      [0, 0], [0.022, 0], [0.022, 0.009], [0.016, 0.016], [0.012, 0.020], [0.012, 0.030], [0, 0.030],
    ], { fillet: 0.0018, seg: 64, material: 'brass', pos: [0, 0.026, 0], name: 'stem_hub' });

    // Stem: one swept brass tube from the hub, over the arc, into the shade collar.
    const stem = m.tube([
      [0, 0.046, 0], [0, 0.160, 0], [0.002, 0.260, 0], [0.018, 0.335, 0],
      [0.055, 0.385, 0], [0.100, 0.410, 0], [0.135, 0.415, 0],
    ], 0.0080, { seg: 96, radial: 20, material: 'brass', name: 'stem' });

    // Shade: double-walled spun cone with a rolled lip, built at its own origin.
    const shadeOuter = m.lathe([
      [0.0215, 0.112], [0.0270, 0.1085], [0.0845, 0.0115], [0.0875, 0.005], [0.0880, 0.001],
      [0.0860, -0.0005], [0.0840, 0.0015], [0.0835, 0.006], [0.0270, 0.104], [0.0215, 0.107],
    ], { fillet: 0.0012, seg: 96, material: black, name: 'shade_outer' });
    const shadeInner = m.lathe([
      [0.000, 0.1035], [0.0205, 0.1035], [0.0825, 0.0045], [0.0825, 0.0008],
    ], { fillet: 0.0008, seg: 96, material: 'shade_inner', name: 'shade_inner' });
    const socket = m.cyl(0.012, 0.012, 0.020, { r: 0.001, seg: 32, material: 'brass', pos: [0, 0.094, 0], name: 'bulb_socket' });
    const bulb = m.sphere(0.021, { seg: 32, seg2: 20, material: 'emissive_warm', pos: [0, 0.058, 0], name: 'bulb' });
    const shade = m.group('shade', [shadeInner, shadeOuter, socket, bulb], { pos: [0.135, 0.300, 0] });
    const collar = m.cyl(0.024, 0.028, 0.014, { r: 0.002, seg: 64, material: 'brass', pos: [0.135, 0.416, 0], name: 'shade_collar' });

    // Cord on the floor, inline switch, plug with two pins.
    const cord = m.tube([
      [-0.080, 0.008, 0.000], [-0.105, 0.004, 0.012], [-0.128, 0.003, 0.040],
      [-0.140, 0.003, 0.080], [-0.146, 0.003, 0.105],
    ], 0.0028, { seg: 48, radial: 10, material: 'rubber_black', name: 'cord' });
    const swBody = m.box(0.013, 0.010, 0.028, { r: 0.003, material: 'rubber_black', pos: [-0.129, 0.007, 0.044], rot: [0, 32, 0], name: 'switch_body' });
    const swLever = m.box(0.005, 0.004, 0.012, { r: 0.0015, material: 'brass', pos: [-0.129, 0.013, 0.044], rot: [0, 32, 0], name: 'switch_lever' });
    const plugBody = m.box(0.022, 0.017, 0.034, { r: 0.005, material: 'rubber_black', pos: [-0.150, 0.0095, 0.124], rot: [0, 11, 0], name: 'plug_body' });
    const pinA = m.cyl(0.0018, 0.0018, 0.014, { r: 0, seg: 14, material: 'steel_polished', rot: [90, 0, 0], pos: [-0.1399, 0.007, 0.1445], name: 'plug_pin_a' });
    const pinB = m.cyl(0.0018, 0.0018, 0.014, { r: 0, seg: 14, material: 'steel_polished', rot: [90, 0, 0], pos: [-0.1517, 0.007, 0.1467], name: 'plug_pin_b' });

    return m.group('lamp', [base, trim, dial, hub, stem, cord, swBody, swLever, plugBody, pinA, pinB, shade, collar]);
  },
};
```

Copy: the shade interior is a separate double-sided surface; the stem ends exactly at the collar; the cord, switch and plug are small parts that make the object feel real.

---

### 19.4 Mini camera quadcopter

![Mini quadcopter rendered with the one-file viewer](shots/drone.png)

**Brief:** A folding-style camera quadcopter: carbon body, battery bay, gimbal camera, four brushless motors, two-blade props and landing rails.

**Gate:** `PASS · 31,280 tris · 47 parts · 8 materials · bbox 0.3465 × 0.1095 × 0.3465 m · 146 ms`

Forty-seven parts in two mirrored arm assemblies. The carbon shell has a battery bay cut with a boolean; the nose carries a gimbal camera with barrel and glass. Each arm has a bar, clamp, stator, turned aluminium bell, hub nut, a propeller laid flat with 11° pitch, and an LED strip: cyan in front, red at the rear, which is why front and rear arms are built separately.

```js
// Mini camera quadcopter — carbon body with a boolean battery bay, four mirrored arms with bell motors
// and pitch-tilted propellers, 3-axis camera gimbal, landing rails, navigation LEDs.
const MODEL = {
  id: 'drone_quad_01',
  name: 'Mini camera quadcopter',
  brief: 'A folding-style camera quadcopter: carbon body, battery bay, gimbal camera, four brushless motors, two-blade props and landing rails.',
  seed: 1,
  lights: 'studio',
  camera: { preset: 'hero', target: [0, 0.06, 0] },
  dims: { w: 0.347, h: 0.110, d: 0.347 },
  budget: 38000,

  build(m) {
    const carbon = 'carbon_fiber', dark = 'plastic_dark', metal = 'aluminum', rubber = 'rubber_black';

    // Body with a battery bay cut from the rear (boolean subtract; cutter runs 5 mm past the shell).
    const shell = m.box(0.116, 0.030, 0.170, { r: 0.010, material: carbon, pos: [0, 0.072, 0], name: 'body_shell' });
    const bayCut = m.box(0.064, 0.050, 0.070, { r: 0, material: dark, pos: [0, 0.072, -0.060], name: 'bay_cutter' });
    const body = m.csg('subtract', shell, bayCut, { name: 'body_bay' });
    const battery = m.box(0.058, 0.026, 0.062, { r: 0.004, material: dark, pos: [0, 0.066, -0.058], name: 'battery_pack' });
    const batteryTab = m.box(0.020, 0.002, 0.010, { r: 0.0008, material: 'plastic_orange', pos: [0, 0.066, -0.092], name: 'battery_tab' });

    // Canopy with a power button, side vents darkened by geometry, gimbal camera at the nose.
    const canopy = m.box(0.082, 0.020, 0.100, { r: 0.009, seg: 4, material: dark, pos: [0, 0.094, 0.016], name: 'canopy' });
    const button = m.cyl(0.007, 0.007, 0.002, { r: 0.0008, seg: 24, material: 'emissive_cyan', pos: [0, 0.1045, 0.042], name: 'power_button' });
    const gimbal = m.box(0.030, 0.028, 0.020, { r: 0.006, material: dark, pos: [0, 0.052, 0.088], name: 'gimbal' });
    const cameraBall = m.sphere(0.016, { seg: 32, seg2: 20, material: dark, pos: [0, 0.050, 0.100], name: 'camera_ball' });
    const lensBarrel = m.cyl(0.0105, 0.0105, 0.012, { r: 0.0012, seg: 32, material: 'aluminum', rot: [90, 0, 0], pos: [0, 0.050, 0.114], name: 'lens_barrel' });
    const lens = m.disc(0.0075, { thickness: 0.0015, material: 'glass_frosted', rot: [90, 0, 0], pos: [0, 0.050, 0.1205], name: 'lens' });

    // Landing gear: rubber rails on four carbon struts, mirrored in x.
    const rail = m.box(0.010, 0.010, 0.120, { r: 0.004, material: rubber, pos: [0.052, 0.011, 0.006], name: 'skid_rail' });
    const strutFront = m.cyl(0.0040, 0.0045, 0.056, { r: 0.001, seg: 16, material: carbon, pos: [0.045, 0.041, 0.050], rot: [-13, 0, 8], name: 'strut_front' });
    const strutRear = m.cyl(0.0040, 0.0045, 0.056, { r: 0.001, seg: 16, material: carbon, pos: [0.045, 0.041, -0.038], rot: [13, 0, 8], name: 'strut_rear' });
    const gear = m.mirror(m.group('gear_side', [rail, strutFront, strutRear]), 'x');

    // One arm assembly (bar, clamp, motor, propeller, LED), rebuilt for front and rear with its own LED colour.
    const makeArm = (led, tag) => {
      const bar = m.box(0.018, 0.009, 0.112, { r: 0.004, material: carbon, pos: [0, 0, 0.050], name: tag + '_bar' });
      const clamp = m.box(0.024, 0.012, 0.026, { r: 0.004, material: dark, pos: [0, 0.001, 0.004], name: tag + '_clamp' });
      const stator = m.cyl(0.0165, 0.0170, 0.008, { r: 0.0015, seg: 32, material: dark, pos: [0, 0.004, 0.104], name: tag + '_stator' });
      const bell = m.lathe([
        [0, 0], [0.0170, 0], [0.0170, 0.012], [0.0155, 0.020], [0.0110, 0.023], [0.0060, 0.024], [0, 0.024],
      ], { fillet: 0.0015, seg: 40, material: metal, pos: [0, 0.008, 0.104], name: tag + '_bell' });
      const hubNut = m.cyl(0.007, 0.008, 0.008, { r: 0.001, seg: 24, material: dark, pos: [0, 0.036, 0.104], name: tag + '_hub' });
      // Blade planform with fine taper, bevelled edge, 14° pitch and 4° tip rise.
      const blade = m.extrude(m.shape.poly([
        [0.006, 0.0032], [0.024, 0.0066], [0.050, 0.0054], [0.071, 0.0016], [0.073, -0.0016],
        [0.052, -0.0050], [0.026, -0.0062], [0.006, -0.0032],
      ]), 0.0016, { bevel: 0.0006, bevelSegments: 2, material: dark, name: tag + '_blade' });
      // Lay the blade flat (chord along z, thickness along y), then pitch it 11° and lift the tip 3°.
      m.place(blade, [0, 0.042, 0.104], [79, 0, 3]);
      const ledStrip = m.box(0.016, 0.004, 0.004, { r: 0.0015, material: led, pos: [0, 0.014, 0.092], name: tag + '_led' });
      return m.group(tag, [bar, clamp, stator, bell, hubNut, m.mirror(blade, 'x'), ledStrip]);
    };
    const frontArms = m.mirror(m.place(makeArm('emissive_cyan', 'front_arm'), [0.040, 0.070, 0.040], [0, 45, 0]), 'x');
    const rearArms = m.mirror(m.place(makeArm('emissive_red', 'rear_arm'), [0.040, 0.070, -0.040], [0, 135, 0]), 'x');

    return m.group('drone', [body, battery, batteryTab, canopy, button, gimbal, cameraBall, lensBarrel, lens, gear, frontArms, rearArms]);
  },
};
```

Copy: the cutter runs 5 mm past the shell; the propeller blade is laid flat before pitching (`rot: [79, 0, 3]`); repeated assemblies are functions with unique part names.

---

### 19.5 Young oak tree

![Young oak tree rendered with the one-file viewer](shots/tree.png)

**Brief:** A young oak tree with a full, uneven crown, about 6.5 m tall.

**Gate:** `PASS · 39,400 tris · 3 parts · 3 materials · bbox 4.9795 × 7.1483 × 5.0265 m · 187 ms`

One call, three merged meshes: wood, crown, crown_b. The trunk leans and flares into five roots; four levels of branches carry lumpy, smooth-shaded leaf clumps in two greens on the outer two levels. `height` is the trunk scale, not the total height: the built bbox is 7.15 m tall.

```js
// Young oak — seeded generator: leaning trunk with root flare, four levels of branches, lumpy leaf clumps in two greens.
const MODEL = {
  id: 'oak_tree_01',
  name: 'Young oak tree',
  brief: 'A young oak tree with a full, uneven crown, about 6.5 m tall.',
  seed: 42,
  lights: 'outdoor_day',
  camera: { preset: 'hero', target: [0, 3.2, 0] },
  dims: { w: 4.980, h: 7.148, d: 5.027 },
  budget: 56000,

  build(m) {
    return m.tree({
      height: 5.4, trunkR: 0.17, levels: 4, fork: 3, angle: 36, spread: 0.80, taper: 0.62,
      leafScale: 1.0, leafDensity: 1.15, material: 'bark',
      leafMaterial: 'foliage_green', leafMaterial2: 'foliage_light', name: 'oak',
    });
  },
};
```

Copy: generator parameters tuned against the measured bbox (section 20). The two foliage materials and `leafDensity` 1.15 fill the crown without blowing the budget.

---

### 19.6 Field boulder

![Field boulder rendered with the one-file viewer](shots/rock.png)

**Brief:** A weathered field boulder with two pebbles beside it, flat base, mottled stone.

**Gate:** `PASS · 14,812 tris · 3 parts · 1 material · bbox 0.8279 × 0.44 × 0.6038 m · 170 ms`

Three `m.rock` calls: a boulder at `res` 52 and two pebbles at `res` 32 and 28, placed by hand. The SDF is a rounded box plus fractal-and-ridged noise, cut flat at the base, scaled to the requested size, and shaded with mottled vertex colours so the crevices read dark.

```js
// Field boulder with two pebbles — signed distance field (rounded box + layered noise) meshed with surface nets.
const MODEL = {
  id: 'boulder_stone_01',
  name: 'Field boulder',
  brief: 'A weathered field boulder with two pebbles beside it, flat base, mottled stone.',
  seed: 7,
  lights: 'outdoor_day',
  camera: { preset: 'product', target: [0, 0.21, 0] },
  dims: { w: 0.828, h: 0.440, d: 0.604 },
  budget: 16000,

  build(m) {
    const boulder = m.rock({ size: [0.66, 0.44, 0.52], rough: 0.38, res: 52, material: 'stone_gray', name: 'boulder' });
    const pebbleA = m.rock({ size: [0.20, 0.11, 0.16], rough: 0.42, res: 32, material: 'stone_gray', name: 'pebble_a' });
    m.place(pebbleA, [0.33, 0, 0.22], [0, 35, 0]);
    const pebbleB = m.rock({ size: [0.13, 0.08, 0.11], rough: 0.40, res: 28, material: 'stone_gray', name: 'pebble_b' });
    m.place(pebbleB, [-0.29, 0, 0.26], [0, -60, 0]);
    return m.group('rocks', [boulder, pebbleA, pebbleB]);
  },
};
```

Copy: darken the stone material (palette `stone_gray`), keep `rough` near 0.4, and add one or two smaller bodies so the scene has scale.

---

## 20. Repair playbook — symptom, cause, fix

| Symptom | Likely cause | Fix |
|---|---|---|
| Gate fails `dims`: built size differs | A part extends further than planned (handle, cord, rotor, pebbles), or declared size was guessed | Read `report.stats.bbox`, decide if the extension is intended; fix the part or update `dims` from the real measurement |
| Dark square or sliver on a surface where a part meets it | A part passes through, or sits flush against, a rounded edge of another part | Stop the part on a flat area of the surface (sunk 2–4 mm), behind it, or beside it. Example: chair back posts stand on the flat rear strip of the seat frame, clear of the 9 mm round-over |
| Flicker / striped lines where two parts meet | Coplanar faces | Offset or recess by 1–5 mm; or make the joint a designed step (collar, ferrule, liner) |
| Gate fails `budget` | High `seg` on lathes/tubes/blades; `res` 52 rock; `levels` 5 tree | Lathe `seg` 96 → 64; tube `seg` 96 → 56, `radial` 20 → 16; rock `res` 52 → 40; tree `levels` 4, `leafDensity` 1 |
| Warning: auto-generated names | `name` omitted | Name every part a reader would look for |
| Warning: more than 8 materials | Each tiny detail got its own material | Merge roles: lens barrel in `aluminum` instead of a second steel; LEDs in one emissive |
| Blank page with red error text | `export` left in the inline script, or a typo in the model | Remove every leading `export ` from the engine; read the error stack |
| Blank page, no error text | Import map missing or CDN unreachable; or the page was opened somewhere that blocks module scripts | Check the four import-map entries and the network; serve over HTTP (`python3 -m http.server`) |
| Built but nothing renders / black canvas | Model built at a huge scale (cm written as m), or all geometry below the floor before grounding | Check units: 45 cm is `0.45`. Read `report.stats.bbox` |
| Build throws `unknown material` | Typo or a material not in the palette | Use one of the 39 palette names or add it in `def.materials` |
| Build throws `csg needs two meshes` | Passed a group to `m.csg` | Pass the single mesh, or rebuild the group as one mesh |
| Boolean result has holes or missing faces | Input was an open shell, or the cutter face was coplanar | Close the inputs; extend the cutter 2–5 mm past the surface |
| Loft looks inside-out (dark, see-through) | Ring winding reversed or sections ordered top-down | Pass `flip: true`, or order sections along +Y with `m.ring` |
| Lathe looks inside-out, or the shade interior is invisible | Profile drawn top-down; or a single-wall shell seen from inside | Redraw the profile bottom → outside → top. For an interior surface, add a second lathe with a `side: 'double'` material (lamp `shade_inner`) |
| Render is washed out / white object glows | White material under a bright key with clearcoat | Use a tinted material (`ceramic_sage`, `oak_light`), `studio` preset, or roughness ≥ 0.4 |
| Model looks like flat plastic | Untextured glossy material on the biggest surfaces; texture maps not attached | Use textured palette materials (`oak_light`, `brass`, `fabric_charcoal`, `stone_gray`, `bark`); pass `tex` in a custom material |
| Metal looks grey and flat | `metalness` below 1 on a custom material, or no environment | Set `metalness: 1`, roughness 0.25–0.45; keep a light backdrop so the metal has something to reflect |
| Glass is invisible or black | `glass_clear` with no environment, or a back face | Engine supplies the environment; give real thickness (≥ 3 mm) or use `glass_frosted` |
| Emissive part does not glow | `emissive` set without `emissive_intensity`, or the part is hidden inside a shade | Use `emissive_warm/cyan/red`, or set both `emissive` and `emissive_intensity`. A bulb inside an opaque shade cannot be seen from above; light the inner shade or expose the LED on the outside (drone) |
| A prop blade looks like a petal or stands on edge | Extruded blade left upright: the planform is in XY, thickness in Z | Lay it flat first: rotate X by about 79° (90° minus pitch), then pitch 10–14° |
| Tree is a lollipop: green cap on a bare pole | Too few levels or clumps; all foliage at the very tips; steep upward bias | `levels: 4`, `leafDensity` 1.1–1.3, `leafScale` 1.0, `spread` 0.78–0.82, `angle` 34–38. The generator already puts clumps on the outer two levels |
| Tree is too tall or too wide for its dims | `height` sets the whole tree, not just the trunk | Measure `report.stats.bbox`; change `height` and copy the new bbox into `dims` |
| Rock is a smooth potato | Low `res`, weak `rough`, or a large rounding radius on the base box | `res` 48–56, `rough` 0.38–0.42. The generator adds ridged noise, a flat base and mottled vertex colours |
| Rock is white / chalky under `outdoor_day` | Stone reads bright under the sky key | Use `stone_gray` (darkened in FORGE-2), or a custom stone material with colour `#5f5f59` |
| SDF shape has flat cut faces | Sampling box clips the shape | Make `size` 10–20% larger on every side, move `center` to the shape centre |
| SDF shape is lumpy | `res` too low | `res` 48–64 |
| Symmetric parts do not match | Position copied by hand, or mirror applied to a part inside a transformed parent | Build one side and call `m.mirror` on the top-level part |
| Mirror copy lands in the wrong place | `m.mirror` called on a child that already has a transformed parent | Mirror top-level parts before adding them to groups |
| `m.array` missing one copy or has one extra | Expecting the original inside | `array` returns copies only; `count` is the total number of copies |
| Cutter sits visibly inside a recess | Cutter matches the cavity exactly | Make the cutter 1–2 mm larger than the part that will fill the recess (battery sits 2 mm inside the bay) |
| Model looks good from the hero angle only | Big forms chosen for one view | Check the clay sheet; change the primary forms until front, side and top differ |
| Model is boring although the gate passes | No tertiary details, no joints, one material | Add the three to six real details the examples have: liner, foot, collar, ferrule, dial, plug, lens, LED, clamp. Use a palette with contrast |

---

## 21. Performance and budgets

### 21.1 Budget guide

| Class | Full LOD triangles | Example in this file |
|---|---|---|
| Hero product | 20,000 – 60,000 | Drone (31.3k), desk lamp (39.7k) |
| Furniture | 8,000 – 25,000 | Chair (15.5k) |
| Small prop | 3,000 – 20,000 | Mug (18.3k), boulder with pebbles (14.8k) |
| Architecture element | 15,000 – 80,000 | Window frame component: under 3k |
| Tree | 20,000 – 56,000 | Oak (39.4k at `levels` 4, `leafDensity` 1.15) |
| Group of rocks | 1,500 – 8,000 each | Pebbles in the boulder example: 28–32 `res` |

Where the triangles go in this engine: a rounded box is ~300–600 triangles; a filleted lathe at `seg` 72 is 3,000–6,000; a `seg` 96 lathe with a double wall (lamp shade) is ~10,000; a `levels` 4 tree is 30,000–40,000; a rock at `res` 52 is ~11,000; a bevelled extruded propeller blade is ~200. A model of 10–25 parts with rounded defaults lands at 8,000–16,000 triangles.

### 21.2 Draw calls

Each mesh is one draw call; `m.mirror`, `m.array` and `m.radial` clone meshes (copies share geometry and material but still draw). Generators merge their output on purpose: a tree is 2–3 draw calls, stairs 1, a frame 1. Scenes with more than 150 draw calls trigger a warning. If a model needs hundreds of identical parts, use `m.scatter` or clone the same geometry: sharing geometry keeps GPU memory flat.

### 21.3 Build time and browser cost

In the final recorded run, builds (gate included) took **63–187 ms** per model in Chromium. Two costs dominate. The texture pass draws 512 × 512 procedural maps on a canvas for each texture kind a model uses (about 30–60 ms each, cached per page). The SDF mesher costs about 100–170 ms for the rock at `res` 52. Simple models without SDF or heavy meshes (chair 182 ms, mug 63 ms, drone 146 ms) are dominated by texture generation. The viewer renders with a capped pixel ratio of 2 and one 2048² shadow map. `contactSheet()` renders six 560×420 frames; with `setPixelRatio(1)` it takes well under a second.

### 21.4 Export

- **GLB** (`view.exportGLB()`): binary glTF 2.0. Geometry, names, hierarchy and materials are preserved. The procedural texture maps are embedded as PNG, so files are larger than the geometry alone suggests: 0.4–2.4 MB for the six examples.
- **STL** (`view.exportSTL()`): binary STL, geometry only, metres. Scale to millimetres in the slicer (×1000). No colour, no parts, no textures. Check the clay sheet for holes before printing; the gate does not prove watertightness.

---

## 22. Limits and what comes next

**What FORGE-2 does not do.**

- Characters, faces, animals, hands, cloth. It is aimed at products, furniture, props, architecture, plants and machines — and it is very good there.
- Hand-painted texture art, UV-packed maps, decals with images, fonts, SVG logos. Textures are seeded procedural maps plus palette colours.
- Verification of hidden intersections, manifoldness of arbitrary CSG output, wall thickness for printing, physics, cost, tolerances.
- Taste. See section 1.1.
- A real decimate or bevel modifier for boolean edges: booleans still give sharp edges, so boolean cutters are for features, not for rounding whole forms.

**How to cover the gaps honestly.**

- Characters and organic sculpture: use FORGE-2 for the hard-surface base (a pedestal, a device, a chair), and say plainly that organic characters are outside its scope.
- Textures: palette materials with albedo plus bump maps are enough for clean product renders. For painted hero art, export the GLB to a DCC tool or a texture generator.
- Printing: export STL, then verify in the slicer.
- Visual self-critique by a VLM: useful hints, not proof (section 17.3).

**Where the engine can grow next** (in rough order of value): per-part triangle report to hunt budget offenders; a decimator for automatic LOD chains; curved-surface restyling for trees (leaf cards instead of clumps); scene composition (several models on one floor with spacing rules); animation hooks (pivots on `group` nodes); USDZ export. None of these are needed to ship a good model today.

---

# Part V — Appendices

## Appendix A — Engine source

This is the complete engine: the exact file that was run to build and check the six models in this document (it is also `demo/engine.js` in this repository). 1344 lines, one file.

- **In the one-file HTML:** copy everything between the code fences into the module script, and delete the leading `export ` from every line (an inline module cannot export). The `import` lines stay at the top.
- **In a multi-file project:** save it as `engine.js` unchanged and `import { forgeModel, show } from './engine.js'`.

It needs the four import-map entries from section 5.2 (three@0.188.0, three-mesh-bvh@0.10.1, three-bvh-csg@0.0.19). `tools/splice.py` in the repository performs the `export ` removal and builds `demo/html/*.html` from `demo/template.html`.

```js
/* =====================================================================
   FORGE-2 · The AI-only 3D modeling engine for Three.js
   One file. Tested with three@0.188.0, three-mesh-bvh@0.10.1,
   three-bvh-csg@0.0.19.
   ===================================================================== */
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import { RoomEnvironment } from 'three/addons/environments/RoomEnvironment.js';
import { RoundedBoxGeometry } from 'three/addons/geometries/RoundedBoxGeometry.js';
import { LoftGeometry } from 'three/addons/geometries/LoftGeometry.js';
import { mergeGeometries, mergeVertices } from 'three/addons/utils/BufferGeometryUtils.js';
import { GLTFExporter } from 'three/addons/exporters/GLTFExporter.js';
import { STLExporter } from 'three/addons/exporters/STLExporter.js';
import { Brush, Evaluator, ADDITION, SUBTRACTION, INTERSECTION } from 'three-bvh-csg';

const D2R = Math.PI / 180;
const TAU = Math.PI * 2;

/* ---------------------------------------------------------------------
   1. Deterministic randomness
   --------------------------------------------------------------------- */
export function mulberry32(seed) {
  let a = seed >>> 0;
  return () => {
    a = (a + 0x6D2B79F5) | 0;
    let t = Math.imul(a ^ (a >>> 15), 1 | a);
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}

function makePerlin(seed) {
  const rnd = mulberry32(seed);
  const p = new Uint8Array(256);
  for (let i = 0; i < 256; i++) p[i] = i;
  for (let i = 255; i > 0; i--) { const j = Math.floor(rnd() * (i + 1)); const t = p[i]; p[i] = p[j]; p[j] = t; }
  const perm = new Uint8Array(512);
  for (let i = 0; i < 512; i++) perm[i] = p[i & 255];
  const fade = (t) => t * t * t * (t * (t * 6 - 15) + 10);
  const lerp = (a, b, t) => a + t * (b - a);
  const grad = (h, x, y, z) => {
    h &= 15;
    const u = h < 8 ? x : y;
    const v = h < 4 ? y : (h === 12 || h === 14 ? x : z);
    return ((h & 1) ? -u : u) + ((h & 2) ? -v : v);
  };
  return (x, y, z) => {
    const X = Math.floor(x) & 255, Y = Math.floor(y) & 255, Z = Math.floor(z) & 255;
    x -= Math.floor(x); y -= Math.floor(y); z -= Math.floor(z);
    const u = fade(x), v = fade(y), w = fade(z);
    const A = perm[X] + Y, AA = perm[A] + Z, AB = perm[A + 1] + Z;
    const B = perm[X + 1] + Y, BA = perm[B] + Z, BB = perm[B + 1] + Z;
    return lerp(
      lerp(lerp(grad(perm[AA], x, y, z), grad(perm[BA], x - 1, y, z), u),
           lerp(grad(perm[AB], x, y - 1, z), grad(perm[BB], x - 1, y - 1, z), u), v),
      lerp(lerp(grad(perm[AA + 1], x, y, z - 1), grad(perm[BA + 1], x - 1, y, z - 1), u),
           lerp(grad(perm[AB + 1], x, y - 1, z - 1), grad(perm[BB + 1], x - 1, y - 1, z - 1), u), v),
      w);
  };
}

/* ---------------------------------------------------------------------
   2. Materials — physically based palette with procedural textures.
      No external assets. Every texture is drawn on a canvas at run time.
   --------------------------------------------------------------------- */
export const PALETTE = {
  aluminum:                 { color: '#b9bcc2', metalness: 1.0, roughness: 0.32, tex: 'brushed' },
  aluminum_anodized_black:  { color: '#1d1e21', metalness: 0.9, roughness: 0.38, tex: 'brushed' },
  steel_brushed:            { color: '#9aa0a6', metalness: 1.0, roughness: 0.42, tex: 'brushed' },
  steel_polished:           { color: '#c8ccd0', metalness: 1.0, roughness: 0.08 },
  cast_iron:                { color: '#3b3d40', metalness: 0.85, roughness: 0.62, tex: 'grain' },
  brass:                    { color: '#c9a24a', metalness: 1.0, roughness: 0.28, tex: 'brushed' },
  copper:                   { color: '#c47a52', metalness: 1.0, roughness: 0.30, tex: 'brushed' },
  gold:                     { color: '#e3b341', metalness: 1.0, roughness: 0.16 },
  plastic_matte:            { color: '#d9d6cf', metalness: 0.0, roughness: 0.62 },
  plastic_gloss:            { color: '#e8e6e1', metalness: 0.0, roughness: 0.18, clearcoat: 0.4 },
  plastic_dark:             { color: '#2b2d31', metalness: 0.0, roughness: 0.55 },
  plastic_orange:           { color: '#e8622c', metalness: 0.0, roughness: 0.45 },
  rubber_black:             { color: '#18191b', metalness: 0.0, roughness: 0.90, tex: 'grain' },
  carbon_fiber:             { color: '#1c1d20', metalness: 0.15, roughness: 0.50 },
  glass_clear:              { color: '#ffffff', metalness: 0.0, roughness: 0.04, transmission: 0.95, ior: 1.5, thickness: 0.006 },
  glass_frosted:            { color: '#e9f1f2', metalness: 0.0, roughness: 0.35, transmission: 0.85, ior: 1.5, thickness: 0.006 },
  ceramic_glaze:            { color: '#f2efe9', metalness: 0.0, roughness: 0.16, clearcoat: 0.7 },
  ceramic_sage:             { color: '#86a58f', metalness: 0.0, roughness: 0.22, clearcoat: 0.6 },
  ceramic_cream:            { color: '#f3efe6', metalness: 0.0, roughness: 0.18, clearcoat: 0.6 },
  ceramic_terracotta:       { color: '#b5623c', metalness: 0.0, roughness: 0.78, tex: 'grain' },
  concrete:                 { color: '#9c9a95', metalness: 0.0, roughness: 0.90, tex: 'grain' },
  stone_gray:               { color: '#6a6a64', metalness: 0.0, roughness: 0.94, tex: 'grain' },
  plaster_white:            { color: '#f1efe9', metalness: 0.0, roughness: 0.88, tex: 'grain' },
  brick_red:                { color: '#9a4b3a', metalness: 0.0, roughness: 0.86, tex: 'grain' },
  oak_light:                { color: '#c9a271', metalness: 0.0, roughness: 0.58, tex: 'wood' },
  walnut:                   { color: '#6f4a2e', metalness: 0.0, roughness: 0.50, tex: 'wood' },
  pine:                     { color: '#d9b98a', metalness: 0.0, roughness: 0.62, tex: 'wood' },
  leather_brown:            { color: '#6d4529', metalness: 0.0, roughness: 0.55, clearcoat: 0.15, tex: 'grain' },
  fabric_linen:             { color: '#d8cfbf', metalness: 0.0, roughness: 0.92, tex: 'weave' },
  fabric_charcoal:          { color: '#3a3c40', metalness: 0.0, roughness: 0.94, tex: 'weave' },
  paper_white:              { color: '#f4f2ec', metalness: 0.0, roughness: 0.85 },
  bark:                     { color: '#5b4634', metalness: 0.0, roughness: 0.92, tex: 'grain' },
  foliage_green:            { color: '#4c7a3a', metalness: 0.0, roughness: 0.78, tex: 'grain' },
  foliage_light:            { color: '#6f9a4d', metalness: 0.0, roughness: 0.80, tex: 'grain' },
  foliage_deep:             { color: '#3d6a36', metalness: 0.0, roughness: 0.84, tex: 'grain' },
  soil:                     { color: '#4a3a2c', metalness: 0.0, roughness: 0.95, tex: 'grain' },
  emissive_warm:            { color: '#ffd9a0', metalness: 0.0, roughness: 0.40, emissive: '#ffd9a0', emissive_intensity: 6 },
  emissive_cyan:            { color: '#00e5ff', metalness: 0.0, roughness: 0.40, emissive: '#00e5ff', emissive_intensity: 5 },
  emissive_red:             { color: '#ff3b30', metalness: 0.0, roughness: 0.40, emissive: '#ff3b30', emissive_intensity: 4 },
};

const TEXTURE_KINDS = ['brushed', 'wood', 'weave', 'grain'];
const BUMP_SCALE = { brushed: 0.0012, wood: 0.0030, weave: 0.0032, grain: 0.0024 };
const _textureCache = new Map();

// One canvas pass makes two maps: a grey albedo map (0.80–1.00) and a height
// map for bump shading. Bump is what lets metal, wood and cloth catch light.
function proceduralTexture(kind, seed = 7) {
  const key = kind + ':' + seed;
  if (_textureCache.has(key)) return _textureCache.get(key);
  const size = 512;
  const rnd = mulberry32(seed);
  const p = makePerlin(seed);
  const row = new Float32Array(size);
  for (let i = 0; i < size; i++) row[i] = rnd();
  const colCv = document.createElement('canvas'); colCv.width = colCv.height = size;
  const bumpCv = document.createElement('canvas'); bumpCv.width = bumpCv.height = size;
  const colG = colCv.getContext('2d'), bumpG = bumpCv.getContext('2d');
  const colI = colG.createImageData(size, size), bumpI = bumpG.createImageData(size, size);
  let o = 0;
  for (let y = 0; y < size; y++) {
    for (let x = 0; x < size; x++) {
      let h;
      if (kind === 'brushed') {
        h = 0.5 + 0.5 * (p(x * 0.012, y * 0.85, 0.5) * 0.7 + (row[y] - 0.5) * 0.5 + (rnd() - 0.5) * 0.16);
      } else if (kind === 'wood') {
        const warp = p(x * 0.012, y * 0.018, 0.3) * 2.4 + p(x * 0.05, y * 0.06, 1.7) * 0.5;
        const ring = Math.sin((y * 0.055 + warp) * TAU);
        const fiber = p(x * 0.02, y * 0.55, 2.6) * 0.35;
        h = 0.5 + 0.32 * ring + 0.18 * fiber + (rnd() - 0.5) * 0.05;
      } else if (kind === 'weave') {
        const a = Math.sin(x * 0.50 + Math.sin(y * 0.10) * 0.8) * Math.sin(y * 0.50 + Math.sin(x * 0.10) * 0.8);
        const fine = Math.sin((x + y) * 1.05) * 0.25;
        h = 0.5 + 0.34 * a + 0.10 * fine + (rnd() - 0.5) * 0.10;
      } else {
        h = 0.5 + 0.34 * p(x * 0.020, y * 0.020, 0.9) + 0.22 * p(x * 0.075, y * 0.075, 2.2)
          + 0.12 * p(x * 0.24, y * 0.24, 4.1) + (rnd() - 0.5) * 0.12;
      }
      h = Math.max(0, Math.min(1, h));
      const c = Math.round((0.80 + 0.20 * h) * 255);
      const b = Math.round(h * 255);
      colI.data[o] = c; colI.data[o + 1] = c; colI.data[o + 2] = c; colI.data[o + 3] = 255;
      bumpI.data[o] = b; bumpI.data[o + 1] = b; bumpI.data[o + 2] = b; bumpI.data[o + 3] = 255;
      o += 4;
    }
  }
  colG.putImageData(colI, 0, 0); bumpG.putImageData(bumpI, 0, 0);
  const rep = kind === 'wood' ? 1.6 : 2.4;
  const map = new THREE.CanvasTexture(colCv);
  map.wrapS = map.wrapT = THREE.RepeatWrapping; map.repeat.set(rep, rep);
  map.colorSpace = THREE.SRGBColorSpace; map.anisotropy = 8;
  const bumpMap = new THREE.CanvasTexture(bumpCv);
  bumpMap.wrapS = bumpMap.wrapT = THREE.RepeatWrapping; bumpMap.repeat.set(rep, rep);
  bumpMap.anisotropy = 8;
  const set = { map, bumpMap, bumpScale: BUMP_SCALE[kind] ?? 0.002 };
  _textureCache.set(key, set);
  return set;
}

/* ---------------------------------------------------------------------
   3. Scene presets — lights, backdrops and cameras
   --------------------------------------------------------------------- */
// mode 'sweep'  : seamless studio backdrop. The floor shows shadow only.
// mode 'ground' : a real ground under a sky gradient, with distance fog.
export const LIGHT_PRESETS = {
  studio: {
    mode: 'sweep', top: '#f7f7f8', bottom: '#d6d8dd', exposure: 1.0, env: 0.85, contact: 0.55, shadow: 0.24,
    key:  { color: '#fff3e2', intensity: 2.6, dir: [-1.1, 1.7, 1.5] },
    fill: { color: '#dbe6ff', intensity: 0.55, dir: [1.7, 0.7, 0.7] },
    rim:  { color: '#ffffff', intensity: 2.0, dir: [0.3, 1.1, -1.9] },
  },
  product: {
    mode: 'sweep', top: '#f1f2f4', bottom: '#c8ccd3', exposure: 1.02, env: 0.95, contact: 0.6, shadow: 0.28,
    key:  { color: '#ffffff', intensity: 2.4, dir: [-0.8, 1.5, 1.9] },
    fill: { color: '#e6efff', intensity: 0.5, dir: [1.6, 0.55, 0.8] },
    rim:  { color: '#ffffff', intensity: 1.6, dir: [0.2, 1.0, -1.7] },
  },
  outdoor_day: {
    mode: 'ground', top: '#7fb4e8', bottom: '#dce9f4', floor: '#7f8e76', fog: '#dce9f4', exposure: 0.95, env: 0.7, contact: 0.38, shadow: 0.30,
    key:  { color: '#fff0d8', intensity: 3.0, dir: [1.0, 2.0, 0.9] },
    fill: { color: '#cfe4ff', intensity: 0.5, dir: [-1.0, 0.5, -0.4] },
    rim:  { color: '#ffffff', intensity: 0.7, dir: [-0.6, 0.7, -1.3] },
  },
  sunset: {
    mode: 'ground', top: '#4f639c', bottom: '#f6b98e', floor: '#7d7368', fog: '#f6b98e', exposure: 1.0, env: 0.55, contact: 0.4, shadow: 0.3,
    key:  { color: '#ff9a5a', intensity: 2.8, dir: [-1.0, 0.45, 0.9] },
    fill: { color: '#8fa8ff', intensity: 0.7, dir: [1.0, 0.6, 0.5] },
    rim:  { color: '#ffd2a1', intensity: 1.4, dir: [0.2, 0.4, -1.2] },
  },
  night: {
    mode: 'ground', top: '#070b14', bottom: '#1a2436', floor: '#111827', fog: '#1a2436', exposure: 1.0, env: 0.25, contact: 0.4, shadow: 0.35,
    key:  { color: '#8fb4ff', intensity: 1.8, dir: [-0.6, 1.3, 1.0] },
    fill: { color: '#5a6ea8', intensity: 0.6, dir: [1.0, 0.5, 0.5] },
    rim:  { color: '#ffd9a0', intensity: 2.0, dir: [0.4, 0.8, -1.2] },
  },
};

export const CAMERA_PRESETS = {
  product: { fov: 30, dir: [1, 0.5, 1.4], padding: 1.18 },
  hero:    { fov: 35, dir: [0.75, 0.35, 1.0], padding: 1.25 },
  front:   { fov: 30, dir: [0, 0.15, 1], padding: 1.15 },
  side:    { fov: 30, dir: [1, 0.15, 0], padding: 1.15 },
  back:    { fov: 30, dir: [0, 0.15, -1], padding: 1.15 },
  top:     { fov: 30, dir: [0, 1, 0.001], padding: 1.1 },
  iso:     { fov: 45, dir: [1, 1, 1], padding: 1.2 },
  macro:   { fov: 40, dir: [0.6, 0.3, 1], padding: 1.05 },
};

/* ---------------------------------------------------------------------
   4. Geometry helpers
   --------------------------------------------------------------------- */

// Round the interior corners of a 2D polyline with quadratic arcs.
function roundPolyline(points, radius, steps = 5) {
  if (!(radius > 0) || points.length < 3) return points.map((p) => [p[0], p[1]]);
  const out = [[points[0][0], points[0][1]]];
  for (let i = 1; i < points.length - 1; i++) {
    const p0 = points[i - 1], p1 = points[i], p2 = points[i + 1];
    const v1x = p0[0] - p1[0], v1y = p0[1] - p1[1];
    const v2x = p2[0] - p1[0], v2y = p2[1] - p1[1];
    const l1 = Math.hypot(v1x, v1y), l2 = Math.hypot(v2x, v2y);
    // A corner with a straight angle needs no rounding.
    const cos = (v1x * v2x + v1y * v2y) / ((l1 * l2) || 1);
    if (l1 < 1e-9 || l2 < 1e-9 || cos < -0.999) { out.push([p1[0], p1[1]]); continue; }
    const d = Math.min(radius, l1 * 0.48, l2 * 0.48);
    const ax = p1[0] + (v1x / l1) * d, ay = p1[1] + (v1y / l1) * d;
    const bx = p1[0] + (v2x / l2) * d, by = p1[1] + (v2y / l2) * d;
    for (let s = 0; s <= steps; s++) {
      const t = s / steps, u = 1 - t;
      out.push([u * u * ax + 2 * u * t * p1[0] + t * t * bx, u * u * ay + 2 * u * t * p1[1] + t * t * by]);
    }
  }
  const last = points[points.length - 1];
  out.push([last[0], last[1]]);
  return out;
}

function makeNoiseDisplacer(perlin, amp, freq) {
  return (x, y, z) => perlin(x * freq, y * freq, z * freq) * amp;
}

// Naive Surface Nets: turn a signed distance function into a closed mesh.
function surfaceNets(f, min, max, res) {
  const sx = max[0] - min[0], sy = max[1] - min[1], sz = max[2] - min[2];
  const h = Math.max(sx, sy, sz) / res;
  const nx = Math.max(1, Math.ceil(sx / h)), ny = Math.max(1, Math.ceil(sy / h)), nz = Math.max(1, Math.ceil(sz / h));
  const X = nx + 1, Y = ny + 1, Z = nz + 1;
  const vals = new Float32Array(X * Y * Z);
  const vi = (i, j, k) => i + X * (j + Y * k);
  for (let k = 0; k < Z; k++) for (let j = 0; j < Y; j++) for (let i = 0; i < X; i++)
    vals[vi(i, j, k)] = f(min[0] + i * h, min[1] + j * h, min[2] + k * h);

  const CORNER = [[0, 0, 0], [1, 0, 0], [0, 1, 0], [1, 1, 0], [0, 0, 1], [1, 0, 1], [0, 1, 1], [1, 1, 1]];
  const EDGES = [[0, 1], [2, 3], [4, 5], [6, 7], [0, 2], [1, 3], [4, 6], [5, 7], [0, 4], [1, 5], [2, 6], [3, 7]];
  const cellVert = new Int32Array(nx * ny * nz).fill(-1);
  const ci = (i, j, k) => i + nx * (j + ny * k);
  const pos = [];
  const v = new Float32Array(8);
  for (let k = 0; k < nz; k++) for (let j = 0; j < ny; j++) for (let i = 0; i < nx; i++) {
    let mask = 0;
    for (let c = 0; c < 8; c++) {
      const o = CORNER[c];
      const val = vals[vi(i + o[0], j + o[1], k + o[2])];
      v[c] = val;
      if (val < 0) mask |= (1 << c);
    }
    if (mask === 0 || mask === 255) continue;
    let ax = 0, ay = 0, az = 0, n = 0;
    for (let e = 0; e < 12; e++) {
      const a = EDGES[e][0], b = EDGES[e][1];
      if ((v[a] < 0) !== (v[b] < 0)) {
        const t = v[a] / (v[a] - v[b]);
        const ca = CORNER[a], cb = CORNER[b];
        ax += ca[0] + (cb[0] - ca[0]) * t;
        ay += ca[1] + (cb[1] - ca[1]) * t;
        az += ca[2] + (cb[2] - ca[2]) * t;
        n++;
      }
    }
    cellVert[ci(i, j, k)] = pos.length / 3;
    pos.push(min[0] + (i + ax / n) * h, min[1] + (j + ay / n) * h, min[2] + (k + az / n) * h);
  }

  const idx = [];
  const cell = (i, j, k) => (i < 0 || j < 0 || k < 0 || i >= nx || j >= ny || k >= nz) ? -1 : cellVert[ci(i, j, k)];
  const quad = (a, b, c, d) => {
    if (a < 0 || b < 0 || c < 0 || d < 0) return;
    idx.push(a, b, c, a, c, d);
  };
  for (let k = 0; k < Z; k++) for (let j = 0; j < Y; j++) for (let i = 0; i < X; i++) {
    const in0 = vals[vi(i, j, k)] < 0;
    if (i < nx && j > 0 && k > 0 && in0 !== (vals[vi(i + 1, j, k)] < 0))
      quad(cell(i, j - 1, k - 1), cell(i, j, k - 1), cell(i, j, k), cell(i, j - 1, k));
    if (j < ny && i > 0 && k > 0 && in0 !== (vals[vi(i, j + 1, k)] < 0))
      quad(cell(i - 1, j, k - 1), cell(i - 1, j, k), cell(i, j, k), cell(i, j, k - 1));
    if (k < nz && i > 0 && j > 0 && in0 !== (vals[vi(i, j, k + 1)] < 0))
      quad(cell(i - 1, j - 1, k), cell(i, j - 1, k), cell(i, j, k), cell(i - 1, j, k));
  }

  // Normals come from the SDF gradient: smooth, exact, and cheap.
  const eps = h * 0.5;
  const normals = new Float32Array(pos.length);
  for (let p = 0; p < pos.length; p += 3) {
    const x = pos[p], y = pos[p + 1], z = pos[p + 2];
    const gx = f(x + eps, y, z) - f(x - eps, y, z);
    const gy = f(x, y + eps, z) - f(x, y - eps, z);
    const gz = f(x, y, z + eps) - f(x, y, z - eps);
    const l = Math.hypot(gx, gy, gz) || 1;
    normals[p] = gx / l; normals[p + 1] = gy / l; normals[p + 2] = gz / l;
  }
  // Make every triangle wind with its gradient normal (outward).
  for (let t = 0; t < idx.length; t += 3) {
    const ia = idx[t] * 3, ib = idx[t + 1] * 3, ic = idx[t + 2] * 3;
    const ux = pos[ib] - pos[ia], uy = pos[ib + 1] - pos[ia + 1], uz = pos[ib + 2] - pos[ia + 2];
    const wx = pos[ic] - pos[ia], wy = pos[ic + 1] - pos[ia + 1], wz = pos[ic + 2] - pos[ia + 2];
    const fx = uy * wz - uz * wy, fy = uz * wx - ux * wz, fz = ux * wy - uy * wx;
    const nx = normals[ia] + normals[ib] + normals[ic];
    const ny = normals[ia + 1] + normals[ib + 1] + normals[ic + 1];
    const nz = normals[ia + 2] + normals[ib + 2] + normals[ic + 2];
    if (fx * nx + fy * ny + fz * nz < 0) { const tmp = idx[t + 1]; idx[t + 1] = idx[t + 2]; idx[t + 2] = tmp; }
  }

  const geo = new THREE.BufferGeometry();
  geo.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
  geo.setAttribute('normal', new THREE.BufferAttribute(normals, 3));
  const uv = new Float32Array((pos.length / 3) * 2);
  for (let i = 0, j = 0; i < pos.length; i += 3, j += 2) { uv[j] = pos[i] * 2; uv[j + 1] = pos[i + 1] * 2; }
  geo.setAttribute('uv', new THREE.BufferAttribute(uv, 2));
  geo.setIndex(idx);
  geo.computeBoundingBox();
  geo.computeBoundingSphere();
  return geo;
}

/* ---------------------------------------------------------------------
   5. Modeling context — the `m` object passed to build(m)
   --------------------------------------------------------------------- */
function createContext(def) {
  const seed = (def.seed ?? 1) >>> 0;
  const rng = mulberry32(seed);
  const perlinBase = makePerlin(seed);
  const perlinSeed = makePerlin((seed ^ 0x9e3779b9) >>> 0);
  const customMats = def.materials ?? {};
  const matCache = new Map();
  const usedNames = new Set();
  const state = { counter: 0, autoNamed: 0, dupNamed: 0, matNames: new Set(), tinyParts: 0 };
  const csgEvaluator = new Evaluator();
  csgEvaluator.attributes = ['position', 'normal'];
  csgEvaluator.useGroups = false;

  /* -- naming & placement -- */
  const snake = (s) => String(s).trim().toLowerCase().replace(/[^a-z0-9]+/g, '_').replace(/^_+|_+$/g, '') || 'part';
  function uniqueName(base, auto) {
    let n = snake(base);
    if (usedNames.has(n)) {
      state.dupNamed++;
      let i = 2;
      while (usedNames.has(n + '_' + i)) i++;
      n = n + '_' + i;
    }
    if (auto) state.autoNamed++;
    usedNames.add(n);
    return n;
  }
  const autoName = (type) => type + '_' + String(++state.counter).padStart(2, '0');
  function applyTransform(obj, o = {}) {
    if (o.pos) obj.position.set(o.pos[0], o.pos[1], o.pos[2]);
    if (o.rot) obj.rotation.set((o.rot[0] || 0) * D2R, (o.rot[1] || 0) * D2R, (o.rot[2] || 0) * D2R, 'XYZ');
    if (o.scale) { const s = typeof o.scale === 'number' ? [o.scale, o.scale, o.scale] : o.scale; obj.scale.set(s[0], s[1], s[2]); }
    return obj;
  }

  /* -- materials -- */
  function resolveMaterial(spec) {
    if (spec && typeof spec === 'object') {
      const key = 'custom:' + JSON.stringify(spec);
      if (!matCache.has(key)) matCache.set(key, buildMaterial(spec, true));
      return matCache.get(key);
    }
    const name = spec ?? 'plastic_matte';
    if (matCache.has(name)) return matCache.get(name);
    const desc = customMats[name] ?? PALETTE[name];
    if (!desc) {
      throw new Error(`FORGE: unknown material "${name}". Use a palette name (section 7) or add it to def.materials.`);
    }
    const mat = buildMaterial(desc, false, name);
    mat.name = name;
    matCache.set(name, mat);
    state.matNames.add(name);
    return mat;
  }
  function buildMaterial(desc, validate, name) {
    const bad = [];
    const chk = (k, lo, hi) => { if (desc[k] !== undefined && (typeof desc[k] !== 'number' || desc[k] < lo || desc[k] > hi)) bad.push(k); };
    chk('metalness', 0, 1); chk('roughness', 0, 1); chk('opacity', 0, 1); chk('clearcoat', 0, 1); chk('transmission', 0, 1);
    if (bad.length && validate) throw new Error(`FORGE: material ${name ?? '(custom)'} has out-of-range values: ${bad.join(', ')}`);
    const physical = desc.transmission !== undefined || desc.clearcoat !== undefined || desc.ior !== undefined || desc.sheen !== undefined;
    const params = {
      color: new THREE.Color(desc.color ?? '#cccccc'),
      metalness: desc.metalness ?? 0,
      roughness: desc.roughness ?? 0.6,
    };
    if (physical) {
      if (desc.clearcoat !== undefined) { params.clearcoat = desc.clearcoat; params.clearcoatRoughness = desc.clearcoat_roughness ?? 0.12; }
      if (desc.transmission !== undefined) { params.transmission = desc.transmission; params.ior = desc.ior ?? 1.5; params.thickness = desc.thickness ?? 0.005; }
      if (desc.ior !== undefined && desc.transmission === undefined) params.ior = desc.ior;
    }
    if (desc.emissive) { params.emissive = new THREE.Color(desc.emissive); params.emissiveIntensity = desc.emissive_intensity ?? 1; }
    if (desc.opacity !== undefined) { params.opacity = desc.opacity; params.transparent = desc.opacity < 1; }
    if (desc.side === 'double') params.side = THREE.DoubleSide;
    const mat = physical ? new THREE.MeshPhysicalMaterial(params) : new THREE.MeshStandardMaterial(params);
    if (desc.tex && TEXTURE_KINDS.includes(desc.tex)) { mat.userData.texKind = desc.tex; mat.userData.bumpScale = desc.bump; }
    return mat;
  }
  // Textures need the DOM. They attach lazily at finalize so models also build headless.
  function attachTextures() {
    for (const [, mat] of matCache) {
      const kind = mat.userData?.texKind;
      if (!kind) continue;
      const t = proceduralTexture(kind, (seed % 97) + 3);
      if (!(mat.transmission > 0)) {
        mat.map = t.map;
        mat.bumpMap = t.bumpMap;
        mat.bumpScale = mat.userData.bumpScale ?? t.bumpScale;
      }
      mat.needsUpdate = true;
      mat.userData.texKind = null;
    }
  }

  /* -- mesh factory -- */
  function finish(geo, material, o = {}, type = 'part') {
    let mat = resolveMaterial(material);
    if (o.vertexColors) { mat = mat.clone(); mat.vertexColors = true; }
    const me = new THREE.Mesh(geo, mat);
    me.castShadow = o.castShadow !== false;
    me.receiveShadow = true;
    applyTransform(me, o);
    me.name = uniqueName(o.name || autoName(type), !o.name);
    return me;
  }

  /* -- primitives -- */
  const m = {};
  m.box = (w, h, d, o = {}) => {
    const minSide = Math.min(w, h, d);
    const r = Math.min(o.r ?? 0.004, 0.48 * minSide);
    const geo = r > 0.0002
      ? new RoundedBoxGeometry(w, h, d, o.seg ?? (r <= 0.003 ? 2 : 3), r)
      : new THREE.BoxGeometry(w, h, d);
    return finish(geo, o.material, o, 'box');
  };
  m.cyl = (rTop, rBot, h, o = {}) => {
    const seg = o.seg ?? 48;
    const r = Math.min(o.r ?? 0.003, 0.48 * Math.min(rTop || rBot, rBot || rTop, h));
    let geo;
    if (r > 0.0002) {
      const prof = roundPolyline([[0, 0], [rBot, 0], [rTop, h], [0, h]], r, 5);
      geo = new THREE.LatheGeometry(prof.map((p) => new THREE.Vector2(Math.max(0, p[0]), p[1])), seg);
      geo.translate(0, -h / 2, 0);
    } else {
      geo = new THREE.CylinderGeometry(rTop, rBot, h, seg, 1, o.open ?? false);
    }
    return finish(geo, o.material, o, 'cyl');
  };
  m.sphere = (radius, o = {}) => finish(new THREE.SphereGeometry(radius, o.seg ?? 48, o.seg2 ?? Math.max(12, Math.round((o.seg ?? 48) / 2))), o.material, o, 'sphere');
  m.ellipsoid = (rx, ry, rz, o = {}) => {
    const geo = new THREE.SphereGeometry(1, o.seg ?? 48, o.seg2 ?? 24);
    geo.scale(rx, ry, rz);
    return finish(geo, o.material, o, 'ellipsoid');
  };
  m.capsule = (radius, length, o = {}) => finish(new THREE.CapsuleGeometry(radius, length, o.capSeg ?? 10, o.seg ?? 32), o.material, o, 'capsule');
  m.torus = (R, tube, o = {}) => finish(new THREE.TorusGeometry(R, tube, o.seg ?? 24, o.seg2 ?? 64, (o.arc ?? 360) * D2R), o.material, o, 'torus');
  m.disc = (radius, o = {}) => m.cyl(radius, radius, o.thickness ?? 0.002, { r: 0, ...o, name: o.name });
  m.plane = (w, h, o = {}) => {
    const geo = new THREE.PlaneGeometry(w, h, o.seg ?? 1, o.seg2 ?? 1);
    const me = finish(geo, o.material, o, 'plane');
    me.castShadow = false;
    return me;
  };
  m.lathe = (profile, o = {}) => {
    const raw = profile.map((p) => [p[0], p[1]]);
    const pts = roundPolyline(raw, o.fillet ?? 0, o.filletSteps ?? 5);
    const geo = new THREE.LatheGeometry(pts.map((p) => new THREE.Vector2(Math.max(0, p[0]), p[1])), o.seg ?? 72, 0, (o.phi ?? 360) * D2R);
    return finish(geo, o.material, o, 'lathe');
  };
  m.extrude = (shape, depth, o = {}) => {
    let sh = shape;
    if (Array.isArray(shape)) sh = new THREE.Shape(shape.map((p) => new THREE.Vector2(p[0], p[1])));
    const bev = o.bevel ?? 0.002;
    const geo = new THREE.ExtrudeGeometry(sh, {
      depth, steps: 1, curveSegments: o.curveSegments ?? 24,
      bevelEnabled: bev > 0, bevelThickness: bev, bevelSize: bev, bevelSegments: o.bevelSegments ?? 3,
    });
    geo.translate(0, 0, -depth / 2);
    return finish(geo, o.material, o, 'extrude');
  };
  m.shape = {
    rect(w, h, r = 0) {
      const rr = Math.max(0, Math.min(r, Math.min(w, h) * 0.49));
      const s = new THREE.Shape();
      const x = -w / 2, y = -h / 2;
      if (rr < 1e-6) { s.moveTo(x, y); s.lineTo(x + w, y); s.lineTo(x + w, y + h); s.lineTo(x, y + h); s.closePath(); return s; }
      s.moveTo(x + rr, y);
      s.lineTo(x + w - rr, y); s.quadraticCurveTo(x + w, y, x + w, y + rr);
      s.lineTo(x + w, y + h - rr); s.quadraticCurveTo(x + w, y + h, x + w - rr, y + h);
      s.lineTo(x + rr, y + h); s.quadraticCurveTo(x, y + h, x, y + h - rr);
      s.lineTo(x, y + rr); s.quadraticCurveTo(x, y, x + rr, y);
      return s;
    },
    poly(points, holes = []) {
      const s = new THREE.Shape(points.map((p) => new THREE.Vector2(p[0], p[1])));
      for (const h of holes) s.holes.push(new THREE.Path(h.map((p) => new THREE.Vector2(p[0], p[1]))));
      return s;
    },
    circle(r) { return new THREE.Shape().absarc(0, 0, r, 0, TAU, false); },
    star(points, outer, inner) {
      const pts = [];
      for (let i = 0; i < points * 2; i++) {
        const a = (i / (points * 2)) * TAU - Math.PI / 2;
        const rr = i % 2 === 0 ? outer : inner;
        pts.push([Math.cos(a) * rr, Math.sin(a) * rr]);
      }
      return m.shape.poly(pts);
    },
    gear({ teeth = 20, radius = 0.05, toothDepth = 0.006, bore = 0.008 } = {}) {
      const pts = [];
      const A = TAU / teeth;
      const root = radius - toothDepth;
      for (let i = 0; i < teeth; i++) {
        const a = i * A;
        for (const [da, rr] of [[-0.30, root], [-0.16, radius], [0.16, radius], [0.30, root]]) {
          pts.push([Math.cos(a + da * A) * rr, Math.sin(a + da * A) * rr]);
        }
      }
      const s = m.shape.poly(pts);
      if (bore > 0) {
        const hole = new THREE.Path();
        hole.absarc(0, 0, bore, 0, TAU, true);
        s.holes.push(hole);
      }
      return s;
    },
  };
  m.ring = (count, rx, rz, o = {}) => {
    const exp = o.exp ?? 2;
    const y = o.y ?? 0;
    const pts = [];
    for (let i = 0; i < count; i++) {
      const t = (i / count) * TAU;
      const c = Math.cos(t), s = Math.sin(t);
      const sx = Math.sign(c) * Math.pow(Math.abs(c), 2 / exp);
      const sz = Math.sign(s) * Math.pow(Math.abs(s), 2 / exp);
      pts.push([rx * sx, y, rz * sz]);
    }
    return pts;
  };
  m.loft = (sections, o = {}) => {
    const secs = sections.map((ring) => ring.map((p) => (p.isVector3 ? p : new THREE.Vector3(p[0], p[1], p[2]))));
    if (o.flip) secs.forEach((r) => r.reverse());
    const geo = new LoftGeometry(secs, { closed: o.closed ?? true, capStart: o.cap ?? true, capEnd: o.cap ?? true });
    return finish(geo, o.material, o, 'loft');
  };
  m.tube = (points, radius, o = {}) => {
    const curve = new THREE.CatmullRomCurve3(points.map((p) => new THREE.Vector3(p[0], p[1], p[2])), o.closed ?? false, 'catmullrom', o.tension ?? 0.5);
    const geo = new THREE.TubeGeometry(curve, o.seg ?? 64, radius, o.radial ?? 16, o.closed ?? false);
    if (o.caps !== false && !(o.closed ?? false)) {
      const a = curve.getPointAt(0), b = curve.getPointAt(1);
      const parts = [geo];
      for (const p of [a, b]) {
        const s = new THREE.SphereGeometry(radius, 12, 8);
        s.translate(p.x, p.y, p.z);
        parts.push(s);
      }
      return finish(mergeGeometries(parts, false), o.material, o, 'tube');
    }
    return finish(geo, o.material, o, 'tube');
  };

  /* -- signed distance fields -- */
  m.noise = (x, y, z) => perlinSeed(x, y, z);
  m.fbm = (x, y, z, octaves = 4, lacunarity = 2, gain = 0.5) => {
    let sum = 0, amp = 1, norm = 0;
    for (let i = 0; i < octaves; i++) {
      sum += perlinSeed(x, y, z) * amp; norm += amp;
      x *= lacunarity; y *= lacunarity; z *= lacunarity; amp *= gain;
    }
    return sum / norm;
  };
  const smin = (a, b, k) => {
    const h = Math.max(k - Math.abs(a - b), 0) / k;
    return Math.min(a, b) - h * h * k * 0.25;
  };
  m.sd = {
    sphere: (cx, cy, cz, r) => (x, y, z) => Math.hypot(x - cx, y - cy, z - cz) - r,
    box: (cx, cy, cz, hx, hy, hz, r = 0) => (x, y, z) => {
      const dx = Math.abs(x - cx) - hx + r, dy = Math.abs(y - cy) - hy + r, dz = Math.abs(z - cz) - hz + r;
      return Math.hypot(Math.max(dx, 0), Math.max(dy, 0), Math.max(dz, 0)) + Math.min(Math.max(dx, dy, dz), 0) - r;
    },
    cylinder: (cx, cy, cz, r, halfH) => (x, y, z) => {
      const dr = Math.hypot(x - cx, z - cz) - r;
      const dy = Math.abs(y - cy) - halfH;
      return Math.min(Math.max(dr, dy), 0) + Math.hypot(Math.max(dr, 0), Math.max(dy, 0));
    },
    capsule: (a, b, r) => {
      const ax = a[0], ay = a[1], az = a[2];
      const bx = b[0] - ax, by = b[1] - ay, bz = b[2] - az;
      const ll = bx * bx + by * by + bz * bz || 1;
      return (x, y, z) => {
        const t = Math.max(0, Math.min(1, ((x - ax) * bx + (y - ay) * by + (z - az) * bz) / ll));
        return Math.hypot(x - ax - bx * t, y - ay - by * t, z - az - bz * t) - r;
      };
    },
    torus: (cx, cy, cz, R, r) => (x, y, z) => {
      const q = Math.hypot(x - cx, z - cz) - R;
      return Math.hypot(q, y - cy) - r;
    },
    union: (...fs) => (x, y, z) => { let d = Infinity; for (const f of fs) d = Math.min(d, f(x, y, z)); return d; },
    intersect: (...fs) => (x, y, z) => { let d = -Infinity; for (const f of fs) d = Math.max(d, f(x, y, z)); return d; },
    subtract: (a, b) => (x, y, z) => Math.max(a(x, y, z), -b(x, y, z)),
    smoothUnion: (a, b, k) => (x, y, z) => smin(a(x, y, z), b(x, y, z), k),
    smoothSubtract: (a, b, k) => (x, y, z) => -smin(-a(x, y, z), b(x, y, z), k),
    displace: (f, amp, freq, octaves = 3) => (x, y, z) => f(x, y, z) + m.fbm(x * freq, y * freq, z * freq, octaves) * amp,
    shell: (f, thickness) => (x, y, z) => Math.abs(f(x, y, z)) - thickness,
  };
  m.sdf = (fn, o = {}) => {
    const c = o.center ?? [0, 0, 0];
    const size = o.size ?? [0.5, 0.5, 0.5];
    const min = o.min ?? [c[0] - size[0] / 2, c[1] - size[1] / 2, c[2] - size[2] / 2];
    const max = o.max ?? [c[0] + size[0] / 2, c[1] + size[1] / 2, c[2] + size[2] / 2];
    const geo = surfaceNets(fn, min, max, o.res ?? 48);
    return finish(geo, o.material, o, 'sdf');
  };

  /* -- boolean solids (three-bvh-csg) -- */
  const OPS = { union: ADDITION, subtract: SUBTRACTION, intersect: INTERSECTION };
  m.csg = (op, a, b, o = {}) => {
    if (!OPS[op]) throw new Error(`FORGE: csg op must be union, subtract or intersect (got "${op}")`);
    if (!a.isMesh || !b.isMesh) throw new Error('FORGE: csg needs two meshes (a and b).');
    a.updateWorldMatrix(true, false);
    b.updateWorldMatrix(true, false);
    const A = new Brush(a.geometry.clone(), a.material);
    const B = new Brush(b.geometry.clone(), b.material);
    A.matrix.copy(a.matrixWorld); A.matrix.decompose(A.position, A.quaternion, A.scale);
    B.matrix.copy(b.matrixWorld); B.matrix.decompose(B.position, B.quaternion, B.scale);
    A.updateMatrixWorld(true); B.updateMatrixWorld(true);
    const out = csgEvaluator.evaluate(A, B, OPS[op]);
    out.geometry.computeVertexNormals();
    out.geometry.computeBoundingBox();
    out.geometry.computeBoundingSphere();
    const me = new THREE.Mesh(out.geometry, a.material);
    me.matrixAutoUpdate = false;
    me.matrix.copy(a.matrixWorld);
    me.matrixWorldNeedsUpdate = true;
    me.castShadow = true; me.receiveShadow = true;
    me.name = uniqueName(o.name || `${a.name}_${op}`, !o.name);
    return me;
  };

  /* -- composition -- */
  m.group = (name, children = [], o = {}) => {
    const g = new THREE.Group();
    g.name = uniqueName(name || autoName('group'), !name);
    for (const c of children) if (c) g.add(c);
    applyTransform(g, o);
    return g;
  };
  m.place = (obj, pos, rot, scale) => applyTransform(obj, { pos, rot, scale });
  m.center = (obj) => {
    obj.updateWorldMatrix(true, true);
    const box = new THREE.Box3().setFromObject(obj);
    const c = box.getCenter(new THREE.Vector3());
    obj.position.sub(c);
    return obj;
  };
  m.rest = (obj, y = 0) => {
    obj.updateWorldMatrix(true, true);
    const box = new THREE.Box3().setFromObject(obj);
    obj.position.y += y - box.min.y;
    return obj;
  };
  const AXES = ['x', 'y', 'z'];
  function cloneWithMatrix(src, matrix, suffix) {
    const c = src.clone(true);
    c.matrixAutoUpdate = false;
    c.matrix.copy(matrix);
    c.matrixWorldNeedsUpdate = true;
    c.name = uniqueName(src.name + suffix, false);
    return c;
  }
  m.mirror = (obj, axes = 'x') => {
    const list = (Array.isArray(axes) ? axes : [axes]).filter((a) => AXES.includes(a));
    if (!list.length) throw new Error('FORGE: mirror needs axes "x", "y" or "z".');
    obj.updateWorldMatrix(true, false);
    const W = obj.matrixWorld.clone();
    const wrap = new THREE.Group();
    wrap.name = uniqueName(obj.name + '_set', false);
    wrap.add(obj);
    const subsets = [];
    for (let mask = 1; mask < (1 << list.length); mask++) {
      const flipped = list.filter((_, i) => mask & (1 << i));
      const M = new THREE.Matrix4().makeScale(flipped.includes('x') ? -1 : 1, flipped.includes('y') ? -1 : 1, flipped.includes('z') ? -1 : 1);
      wrap.add(cloneWithMatrix(obj, M.multiply(W), '_m' + flipped.join('')));
    }
    wrap.matrixAutoUpdate = true;
    return wrap;
  };
  m.array = (obj, o = {}) => {
    const count = o.count ?? 2;
    const axis = AXES.includes(o.axis) ? o.axis : 'x';
    const spacing = o.spacing ?? 0.1;
    const centered = o.centered !== false;
    obj.updateWorldMatrix(true, false);
    const W = obj.matrixWorld.clone();
    const wrap = new THREE.Group();
    wrap.name = uniqueName(obj.name + '_row', false);
    for (let i = 0; i < count; i++) {
      const d = (centered ? i - (count - 1) / 2 : i) * spacing;
      const T = new THREE.Matrix4().makeTranslation(axis === 'x' ? d : 0, axis === 'y' ? d : 0, axis === 'z' ? d : 0);
      wrap.add(cloneWithMatrix(obj, T.multiply(W), '_' + (i + 1)));
    }
    return wrap;
  };
  m.radial = (obj, o = {}) => {
    const count = o.count ?? 6;
    const pivot = o.pivot ?? [0, 0];
    const axis = o.axis ?? 'y';
    obj.updateWorldMatrix(true, false);
    const W = obj.matrixWorld.clone();
    const wrap = new THREE.Group();
    wrap.name = uniqueName(obj.name + '_ring', false);
    const P = new THREE.Matrix4().makeTranslation(axis === 'y' ? pivot[0] : 0, axis === 'y' ? 0 : pivot[0], axis === 'y' ? pivot[1] : pivot[1]);
    const Pi = P.clone().invert();
    for (let i = 0; i < count; i++) {
      const R = new THREE.Matrix4().makeRotationAxis(new THREE.Vector3(axis === 'x' ? 1 : 0, axis === 'y' ? 1 : 0, axis === 'z' ? 1 : 0), (i / count) * TAU);
      const M = P.clone().multiply(R).multiply(Pi).multiply(W);
      wrap.add(cloneWithMatrix(obj, M, '_' + (i + 1)));
    }
    return wrap;
  };

  /* -- generators -- */
  m.tree = (o = {}) => {
    const P = {
      height: 6, trunkR: 0.15, levels: 4, fork: 3, angle: 32, spread: 0.72, taper: 0.62,
      leafScale: 1, leafDensity: 1, material: 'bark',
      leafMaterial: 'foliage_green', leafMaterial2: 'foliage_light', ...o,
    };
    const woodGeos = [];
    const leafSets = [[], []];
    const up = new THREE.Vector3(0, 1, 0);
    const perp = (dir) => {
      const h = Math.abs(dir.z) < 0.9 ? new THREE.Vector3(0, 0, 1) : new THREE.Vector3(1, 0, 0);
      return new THREE.Vector3().crossVectors(dir, h).normalize();
    };
    const seg = (a, b, ra, rb, segs) => {
      const dir = new THREE.Vector3().subVectors(b, a);
      const len = dir.length();
      if (len < 1e-6) return;
      const geo = new THREE.CylinderGeometry(Math.max(0.004, rb), Math.max(0.004, ra), len, segs, 1, false);
      geo.translate(0, len / 2, 0);
      geo.applyQuaternion(new THREE.Quaternion().setFromUnitVectors(up, dir.normalize()));
      geo.translate(a.x, a.y, a.z);
      woodGeos.push(geo);
    };
    // A leaf clump is a lumpy, slightly flattened icosphere. Lumps hide the
    // sphere shape, so the crown reads as leaves, not as balls.
    const blob = (p, r, which) => {
      const geo = mergeVertices(new THREE.IcosahedronGeometry(1, 1));
      const pa = geo.getAttribute('position');
      for (let i = 0; i < pa.count; i++) {
        const x = pa.getX(i), y = pa.getY(i), z = pa.getZ(i);
        const d = 1 + 0.30 * m.fbm(x * 1.3 + p.x * 0.7, y * 1.3 + p.y * 0.7, z * 1.3 + p.z * 0.7, 2);
        pa.setXYZ(i, x * d, y * d * 0.80, z * d);
      }
      geo.computeVertexNormals();
      geo.scale(r, r, r);
      geo.translate(p.x, p.y, p.z);
      leafSets[which].push(geo);
    };
    const clump = (tip, dir, length) => {
      const n = Math.max(2, Math.round(3 * P.leafDensity));
      for (let i = 0; i < n; i++) {
        const back = i === 0 ? 0 : (0.35 + rng() * 0.55) * length;
        const r = Math.max(0.16, length * 1.05) * P.leafScale * (0.72 + 0.5 * rng());
        const c = tip.clone().addScaledVector(dir, -back);
        c.x += (rng() - 0.5) * r * 1.2;
        c.y += (rng() - 0.35) * r * 0.7;
        c.z += (rng() - 0.5) * r * 1.2;
        blob(c, r, i % 2);
      }
    };
    const branch = (origin, dir, length, radius, level) => {
      const tip = origin.clone().addScaledVector(dir, length);
      seg(origin, tip, radius, radius * 0.82, level === 0 ? 12 : level === 1 ? 10 : 7);
      if (level >= P.levels) { clump(tip, dir, length); return; }
      if (level === P.levels - 1) clump(tip, dir, length * 0.8); // leaves on the outer branches too
      const p0 = perp(dir);
      const leadDir = dir.clone().applyAxisAngle(p0, (4 + rng() * 8) * D2R);
      leadDir.y += 0.10; leadDir.normalize();
      branch(tip, leadDir, length * P.spread * (0.92 + 0.12 * rng()), radius * P.taper, level + 1);
      const f = level === 0 ? P.fork : Math.max(1, P.fork - 1);
      const a0 = rng() * TAU;
      for (let i = 0; i < f; i++) {
        const az = a0 + (i / f) * TAU + (rng() - 0.5) * 0.5;
        const axis = p0.clone().applyAxisAngle(dir, az);
        const nd = dir.clone().applyAxisAngle(axis, P.angle * (0.75 + 0.5 * rng()) * D2R);
        nd.y += 0.18; nd.normalize(); // upward habit: branches reach for light
        branch(tip, nd, length * P.spread * (0.8 + 0.25 * rng()), radius * P.taper, level + 1);
      }
    };
    // Trunk: two tapered sections with a small lean, plus root flare.
    const H = P.height, R = P.trunkR;
    const lean = [(rng() - 0.5) * 0.16, (rng() - 0.5) * 0.16];
    const mid = new THREE.Vector3(lean[0] * 0.35, H * 0.14, lean[1] * 0.35);
    const top = new THREE.Vector3(lean[0], H * 0.29, lean[1]);
    seg(new THREE.Vector3(0, 0, 0), mid, R * 1.5, R * 1.05, 14);
    seg(mid, top, R * 1.05, R * 0.82, 12);
    for (let i = 0; i < 5; i++) {
      const a = (i / 5) * TAU + 0.4 + rng() * 0.3;
      const cx = Math.cos(a), cz = Math.sin(a);
      seg(new THREE.Vector3(cx * R * 2.2, -H * 0.01, cz * R * 2.2),
          new THREE.Vector3(cx * R * 0.5, H * 0.075, cz * R * 0.5), R * 0.42, R * 0.85, 8);
    }
    branch(top, new THREE.Vector3(lean[0] * 1.4, H * 0.2, lean[1] * 1.4).normalize(), H * 0.27, R * 0.80, 0);
    const parts = [];
    if (woodGeos.length) {
      const wood = new THREE.Mesh(mergeGeometries(woodGeos, false), resolveMaterial(P.material));
      wood.name = uniqueName(o.name ? o.name + '_wood' : autoName('trunk'), !o.name);
      wood.castShadow = true; wood.receiveShadow = true;
      parts.push(wood);
    }
    [P.leafMaterial, P.leafMaterial2].forEach((matName, i) => {
      if (!leafSets[i].length) return;
      const leaf = new THREE.Mesh(mergeGeometries(leafSets[i], false), resolveMaterial(matName));
      leaf.name = uniqueName(o.name ? o.name + (i ? '_crown_b' : '_crown') : autoName(i ? 'crown_b' : 'crown'), !o.name);
      leaf.castShadow = true; leaf.receiveShadow = true;
      parts.push(leaf);
    });
    const g = new THREE.Group();
    g.name = uniqueName(o.name || autoName('tree'), !o.name);
    for (const p of parts) g.add(p);
    return g;
  };

  m.rock = (o = {}) => {
    const size = o.size ?? [0.6, 0.4, 0.5];
    const rough = o.rough ?? 0.35;
    const [w, h, d] = size;
    const r = Math.min(w, h, d) * 0.24;
    const base = m.sd.box(0, h * 0.5, 0, w * 0.40, h * 0.38, d * 0.40, r);
    const freq = (o.freq ?? 2.4) / Math.max(w, h, d);
    const f = (x, y, z) => {
      const big = m.fbm(x * freq, y * freq, z * freq, 4);
      const ridge = 1 - Math.abs(m.fbm(x * freq * 2.1 + 11, y * freq * 2.1, z * freq * 2.1 + 5, 3)) * 2;
      const body = base(x, y, z) + (big * 0.72 + ridge * 0.70) * rough * h * 0.55;
      return Math.max(body, -(y - 0.015)); // flat base, slightly sunk into the ground
    };
    const me = m.sdf(f, {
      center: [0, h * 0.5, 0], size: [w * 1.15, h + 0.12, d * 1.15], res: o.res ?? 52,
      material: o.material ?? 'stone_gray', name: o.name, vertexColors: true,
    });
    // Fit the meshed rock to the requested size: `size` is the real bounding box.
    const geo = me.geometry;
    geo.computeBoundingBox();
    const gs = geo.boundingBox.getSize(new THREE.Vector3());
    geo.scale(w / gs.x, h / gs.y, d / gs.z);
    geo.computeBoundingBox();
    const b = geo.boundingBox;
    geo.translate(-(b.min.x + b.max.x) / 2, -b.min.y, -(b.min.z + b.max.z) / 2);
    geo.computeBoundingBox();
    geo.computeBoundingSphere();
    // Mottled colour: dark in the crevices and under the overhangs.
    const pos = geo.getAttribute('position'), nor = geo.getAttribute('normal');
    const col = new Float32Array(pos.count * 3);
    const shade = (x, y, z) => 0.84 + 0.30 * m.fbm(x * 3.5, y * 3.5, z * 3.5, 3) + 0.14 * m.fbm(x * 9, y * 9, z * 9, 2);
    for (let i = 0; i < pos.count; i++) {
      const s = Math.max(0.55, Math.min(1.15, shade(pos.getX(i), pos.getY(i), pos.getZ(i)) + 0.06 * nor.getY(i)));
      col[i * 3] = s; col[i * 3 + 1] = s; col[i * 3 + 2] = s * 0.97;
    }
    geo.setAttribute('color', new THREE.BufferAttribute(col, 3));
    return me;
  };

  m.stairs = (o = {}) => {
    const { width = 0.9, steps = 8, riser = 0.18, tread = 0.28, material = 'oak_light', r = 0.004, name } = o;
    const geos = [];
    for (let i = 0; i < steps; i++) {
      const h = (i + 1) * riser;
      const g = new RoundedBoxGeometry(width, h, tread + (i === 0 ? 0 : 0), 2, Math.min(r, tread * 0.4));
      g.translate(0, h / 2, i * tread + tread / 2);
      geos.push(g);
    }
    const geo = mergeGeometries(geos, false);
    return finish(geo, material, { ...o, name }, 'stairs');
  };

  m.scatter = (template, o = {}) => {
    const count = o.count ?? 12;
    const [ex, ez] = o.extent ?? [0.5, 0.5];
    const y = o.y ?? 0;
    const sMin = o.scaleMin ?? 0.8, sMax = o.scaleMax ?? 1.2;
    const rot = o.rotY ?? [0, 360];
    const g = new THREE.Group();
    g.name = uniqueName(o.name || autoName('scatter'), !o.name);
    for (let i = 0; i < count; i++) {
      const c = template.clone(true);
      c.position.set((rng() - 0.5) * 2 * ex, y, (rng() - 0.5) * 2 * ez);
      c.rotation.y = (rot[0] + rng() * (rot[1] - rot[0])) * D2R;
      const s = sMin + rng() * (sMax - sMin);
      c.scale.multiplyScalar(s);
      c.name = uniqueName(template.name + '_' + (i + 1), false);
      g.add(c);
    }
    return g;
  };

  /* -- parts library -- */
  m.parts = {
    screw(o = {}) {
      const d = o.d ?? 0.004, len = o.len ?? 0.012, mat = o.material ?? 'steel_brushed';
      const head = m.cyl(d, d, d * 0.6, { r: d * 0.12, seg: 24, material: mat, pos: [0, d * 0.3, 0], name: (o.name ?? 'screw') + '_head' });
      const shank = m.cyl(d * 0.5, d * 0.5, len, { r: 0, seg: 16, material: mat, pos: [0, -len / 2, 0], name: (o.name ?? 'screw') + '_shank' });
      return m.group(o.name ?? 'screw', [head, shank], { pos: o.pos, rot: o.rot });
    },
    knob(o = {}) {
      const r = o.r ?? 0.02, h = o.h ?? 0.02, mat = o.material ?? 'aluminum';
      return m.lathe([[0, 0], [r, 0], [r, h * 0.62], [r * 0.84, h], [0, h]], { fillet: o.fillet ?? Math.min(r, h) * 0.18, seg: 64, material: mat, name: o.name ?? 'knob', pos: o.pos, rot: o.rot });
    },
    knobSkirted(o = {}) {
      const r = o.r ?? 0.03, h = o.h ?? 0.026, mat = o.material ?? 'aluminum';
      const base = m.cyl(r, r * 1.06, h * 0.25, { r: 0.0015, seg: 64, material: mat, pos: [0, h * 0.125, 0], name: (o.name ?? 'knob') + '_base' });
      const cap = m.lathe([[0, 0], [r * 0.78, 0], [r * 0.78, h * 0.55], [r * 0.62, h * 0.84], [r * 0.18, h * 0.9], [0, h * 0.9]], { fillet: 0.003, seg: 64, material: mat, pos: [0, h * 0.25, 0], name: (o.name ?? 'knob') + '_cap' });
      return m.group(o.name ?? 'knob', [base, cap], { pos: o.pos, rot: o.rot });
    },
    handle(o = {}) {
      const span = o.span ?? 0.12, r = o.r ?? 0.006, standoff = o.standoff ?? 0.03, mat = o.material ?? 'steel_brushed';
      const bar = m.cyl(r, r, span, { r: r * 0.5, seg: 20, material: mat, rot: [0, 0, 90], pos: [0, standoff, 0], name: (o.name ?? 'handle') + '_bar' });
      const leg = m.cyl(r * 0.85, r * 0.85, standoff, { r: 0.001, seg: 16, material: mat, pos: [span * 0.5 - r * 0.6, standoff / 2, 0], name: (o.name ?? 'handle') + '_leg' });
      return m.group(o.name ?? 'handle', [bar, m.mirror(leg, 'x')], { pos: o.pos, rot: o.rot });
    },
    wheel(o = {}) {
      const r = o.r ?? 0.03, width = o.width ?? 0.012, tire = o.material ?? 'rubber_black', rim = o.rimMaterial ?? 'aluminum';
      const tube = width * 0.42;
      const t = m.torus(r - tube, tube, { seg: 18, seg2: 48, material: tire, rot: [0, 90, 0], name: (o.name ?? 'wheel') + '_tire' });
      const rimMesh = m.cyl(r - tube * 1.9, r - tube * 1.9, width * 0.62, { r: width * 0.08, seg: 40, material: rim, rot: [0, 0, 90], name: (o.name ?? 'wheel') + '_rim' });
      return m.group(o.name ?? 'wheel', [t, rimMesh], { pos: o.pos, rot: o.rot });
    },
    leaf(o = {}) {
      const len = o.len ?? 0.09, w = o.width ?? 0.05, mat = o.material ?? 'foliage_green';
      const s = new THREE.Shape();
      s.moveTo(0, 0);
      s.quadraticCurveTo(len * 0.38, w * 0.62, len, 0);
      s.quadraticCurveTo(len * 0.38, -w * 0.62, 0, 0);
      return m.extrude(s, 0.0008, { bevel: 0, material: mat, name: o.name ?? 'leaf', pos: o.pos, rot: o.rot });
    },
    frame(o = {}) {
      const { w = 0.4, h = 0.3, t = 0.025, d = 0.025, r = 0.003, material = 'oak_light', name } = o;
      const parts = [
        new RoundedBoxGeometry(w, t, d, 2, Math.min(r, t * 0.4)),
        new RoundedBoxGeometry(w, t, d, 2, Math.min(r, t * 0.4)),
        new RoundedBoxGeometry(t, h - 2 * t, d, 2, Math.min(r, t * 0.4)),
        new RoundedBoxGeometry(t, h - 2 * t, d, 2, Math.min(r, t * 0.4)),
      ];
      parts[0].translate(0, h / 2 - t / 2, 0);
      parts[1].translate(0, -h / 2 + t / 2, 0);
      parts[2].translate(w / 2 - t / 2, 0, 0);
      parts[3].translate(-w / 2 + t / 2, 0, 0);
      const me = finish(mergeGeometries(parts, false), material, { ...o, name }, 'frame');
      return me;
    },
  };

  m._state = state;
  m._attachTextures = attachTextures;
  m._usedNames = usedNames;
  return m;
}

/* ---------------------------------------------------------------------
   6. forgeModel — build, normalize, verify
   --------------------------------------------------------------------- */
export function forgeModel(def) {
  if (!def || typeof def.build !== 'function') throw new Error('FORGE: defineModel needs a build(m) function.');
  const t0 = (typeof performance !== 'undefined' ? performance.now() : Date.now());
  const m = createContext(def);
  const root = def.build(m);
  if (!root || !root.isObject3D) throw new Error('FORGE: build(m) must return an Object3D (a mesh or a group).');
  if (!root.name) root.name = def.id || 'model';
  m._attachTextures();

  // Quality by construction: the engine grounds and centers the model.
  root.updateMatrixWorld(true);
  const box0 = new THREE.Box3().setFromObject(root);
  const c0 = box0.getCenter(new THREE.Vector3());
  root.position.x -= c0.x;
  root.position.z -= c0.z;
  root.position.y -= box0.min.y;
  root.updateMatrixWorld(true);

  // Walk the scene and collect facts.
  const box = new THREE.Box3().setFromObject(root);
  const size = box.getSize(new THREE.Vector3());
  const stats = { triangles: 0, vertices: 0, parts: 0, drawCalls: 0, materials: new Set(), autoNamed: m._state.autoNamed, tiny: 0 };
  let finite = true;
  const meshNames = [];
  root.traverse((obj) => {
    if (!obj.isMesh) return;
    stats.parts++;
    stats.drawCalls++;
    meshNames.push(obj.name);
    const mats = Array.isArray(obj.material) ? obj.material : [obj.material];
    for (const mt of mats) if (mt?.name) stats.materials.add(mt.name);
    const geo = obj.geometry;
    const posAttr = geo.getAttribute('position');
    if (!posAttr) { finite = false; return; }
    const arr = posAttr.array;
    let bad = false;
    for (let i = 0; i < arr.length; i++) if (!Number.isFinite(arr[i])) { bad = true; break; }
    if (bad) finite = false;
    const tris = (geo.index ? geo.index.count : posAttr.count) / 3;
    const instances = obj.isInstancedMesh ? obj.count : 1;
    stats.triangles += Math.round(tris * instances);
    stats.vertices += posAttr.count * instances;
    geo.computeBoundingBox();
    if (geo.boundingBox) {
      const gs = geo.boundingBox.getSize(new THREE.Vector3());
      const worldScale = obj.getWorldScale(new THREE.Vector3());
      const minDim = Math.min(gs.x * Math.abs(worldScale.x), gs.y * Math.abs(worldScale.y), gs.z * Math.abs(worldScale.z));
      if (minDim < 0.0015) stats.tiny++;
    }
  });

  // Checks.
  const budget = def.budget ?? 60000;
  const checks = [];
  const warnings = [];
  checks.push({ id: 'finite', ok: finite, detail: finite ? 'all vertex data is finite' : 'found NaN or Infinity in vertex data' });
  checks.push({ id: 'triangles', ok: stats.triangles > 0, detail: `${stats.triangles} triangles` });
  checks.push({ id: 'budget', ok: stats.triangles <= budget, detail: `${stats.triangles} / ${budget} triangles` });
  checks.push({ id: 'names', ok: m._state.dupNamed === 0 && meshNames.every((n) => /^[a-z][a-z0-9_]*$/.test(n)), detail: m._state.dupNamed === 0 ? 'unique snake_case ids' : `${m._state.dupNamed} duplicate id(s) were auto-renamed` });
  checks.push({ id: 'grounded', ok: true, detail: 'ensured by engine (min y = 0)' });
  checks.push({ id: 'centered', ok: true, detail: 'ensured by engine (bbox center x,z = 0)' });
  let dimsOk = true, dimsDetail = 'not declared — scale unverified';
  if (def.dims) {
    const exp = def.dims;
    const tol = (e) => Math.max(0.002, Math.abs(e) * 0.02);
    const badAxes = [];
    for (const [k, i] of [['w', 0], ['h', 1], ['d', 2]]) {
      if (exp[k] === undefined) continue;
      if (Math.abs(size.getComponent(i) - exp[k]) > tol(exp[k])) badAxes.push(`${k}: expected ${exp[k].toFixed(3)}, got ${size.getComponent(i).toFixed(3)}`);
    }
    dimsOk = badAxes.length === 0;
    dimsDetail = dimsOk ? `within 2% of declared ${exp.w ?? '?'} × ${exp.h ?? '?'} × ${exp.d ?? '?'} m` : badAxes.join('; ');
  } else {
    warnings.push('No dims declared. Declare def.dims = { w, h, d } to verify the real-world scale.');
  }
  checks.push({ id: 'dims', ok: dimsOk, detail: dimsDetail });
  if (stats.autoNamed > 0) warnings.push(`${stats.autoNamed} part(s) have automatic names. Name the important parts with { name: "..." }.`);
  if (stats.drawCalls > 150) warnings.push(`${stats.drawCalls} draw calls. Merge or instance repeated parts.`);
  if (stats.materials.size > 8) warnings.push(`${stats.materials.size} materials used. A tight palette (3–6) reads better.`);
  if (stats.tiny > 0) warnings.push(`${stats.tiny} part(s) are smaller than 1.5 mm on their smallest side.`);
  if (!def.dims) checks.find((c) => c.id === 'dims').soft = true;

  const report = {
    id: def.id ?? 'model',
    name: def.name ?? def.id ?? 'model',
    status: checks.every((c) => c.ok || c.soft) ? (warnings.length ? 'warn' : 'pass') : 'fail',
    hardFailures: checks.filter((c) => !c.ok && !c.soft).map((c) => c.id),
    checks,
    warnings,
    stats: {
      triangles: stats.triangles, vertices: stats.vertices, parts: stats.parts, drawCalls: stats.drawCalls,
      materials: [...stats.materials], bbox: { w: +size.x.toFixed(4), h: +size.y.toFixed(4), d: +size.z.toFixed(4) },
      buildMs: Math.round(((typeof performance !== 'undefined' ? performance.now() : Date.now()) - t0)),
    },
  };
  if (typeof console !== 'undefined') {
    const tag = report.status === 'pass' ? 'PASS' : report.status === 'warn' ? 'PASS with warnings' : 'FAIL';
    console.info(`[FORGE] ${report.id}: ${tag} · ${stats.triangles} tris · ${stats.parts} parts · ${report.stats.materials.length} materials · bbox ${report.stats.bbox.w}×${report.stats.bbox.h}×${report.stats.bbox.d} m · ${report.stats.buildMs} ms`);
    if (report.hardFailures.length) console.error('[FORGE] hard failures:', report.hardFailures.join(', '));
    for (const w of warnings) console.warn('[FORGE] warning:', w);
  }
  return { def, root, report, m };
}

/* ---------------------------------------------------------------------
   7. Viewer — backdrop, lights, contact shadow, contact sheet, export
   --------------------------------------------------------------------- */
function downloadBlob(blob, filename) {
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url; a.download = filename;
  document.body.appendChild(a); a.click(); a.remove();
  setTimeout(() => URL.revokeObjectURL(url), 2000);
}

function gradientTexture(top, bottom, haze = 1) {
  const cv = document.createElement('canvas'); cv.width = 4; cv.height = 256;
  const g = cv.getContext('2d');
  const gr = g.createLinearGradient(0, 0, 0, 256);
  gr.addColorStop(0, top); gr.addColorStop(haze, bottom); gr.addColorStop(1, bottom);
  g.fillStyle = gr; g.fillRect(0, 0, 4, 256);
  const tex = new THREE.CanvasTexture(cv);
  tex.colorSpace = THREE.SRGBColorSpace;
  return tex;
}

function contactTexture() {
  const s = 256;
  const cv = document.createElement('canvas'); cv.width = cv.height = s;
  const g = cv.getContext('2d');
  const gr = g.createRadialGradient(s / 2, s / 2, 0, s / 2, s / 2, s / 2);
  gr.addColorStop(0.00, 'rgba(0,0,0,0.80)');
  gr.addColorStop(0.30, 'rgba(0,0,0,0.46)');
  gr.addColorStop(0.62, 'rgba(0,0,0,0.14)');
  gr.addColorStop(1.00, 'rgba(0,0,0,0)');
  g.fillStyle = gr; g.fillRect(0, 0, s, s);
  const tex = new THREE.CanvasTexture(cv);
  tex.colorSpace = THREE.SRGBColorSpace;
  return tex;
}

export function show(result, opts = {}) {
  const container = opts.container ?? document.body;
  const root = result.root;
  const def = result.def;
  const lightPresetName = opts.lights ?? def.lights ?? 'studio';
  const preset = LIGHT_PRESETS[lightPresetName];
  if (!preset) throw new Error(`FORGE: unknown light preset "${lightPresetName}".`);

  const renderer = new THREE.WebGLRenderer({ antialias: true, preserveDrawingBuffer: true, powerPreference: 'high-performance' });
  renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
  renderer.toneMapping = THREE.ACESFilmicToneMapping;
  renderer.toneMappingExposure = preset.exposure ?? 1.0;
  renderer.outputColorSpace = THREE.SRGBColorSpace;
  renderer.shadowMap.enabled = true;
  renderer.shadowMap.type = THREE.PCFShadowMap;
  container.appendChild(renderer.domElement);
  renderer.domElement.style.display = 'block';
  renderer.domElement.style.width = '100%';
  renderer.domElement.style.height = '100%';

  const scene = new THREE.Scene();
  const backdrop = gradientTexture(preset.top, preset.bottom, preset.mode === 'ground' ? 0.62 : 0.98);
  scene.background = backdrop;
  const pmrem = new THREE.PMREMGenerator(renderer);
  const envRT = pmrem.fromScene(new RoomEnvironment(), 0.04);
  scene.environment = envRT.texture;
  scene.environmentIntensity = preset.env ?? 0.85;
  pmrem.dispose();

  scene.add(root);
  root.updateMatrixWorld(true);
  const box = new THREE.Box3().setFromObject(root);
  const center = box.getCenter(new THREE.Vector3());
  const size = box.getSize(new THREE.Vector3());
  const sphere = box.getBoundingSphere(new THREE.Sphere());
  const R = Math.max(sphere.radius, 1e-3);

  // Lights: key (shadow), fill, rim. Positions come from directions.
  const lightObjs = [];
  for (const role of ['key', 'fill', 'rim']) {
    const cfg = preset[role];
    if (!cfg) continue;
    const light = new THREE.DirectionalLight(new THREE.Color(cfg.color), cfg.intensity);
    const d = new THREE.Vector3(cfg.dir[0], cfg.dir[1], cfg.dir[2]).normalize();
    light.position.copy(center).addScaledVector(d, R * 4);
    light.target.position.copy(center);
    scene.add(light); scene.add(light.target);
    if (role === 'key') {
      light.castShadow = true;
      light.shadow.mapSize.set(2048, 2048);
      const s = R * 1.45;
      light.shadow.camera.left = -s; light.shadow.camera.right = s;
      light.shadow.camera.top = s; light.shadow.camera.bottom = -s;
      light.shadow.camera.near = R * 0.5; light.shadow.camera.far = R * 12;
      light.shadow.bias = -0.0004;
      light.shadow.normalBias = R * 0.012;
      light.shadow.radius = 6;
    }
    lightObjs.push(light);
  }

  const ground = preset.mode === 'ground';
  let floor;
  if (ground) {
    // Real ground; fog hides the far edge and joins it to the sky.
    floor = new THREE.Mesh(
      new THREE.CircleGeometry(R * 30, 72),
      new THREE.MeshStandardMaterial({ color: new THREE.Color(preset.floor), roughness: 0.96, metalness: 0 })
    );
    floor.rotation.x = -Math.PI / 2;
    floor.position.set(center.x, 0, center.z);
    floor.receiveShadow = true;
    scene.fog = new THREE.Fog(new THREE.Color(preset.fog), R * 7, R * 26);
  } else {
    // Seamless studio: the floor is invisible except for the shadow it catches.
    floor = new THREE.Mesh(
      new THREE.CircleGeometry(R * 14, 64),
      new THREE.ShadowMaterial({ opacity: preset.shadow ?? 0.25, color: '#1a1e26' })
    );
    floor.rotation.x = -Math.PI / 2;
    floor.position.set(center.x, 0, center.z);
    floor.receiveShadow = true;
  }
  floor.name = '__floor';
  const showFloor = opts.floor !== false;
  if (showFloor) scene.add(floor);

  // Contact shadow: a soft dark pool under the model. This is what makes a
  // render look grounded, even where the shadow map is thin.
  const contact = new THREE.Mesh(
    new THREE.PlaneGeometry(1, 1),
    new THREE.MeshBasicMaterial({ map: contactTexture(), transparent: true, depthWrite: false, opacity: preset.contact ?? 0.5 })
  );
  contact.rotation.x = -Math.PI / 2;
  contact.position.set(center.x, 0.0006, center.z);
  contact.scale.set(size.x * 1.55 + 0.06, size.z * 1.55 + 0.06, 1);
  contact.renderOrder = 1;
  contact.name = '__contact';
  if (showFloor) scene.add(contact);

  // Camera.
  const camCfg = { ...(CAMERA_PRESETS[(def.camera && def.camera.preset) || 'product'] ?? CAMERA_PRESETS.product) };
  const camera = new THREE.PerspectiveCamera(camCfg.fov, 1, 0.01, 100);
  const target = new THREE.Vector3(...((def.camera && def.camera.target) || [center.x, center.y, center.z]));
  function setView(name, custom) {
    const cfg = custom ?? CAMERA_PRESETS[name] ?? camCfg;
    camera.fov = cfg.fov;
    const dir = new THREE.Vector3(cfg.dir[0], cfg.dir[1], cfg.dir[2]).normalize();
    const dist = (R / Math.sin((cfg.fov * D2R) / 2)) * cfg.padding;
    camera.position.copy(target).addScaledVector(dir, dist);
    camera.near = Math.max(dist / 200, 0.001);
    camera.far = dist * 400;
    camera.lookAt(target);
    camera.updateProjectionMatrix();
  }
  setView(null, camCfg);

  const controls = new OrbitControls(camera, renderer.domElement);
  controls.target.copy(target);
  controls.enableDamping = true;
  controls.dampingFactor = 0.08;
  controls.minDistance = R * 0.3;
  controls.maxDistance = R * 14;
  controls.maxPolarAngle = Math.PI * 0.495;
  controls.update();

  let W = 0, H = 0;
  function resize() {
    const w = container.clientWidth || 640, h = container.clientHeight || 420;
    if (w === W && h === H) return;
    W = w; H = h;
    renderer.setSize(w, h, false);
    camera.aspect = w / h;
    camera.updateProjectionMatrix();
  }
  resize();
  const ro = new ResizeObserver(resize);
  ro.observe(container);

  let running = true;
  function frame() {
    if (!running) return;
    controls.update();
    renderer.render(scene, camera);
    requestAnimationFrame(frame);
  }
  requestAnimationFrame(frame);

  // Contact sheet: six views, optionally in clay, rendered to one canvas.
  function contactSheet(o = {}) {
    const views = o.views ?? ['hero', 'front', 'side', 'back', 'top', 'iso'];
    const cols = o.cols ?? 3;
    const rows = Math.ceil(views.length / cols);
    const cw = o.cellW ?? 560, ch = o.cellH ?? 420;
    const sheet = document.createElement('canvas');
    sheet.width = cols * cw; sheet.height = rows * ch;
    const g = sheet.getContext('2d');
    g.fillStyle = preset.bottom; g.fillRect(0, 0, sheet.width, sheet.height);

    const prev = { pos: camera.position.clone(), quat: camera.quaternion.clone(), fov: camera.fov, near: camera.near, far: camera.far, aspect: camera.aspect };
    const prevOverride = scene.overrideMaterial;
    const prevFloor = floor.parent;
    if (o.clay) scene.overrideMaterial = new THREE.MeshStandardMaterial({ color: '#cfccc6', roughness: 0.62, metalness: 0 });
    if (o.hideFloor && floor.parent) scene.remove(floor);
    contact.visible = false;

    renderer.setPixelRatio(1);
    renderer.setSize(cw, ch, false);
    camera.aspect = cw / ch;
    for (let i = 0; i < views.length; i++) {
      setView(views[i]);
      camera.aspect = cw / ch;
      camera.updateProjectionMatrix();
      renderer.render(scene, camera);
      g.drawImage(renderer.domElement, (i % cols) * cw, Math.floor(i / cols) * ch, cw, ch);
      g.fillStyle = 'rgba(0,0,0,0.55)';
      g.font = '600 16px system-ui, sans-serif';
      g.fillText(String(views[i]).toUpperCase(), (i % cols) * cw + 14, Math.floor(i / cols) * ch + ch - 14);
    }

    scene.overrideMaterial = prevOverride;
    if (o.hideFloor && prevFloor) scene.add(floor);
    contact.visible = true;
    renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
    W = 0; H = 0; resize();
    camera.position.copy(prev.pos); camera.quaternion.copy(prev.quat);
    camera.fov = prev.fov; camera.near = prev.near; camera.far = prev.far; camera.aspect = prev.aspect;
    camera.updateProjectionMatrix();
    controls.update();
    return sheet;
  }

  async function exportGLB() {
    const exporter = new GLTFExporter();
    const buf = await exporter.parseAsync(root, { binary: true });
    downloadBlob(new Blob([buf], { type: 'model/gltf-binary' }), `${def.id ?? 'model'}.glb`);
  }
  function exportSTL() {
    const exporter = new STLExporter();
    const data = exporter.parse(root, { binary: true });
    downloadBlob(new Blob([data], { type: 'model/stl' }), `${def.id ?? 'model'}.stl`);
  }
  function dispose() {
    running = false;
    ro.disconnect();
    controls.dispose();
    renderer.dispose();
    envRT.dispose();
    backdrop.dispose();
    if (renderer.domElement.parentNode) renderer.domElement.parentNode.removeChild(renderer.domElement);
  }

  return { scene, camera, renderer, controls, root, setView, contactSheet, exportGLB, exportSTL, dispose, frame: () => frameOnce() };
  function frameOnce() { controls.update(); renderer.render(scene, camera); }
}
```

---

## Appendix B — Cheat sheet

```text
OUTPUT       ONE html file: skeleton (5.2) + engine (App. A, "export " removed) + const MODEL = {...} + run block
MODEL        { id, name, brief, seed, lights, camera:{preset,target}, dims:{w,h,d}, budget, materials, build(m) }

UNITS        metres · Y up · front +Z · degrees for rot · engine grounds (min y=0) and centres (x,z)

PLACE        { material, name, pos:[x,y,z], rot:[rx,ry,rz], scale }
SYMMETRY     m.mirror(part, 'x' | ['x','z'])            keeps the original + copies
REPEAT       m.array(part, {count, spacing, axis, centered})     copies only
             m.radial(part, {count, axis:'y', pivot:[x,z]})       copies only

SOLIDS       m.box(w,h,d,{r:0.004})      m.cyl(rTop,rBot,h,{r:0.003,seg:48})
             m.sphere(r)  m.ellipsoid(rx,ry,rz)  m.capsule(r,len)  m.torus(R,r)  m.disc(r)
TURNED       m.lathe([[r,y],...], {fillet, seg})         profile: bottom → out → top (→ in → top for a hollow lip)
EXTRUDED     m.extrude(m.shape.rect|poly|circle|star|gear, depth, {bevel:0.002})   XY shape, Z depth
LOFTED       m.loft([m.ring(n, rx, rz, {exp, y}), ...])  exp 2 ellipse · 4 squircle · 8 boxy
SWEPT        m.tube([[x,y,z],...], radius, {seg, radial, caps})
SDF          m.sdf(fn, {center, size, res, material, vertexColors})   m.sd.sphere/box/cylinder/capsule/torus
             m.sd.union/intersect/subtract/smoothUnion(a,b,k)/smoothSubtract/displace(f,amp,freq,oct)/shell
BOOLEAN      m.csg('union'|'subtract'|'intersect', meshA, meshB)   closed solids · cutter sticks out 2–5 mm
GENERATORS   m.tree({height, trunkR, levels:4, fork, angle, spread, taper, leafScale, leafDensity,
                     leafMaterial, leafMaterial2})   wood + 2 crowns · outer two levels carry leaf clumps
             m.rock({size:[w,h,d], rough:0.38, res:52})   fits size exactly · mottled vertex colours
             m.stairs({width,steps,riser,tread})  m.scatter(template,{count,extent,y,scaleMin,scaleMax})
PARTS        m.parts.screw|knob|knobSkirted|handle|wheel|leaf|frame
COMPOSE      m.group(name, children, opts)  m.place  m.center  m.rest

MATERIALS    39 palette names (7.8) or custom {color, roughness, metalness, clearcoat, tex, bump, ...}
             metalness 0 or 1 · roughness follows the real surface · 3–6 materials · 1 accent
             textured = brushed (metal) · wood · weave (cloth) · grain (stone, rubber, bark)
LIGHTS       studio · product (sweep, shadow-only floor) · outdoor_day · sunset · night (ground + fog)
             all add: environment map, key/fill/rim, contact shadow, ACES tone mapping
CAMERAS      product · hero · front · side · back · top · iso · macro
VIEW         show(result, {container, lights}) → view.setView(name) · view.contactSheet({clay})
             view.exportGLB() · view.exportSTL() · view.dispose()
GATE         finite · triangles · budget · names · dims (HARD)   grounded · centred (ensured)
             warnings: no dims · auto names · draw calls >150 · materials >8 · parts <1.5 mm
EDGES        family {2, 4, 8} mm for a 1 m object · radius 0.5–3% of smallest side, 1–8 mm
DETAIL       60 / 30 / 10 · real features only (liner, foot, lip, collar, ferrule, clamp, dial, lens, plug, LED)
LOOP         gate → clay sheet → material sheet → fix top 3 defects → repeat (max 3 passes)
OUTPUT       one html block (complete file) + 3 lines: idea · gate status + numbers · what was not checked
```

---

## Appendix C — Sources and further reading

These are pointers for background, not inputs to the numbers in this file. The engine was checked against the three.js documentation and manual pages below during revision (web search was available for this version); every measured number here (triangle counts, bounding boxes, build times, export sizes, gate results) comes from running the engine in a browser. The research works are listed from established knowledge of the literature; check current versions before citing them.

| Work | Why it is relevant |
|---|---|
| DeepCAD — "DeepCAD: A Deep Generative Network for Computer-Aided Design Models" — https://arxiv.org/abs/2105.09492 | Models shapes as sequences of CAD operations, not meshes: evidence that a *construction program* is the right representation. |
| Text2CAD — https://arxiv.org/abs/2409.17106 | Text to sequential CAD construction. |
| 3D-GPT — https://arxiv.org/abs/2310.12945 | LLM agents driving procedural modeling functions. |
| Blender-MCP — https://github.com/ahujasid/blender-mcp | LLM tool-calling into a DCC tool; shows both the promise and the fragility of unconstrained tool APIs. |
| MeshGPT — https://arxiv.org/abs/2311.15475 | Mesh-token generation; illustrates why free-form mesh output is hard to edit and constrain. |
| Hunyuan3D 2.0 — https://arxiv.org/abs/2501.12202 · TRELLIS — https://arxiv.org/abs/2412.01506 | Strong generative text/image-to-3D shape systems; complementary to exact procedural modeling. |
| Self-Refine — https://arxiv.org/abs/2303.17651 | Iterative self-feedback; background for the two-witness loop. |
| three.js documentation — https://threejs.org/docs/ | API reference for everything in Appendix A. |
| three.js manual: Primitives, Shadows — https://threejs.org/manual/#en/primitives · https://threejs.org/manual/#en/shadows | Segment counts and shadow requirements behind section 21 and section 8. |
| RoomEnvironment — https://threejs.org/docs/pages/RoomEnvironment.html · RoundedBoxGeometry — https://threejs.org/docs/pages/RoundedBoxGeometry.html | The environment-map and rounded-box addons used by the engine. |
| three r188 — https://www.npmjs.com/package/three/v/0.188.0 | The tested release (`three@0.188.0`). r187 removed `PCFSoftShadowMap`; the engine uses `PCFShadowMap`. |
| three-bvh-csg — https://github.com/gkjohnson/three-bvh-csg · three-mesh-bvh — https://github.com/gkjohnson/three-mesh-bvh | The boolean library behind `m.csg`. |
| Blender manual: Bevel modifier — https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/bevel.html · Principled BSDF — https://docs.blender.org/manual/en/latest/render/shader_nodes/shader/principled.html | Craft references for bevel discipline and PBR values. |

---

## Appendix D — Glossary

| Term | Meaning in this file |
|---|---|
| **One-file model** | One HTML file that holds the skeleton, the engine, the model block and the run block. The deliverable of every job. |
| **Model block** | The `const MODEL = { … }` object: the only part of the HTML the AI writes. |
| **`m`** | The modeling context: the API object passed into `build`. |
| **Gate** | The automatic check run by `forgeModel`; produces `report`. |
| **HARD / SOFT** | A check that fails the model / a check or warning that does not. |
| **Ensured** | A property the engine guarantees, so it is not checked. |
| **Lathe** | Revolving a 2D profile around the Y axis: mugs, bowls, knobs, lamp bases. |
| **Fillet** | A rounded corner on a profile (what `lathe({ fillet })` adds). |
| **Bevel** | A rounded or chamfered edge on a solid (what `box({ r })`, `cyl({ r })`, `extrude({ bevel })` add). |
| **Loft** | Skinning a surface through a series of cross-section rings. |
| **Squircle** | A superellipse section between a circle and a rounded rectangle (`m.ring` with `exp: 4`). |
| **SDF** | Signed distance field: a function that is negative inside a shape and positive outside. |
| **Surface nets** | The algorithm that turns an SDF sampled on a grid into a closed mesh. |
| **CSG** | Constructive solid geometry: union, subtract, intersect of closed solids (`m.csg`). |
| **PBR** | Physically based rendering: metalness/roughness materials. |
| **Albedo / bump map** | The grey colour map and the height map the engine draws for textured materials; bump makes the surface catch light. |
| **Environment / IBL** | Image-based lighting from a surround; here `RoomEnvironment`, no HDRI file. |
| **Tone mapping** | Mapping bright linear values to the screen; here ACES filmic. |
| **Sweep backdrop** | A seamless studio background: gradient plus a shadow-only floor, no horizon line. |
| **Ground preset** | An outdoor background: sky gradient, real ground, distance fog. |
| **Contact shadow** | The soft dark pool under the model that makes it look grounded. |
| **Draw call** | One mesh handed to the GPU. Fewer is faster. |
| **Bounding box / sphere** | The axis-aligned box / enclosing sphere of a model; used for `dims`, grounding and camera framing. |
| **Winding / normals** | The order of a triangle's vertices, and the direction its face points; wrong winding makes a shell render inside-out. |
| **PRNG / seed** | A deterministic pseudo-random generator, fixed by `def.seed`; no `Math.random` anywhere. |
| **Contact sheet** | One image with six rendered views (hero, front, side, back, top, iso). |
| **Clay render** | The contact sheet with all materials replaced by grey, to judge form alone. |
| **LOD** | Level of detail: a lower-triangle version for distant use. |

---

## Appendix E — Colophon: what was verified, and how

- **Engine:** 1,344 lines of JavaScript, one file, three dependencies (`three@0.188.0`, `three-mesh-bvh@0.10.1`, `three-bvh-csg@0.0.19`). No other libraries, no image files, no font files, no HDRI. Textures are drawn on a canvas at run time.
- **Deliverable form:** each model is one HTML file in `demo/html/`, 65–75 KB, loading three.js from the pinned CDN URLs through an import map. The six files were built from `demo/template.html`, `demo/engine.js` and `demo/models/*.js` by `tools/splice.py`, which removes the leading `export ` and replaces `export default` with `const MODEL =`.
- **Tested in:** Chromium in the cloud browser, served over HTTP from this repository. The four CDN URLs were checked to return HTTP 200. Opening the HTML with `file://` was blocked by the test browser's policy and was **not** verified; over HTTP it works.
- **Six one-file models, all passing the gate** in the final recorded run:

| Model | Status | Triangles | Parts | Materials | bbox w × h × d (m) | Build | GLB | STL |
|---|---|---|---|---|---|---|---|---|
| Mug | pass | 18,304 | 4 | 3 | 0.1262 × 0.0955 × 0.0824 | 63 ms | 1.02 MB | 0.92 MB |
| Chair | pass | 15,456 | 19 | 3 | 0.46 × 0.904 × 0.44 | 182 ms | 2.34 MB | 0.77 MB |
| Lamp | pass | 39,732 | 16 | 6 | 0.3869 × 0.423 × 0.2416 | 134 ms | 2.23 MB | 1.99 MB |
| Drone | pass | 31,280 | 47 | 8 | 0.3465 × 0.1095 × 0.3465 | 146 ms | 2.18 MB | 1.56 MB |
| Tree | pass | 39,400 | 3 | 3 | 4.9795 × 7.1483 × 5.0265 | 187 ms | 1.88 MB | 1.97 MB |
| Boulder | pass | 14,812 | 3 | 1 | 0.8279 × 0.44 × 0.6038 | 170 ms | 0.42 MB | 0.74 MB |

- **Also checked:** all six models were rendered and each final render was looked at after the revision. No console errors or warnings appeared in the six one-file pages. The clay contact sheet ran for all six (1680 × 840 canvas). GLB and STL export ran for all six (sizes above; the GLB carries PNG copies of the procedural maps). The multi-file demo app (`demo/index.html?model=chair`) still builds and passes. Build times were 63–187 ms in the final run and vary by run, mostly with texture generation.
- **Not checked:** opening the file with `file://` (blocked by the test browser), behaviour in Firefox and Safari, behaviour with versions other than the pinned ones, any physics, watertightness and printability (no slicer run), and the CDN pages' content beyond the HTTP status. The literature links in Appendix C were not opened during this revision.
- **How this file was made:** the engine was designed and written first, then tested and repaired through six real models. In FORGE-2 the viewer was rebuilt (seamless backdrop, contact shadow, environment lighting, soft shadows), the texture maps were fixed (the albedo map had never been attached, and bump maps were added), the chair's post-on-seat defect was removed by rebuilding the chair, and every example was redesigned with real details; the tree and rock generators were rewritten. Each change was judged by looking at the rendered result. The prose and tables were written from the tested code and runs. That is the method this file asks you to use: build, measure, look, fix, and say what you did not verify.

---

*FORGE-2 · threejs.md · version 2.0 · end of file*
