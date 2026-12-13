# Element names

Every approved asset gets one **Element name**. Claude saves the approved image on Higgsfield as an Element under that name (see "Claude saves the Element"), and every later prompt names the asset by it (uploaded as `Image 2 (ash_ch01_sena_b)`, or called as `@ash_ch01_sena_b` once the pilot shows Elements work). The same name is the file name in the movie's `assets/` folder and the name in `cast.md` and `world.md`, so one name finds the asset everywhere.

## The pattern

`movie_ID_name_state`, all lowercase.

| Part | What it is | Example |
|---|---|---|
| `movie` | The movie code: 2-4 letters, chosen at the start and saved in `movie-bible.md` | `ash` |
| `ID` | The asset ID without the dash: `ch01`, `loc02`, `pr01`, `gr01` | `ch01` |
| `name` | One short word for who or what it is, hyphens inside if needed (at most 12 letters) | `sena`, `ember-sword` |
| `state` | Only when there is more than one version: the state letter or name, or the kind of file | `b`, `night`, `voice` |

Rules:
- Only lowercase letters, digits, `_` between parts and `-` inside a part. No spaces, no capitals, no other signs.
- At most 32 characters in all (Higgsfield's limit for an Element name).
- Every name is unique. The movie code keeps it apart from the user's other projects in the same Elements library. Higgsfield refuses a name that is already taken; if that happens, the movie code is not unique enough, so change the code, not one asset.
- The name never changes once saved. A new version of an asset gets a new state, not a renamed Element.
- The person's or place's name comes from `cast.md` or `world.md`. If two assets share a first name, use the ID to tell them apart; never shorten a name until it is ambiguous.

## Names by kind

| Asset | Element name | What is saved |
|---|---|---|
| Art style | `ash_style` | The movie's locked style reference |
| Main or speaking character, per state | `ash_ch01_sena_a`, `ash_ch01_sena_b` | The base sheet of that state |
| Character face close-up (optional) | `ash_ch01_sena_face` | The face sheet, when the pilot shows faces need it |
| Voice sample | `ash_ch01_sena_voice` | Not an Element: the sound file from the expressions clip, and a saved Higgsfield voice with the same name (see "Voices are not Elements") |
| Secondary character | `ash_ch12_baker_a` | Their base or three-view sheet |
| Group or crowd | `ash_gr01_raiders` | The group sheet |
| Location, main view | `ash_loc02_forge` | The master view |
| Location, other views and states | `ash_loc02_forge_reverse`, `ash_loc02_forge_night`, `ash_loc02_forge_burned` | One Element per approved view or state |
| Prop or vehicle | `ash_pr01_ember-sword` | The multi-angle prop sheet |

Working files keep the same start and add the kind: `ash_ch01_sena_a_front` (a single front view), `ash_ch01_sena_a_turn` (the turnaround video), `ash_ch01_sena_a_expr` (the expressions clip). Name their files in the Higgsfield folder and record their job ids in `cast.md`.

**Turnaround and expressions clips are video Elements** (works since 2026-12-13). Claude makes them itself: `media_import_url` with the clip's original video file URL (`hf_<date>_<time>_<job>.mp4`, not the renamed file name), then `elements_create` with `video_medias` (type `video_input`) and the name `ash_ch01_sena_a_turn` or `ash_ch01_sena_a_expr`.

**Turnaround views (working stills, not saved).** Claude takes four sharp stills from each turnaround clip: front, three-quarter, side, back. Turnarounds turn to the character's own right, so the 3/4 and side views show the right side. How: download the clip in the Higgsfield sandbox, cut each time window with ffmpeg (front about 0-0.3 s, 3/4 about 0.7-0.95 s, side about 1.4-1.65 s, back about 2.4-2.65 s for a 4 fps-turn human clip; check animals by eye), keep the sharpest frame (highest edge variance) and look at all four. Low-resolution clips (480p) give soft stills: say so in the sheet's Element description. The four stills are only used to build the turnaround sheet; they are not saved (Ayman, 2026-12-13).

**Turnaround sheet (one picture).** Claude joins the four stills into one picture and saves it as `ash_ch01_sena_a_turnsheet` (Ayman, 2026-12-13). It is a reference that can be attached when a prompt needs to show a character from other sides; it is not required in every prompt. Layout: plain light background (rgb 250,250,250), no labels or text, each view the same height. People: front, 3/4, side, back from left to right in one row. Horses: 2x2 grid (top: front, near side with head right; bottom: side with head left, back). How: ImageMagick in the Higgsfield sandbox (`-resize x1280 -bordercolor 'rgb(250,250,250)' -border 12 +append`, 8-bit PNG), then `media_upload`, `media_confirm`, `elements_create`, `attach_project_asset` to the "Turnaround views" folder. Free.

## Clips and their frames

Every clip gets an Element name too, built from the movie code and the clip ID (chapter-scene-clip), so clips sort in order and you can always see which came before.

| What | Element name |
|---|---|
| The video clip (chapter 3, scene 7, clip 2): its name on the site and in the user's storage; save it as an Element only if it will be used as a video reference | `ash_clip_03-07-02` |
| Its start frame | `ash_clip_03-07-02_start` |
| Its last frame, when the next clip continues from it | `ash_clip_03-07-02_end` |
| A second or third take | `ash_clip_03-07-02_t2`, `ash_clip_03-07-02_t3` |

- Every clip card opens with **Save as:** its name and **Comes after:** the name of the clip before it (`Comes after: ash_clip_03-07-01`). The first clip of a chapter comes after the last clip of the chapter before.
- The start frame goes in the first-frame slot of the video tool. Claude saves it as an Element as well, so it is easy to find again.
- When a clip continues from the last one (**Link: Continue**), its first frame is the earlier clip's `_end` image (`ash_clip_03-07-01_end`), uploaded as Image 1, and the earlier clip itself (`ash_clip_03-07-01`, picked from its Higgsfield job) is attached as Video 1. After a **Cut**, the previous clip is not attached.
- When a take is approved, write its name in the clip status table of the chapter file. If take 2 wins, the next clip's "Comes after" names `ash_clip_03-07-02_t2`.

## When to give the name

- With every asset prompt, give the Element name in the task name: "Task: ash_ch01_sena_b (Sena, travel cloak, base sheet)".
- Ask the user to generate into the movie's Higgsfield project folder (saved in `movie-bible.md`), so the result can be found.

## Claude saves the Element

The user does not save Elements by hand. When the user says a prompt has been used:
1. **Find the result** in the movie's project folder with the Higgsfield tools (reading only, free): `list_project_assets` with the folder id, newest first. Match it to the prompt by time and kind. If it is not there, look in the user's recent generations (`show_generations`), or ask where it is.
2. **Look at it** and check it against the prompt's Check line. If there are several takes, show them and ask which one wins.
3. **After the user approves it,** create the Element with `elements_create`: `medias` = the result's id with type `image_job` (or `media_input` for an upload), `name` = the Element name exactly, `display_name` = the character, place or prop name, `category` character, environment or prop, `scope` and `element_folder` from `movie-bible.md`. This costs nothing.
4. **Confirm** the receipt shows it was created and its status reaches `completed` (`elements_search` with the name). If Higgsfield says the name is taken, stop and tell the user; never invent another name.
5. **Tell the user** in one line: "Saved on Higgsfield as `ash_ch01_sena_b`." Write the name and the Higgsfield item id in `cast.md`, `world.md` or the chapter file.
6. **Back up the main pictures** in the repository: for the style picture, character and group sheets, places and props (not clip frames, which are too many), download the approved image into `movies/<movie-name>/assets/` as `ash_ch01_sena_b.png` and save it to GitHub. If the session cannot download it, ask the user to attach it in chat once. Clip frames stay on Higgsfield only, recorded by their item id.

**Clips.** Videos can become Elements only through `media_import_url` + `video_medias` (used for turnaround and expressions clips). Story clips are not saved as Elements. For a clip, Claude records its job id under the clip name (`ash_clip_03-07-02`) in the chapter file's clip table, and saves its start frame (`_start`) as an Element. For an `_end` frame, Claude tries to download the clip, take its last frame with ffmpeg, upload it (`media_upload`, `media_confirm`) and save it as an Element; if that fails, the user saves the last frame as an image and Claude makes the Element from it.

## Using names in prompts

Higgsfield's own list of models that accept Elements (checked 2026-12-11) does **not** include Seedream 5.5 or Seedance 2.5. So until the pilot proves otherwise, every card works both ways, and uploading is the default.

**Attach method** is saved in `movie-bible.md` under Settings: `upload` (the default) or `elements` (only after the pilot shows `@` names work in both models).

**Attach** lists every file in upload order, with its Element name, so the user can either upload the saved image or pick the Element:
```
Attach (in this order): 1. start frame ash_clip_03-07-02_start. 2. ash_ch01_sena_b (Sena). 3. ash_ch03_orrin_a (Orrin). Audio: 1. ash_ch01_sena_voice. 2. ash_ch03_orrin_voice.
If Elements work on your site: pick @ash_ch01_sena_b and @ash_ch03_orrin_a instead of uploading 2 and 3.
```

**In the prompt**, with Attach method `upload`, call each reference by its number and add the Element name in brackets:
```
References: Image 1 is the first frame. Image 2 (ash_ch01_sena_b) is Sena: keep the face, hair, outfit and height exactly. Image 3 (ash_ch03_orrin_a) is Orrin: keep the face, hair, outfit and height exactly. Audio 1 is Sena's voice. Audio 2 is Orrin's voice.
```
With Attach method `elements`, write `@ash_ch01_sena_b is Sena` in place of `Image 2 (ash_ch01_sena_b) is Sena`. Nothing else changes.

Still give every reference one job and say it. Use the character's own name in the action lines ("Sena steps forward"); the number or `@` name is only needed where the reference is introduced.

Seedream 5.5 takes at most 10 images, so a start frame can call at most 10 references in all.

## Voices are not Elements

Higgsfield Elements hold images and videos only, not sound. A voice keeps its name (`ash_ch01_sena_voice`) in two places:
- **The sound file:** the sound of the character's approved expressions clip (10-15 seconds of speech, no music), taken out by Claude. Kept in the movie's `assets/` folder and uploaded as an audio reference with every clip where the character speaks. This is what locks the voice.
- **A saved Higgsfield voice** under the same name (optional, costs credits, only when the user asks). Useful for fixing lines in the edit.

See `cast.md`, "Voice", for how the voice is locked.

## Two kinds of folder on Higgsfield

- **The project folder** holds the images and videos the user made (generations and uploads). Its project and folder ID go in `movie-bible.md`.
- **The Elements library** holds saved Elements. It is separate: the user's personal library (My Elements) or a project's library, with its own Elements folders. The library and Elements folder for this movie go in `movie-bible.md` too.

Saving an Element does not move the image; checking an Element means searching the Elements library, not the project folder.
