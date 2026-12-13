# Camera-aware prompt contract for AI video generators

## Prompt construction rules

**Always include:** (1) world-state lock, (2) exact camera side and camera motion, (3) shot-specific projected screen order (when determinable), (4) immutable actor/horse identity, (5) permitted action and forbidden changes, (6) environment anchors. All details must agree with the current story beat and projection.

Do NOT insert a historical left/right label without first computing the current shot. If the camera is oblique or both characters overlap, describe one as foreground/behind, silhouette separation, and projected overlap accurately rather than forcing an unsupported screen order.

### General shot template

```
SHOT: [ID], [beat], [duration if known], [shot size/framing].
WORLD: [world-forward], [landmarks], [positions / physical left-right / spacing / ahead-behind], [unchanged or movement event].
IDENTITIES: [Character A name, defining features, costume, horse identity and coat], [Character B ...].
CAMERA: [behind / front / LEFT flank / RIGHT flank / oblique angle], [eye location and height], [where camera points], [static / dolly / orbit and direction], [lens if known], [roll/up].
SCREEN PROJECTION FOR THIS CAMERA: [left-to-right visible IDs or overlap], [foreground/behind], [who is facing which way], [landmark frame position if predictable].
ACTION: [only movements actually scripted]; keep every other subject rooted in canonical world position.
STABILITY: Maintain all distances, scale, clothing, mounts, tack, horizon and canyon geography consistent with the scene; no mirror flip or identity swapping.
NEGATIVE: No spontaneous rider lane swap, no teleport, no mount exchange, no extra riders, no incorrect animal coat color, no unmotivated direction reversal, no random camera-side jump.
```

The prompt is not a hard guarantee. Prefer reference-to-video/image-to-video and character reference locking when a generator supports them. For complicated multi-person sequences, make camera changes across separate shots with an explicitly validated start frame for each.

## Vane and Rourke: requested corrected side view

```
Cinematic Western, stationary LEFT-FLANK medium-wide side-profile shot.
Both riders continue toward world-forward +Y; camera is stationed to their PHYSICAL LEFT and looks across to their PHYSICAL RIGHT. From this camera, the horses' noses point SCREEN-LEFT. Amos Vane is the LEADING rider, riding his black horse Bishop, and appears on SCREEN-LEFT. Eli Rourke rides the chestnut horse Cinder approximately half a horse-length behind Vane, slightly to Vane's physical left, and appears on SCREEN-RIGHT. Both maintain their established world positions; neither crosses behind or overtakes the other in this beat. The canyon remains on the riders' physical right, across the formation from the camera. Keep their clothing, saddles, horse colors, size, and trail landmarks consistent with the approved previous shots.
NO mirrored composition, NO swapping the rider identities, NO placing Vane on screen-right in this left-flank shot, NO changing which rider leads, NO teleportation, NO extra riders.
```

**Why:** a left-flank camera looks toward world +X, which makes world +Y appear toward image-left. The leading rider therefore appears image-left. An instruction such as "keep Vane screen-right as in the rear shot" would break this shot.

## Vane and Rourke: rear view (different screen map)

```
Cinematic Western rear following wide shot. Camera behind the formation, looking along their forward travel direction +Y. Amos Vane is riding Bishop, the black horse, farther ahead near the canyon destination, on the SCREEN-RIGHT side relative to Eli Rourke. Rourke follows just behind and physically left of Vane on his chestnut horse Cinder, projecting to SCREEN-LEFT. Both face away from camera; the canyon is on the riders' physical right. No riders exchange lanes or horses; spacing remains fixed.
```

## If the camera moves during one clip

Describe the orbit with camera-side checkpoints, not one frozen screen order:

```
Camera begins directly BEHIND riders: Rourke projects LEFT, Vane RIGHT.
Camera arcs around the riders' LEFT FLANK toward a side profile; riders remain stationary relative to each other.
During the orbit their projected centers can overlap briefly; keep depth cues and horse identities intact.
By the LEFT-FLANK profile end frame, Vane projects LEFT and Rourke RIGHT.
Neither rider overtakes, crosses, changes lane, teleports, or swaps horses. The apparent screen-side reversal comes solely from the camera orbit.
```

If the model struggles with a long complex orbit, generate multiple camera-keyframed clips or still-keyframes and match their endpoints, rather than asking the model to arbitrarily satisfy contradictory static screen labels.

## Output and QA record

```markdown
SHOT: [id] | BEAT: [beat] | LEDGER VERSION: [version]
CAMERA: [eye, target, physical side, motion]
WORLD LOCK: [A world coords, B world coords, spacing, heading, landmarks]
SCREEN MAP: [A screen u, B screen u, left-to-right if clear; near/far or overlap]
PROMPT: [complete generation prompt]
NEGATIVE: [identity, horse, geography, movement errors to prohibit]
CHECKS: [ ] actor IDs [ ] horse colors [ ] leader/trailer [ ] screen projection [ ] terrain side [ ] action event [ ] no teleport [ ] start/end match
EVIDENCE: [frame names inspected or 'not yet available']
STATUS: PASS | FAIL | UNCERTAIN (never PASS without inspecting actual generated frames)
```

## Prompt conflict resolution

If two requests conflict, rank constraints as: **explicit user corrections > approved 3D scene ledger > explicitly scripted movement > camera/shot description > historical screen labels > an unverified AI-generated frame**. Explain why the screen order changes when changing cameras. For a camera specified only as "side view", cannot guarantee which screen side: determine left or right flank from references or show two labeled conditional alternatives rather than silently guessing.
