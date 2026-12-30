# threejs.md — FORGE-1

## The AI-only 3D modeling engine for Three.js

**Version 1.0** · tested with three r188 · one engine file · no external assets · deterministic

> An AI does not sculpt. An AI writes a short, exact program. This engine turns that program into a finished, verified, real-scale 3D model.
>
> This file is the complete engine: the idea, the rules, the API, the design knowledge, the quality gate, the working code, and six finished models with their test results.
>
> Companion files in this repository: `demo/` (the running engine and all six models) and `shots/` (renders made with it).

---

## How to read this file

| You are | Read | Time |
|---|---|---|
| A human who wants to see the result | Section 0, then `demo/` in a browser | 2 min |
| An AI that must build a model now | Sections 0, 3, 5, 6, 7, then the operator protocol in section 18 and the prompt in section 18.2 | 10 min |
| An AI that must build a model *well* | All of Part III, and the repair playbook in section 20 | 25 min |
| Someone who will extend the engine | Part II, section 9, and Appendix A | 30 min |

**The shortest possible version:** copy the engine from Appendix A into `engine.js`, write a model file with `defineModel`-style fields and a `build(m)` function, call `forgeModel(def)`, read the gate report, fix every HARD failure, call `show(result)`.

---

# Part I — Why

## 0. The thesis

Three facts shape this engine.

1. **A language model is poor at producing vertices and excellent at producing programs.** A mesh with 20,000 triangles is noise to an LLM. Fifty lines of calls like `m.lathe(...)`, `m.mirror(...)`, `m.csg(...)` are easy for an LLM to write, read and repair.
2. **Most quality defects in procedural 3D are not creative defects. They are bookkeeping defects.** A model floats 2 cm above the floor. The left leg is not the mirror of the right leg. An edge is razor sharp while its neighbours are rounded. A part pokes 3 mm through a surface. The declared size is 30 cm and the model is 43 cm. A program cannot make these mistakes if the engine owns the bookkeeping.
3. **A model is finished only when two different witnesses agree.** The numbers (a gate that measures the built geometry) and the eyes (a six-view contact sheet, in clay as well as in material) catch different failures. A beautiful render can hide inverted normals, open shells and parts that pass through each other. A clean gate cannot see that the silhouette is boring.

FORGE-1 is built on these three facts. The AI writes a compact model program against a small, fixed API. The engine turns it into geometry, grounds it, centres it, textures it, frames it, lights it, checks it and renders it. The AI looks at the numbers and the pictures, and fixes what is wrong.

The result is a modeling workflow that is **fast, exact, repeatable and inspectable**. Models built this way are better than hand-built models at the things hands are bad at: real-world scale, symmetry to the bit, consistency across hundreds of parts, zero-drift placement, and rebuilding after a change. See section 1.

---

## 1. What "better than a human" means here

This phrase must be defined, or it is marketing. FORGE-1 compares itself to a **good human modeler with a deadline**, and it competes on measurable craft only.

| Dimension | A good human modeler | FORGE-1 | How it is shown |
|---|---|---|---|
| Real-world size | Measures, or estimates from memory. Furniture is often off by 1–3 cm. | Takes values from the dimension library or the brief. Rejects the model if the built bounding box misses the declared size by more than 2%. | Gate check `dims` (HARD) |
| Symmetry | Uses a mirror modifier, or copies carefully. Small drift is common. | Mirrors by matrix. Twins are identical to floating-point precision. | `m.mirror`, `m.array`, `m.radial` |
| Position and pivot | Manual. Off-centre and floating models are the most common import bugs. | The engine moves every finished model so `min y = 0` and the bounding-box centre on X and Z is 0. | Guaranteed in `forgeModel` |
| Consistency of edges | Each part gets its own radius. The family of radii drifts. | Every primitive has a sensible default bevel. The model uses one radius family. | Defaults + rubric B3 / section 10 |
| Speed | Hours per finished model. | 7–43 ms per model in the six tested models, including gate. | `stats.buildMs` |
| Revision cost | Re-model, or edit a brittle feature history. | Change a number. Rebuild. | The model is a short text file. |
| Stamina | The 200th detail is worse than the first. | The same rule applies at part 1 and part 200. | Code |
| Reproducibility | None. "The final_final_v3.blend" is a joke for a reason. | Same file, same seed, same vertices, every time. | Seeded PRNG only |
| Clean part names | Usually some `Cube.042`. | Every mesh has a unique `snake_case` name. | Gate check `names` |
| Measurement | Eyeballs it in the viewport. | Report gives triangle count, part count, draw calls, materials, bounding box and build time. | `report.stats` |

### 1.1 What FORGE-1 does not claim

A human master still does things FORGE-1 cannot. Do not pretend otherwise.

- **Taste and intent.** The engine can enforce the *craft* of a chair. It cannot decide that the chair should feel calm. Taste comes from the brief, and the author of the brief.
- **Novel form invention.** The engine composes what the API can express. It will not invent a new typology.
- **Characters, creatures, faces, cloth.** SDF and lofting go far, but this engine is aimed at products, furniture, props, architecture elements, plants and machines — the objects people need most.
- **Hand-painted texture art and UV layout for hero assets.** Surfaces are PBR palette materials plus subtle procedural maps.
- **Engineering proof.** No stress analysis, no thermal check, no print-support generation. The gate checks geometry facts, not physics.

So: **FORGE-1 beats the hand at everything measured. A human master beats FORGE-1 at judgment.** Use both. The AI gets the model 90% of the way with perfect craft. A human says yes or no, and why.

---

## 2. What AI is bad at, and how the engine removes each weakness

| Known AI failure mode in 3D | How FORGE-1 removes it |
|---|---|
| Free-form vertex or mesh-token output is noisy and hard to edit | The AI writes a program with named primitives and operations (section 7). The engine builds the mesh. |
| Coordinate drift and weak spatial reasoning: parts miss each other by a few millimetres | Symmetry is `m.mirror`, repeats are `m.array` / `m.radial`, the engine grounds and centres the result. The AI places a few parts against a dimension table, not 2,000 vertices by hand. |
| Hallucinated APIs and silent misuse | The API is closed and small: every function, parameter and default is listed in this file. An unknown material or a bad CSG operation throws a clear error at build time. |
| Pretty renders hide broken geometry (inside-out shells, open solids, parts inside each other) | The gate measures the actual built geometry (section 9). The contact sheet shows the model from six views and in clay, where these defects are visible. |
| Inconsistent real-world scale | The dimension library (section 14) gives numbers. `def.dims` declares the expected size. The gate fails the model when the built size is off by more than 2%. |
| Nonsense from raw random numbers | Every generator is a proven construction: branching trees, rounded-box-minus-noise rocks, stacked stairs. Randomness only varies parameters, seeded and repeatable. |
| Bad booleans: open inputs, coplanar faces, garbage result | `m.csg` runs on the `three-bvh-csg` library and requires closed solid inputs. Section 7.4 states the three rules. |
| A large idea collapses into 40 rushed parts | The parts library (screws, handles, knobs, wheels, frames, leaves) and the pattern recipes (section 16) carry the detail. |
| The model looks like a programmer's model: grey boxes, sharp edges | Defaults are on the modeler's side: every box is rounded, every cylinder is turned, every lathe profile can be filleted, and presets give professional lighting and framing. |
| No idea what it looks like | `contactSheet()` renders hero, front, side, back, top and isometric views in one image, plus a clay pass and an optional material pass. |

### 2.1 What the research field shows

Short pointers. Links are in Appendix C. These were collected as background; the engine was then tested directly, and the numbers in this file come from those tests, not from papers.

- **Programs beat mesh tokens when editability and constraints matter.** DeepCAD learns sequences of CAD operations, not surfaces. Text2CAD generates CAD construction sequences from text. The lesson is not "copy DeepCAD"; it is that *a model as a sequence of construction steps* is a natural representation for an LLM.
- **LLM-plus-tools workflows work, but they are only as good as the tools and the feedback.** 3D-GPT drives procedural functions from an LLM. Blender-MCP exposes Blender as tools. The lesson: the tool API must be small, documented and forgiving, and the loop must be closed.
- **Generative text-to-3D systems (Hunyuan3D 2.0, TRELLIS and others) are strong at appearance and ideation.** They do not give you a CAD-style size guarantee, parametric edit history, or clean named parts. FORGE-1 is the other half: exact, parametric and verifiable.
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
  model file  ──►  forgeModel(def)  ──►  build(m)  ──►  THREE.Group + report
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
| Model file | Section 6, examples in section 19 | The only thing the AI writes per model |
| Gate | Section 9 | Machine-checkable quality |
| Knowledge | Part III | What "good" looks like, with numbers |

---

# Part II — The engine

## 5. Quick start

### 5.1 Option A — run the tested demo (this repository)

```bash
npm install            # three@0.188.0, three-mesh-bvh@0.10.1, three-bvh-csg@0.0.19
npm start              # python3 -m http.server 3000 --bind 0.0.0.0
# open http://localhost:3000/demo/index.html?model=chair
```

`?model=` takes `mug`, `chair`, `lamp`, `drone`, `tree`, `rock`. `&hud=0` hides the panel. `&sheet=clay` opens a clay contact sheet at once.

### 5.2 Option B — standalone, two files and an HTML page

1. Copy **Appendix A** into `engine.js` next to your page. It is one file and has no other project dependencies.
2. Create `index.html`:

```html
<!doctype html>
<html>
<head>
  <meta charset="utf-8">
  <title>FORGE-1</title>
  <style>html,body{margin:0;height:100%}#stage{position:fixed;inset:0}</style>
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
  <script type="module">
    import { forgeModel, show } from './engine.js';
    import chair from './chair.js';
    const result = forgeModel(chair);
    const view = show(result, { container: document.getElementById('stage') });
    window.__forge = { result, view };   // for the console and for tests
  </script>
</body>
</html>
```

3. Create `chair.js` (or any model file; the full code is in section 19.2) and open the page through any static server. `file://` will not work because ES modules need HTTP.

The four CDN URLs above were checked and return HTTP 200. Versions are pinned: the engine is tested against exactly these versions.

### 5.3 Your first model, six lines of build

```js
export default {
  id: 'coaster_oak_01',
  name: 'Oak coaster',
  brief: 'A round oak coaster, 95 mm across, 8 mm thick, softened edges.',
  seed: 1,
  lights: 'product',
  camera: { preset: 'product' },
  dims: { w: 0.095, h: 0.008, d: 0.095 },
  budget: 2000,
  build(m) {
    return m.cyl(0.0475, 0.0475, 0.008, { r: 0.0025, seg: 64, material: 'oak_light', name: 'coaster' });
  },
};
```

What happens when you run it:

- `forgeModel` builds the disc (a turned solid, with rounded top and bottom edges), attaches the wood grain texture, grounds it and centres it.
- The report says `pass · 512 triangles · 1 part · bbox 0.095 × 0.008 × 0.095 m`. The declared size matches the built size.
- `show` puts it on a soft grey floor, lights it with the `product` preset and frames it from a three-quarter view.

---

## 6. The model file

A model file is a plain ES module with a default export: a **model definition** object. One file per model.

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
- The mesh is closed by construction and is usually 3k–15k triangles at `res` 40–48.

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
| `m.tree(o)` | `height` 6, `trunkR` 0.14, `levels` 4, `fork` 3, `angle` 32 (deg), `lengthFalloff` 0.72, `radiusFalloff` 0.62, `leafScale` 1, `material` `'bark'`, `leafMaterial` `'foliage_green'`, `name` | Returns a group with two merged meshes: `…_wood` and `…_crown`. Trunk starts at y = 0. Seeded. `levels` 4 gives ~16k–25k triangles; `levels` 3 gives ~6k and a sparser crown. |
| `m.rock(o)` | `size` `[0.6, 0.4, 0.5]`, `rough` 0.35, `freq` 2.6, `res` 40, `material` `'stone_gray'`, `name` | SDF rounded box + fractal displacement, flattened bottom. **The result is fitted to exactly `size`.** |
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

**Palette — 34 materials, all PBR, all asset-free.** `tex` adds a subtle seeded procedural map (brushed streaks, wood grain, linen weave, fine grain) drawn at load time.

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
| `rubber_black` | `#18191b` | 0.0 | 0.90 | tex: grain |
| `carbon_fiber` | `#1c1d20` | 0.15 | 0.50 | |
| `glass_clear` | `#ffffff` | 0.0 | 0.04 | transmission 0.95, ior 1.5, thickness 0.006 |
| `glass_frosted` | `#e9f1f2` | 0.0 | 0.35 | transmission 0.85, ior 1.5 |
| `ceramic_glaze` | `#f2efe9` | 0.0 | 0.16 | clearcoat 0.7 |
| `ceramic_sage` | `#9fb3a2` | 0.0 | 0.22 | clearcoat 0.6 |
| `ceramic_terracotta` | `#b5623c` | 0.0 | 0.78 | tex: grain |
| `concrete` | `#9c9a95` | 0.0 | 0.90 | tex: grain |
| `stone_gray` | `#8a8a86` | 0.0 | 0.92 | tex: grain |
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

Custom materials are validated at creation: `metalness`, `roughness`, `opacity`, `clearcoat` and `transmission` must be between 0 and 1, or the build throws. Supported keys: `color`, `metalness`, `roughness`, `clearcoat`, `clearcoat_roughness`, `transmission`, `ior`, `thickness`, `emissive`, `emissive_intensity`, `opacity`, `side` (`'double'`). Any key that needs `MeshPhysicalMaterial` (`transmission`, `clearcoat`, `ior`) switches the material automatically.

### 7.9 API mistakes to avoid

| Mistake | Symptom | Correct call |
|---|---|---|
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

```js
const view = show(result, { container: document.getElementById('stage'), lights: 'studio', floor: true });
```

`show` creates the renderer, the scene, the environment map, the lights, a shadow-catching floor, a framed camera and `OrbitControls`. It returns:

| Member | What it does |
|---|---|
| `view.setView(name)` | Switch to a camera preset (section 8.2) |
| `view.contactSheet(opts)` | Returns a `<canvas>` with the six-view sheet. `opts`: `clay` (bool), `views` (array), `cols` (3), `cellW` (560), `cellH` (420), `hideFloor` (bool) |
| `view.exportGLB()` | Downloads `<id>.glb` via `GLTFExporter` |
| `view.exportSTL()` | Downloads `<id>.stl` via `STLExporter` (binary) |
| `view.scene`, `view.camera`, `view.renderer`, `view.controls`, `view.root` | Direct access |
| `view.dispose()` | Stops the loop and frees the renderer |

Renderer settings: ACES filmic tone mapping, exposure 1.0, sRGB output, `PCFSoftShadowMap`, pixel ratio capped at 2. Environment light comes from a `RoomEnvironment` through `PMREMGenerator` — a built-in studio environment, so no HDRI file is needed.

### 8.1 Light presets

| Preset | Background | Env | Key (colour · intensity · direction) | Fill | Rim | Use for |
|---|---|---|---|---|---|---|
| `studio` | `#e6e6ea` | 0.42 | `#fff4e6` · 2.4 · (−1.2, 1.6, 1.6) | `#dbe7ff` · 0.65 · (1.6, 0.8, 0.6) | `#fff` · 1.5 · (0.4, 1.2, −1.8) | Furniture, hard-surface objects |
| `product` | `#e9ebee` | 0.50 | `#fff` · 2.0 · (−0.8, 1.4, 1.8) | `#e8f0ff` · 0.5 · (1.5, 0.6, 0.8) | `#fff` · 1.1 · (0.2, 1.0, −1.6) | Single hero objects, soft and bright |
| `outdoor_day` | `#bfd8ee` | 0.42 | `#fff1dc` · 3.0 · (1.0, 2.0, 1.0) | `#cfe2ff` · 0.45 | `#fff` · 0.6 | Trees, rocks, architecture |
| `sunset` | `#f2c4a4` | 0.33 | `#ff9a5a` · 2.6 · (−1.0, 0.35, 0.8) | `#8fa8ff` · 0.55 | `#ffd2a1` · 1.0 | Mood shots |
| `night` | `#0d1018` | 0.12 | `#8fb4ff` · 1.5 · (−0.6, 1.2, 1.0) | `#5a6ea8` · 0.5 | `#ffd9a0` · 1.4 | Screens, lamps, night scenes |

Directions are from the model centre. The key light casts the shadow (2048² map, camera fitted to the model's bounding sphere). The floor is the background colour darkened 7% (lightened in `night`), roughness 0.95.

### 8.2 Camera presets

| Preset | Vertical FOV | ≈ full-frame lens | Direction from target | Padding | Use |
|---|---|---|---|---|---|
| `product` | 30° | 45 mm | (1, 0.55, 1.4) | 1.18 | Default. Slight high three-quarter view |
| `hero` | 35° | 38 mm | (0.75, 0.35, 1.0) | 1.25 | Lower, more dramatic three-quarter |
| `front` | 30° | 45 mm | (0, 0.15, 1) | 1.15 | Front elevation |
| `side` | 30° | 45 mm | (1, 0.15, 0) | 1.15 | Side elevation |
| `back` | 30° | 45 mm | (0, 0.15, −1) | 1.15 | Back |
| `top` | 30° | 45 mm | (0, 1, 0.001) | 1.10 | Plan view |
| `iso` | 45° | 29 mm | (1, 1, 1) | 1.20 | Isometric-style three-quarter |
| `macro` | 40° | 33 mm | (0.6, 0.3, 1) | 1.05 | Close detail; set `camera.target` |

Framing rule: `distance = radius / sin(fov / 2) × padding`, where `radius` is the bounding sphere. `controls.maxPolarAngle` stops the camera at the floor, so you never see under the studio floor.

### 8.3 Reading the contact sheet

`contactSheet()` renders six views (`hero`, `front`, `side`, `back`, `top`, `iso`) into one image. Call it twice: once with `{ clay: true }` and once with `{}`.

| Sheet | Shows you | Hides from you |
|---|---|---|
| Clay (`clay: true`) | Form, silhouette, proportions, overlaps, gaps, intersections, bevels | Materials, colour balance, texture |
| Material (`clay: false`) | Palette, value grouping, highlights, emissive parts | Form errors that a dark material hides |

In the clay sheet, look for: a boring silhouette (fix the big forms, not the small ones), parts that vanish in one view (they are hidden inside or too small), a lopsided crown (tree), and dark slivers at junctions (a part passing through another). In the material sheet, look for: washed-out whites, a material that reads as plastic when it should be metal, more than one loud accent, and a model that does not separate from its background.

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
  name: 'Oak dining chair',
  status: 'pass' | 'warn' | 'fail',
  hardFailures: [],                      // ids of HARD checks that failed
  checks: [{ id: 'dims', ok: true, detail: 'within 2% of declared 0.46 × 0.855 × 0.44 m' }, ...],
  warnings: [],
  stats: {
    triangles: 7056, vertices: 5100, parts: 12, drawCalls: 12,
    materials: ['oak_light', 'aluminum_anodized_black'],
    bbox: { w: 0.46, h: 0.855, d: 0.44 },
    buildMs: 36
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

## 10. Form — sixteen rules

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
8. **Textures are subtle.** The engine's procedural maps vary 5–10% in value. That is right. Colour variety comes from the palette, not from noise.

### 11.2 Common material mistakes

| Mistake | Why it looks wrong | Do this instead |
|---|---|---|
| `metalness: 0.5`, `roughness: 0.2` "shiny plastic" | Half-metal reflects the environment but does not behave like a metal | `metalness: 0, roughness: 0.2, clearcoat: 0.4` (`plastic_gloss`) |
| Everything `roughness: 0.15` | Everything looks wet and identical | Vary roughness by material: wood 0.55, metal 0.3, rubber 0.9 |
| White ceramic under a bright key | Blown-out highlights, no form | Use a tinted glaze (`ceramic_sage`), or a softer preset (`studio`) |
| Black plastic with `#000000` | No shading detail | `plastic_dark` is `#2b2d31` — keep dark values at 8–20% |
| Emissive on a large surface | Glows like a lamp | Emissive only on the bulb / strip / LED |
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
| Outdoor | `stone_gray` / `bark` / `foliage_green` | `soil` |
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
- **Environment:** the room. `RoomEnvironment` through the engine gives soft sky-like fill and believable reflections on metal and glass. Low values (0.4–0.5) keep contrast; high values (0.8+) look flat and washed out.
- **Floor:** receives the shadow. It is the background darkened 7%, so the horizon line is visible but quiet.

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
| Clean product | 3 : 1 – 4 : 1 | 0.5 | `product` / `studio` |
| Soft furniture | 3 : 1 | 0.42 | `studio` |
| Bright outdoor | 5 : 1 | 0.42 + sky background | `outdoor_day` |
| Dramatic | 6 : 1 – 8 : 1 | 0.2–0.3 | `sunset` (add a custom `rim` if needed) |
| Night | 2 : 1 | 0.12 | `night` |

To add a custom preset, pass a full preset object to `show(result, { lights: myPreset })` with the same shape as `LIGHT_PRESETS` in the engine: `{ bg, env, key, fill, rim }`.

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

### 17.3 About AI eyes

If you are a multimodal model, you can look at the contact sheet directly. Treat what you see as a **hint**: "the left side looks darker" may be a shadow, not a material error. Verify any visual suspicion in the geometry (check the numbers in the code) before you "fix" it — most wrong fixes come from misreading lighting as geometry. If you cannot view images, rely on the gate, the stats and your own arithmetic (compute the bounding boxes of key parts from the code), and say in your answer that the visual check was not done.

---

# Part IV — Practice

## 18. Operator protocol — how an AI fulfils a request

### 18.1 The ten steps

1. **Parse the brief.** Extract: the object, its function, its style words, any explicit size, must-have parts, and forbidden things. If a size is given, write it down in metres. If a size is missing, pick the midpoint of the class range from section 14 and say so in the code comment.
2. **Choose the class and the dims.** Write `def.dims` before you write geometry. This is your target; the gate will check it.
3. **Pick the recipe.** Choose the closest pattern in section 16 and the style mapping in section 15. Pick the lights and camera presets.
4. **Block the primary forms.** Write the 3–6 large parts first (`seat`, `body`, `shade`). Run the build in your head: do their bounding boxes touch or overlap by ≥ 2 mm? Put the seat height in a variable.
5. **Add secondary forms.** Legs, arms, handle, stem, canopy. Use `m.mirror` / `m.array` for every repeated part. Keep the points of symmetry at x = 0 (and z = 0 where it makes sense).
6. **Add tertiary details with a reason.** A knob, a vent bay, a status light, a seam, a frame. Each takes one material or one cut. Stop at three or four.
7. **Apply the edge family.** Pass `r` from one family (2 / 4 / 8 mm). Boolean cutters get their own radius, extended past the surface.
8. **Set the palette.** 3–6 materials from section 7.8, or one of the pairings in 11.3. Check: one accent, one emissive at most.
9. **Declare honest numbers.** `dims` as measured or intended (within 2%); `budget` from the class table (section 21); name every important part.
10. **Run both witnesses.** Gate first. Then contact sheet in clay and material. Fix in the priority order of section 17. Answer with the model file, the report line and your honest note about what was not checked.

### 18.2 The prompt — paste to any AI, with this file attached

```text
You are the modeling AI for FORGE-1, the AI-only 3D modeling engine defined in threejs.md.
Read threejs.md before you answer. It is the operating manual: the API (section 7),
the presets (section 8), the gate (section 9), the design rules (Part III) and the
worked examples (section 19).

Brief:
<one paragraph: object, function, style words, size if you know it>

Do this:
1. Follow the operator protocol in section 18.1.
2. Build the closest pattern from section 16. Use the dimension library (section 14)
   for every real-world number. Declare dims { w, h, d } in metres.
3. Write the model file: one ES module with a default export and build(m).
4. Check your own code against the API tables in section 7 — parameter names and
   defaults must match exactly. Do not invent API calls.
5. If you can run code: run forgeModel(def), fix every HARD failure, then render
   the clay contact sheet and fix the three most visible defects. Report the final
   report line (status, triangles, parts, bbox, buildMs).
6. If you cannot run code: verify dims and grounding by arithmetic, and say so.

Answer format:
- One fenced js block with the complete model file. No other code.
- Then at most three short lines: the design idea in one line; the gate status
  (pass / warn / fail / pending) with the numbers you know; what you could not
  verify.

Never claim the gate passed if you did not run it. Never hide a failure.
```

### 18.3 What a good answer looks like

- ≤ 90 lines of JavaScript per model. If it is longer, the model is overbuilt or the parts are not mirrored.
- Every number is explainable: either from section 14, from the brief, or a variable in the file.
- `dims` matches the geometry (the gate proves it).
- Parts have purpose names: `seat_panel`, `mug_handle`, `battery_pack`, `arm_bar`, never `mesh_3`.
- The report line is copied from the real run: `pass · 7056 tris · 12 parts · bbox 0.46 × 0.855 × 0.44 m · 36 ms`.
- The honesty line names what was not checked.

---

## 19. Worked examples

Six finished models. Every one was built with the engine in Appendix A, passed the gate in a real browser run, and was inspected in the render shown. The report numbers are copied from those runs. The code is the exact model file.

| # | Model | Recipe | Tris | Parts | Materials | Build |
|---|---|---|---|---|---|---|
| 19.1 | Ceramic mug | Lathe + fillet + swept handle | 8,400 | 2 | 1 | 7 ms |
| 19.2 | Oak dining chair | Frame + panels + mirror | 7,056 | 12 | 2 | 36 ms |
| 19.3 | Arc desk lamp | Turned base + tube + hollow lathe + emissive | 16,496 | 6 | 4 | 16 ms |
| 19.4 | Mini quadcopter | Rounded box + CSG bay + mirrored groups | 11,588 | 23 | 6 | 29 ms |
| 19.5 | Young oak tree | Seeded generator | 24,008 | 2 | 2 | 34 ms |
| 19.6 | Field boulder | SDF + surface nets | 6,424 | 1 | 1 | 43 ms |

### 19.1 Ceramic mug

![Ceramic mug rendered with the product preset](shots/mug.png)

**Brief:** a sage-glazed stoneware mug. 82 mm wide, 95 mm tall, thick rounded handle.

**Design decisions.** One material (`ceramic_sage`) carries the whole object — a glaze is about highlight, not colour. The body is one lathe profile: 64 segments, 2.2 mm fillet on every corner including the rim and the inner floor. The handle is a 5.2 mm-radius tube through seven control points; both ends stop at x = 0.040 and 0.036, inside the 4 mm wall, so no cap shows. Declared width 0.120 m; the built width 0.1212 m comes from the handle reaching x = 0.0802 (0.075 + 0.0052), which the 2% tolerance accepts.

**Code** (`demo/models/mug.js`):

```js
// Mug — lathe body with rounded edges, swept handle.
export default {
  id: 'mug_ceramic_01',
  name: 'Ceramic mug',
  brief: 'A sage-glazed stoneware mug. 82 mm wide, 95 mm tall, thick rounded handle.',
  seed: 1,
  lights: 'product',
  camera: { preset: 'product', target: [0, 0.048, 0] },
  dims: { w: 0.120, h: 0.095, d: 0.082 },
  budget: 12000,

  build(m) {
    const body = m.lathe([
      [0.000, 0.000], [0.035, 0.000], [0.041, 0.006], [0.041, 0.088], [0.040, 0.095],
      [0.038, 0.095], [0.037, 0.088], [0.037, 0.020], [0.032, 0.014], [0.000, 0.014],
    ], { fillet: 0.0022, seg: 64, material: 'ceramic_sage', name: 'mug_body' });

    const handle = m.tube([
      [0.040, 0.078, 0], [0.058, 0.083, 0], [0.071, 0.072, 0], [0.075, 0.052, 0],
      [0.071, 0.032, 0], [0.058, 0.020, 0], [0.036, 0.022, 0],
    ], 0.0052, { seg: 56, radial: 16, material: 'ceramic_sage', name: 'mug_handle' });

    return m.group('mug', [body, handle]);
  },
};
```

**Gate:** `pass · 8400 tris · 2 parts · 1 material · bbox 0.1212 × 0.095 × 0.082 m · 7 ms`

**To push it further:** a second clay body (`ceramic_terracotta`) for the foot ring: one extra `m.cyl(0.036, 0.037, 0.004, { r: 0.0015, material: 'ceramic_terracotta', pos: [0, 0.002, 0] })`. Two materials, and the mug reads as handmade.

### 19.2 Oak dining chair

![Oak dining chair rendered with the studio preset](shots/chair.png)

**Brief:** an oak dining chair on a black steel frame. Seat 450 mm, back top 855 mm.

**Design decisions.** The seat height is one variable (`seatY` would be 0.45; here the parts are derived from it directly). Four legs are one box mirrored across X and Z. The back posts stand **on** the seat (their boxes start at y = 0.447, 3 mm into the seat top), so the seat top stays clean and the posts read as mounted. The back panel is 3 mm recessed between the posts (panel z = −0.180 ± 0.011 inside posts −0.180 ± 0.014) so there are no coplanar faces. Two aprons join the legs under the seat; two side stretchers tie the legs together at 140 mm.

**A lesson this model taught.** The first version ran the back posts through the seat. The render showed two black rectangles on the seat top. Placing the posts with their front face flush with the seat's back face turned them into dark slivers at the rounded corners. The fix was neither: posts stand on the seat. **Always look at the render before deciding the geometry is right.**

**Code** (`demo/models/chair.js`):

```js
// Chair — rounded oak panels on a black anodized frame. Symmetry by mirror.
export default {
  id: 'oak_chair_01',
  name: 'Oak dining chair',
  brief: 'An oak dining chair on a black steel frame. Seat 450 mm, back top 855 mm.',
  seed: 1,
  lights: 'studio',
  camera: { preset: 'product', target: [0, 0.43, 0] },
  dims: { w: 0.460, h: 0.855, d: 0.440 },
  budget: 16000,

  build(m) {
    const frame = 'aluminum_anodized_black';

    // Seat: z from -0.220 to +0.220, top at y = 0.450.
    const seat = m.box(0.460, 0.036, 0.440, {
      r: 0.008, material: 'oak_light', pos: [0, 0.432, 0], name: 'seat_panel',
    });

    // Legs: floor to 0.450, tucked under the seat. Mirror gives all four.
    const leg = m.box(0.036, 0.450, 0.036, {
      r: 0.005, material: frame, pos: [0.195, 0.225, 0.185], name: 'leg',
    });
    const legs = m.mirror(leg, ['x', 'z']);

    // Back posts stand on the seat (3 mm into it) and carry the backrest.
    const backPost = m.box(0.028, 0.408, 0.028, {
      r: 0.005, material: frame, pos: [0.190, 0.651, -0.180], name: 'back_post',
    });
    const backPosts = m.mirror(backPost, 'x');

    // Back panel: 3 mm recessed between the posts, overhanging them by 16 mm.
    const backPanel = m.box(0.440, 0.190, 0.022, {
      r: 0.007, material: 'oak_light', pos: [0, 0.755, -0.180], name: 'back_panel',
    });

    // Seat aprons join front and rear legs under the seat (3 mm into the seat).
    const apron = m.box(0.360, 0.030, 0.030, {
      r: 0.004, material: frame, pos: [0, 0.402, 0.185], name: 'apron',
    });
    const aprons = m.mirror(apron, 'z');

    // Low side stretchers tie each leg pair together.
    const stretcher = m.box(0.030, 0.028, 0.400, {
      r: 0.004, material: frame, pos: [0.195, 0.140, 0], name: 'side_stretcher',
    });
    const stretchers = m.mirror(stretcher, 'x');

    return m.group('chair', [legs, aprons, stretchers, seat, backPosts, backPanel]);
  },
};
```

**Gate:** `pass · 7056 tris · 12 parts · 2 materials · bbox 0.46 × 0.855 × 0.44 m · 36 ms`

**To push it further:** taper the legs with a loft (0.040 at the floor, 0.030 at the seat), and lean the backrest 6° with a `rot: [-6, 0, 0]` on the posts and panel after lowering them together.

### 19.3 Arc desk lamp

![Arc desk lamp rendered with the studio preset](shots/lamp.png)

**Brief:** a compact desk lamp: weighted round base, brass arc stem, black cone shade, warm bulb.

**Design decisions.** Three recipes in one object: a turned base (lathe, 4 mm fillets), a swept stem (tube with spherical caps, 8.5 mm radius), and a hollow shade (a lathe whose profile goes up the inside, around the rim and down the outside — counter-clockwise, so normals point outward). The bulb is an emissive disc at the ceiling of the shade. The cord is a tube that leaves the base and lies on the floor; it extends the bounding box to 0.432 m in X, which `dims` honestly declares. The shade flares from 0.024 to 0.071 m — a 3:1 flare, readable from every view (see the sheet below).

<img src="shots/lamp_sheet.png" alt="Desk lamp contact sheet: hero, front, side, back, top, iso in material" width="720">

**Code** (`demo/models/lamp.js`):

```js
// Desk lamp — turned base, swept brass stem, hollow lathed shade, emissive bulb.
export default {
  id: 'desk_lamp_01',
  name: 'Arc desk lamp',
  brief: 'A compact desk lamp: weighted round base, brass arc stem, black cone shade, warm bulb.',
  seed: 1,
  lights: 'studio',
  camera: { preset: 'hero', target: [0.04, 0.21, 0] },
  dims: { w: 0.432, h: 0.407, d: 0.181 },
  budget: 20000,

  build(m) {
    const baseR = 0.078;
    const base = m.lathe([
      [0.000, 0.000], [baseR, 0.000], [baseR, 0.012], [baseR - 0.006, 0.021],
      [0.020, 0.024], [0.000, 0.024],
    ], { fillet: 0.004, seg: 80, material: 'aluminum_anodized_black', name: 'base' });

    const hub = m.cyl(0.016, 0.019, 0.016, {
      r: 0.002, seg: 40, material: 'brass', pos: [0, 0.030, 0], name: 'stem_hub',
    });

    const stem = m.tube([
      [0, 0.030, 0], [0, 0.190, 0], [0.004, 0.290, 0], [0.036, 0.360, 0],
      [0.100, 0.384, 0], [0.148, 0.384, 0],
    ], 0.0085, { seg: 96, radial: 20, material: 'brass', name: 'stem' });

    // Shade: hollow shell, revolved from an inner-ceiling profile.
    const shade = m.lathe([
      [0.000, 0.062], [0.020, 0.062], [0.068, 0.004], [0.071, 0.004],
      [0.071, 0.010], [0.024, 0.070], [0.000, 0.070],
    ], { fillet: 0.0018, seg: 96, material: 'aluminum_anodized_black', pos: [0.148, 0.337, 0], name: 'shade' });

    const bulb = m.disc(0.024, {
      thickness: 0.006, material: 'emissive_warm', pos: [0.148, 0.391, 0], name: 'bulb',
    });

    const cord = m.tube([
      [-0.080, 0.010, 0.010], [-0.120, 0.006, 0.050], [-0.170, 0.004, 0.060], [-0.210, 0.004, 0.100],
    ], 0.0028, { seg: 40, radial: 10, material: 'rubber_black', name: 'cord' });

    return m.group('lamp', [base, hub, stem, shade, bulb, cord]);
  },
};
```

**Gate:** `pass · 16496 tris · 6 parts · 4 materials · bbox 0.4318 × 0.407 × 0.1808 m · 16 ms`

**To push it further:** the shade's inner surface is the same black as the outside; switching the lathe to `ceramic_glaze` with a `night` light preset would make the warm interior light read in the render.

---

### 19.4 Mini quadcopter

![Mini quadcopter rendered with the studio preset](shots/drone.png)

**Brief:** a mini quadcopter with a carbon body, boolean battery bay, four mirrored rotor arms, skids and a status light.

**Design decisions.** Hard-surface recipe: one rounded carbon body, one boolean cut for the battery bay at the rear (a solid cutter, 5 mm longer than the body so no face is coplanar), one dark battery pack sitting 2 mm inside the bay, a raised canopy, a frosted lens sphere under the nose, and a cyan status strip. **One arm assembly is built at the front-right and mirrored across X and Z**, giving all four arms with their motor and two-blade rotor as nested children. The rotor group turns 30° on top of the arm's 45°, so the blades do not line up with the arms. Six materials, all from the palette.

The clay contact sheet below shows the same model with `scene.overrideMaterial` set to grey: the bay cut in the back view and the arm/rotor stack are easy to read without colour.

<img src="shots/drone_sheet.png" alt="Quadcopter clay contact sheet: hero, front, side, back, top, iso" width="720">

**Code** (`demo/models/drone.js`):

```js
// Quadcopter — rounded carbon body with a boolean battery bay, mirrored arm assemblies.
export default {
  id: 'drone_quad_01',
  name: 'Mini quadcopter',
  brief: 'A mini quadcopter with a carbon body, boolean battery bay, four mirrored rotor arms, skids and a status light.',
  seed: 1,
  lights: 'studio',
  camera: { preset: 'hero', target: [0, 0.055, 0] },
  dims: { w: 0.317, h: 0.101, d: 0.412 },
  budget: 30000,

  build(m) {
    // Shell, then cut a battery bay from the rear (boolean subtract).
    const shell = m.box(0.130, 0.032, 0.170, {
      r: 0.009, material: 'carbon_fiber', pos: [0, 0.060, 0], name: 'body_shell',
    });
    const bayCutter = m.box(0.062, 0.040, 0.074, {
      r: 0, material: 'plastic_dark', pos: [0, 0.060, -0.055], name: 'bay_cutter',
    });
    const body = m.csg('subtract', shell, bayCutter, { name: 'body_bay' });

    const battery = m.box(0.056, 0.030, 0.060, {
      r: 0.004, material: 'plastic_dark', pos: [0, 0.060, -0.048], name: 'battery_pack',
    });
    const canopy = m.box(0.090, 0.020, 0.100, {
      r: 0.008, material: 'plastic_dark', pos: [0, 0.084, 0.014], name: 'canopy',
    });
    const lens = m.sphere(0.0115, {
      seg: 32, material: 'glass_frosted', pos: [0, 0.044, 0.078], name: 'camera_lens',
    });
    const light = m.box(0.050, 0.004, 0.004, {
      r: 0.0015, material: 'emissive_cyan', pos: [0, 0.060, 0.086], name: 'status_light',
    });

    const skid = m.box(0.012, 0.044, 0.120, {
      r: 0.003, material: 'rubber_black', pos: [0.040, 0.022, 0], name: 'skid',
    });
    const skids = m.mirror(skid, 'x');

    // One arm assembly at the front-right; mirror makes the other three.
    const bar = m.box(0.014, 0.008, 0.130, {
      r: 0.002, material: 'carbon_fiber', pos: [0, 0, 0.055], name: 'arm_bar',
    });
    const motor = m.cyl(0.014, 0.014, 0.026, {
      r: 0.0015, seg: 28, material: 'aluminum', pos: [0, 0.012, 0.115], name: 'motor',
    });
    const hub = m.cyl(0.010, 0.010, 0.010, {
      r: 0.0015, seg: 24, material: 'plastic_dark', pos: [0, 0, 0], name: 'rotor_hub',
    });
    const blade = m.box(0.150, 0.0025, 0.016, {
      r: 0.001, material: 'plastic_dark', pos: [0, 0.008, 0], name: 'rotor_blade',
    });
    const rotor = m.group('rotor', [hub, blade]);
    const arm = m.group('arm', [bar, motor, rotor], { pos: [0.050, 0.060, 0.050], rot: [0, 45, 0] });
    m.place(rotor, [0, 0.032, 0.115], [0, 30, 0]);
    const arms = m.mirror(arm, ['x', 'z']);

    return m.group('drone', [body, battery, canopy, lens, light, skids, arms]);
  },
};
```

**Gate:** `pass · 11588 tris · 23 parts · 6 materials · bbox 0.3169 × 0.1012 × 0.4117 m · 29 ms`

**To push it further:** the rotor blades are rounded boxes; a `m.loft` along a thin squircle would give them a real aerofoil taper. The bbox is wider in Z than X because the rotor's 30° turn projects the blades further along Z — either declare it (done) or set the rotor turn to 0° for a symmetric footprint.

### 19.5 Young oak tree

![Young oak tree rendered with the outdoor_day preset](shots/tree.png)

**Brief:** a young oak tree, about 6.5 m tall, with a full crown.

**Design decisions.** A single generator call with a seed. The trunk is 0.34 × height = 2.2 m before the first fork, so the crown starts at a believable height for an oak. `fork: 3` at the root, `2` deeper (the engine uses `fork − 1` below level 0) gives three main limbs and a natural asymmetry. Branch lengths fall by 0.72 per level, radii by 0.62. Leaf clusters are flattened spheres merged with the branches into **two meshes only** (wood and crown), so the whole tree costs two draw calls. The bounding box is lopsided (5.08 × 6.68 × 7.32 m) because a tree is asymmetric by nature; `dims` records the real one.

**Code** (`demo/models/tree.js`):

```js
// Oak tree — seeded procedural generator: tapered branches, merged geometry, leaf clusters.
export default {
  id: 'oak_tree_01',
  name: 'Young oak tree',
  brief: 'A young oak tree, about 6.5 m tall, with a full crown.',
  seed: 42,
  lights: 'outdoor_day',
  camera: { preset: 'hero', target: [0, 3.1, 0] },
  dims: { w: 5.075, h: 6.683, d: 7.318 },
  budget: 40000,

  build(m) {
    return m.tree({
      height: 6.5, trunkR: 0.15, levels: 4, fork: 3, angle: 32,
      lengthFalloff: 0.72, radiusFalloff: 0.62, leafScale: 1.0,
      material: 'bark', leafMaterial: 'foliage_green', name: 'oak',
    });
  },
};
```

**Gate:** `pass · 24008 tris · 2 parts · 2 materials · bbox 5.0751 × 6.6826 × 7.3183 m · 34 ms`

**To push it further:** change `seed` to get a different tree for free; `levels: 3` cuts the model to roughly 8k triangles for background use. For an autumn variant, define `foliage_green` in `def.materials` with a warm colour.

### 19.6 Field boulder

![Field boulder rendered with the outdoor_day preset](shots/rock.png)

**Brief:** a weathered field boulder, 70 cm wide, with a flat base and organic facets.

**Design decisions.** One line of code, one SDF: a rounded box plus four octaves of fractal noise, flattened at the bottom. The engine's `m.rock` samples it on a 44³ grid with surface nets, takes normals from the exact gradient, and **fits the result to the requested size**, so the declared `dims` are exact. 6,424 triangles, one draw call.

**Code** (`demo/models/rock.js`):

```js
// Boulder — signed distance field (rounded box + fractal noise) meshed with surface nets.
export default {
  id: 'boulder_stone_01',
  name: 'Field boulder',
  brief: 'A weathered field boulder, 70 cm wide, with a flat base and organic facets.',
  seed: 7,
  lights: 'outdoor_day',
  camera: { preset: 'product', target: [0, 0.2, 0] },
  dims: { w: 0.70, h: 0.45, d: 0.55 },
  budget: 12000,

  build(m) {
    return m.rock({ size: [0.70, 0.45, 0.55], rough: 0.38, res: 44, material: 'stone_gray', name: 'boulder' });
  },
};
```

**Gate:** `pass · 6424 tris · 1 part · 1 material · bbox 0.7 × 0.45 × 0.55 m · 43 ms`

**To push it further:** raise `res` to 56 for a smoother surface, or wrap two rocks in `m.scatter` for a cluster (recipe 16.6).

---

## 20. Repair playbook — symptom, cause, fix

| Symptom | Likely cause | Fix |
|---|---|---|
| Gate fails `dims`: built size differs | A part extends further than planned (handle, cord, rotor), or declared size was guessed | Read `report.stats.bbox`, decide if the extension is intended; fix the part or update `dims` from the real measurement |
| Dark square or sliver on a surface where a part meets it | A part passes through or sits flush against a rounded edge of another part | Stop the part **on** the surface (sunk 2–4 mm), behind it, or beside it. Look at the clay sheet |
| Flicker / striped lines where two parts meet | Coplanar faces | Offset or recess by 1–5 mm (chair back panel: 3 mm recess) |
| Gate fails `budget` | High `seg` on lathes/tubes; `levels: 5` tree | Lathe `seg` 96 → 64; tube `seg` 96 → 56, `radial` 20 → 16; rock `res` 44 → 36 |
| Warning: auto-generated names | `name` omitted | Name every part a reader would look for |
| Model built but blank page / nothing renders | Module loaded over `file://`, or an importmap entry missing | Serve over HTTP; check all four importmap entries |
| Build throws `unknown material` | Typo or a material not in the palette | Use one of the 34 palette names or add it in `def.materials` |
| Build throws `csg needs two meshes` | Passed a group to `m.csg` | Pass the single mesh, or rebuild the group as one mesh |
| Boolean result has holes or missing faces | Input was an open shell, or the cutter face was coplanar | Close the inputs; extend the cutter 2–5 mm past the surface |
| Loft looks inside-out (dark, see-through) | Ring winding reversed or sections ordered top-down | Pass `flip: true`, or order sections along +Y with `m.ring` |
| Lathe looks inside-out | Profile drawn top-down | Redraw the profile bottom → outside → top |
| Render is washed out / white object glows | White material under `product` with clearcoat | Use a tinted material (`ceramic_sage`, `oak_light`), `studio` preset, or a custom material with roughness ≥ 0.4 |
| Metal looks grey and flat | `metalness` below 1 on a palette material (custom material) | Set `metalness: 1`, roughness 0.25–0.45; keep a light-coloured or gradient background |
| Glass is invisible or black | `glass_clear` with no environment, or a back face | Engine supplies the environment; give real thickness (≥ 3 mm) or use `glass_frosted` |
| Emissive part does not glow | `emissive` set without `emissive_intensity`, or the palette emissive is hidden inside a shade | Use `emissive_warm/cyan/red`, or set both `emissive` and `emissive_intensity` |
| Symmetric parts do not match | Position copied by hand, or mirror applied to a part inside a transformed parent | Build one side and call `m.mirror` on the top-level part |
| Mirror copy lands in the wrong place | `m.mirror` called on a child that already has a transformed parent | Mirror top-level parts before adding them to groups |
| `m.array` missing one copy or has one extra | Expecting the original inside | `array` returns copies only; `count` is the total number of copies |
| Tree drops triangles to budget but crown looks thin | `levels: 3`, `leafScale` too low | `levels: 4`, `leafScale: 1.0`, or lower `fork` and raise `leafScale` |
| SDF shape has flat cut faces | Sampling box clips the shape | Make `size` 10–20% larger on every side, move `center` to the shape centre |
| SDF shape is lumpy | `res` too low | `res` 48–64 |
| Rock is noise soup | `rough` above ~0.55 | `rough` 0.3–0.4, `freq` 2.4–3.0 |
| Model looks like grey boxes | No palette, no bevels, no mirrors | Palette pairings (11.3), edge family (10.1), style codex (15) |
| Model reads only from the hero angle | Big forms chosen for one view | Check the clay sheet; change the primary forms until front, side and top differ |
| Cutter sits visibly inside a recess | Cutter matches the cavity exactly | Make the cutter 1–2 mm larger than the part that will fill the recess (battery 2 mm inside the bay) |

---

## 21. Performance and budgets

### 21.1 Budget guide

| Class | Full LOD triangles | Example in this file |
|---|---|---|
| Hero product | 20,000 – 60,000 | Drone (11.6k, light), desk lamp (16.5k) |
| Furniture | 8,000 – 25,000 | Chair (7.1k) |
| Small prop | 3,000 – 10,000 | Mug (8.4k), boulder (6.4k) |
| Architecture element | 15,000 – 80,000 | Window frame component: under 3k |
| Tree | 10,000 – 40,000 | Oak (24k) |
| Group of rocks | 1,500 – 8,000 each | Pebbles: 200–1,500 each at `res` 20–24 |

Where the triangles go in this engine: a rounded box is ~300–600 triangles; a 64-segment filleted lathe is 3,000–6,000; an `sdf` at `res` 44 is ~6,000–8,000; a `levels: 4` tree is ~16,000–25,000. A model of 10–25 parts with rounded defaults lands at 5,000–12,000 triangles.

### 21.2 Draw calls

Each mesh is one draw call; `m.mirror`, `m.array` and `m.radial` clone meshes (copies share geometry and material but still draw). Generators merge their output on purpose: a tree is 2 draw calls, stairs 1, a frame 1. Scenes with more than 150 draw calls trigger a warning. If a model needs hundreds of identical parts, use `m.scatter` or clone the same geometry: sharing geometry keeps GPU memory flat.

### 21.3 Build time and browser cost

In the tested set, builds took 7–43 ms in Chromium, gate included. The SDF mesher dominates when used (`res` 44 ≈ 40 ms). The viewer renders with a capped pixel ratio of 2 and a single 2048² shadow map. `contactSheet()` renders six 560×420 frames; with `setPixelRatio(1)` it takes well under a second.

### 21.4 Export

- **GLB** (`view.exportGLB()`): binary glTF 2.0, materials, names and hierarchy preserved. Best for sharing and for other Three.js/Babylon/Blender users.
- **STL** (`view.exportSTL()`): binary STL, geometry only, metres. Scale to millimetres in the slicer (×1000). No colour, no parts. Check the clay sheet for holes before printing; the gate does not prove watertightness.

---

## 22. Limits and what comes next

**What FORGE-1 does not do.**

- Characters, faces, animals, hands, cloth. Not a criticism of the engine; it is aimed at products, furniture, props, architecture, plants and machines — and it is very good there.
- Hand-painted texture art, UV-packed maps, decals with images, fonts, SVG logos.
- Verification of hidden intersections, manifoldness of arbitrary CSG output, wall-thickness for printing, physics, cost, tolerances.
- Taste. See section 1.1.

**How to cover the gaps honestly.**

- Characters and organic sculpture: use FORGE-1 for the hard-surface base (a pedestal, a device, a chair), and say plainly that organic characters are outside its scope.
- Textures: palette materials and procedurals are enough for clean product-style renders. For hero texture art, the GLB can go to a DCC tool or a texture generator.
- Printing: export STL, then verify in the slicer.
- Visual self-critique by a VLM: useful hints, not proof (section 17.3).

**Where the engine can grow next** (in rough order of value): a real bevel modifier for boolean edges; a decimator for automatic LOD chains; per-part triangle report to hunt budget offenders; scene composition (several models on one floor with spacing rules); animation hooks (pivots on `group` nodes); USDZ export; a `m.text` part using a bundled open-licence font. None of these are needed to ship a good model today.

---

# Part V — Appendices

## Appendix A — Engine source

This is the complete engine, the exact file that was run to build and check the six models in this document (it is also `demo/engine.js` in this repository). Copy everything between the code fences into `engine.js` next to your page. It needs the four import-map entries from section 5.2. Total: 1211 lines, one file.

```js
/* =====================================================================
   FORGE-1 · The AI-only 3D modeling engine for Three.js
   One file. Tested with three@0.188.0, three-mesh-bvh@0.10.1,
   three-bvh-csg@0.0.19.
   ===================================================================== */
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import { RoomEnvironment } from 'three/addons/environments/RoomEnvironment.js';
import { RoundedBoxGeometry } from 'three/addons/geometries/RoundedBoxGeometry.js';
import { LoftGeometry } from 'three/addons/geometries/LoftGeometry.js';
import { mergeGeometries } from 'three/addons/utils/BufferGeometryUtils.js';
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
   2. Materials — physically based palette. No external assets.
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
  rubber_black:             { color: '#18191b', metalness: 0.0, roughness: 0.90, tex: 'grain' },
  carbon_fiber:             { color: '#1c1d20', metalness: 0.15, roughness: 0.50 },
  glass_clear:              { color: '#ffffff', metalness: 0.0, roughness: 0.04, transmission: 0.95, ior: 1.5, thickness: 0.006 },
  glass_frosted:            { color: '#e9f1f2', metalness: 0.0, roughness: 0.35, transmission: 0.85, ior: 1.5, thickness: 0.006 },
  ceramic_glaze:            { color: '#f2efe9', metalness: 0.0, roughness: 0.16, clearcoat: 0.7 },
  ceramic_sage:             { color: '#9fb3a2', metalness: 0.0, roughness: 0.22, clearcoat: 0.6 },
  ceramic_terracotta:       { color: '#b5623c', metalness: 0.0, roughness: 0.78, tex: 'grain' },
  concrete:                 { color: '#9c9a95', metalness: 0.0, roughness: 0.90, tex: 'grain' },
  stone_gray:               { color: '#8a8a86', metalness: 0.0, roughness: 0.92, tex: 'grain' },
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
  soil:                     { color: '#4a3a2c', metalness: 0.0, roughness: 0.95, tex: 'grain' },
  emissive_warm:            { color: '#ffd9a0', metalness: 0.0, roughness: 0.40, emissive: '#ffd9a0', emissive_intensity: 6 },
  emissive_cyan:            { color: '#00e5ff', metalness: 0.0, roughness: 0.40, emissive: '#00e5ff', emissive_intensity: 5 },
  emissive_red:             { color: '#ff3b30', metalness: 0.0, roughness: 0.40, emissive: '#ff3b30', emissive_intensity: 4 },
};

const TEXTURE_KINDS = ['brushed', 'wood', 'weave', 'grain'];
const _textureCache = new Map();

function proceduralTexture(kind, seed = 7) {
  const key = kind + ':' + seed;
  if (_textureCache.has(key)) return _textureCache.get(key);
  const size = 256;
  const cv = document.createElement('canvas');
  cv.width = cv.height = size;
  const g = cv.getContext('2d');
  const img = g.createImageData(size, size);
  const rnd = mulberry32(seed);
  const p = makePerlin(seed);
  const rowShade = new Float32Array(size);
  for (let i = 0; i < size; i++) rowShade[i] = 0.93 + rnd() * 0.07;
  let o = 0;
  for (let y = 0; y < size; y++) {
    for (let x = 0; x < size; x++) {
      let v = 1;
      if (kind === 'brushed') {
        v = rowShade[y] * (0.97 + 0.05 * p(x * 0.045, y * 0.7, 0.5)) + (rnd() - 0.5) * 0.02;
      } else if (kind === 'wood') {
        const n = p(x * 0.012, y * 0.04, 0.3) * 1.6 + p(x * 0.05, y * 0.12, 1.7) * 0.45;
        v = 0.90 + 0.09 * (0.5 + 0.5 * Math.sin((x * 0.035 + n) * TAU));
      } else if (kind === 'weave') {
        const a = Math.sin(x * 0.9) * Math.sin(y * 0.9);
        const b = Math.sin((x + y) * 0.45) * 0.5;
        v = 0.92 + 0.055 * (a * 0.6 + b * 0.4) + (rnd() - 0.5) * 0.02;
      } else {
        v = 0.93 + 0.07 * (p(x * 0.03, y * 0.03, 0.9) * 0.7 + p(x * 0.12, y * 0.12, 2.2) * 0.3) + (rnd() - 0.5) * 0.02;
      }
      const c = Math.max(0, Math.min(255, Math.round(v * 255)));
      img.data[o++] = c; img.data[o++] = c; img.data[o++] = c; img.data[o++] = 255;
    }
  }
  g.putImageData(img, 0, 0);
  const tex = new THREE.CanvasTexture(cv);
  tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
  tex.repeat.set(kind === 'wood' ? 1.5 : 3, kind === 'wood' ? 1.5 : 3);
  tex.colorSpace = THREE.SRGBColorSpace;
  tex.anisotropy = 4;
  _textureCache.set(key, tex);
  return tex;
}

/* ---------------------------------------------------------------------
   3. Scene presets — lights and cameras
   --------------------------------------------------------------------- */
export const LIGHT_PRESETS = {
  studio: {
    bg: '#e6e6ea', env: 0.42,
    key:  { color: '#fff4e6', intensity: 2.4, dir: [-1.2, 1.6, 1.6] },
    fill: { color: '#dbe7ff', intensity: 0.65, dir: [1.6, 0.8, 0.6] },
    rim:  { color: '#ffffff', intensity: 1.5, dir: [0.4, 1.2, -1.8] },
  },
  product: {
    bg: '#e9ebee', env: 0.50,
    key:  { color: '#ffffff', intensity: 2.0, dir: [-0.8, 1.4, 1.8] },
    fill: { color: '#e8f0ff', intensity: 0.5, dir: [1.5, 0.6, 0.8] },
    rim:  { color: '#ffffff', intensity: 1.1, dir: [0.2, 1.0, -1.6] },
  },
  outdoor_day: {
    bg: '#bfd8ee', env: 0.42,
    key:  { color: '#fff1dc', intensity: 3.0, dir: [1.0, 2.0, 1.0] },
    fill: { color: '#cfe2ff', intensity: 0.45, dir: [-1.0, 0.5, -0.5] },
    rim:  { color: '#ffffff', intensity: 0.6, dir: [-0.6, 0.8, -1.2] },
  },
  sunset: {
    bg: '#f2c4a4', env: 0.33,
    key:  { color: '#ff9a5a', intensity: 2.6, dir: [-1.0, 0.35, 0.8] },
    fill: { color: '#8fa8ff', intensity: 0.55, dir: [1.0, 0.6, 0.6] },
    rim:  { color: '#ffd2a1', intensity: 1.0, dir: [0.2, 0.4, -1.0] },
  },
  night: {
    bg: '#0d1018', env: 0.12,
    key:  { color: '#8fb4ff', intensity: 1.5, dir: [-0.6, 1.2, 1.0] },
    fill: { color: '#5a6ea8', intensity: 0.5, dir: [1.0, 0.5, 0.5] },
    rim:  { color: '#ffd9a0', intensity: 1.4, dir: [0.4, 0.8, -1.2] },
  },
};

export const CAMERA_PRESETS = {
  product: { fov: 30, dir: [1, 0.55, 1.4], padding: 1.18 },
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
    if (desc.tex && TEXTURE_KINDS.includes(desc.tex)) { mat.userData.texKind = desc.tex; }
    return mat;
  }
  // Textures need the DOM. They attach lazily at finalize so models also build headless.
  function attachTextures() {
    for (const [key, mat] of matCache) {
      const kind = mat.userData?.texKind;
      if (!kind) continue;
      const tex = proceduralTexture(kind, (seed % 97) + 3);
      if (mat.transmission === 0) mat.map = tex;
      mat.userData.texKind = null;
    }
  }

  /* -- mesh factory -- */
  function finish(geo, material, o = {}, type = 'part') {
    const me = new THREE.Mesh(geo, resolveMaterial(material));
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
    const P = { height: 6, trunkR: 0.14, levels: 4, fork: 3, angle: 32, lengthFalloff: 0.72, radiusFalloff: 0.62, leafScale: 1, material: 'bark', leafMaterial: 'foliage_green', ...o };
    const branchGeos = [], leafGeos = [];
    const up = new THREE.Vector3(0, 1, 0);
    const perp = (dir) => {
      const h = Math.abs(dir.z) < 0.9 ? new THREE.Vector3(0, 0, 1) : new THREE.Vector3(1, 0, 0);
      return new THREE.Vector3().crossVectors(dir, h).normalize();
    };
    const seg = (a, b, ra, rb, segs) => {
      const dir = new THREE.Vector3().subVectors(b, a);
      const len = dir.length();
      if (len < 1e-6) return;
      const geo = new THREE.CylinderGeometry(rb, ra, len, segs, 1, false);
      geo.translate(0, len / 2, 0);
      geo.applyQuaternion(new THREE.Quaternion().setFromUnitVectors(up, dir.normalize()));
      geo.translate(a.x, a.y, a.z);
      branchGeos.push(geo);
    };
    const blob = (p, r) => {
      const geo = new THREE.SphereGeometry(1, 9, 6);
      geo.scale(r, r * 0.82, r);
      geo.translate(p.x, p.y, p.z);
      leafGeos.push(geo);
    };
    const branch = (origin, dir, length, radius, level) => {
      const tip = origin.clone().addScaledVector(dir, length);
      seg(origin, tip, radius * (level === 0 ? 1.3 : 1), radius * 0.86, level < 2 ? 10 : 7);
      if (level >= P.levels) {
        const r = Math.max(0.16, length * 0.95) * P.leafScale * (0.8 + 0.4 * rng());
        blob(tip, r);
        blob(tip.clone().add(new THREE.Vector3((rng() - 0.5) * r, r * 0.3, (rng() - 0.5) * r)), r * 0.78);
        return;
      }
      const p0 = perp(dir);
      const leaderDir = dir.clone().applyAxisAngle(p0, (5 + rng() * 9) * D2R).normalize();
      branch(tip, leaderDir, length * P.lengthFalloff * (0.92 + 0.12 * rng()), radius * P.radiusFalloff, level + 1);
      const f = level === 0 ? P.fork : Math.max(1, P.fork - 1);
      for (let i = 0; i < f; i++) {
        const az = (i / f) * TAU + rng() * 0.8;
        const axis = p0.clone().applyAxisAngle(dir, az);
        const nd = dir.clone().applyAxisAngle(axis, P.angle * (0.75 + 0.5 * rng()) * D2R).normalize();
        branch(tip, nd, length * P.lengthFalloff * (0.8 + 0.25 * rng()), radius * P.radiusFalloff, level + 1);
      }
    };
    const start = new THREE.Vector3(0, 0, 0);
    branch(start, up.clone(), P.height * 0.34, P.trunkR, 0);
    const parts = [];
    if (branchGeos.length) {
      const wood = new THREE.Mesh(mergeGeometries(branchGeos, false), resolveMaterial(P.material));
      wood.name = uniqueName(o.name ? o.name + '_wood' : autoName('trunk'), !o.name);
      wood.castShadow = true; wood.receiveShadow = true;
      parts.push(wood);
    }
    if (leafGeos.length) {
      const leaf = new THREE.Mesh(mergeGeometries(leafGeos, false), resolveMaterial(P.leafMaterial));
      leaf.name = uniqueName(o.name ? o.name + '_crown' : autoName('crown'), !o.name);
      leaf.castShadow = true; leaf.receiveShadow = true;
      parts.push(leaf);
    }
    const g = new THREE.Group();
    g.name = uniqueName(o.name || autoName('tree'), !o.name);
    for (const p of parts) g.add(p);
    return g;
  };

  m.rock = (o = {}) => {
    const size = o.size ?? [0.6, 0.4, 0.5];
    const rough = o.rough ?? 0.35;
    const [w, h, d] = size;
    const r = Math.min(w, h, d) * 0.34;
    const base = m.sd.box(0, h * 0.5, 0, w * 0.38, h * 0.36, d * 0.38, r);
    const freq = (o.freq ?? 2.6) / Math.max(w, h, d);
    const f = (x, y, z) => {
      const n = m.fbm(x * freq, y * freq, z * freq, 4);
      const body = base(x, y, z) + n * rough * h * 0.55;
      return Math.max(body, -(y - 0.02)); // flat bottom, slightly sunk
    };
    const me = m.sdf(f, {
      center: [0, h * 0.5, 0], size: [w * 1.15, h + 0.12, d * 1.15], res: o.res ?? 40, material: o.material ?? 'stone_gray', name: o.name,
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
   7. Viewer — lights, camera, contact sheet, export
   --------------------------------------------------------------------- */
function downloadBlob(blob, filename) {
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url; a.download = filename;
  document.body.appendChild(a); a.click(); a.remove();
  setTimeout(() => URL.revokeObjectURL(url), 2000);
}

export function show(result, opts = {}) {
  const container = opts.container ?? document.body;
  const root = result.root;
  const def = result.def;
  const lightPresetName = opts.lights ?? def.lights ?? 'studio';
  const preset = LIGHT_PRESETS[lightPresetName];
  if (!preset) throw new Error(`FORGE: unknown light preset "${lightPresetName}".`);

  const renderer = new THREE.WebGLRenderer({ antialias: true, preserveDrawingBuffer: true });
  renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
  renderer.toneMapping = THREE.ACESFilmicToneMapping;
  renderer.toneMappingExposure = 1.0;
  renderer.outputColorSpace = THREE.SRGBColorSpace;
  renderer.shadowMap.enabled = true;
  renderer.shadowMap.type = THREE.PCFSoftShadowMap;
  container.appendChild(renderer.domElement);
  renderer.domElement.style.display = 'block';
  renderer.domElement.style.width = '100%';
  renderer.domElement.style.height = '100%';

  const scene = new THREE.Scene();
  scene.background = new THREE.Color(preset.bg);
  const pmrem = new THREE.PMREMGenerator(renderer);
  const envRT = pmrem.fromScene(new RoomEnvironment(), 0.04);
  scene.environment = envRT.texture;
  scene.environmentIntensity = preset.env;
  pmrem.dispose();

  scene.add(root);
  root.updateMatrixWorld(true);
  const box = new THREE.Box3().setFromObject(root);
  const center = box.getCenter(new THREE.Vector3());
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
      const s = R * 1.9;
      light.shadow.camera.left = -s; light.shadow.camera.right = s;
      light.shadow.camera.top = s; light.shadow.camera.bottom = -s;
      light.shadow.camera.near = R * 0.5; light.shadow.camera.far = R * 12;
      light.shadow.bias = -0.0004;
      light.shadow.normalBias = R * 0.02;
      light.shadow.radius = 4;
    }
    lightObjs.push(light);
  }

  // Floor: a matte seamless surface that receives the shadow.
  const floorColor = new THREE.Color(preset.bg).multiplyScalar(preset.bg === '#0d1018' ? 2.2 : 0.93);
  const floor = new THREE.Mesh(
    new THREE.CircleGeometry(R * 14, 64),
    new THREE.MeshStandardMaterial({ color: floorColor, roughness: 0.95, metalness: 0 })
  );
  floor.rotation.x = -Math.PI / 2;
  floor.position.set(center.x, 0, center.z);
  floor.receiveShadow = true;
  floor.name = '__floor';
  const showFloor = opts.floor !== false;
  if (showFloor) scene.add(floor);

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
    camera.far = dist * 200;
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
    g.fillStyle = preset.bg; g.fillRect(0, 0, sheet.width, sheet.height);

    const prev = { pos: camera.position.clone(), quat: camera.quaternion.clone(), fov: camera.fov, near: camera.near, far: camera.far, aspect: camera.aspect };
    const prevOverride = scene.overrideMaterial;
    const prevFloor = floor.parent;
    if (o.clay) scene.overrideMaterial = new THREE.MeshStandardMaterial({ color: '#cfccc6', roughness: 0.62, metalness: 0 });
    if (o.hideFloor && floor.parent) scene.remove(floor);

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
    if (renderer.domElement.parentNode) renderer.domElement.parentNode.removeChild(renderer.domElement);
  }

  return { scene, camera, renderer, controls, root, setView, contactSheet, exportGLB, exportSTL, dispose, frame: () => frameOnce() };
  function frameOnce() { controls.update(); renderer.render(scene, camera); }
}
```

**Engine file map** (for reading or extending it): section 1 deterministic randomness · section 2 materials and procedural textures · section 3 light and camera presets · section 4 geometry helpers (`roundPolyline`, `surfaceNets`) · section 5 the `m` context: naming, materials, primitives, shapes, lofts, tubes, SDF, CSG, composition, generators, parts library · section 6 `forgeModel` (ground, centre, verify, report) · section 7 `show` (renderer, lights, floor, camera, contact sheet, export).

---

## Appendix B — Cheat sheet

```text
DEFINITION   { id, name, brief, seed, lights, camera:{preset,target}, dims:{w,h,d}, budget, materials, build(m) }

UNITS        metres · Y up · front +Z · degrees for rot · engine grounds (min y=0) and centres (x,z)

PLACE        { material, name, pos:[x,y,z], rot:[rx,ry,rz], scale }
SYMMETRY     m.mirror(part, 'x' | ['x','z'])            keeps the original + copies
REPEAT       m.array(part, {count, spacing, axis, centered})     copies only
             m.radial(part, {count, axis:'y', pivot:[x,z]})       copies only

SOLIDS       m.box(w,h,d,{r:0.004})      m.cyl(rTop,rBot,h,{r:0.003,seg:48})
             m.sphere(r)  m.ellipsoid(rx,ry,rz)  m.capsule(r,len)  m.torus(R,r)  m.disc(r)
TURNED       m.lathe([[r,y],...], {fillet, seg})         profile: bottom → out → up → in → top
EXTRUDED     m.extrude(m.shape.rect|poly|circle|star|gear, depth, {bevel:0.002})   XY shape, Z depth
LOFTED       m.loft([m.ring(n, rx, rz, {exp, y}), ...])  exp 2 ellipse · 4 squircle · 8 boxy
SWEPT        m.tube([[x,y,z],...], radius, {seg, radial, caps})
SDF          m.sdf(fn, {center, size, res, material})    m.sd.sphere/box/cylinder/capsule/torus
             m.sd.union/intersect/subtract/smoothUnion(a,b,k)/smoothSubtract/displace(f,amp,freq,oct)/shell
BOOLEAN      m.csg('union'|'subtract'|'intersect', meshA, meshB)   closed solids · cutter sticks out 2–5 mm
GENERATORS   m.tree({height,trunkR,levels,fork,angle,lengthFalloff,radiusFalloff,leafScale})
             m.rock({size:[w,h,d], rough, res})   fits size exactly
             m.stairs({width,steps,riser,tread})  m.scatter(template,{count,extent,y,scaleMin,scaleMax})
PARTS        m.parts.screw|knob|knobSkirted|handle|wheel|leaf|frame
COMPOSE      m.group(name, children, opts)  m.place  m.center  m.rest

MATERIALS    34 palette names (7.8) or custom {color, roughness, metalness, clearcoat, ...}
             metalness 0 or 1 · roughness follows the real surface · 3–6 materials · 1 accent
LIGHTS       studio · product · outdoor_day · sunset · night
CAMERAS      product · hero · front · side · back · top · iso · macro
VIEW         show(result, {container, lights}) → view.setView(name) · view.contactSheet({clay})
             view.exportGLB() · view.exportSTL() · view.dispose()
GATE         finite · triangles · budget · names · dims (HARD)   grounded · centred (ensured)
             warnings: no dims · auto names · draw calls >150 · materials >8 · parts <1.5 mm
EDGES        family {2, 4, 8} mm for a 1 m object · radius 0.5–3% of smallest side, 1–8 mm
DETAIL       60 / 30 / 10 · one idea · one accent · biggest faces stay calm
LOOP         gate → clay sheet → material sheet → fix top 3 defects → repeat (max 3 passes)
OUTPUT       one js block (the model file) + 3 lines: idea · gate status + numbers · what was not checked
```

---

## Appendix C — Sources and further reading

These are pointers for background, not inputs to the numbers in this file. Web access was not available while this file was written. Every measured number here (triangle counts, bounding boxes, build times, export sizes, gate results) comes from running the engine in a browser. The works below are listed from established knowledge of the literature; check current versions before citing them.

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
| three r188 — https://www.npmjs.com/package/three/v/0.188.0 | The tested release (`three@0.188.0`). |
| three-bvh-csg — https://github.com/gkjohnson/three-bvh-csg · three-mesh-bvh — https://github.com/gkjohnson/three-mesh-bvh | The boolean library behind `m.csg`. |
| Blender manual: Bevel modifier — https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/bevel.html · Principled BSDF — https://docs.blender.org/manual/en/latest/render/shader_nodes/shader/principled.html | Craft references for bevel discipline and PBR values. |

---

## Appendix D — Glossary

| Term | Meaning in this file |
|---|---|
| **Model file** | The short ES module the AI writes: a definition object plus `build(m)`. |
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
| **Environment / IBL** | Image-based lighting from a surround; here `RoomEnvironment`, no HDRI file. |
| **Tone mapping** | Mapping bright linear values to the screen; here ACES filmic. |
| **Draw call** | One mesh handed to the GPU. Fewer is faster. |
| **Bounding box / sphere** | The axis-aligned box / enclosing sphere of a model; used for `dims`, grounding and camera framing. |
| **Winding / normals** | The order of a triangle's vertices, and the direction its face points; wrong winding makes a shell render inside-out. |
| **PRNG / seed** | A deterministic pseudo-random generator, fixed by `def.seed`; no `Math.random` anywhere. |
| **Contact sheet** | One image with six rendered views (hero, front, side, back, top, iso). |
| **Clay render** | The contact sheet with all materials replaced by grey, to judge form alone. |
| **LOD** | Level of detail: a lower-triangle version for distant use. |

---

## Appendix E — Colophon: what was verified, and how

- **Engine:** 1211 lines of JavaScript, one file, three dependencies (`three@0.188.0`, `three-mesh-bvh@0.10.1`, `three-bvh-csg@0.0.19`). No other libraries, no image files, no font files, no HDRI.
- **Tested in:** Chromium in the cloud browser, served over HTTP from this repository. The four CDN URLs in section 5.2 were checked to return HTTP 200.
- **Six models, all passing the gate** in the recorded runs:

| Model | Status | Triangles | Parts | Materials | bbox w × h × d (m) | GLB | STL |
|---|---|---|---|---|---|---|---|
| Mug | pass | 8,400 | 2 | 1 | 0.1212 × 0.095 × 0.082 | 195 KB | 420 KB |
| Chair | pass | 7,056 | 12 | 2 | 0.46 × 0.855 × 0.44 | 345 KB | 353 KB |
| Lamp | pass | 16,496 | 6 | 4 | 0.4318 × 0.407 × 0.1808 | 395 KB | 825 KB |
| Drone | pass | 11,588 | 23 | 6 | 0.3169 × 0.1012 × 0.4117 | 359 KB | 579 KB |
| Tree | pass | 24,008 | 2 | 2 | 5.0751 × 6.6826 × 7.3183 | 871 KB | 1,200 KB |
| Boulder | pass | 6,424 | 1 | 1 | 0.70 × 0.45 × 0.55 | 143 KB | 321 KB |

- **Also checked:** all six models were rendered and each render was looked at. Clay and material contact sheets were rendered for the drone and the lamp. GLB and STL export ran for all six models. Build times were 7–52 ms per model across runs (they vary by run and by JIT warm-up; the per-example numbers in section 19 are from one recorded run each).
- **Not checked:** watertightness and printability (no slicer run), behaviour in Firefox and Safari, behaviour with versions other than the pinned ones, any physics, and the CDN pages' content beyond the HTTP status.
- **How this file was made:** the engine was designed and written first, then tested and repaired through six real models; the chair alone went through three geometric revisions after looking at its renders. The prose and tables were written from the tested code and runs. That is the method this file asks you to use: build, measure, look, fix, and say what you did not verify.

---

*FORGE-1 · threejs.md · version 1.0 · end of file*
