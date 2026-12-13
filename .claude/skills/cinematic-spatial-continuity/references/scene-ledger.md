# Scene ledger: canonical world state, camera shots, and action beats

## Purpose

Treat this JSON as the **single source of truth** for camera-independent scene geometry. A shot describes *where the camera is*; a beat describes *where performers actually are*. Never encode performer world-position changes in a camera-only record. Do not hard-code "Vane must be on screen-right" as a scene invariant.

Use `assets/western-example.json` as a complete, executable fixture.

## Fields

| Key | Purpose |
|---|---|
| `scene_id` | Stable sequence ID. |
| `coordinate_system` | Define units, +X/+Y/+Z, reference travel heading and image-up convention. |
| `landmarks` | Fixed environment positions and properties, including canyon side. |
| `entities` | Map immutable IDs to name, mount, features, 3D baseline `position`, facing, identity locks. |
| `beats` | Chronological world-state snapshots. Each beat has optional `parent_beat`, `position_overrides`, and `movement_events`. |
| `shots` | Shot ID, story `beat`, camera transform, predicted screen order, framing, notes and desired story action. |
| `camera.position` | `[x,y,z]` in meters. |
| `camera.target` | World point aimed at (look-at); this is *not* a second camera position. |
| `camera.up` | Approximate image-up vector, ordinarily `[0,0,1]`, **not parallel** to the look direction. |
| `camera.projection` | `perspective` (default) or `orthographic`. |
| `camera.horizontal_fov_degrees` | Perspective horizontal field of view; `55` default. |
| `camera.aspect_ratio` | Width/height; `1.7777778` default. |
| `camera.roll_degrees` | Positive rotates resulting image clockwise. |
| `camera.horizontal_half_span` | World-unit width/2 for ortho; required for meaningful clipping. |
| `expected_screen_order` | Optional ordered list of actor IDs, left-to-right, used for regression checking (other background actors may be omitted). |
| `camera_keyframes` | Optional list for a moving camera; each has increasing `time_seconds`, `camera`, optional `beat`, and optional `expected_screen_order`. Use this instead of a single `camera` for an orbit within one clip. |

`position` of a horse-and-rider entity should be measured at a consistent reference point such as rider torso; the example uses height `z=1.6`. For nearby actors of very different sizes, annotate their occupied 3D volumes; center point alone is not complete collision or occlusion analysis.

## Change protocol

1. `hold` beat: inherit baseline. No actor movement.
2. A new action beat may reference `parent_beat`. Inherit all previous positions, then apply explicit `position_overrides`.
3. For every changed position, add a `movement_events` entry naming the entity and actual action: `rode forward`, `crossed behind`, `pivoted in place`, etc. Give story time, intended screen continuity if relevant, and from/to beats.
4. Actors absent from overrides remain exactly where they were in their parent beat. Camera changes do not create new beats by themselves.
5. New actor heading without position change belongs to a facing/orientation event. This example checker validates position changes; Claude must separately inspect heading/orientation and pose consistency.
6. If a storyboard frame shows a supposed swap but no scene movement, mark the frame `continuity_failure` and propose a corrected prompt; do not edit canonical coordinates to fit a wrong model output.

## Using the projection checker

Run from the skill folder or use its absolute script path:

```bash
python scripts/check_projection.py assets/western-example.json
python scripts/check_projection.py assets/western-example.json --shot S02_LEFT_FLANK
python scripts/check_projection.py assets/western-example.json --json
python scripts/check_projection.py assets/western-example.json --strict
```

`--strict` exits non-zero for schema/geometry/expected-order errors and movement events missing for actual overrides. `--json` prints structured projections for integration with your prompt generator. A warning about projected positions being very close means **ambiguous/overlap**, not a reason to invent a new character position.

## Store results and versions

For a production, save one `scene-ledgers/<scene-id>.json`, and record keyframe stills/video filenames and prompt version metadata alongside it. Keep an immutable approved reference image per actor/horse when available. A corrected scene canon should include a version and a reason; preserve prior beats rather than rewriting history. Apply a shot-specific prompt revision without rewriting the scene ledger unless the story's actual blocking changed.

## Limits

The checker computes torso-center projections from author-provided 3D coordinates. It cannot infer those coordinates automatically from an uncalibrated 2D image, confirm which character is visible in a rendered clip, reconstruct a full terrain mesh, or guarantee that a video model follows the prompt. Claude should use source frames to check identity and geometry, then update a confidence field rather than pretending a calculation is equivalent to visual inspection.
