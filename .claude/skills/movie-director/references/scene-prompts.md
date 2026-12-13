# Scene prompts

How a scene becomes clips, and how each clip becomes a start-frame prompt and a video prompt.

## Contents
1. From scene to clip plan
2. Timing rules
3. How each clip starts
4. What to attach
5. Start-frame prompt (Seedream 5.5)
6. Video prompt (Seedance 2.5)
7. Camera language
8. Light and colour
9. Dialogue in prompts
10. Sound
11. Continuity record
12. Summary clips
13. Worked example
14. What the pilot must settle

## 1. From scene to clip plan

Start from the scene card: purpose, place, time, who is present, what each person wants, what is different at the end, seconds.

Then decide how the viewer should experience it:
- Whose eyes are we in? Favour that character's view and reactions.
- Where is the turn? Build toward that moment and give it the closest, stillest framing.
- What must be seen for the story to be clear? Geography first, faces second, details third.

Write the **clip plan** as a table in the chapter file:

| Clip | Sec | Starts from | Shots | What happens | Lines | Carries over |
|---|---|---|---|---|---|---|
| 03-07-01 | 12 | new start frame | 2 | ... | none | ... |

Split a scene into a new clip when: the place or time changes; a new group of characters is on screen; the camera setup changes completely; the clip would pass 30 seconds; or the action needs tight control.

## 2. Timing rules

- **Clip length:** whole seconds, 4 to 30. Calm dialogue and slow travel: 20-30. Most moments: 8-15. Fights and fast action: 5-10. A reaction or insert: 4-6.
- **Speech:** about 2.5 words per second while speaking. Leave at least 1 second before the first line and 2 seconds after the last (in a 30-second clip, all speech ends by second 25). As a quick budget for a clip that is mostly talk, allow about 2 words per second of clip: 10 seconds holds about 20 words, 30 seconds about 55.
- **Speakers:** one or two per clip. With three or more, split the conversation across clips and use listening shots.
- **Shots:** about one per 4-8 seconds. A 6-second clip is one or two shots; 15 seconds is two or three; 30 seconds is four to six. Fewer, longer shots for calm; more for tension.
- **Action:** one clear beat takes 2-3 seconds. Two to four beats per clip.
- **Running total:** add up each scene and chapter and compare with the budget in `story.md`. If a scene runs long, cut lines before cutting pauses; the pauses are where the acting lives.

A model given too little to show in a span invents filler; given too much, it rushes or drops things. Aim for a prompt whose described events could comfortably be acted out in the stated seconds.

## 3. How each clip starts

Choose one per clip and write it in the plan. Every clip card also says **Link: Continue** or **Link: Cut**. Continue means the clip carries on the previous shot in the same place and moment. Cut means a new angle or a new scene: never attach the previous clip, and use a new start frame (or references only).

| Method | Use it for | Notes |
|---|---|---|
| **New start frame** | First clip of a scene; a new angle or arrangement | A Seedream image of the opening moment, used as the first frame. The most reliable way to keep faces, outfits and places right |
| **Continue** | The same place and moment carries on from the previous clip, with no cut | Two links to the previous clip: its last frame (`[code]_clip_[previous ID]_end`, saved by Claude, `element-names.md`, "Clips") is this clip's first frame (Image 1), and the previous clip itself is attached as **Video 1**, a video reference, so Seedance continues its motion, light and camera. Quality fades over long chains, so use a **Cut** with a new start frame every two or three clips |
| **Extend** | One unbroken take longer than 30 seconds | Seedance extends the previous clip forward. The prompt begins "Extend Video 1 forward:" and describes only what happens next |
| **References only** | Quick inserts, wide views of the world, summary clips | No first frame; character sheets, the location image and the style picture (`[code]_style`) guide the model |

When a clip must end on an exact picture (to match the next clip's start frame), also give a **last-frame** image.

## 4. What to attach

Saved assets (character sheets, locations, props, groups) carry their Element names (`references/element-names.md`). Follow the **Attach method** in `movie-bible.md`: `upload` (the default until the pilot proves Elements) means the user uploads each saved image in the listed order and the prompt calls it `Image 2 (ash_ch01_sena_b)`; `elements` means the prompt calls it `@ash_ch01_sena_b`. Every card lists the upload order and the Element names, so either way works. The start frame goes in the first-frame slot and is always Image 1; it is named after its clip (`ash_clip_02-03-01_start`, or the previous clip's `_end` image when the action continues). Voice samples and motion videos are uploaded, listed in upload order and called by that order (Audio 1, Video 1). In a **Continue** clip the previous clip is always Video 1; any motion reference video comes after it (Video 2). Voices are sound files, never Elements. Every clip card also gives the clip's own name and the clip before it.

Attach only what the clip needs:
- the start frame, if there is one (always Image 1)
- the style picture (`[code]_style`) on every start frame and every clip with no start frame
- the sheet of each character on screen, in the right **state**
- the location image, when there is no start frame or the camera will reveal more of the place
- a prop sheet, when the object is seen clearly
- the voice sample of each speaking character
- a motion reference video, when the user supplies one

Give every attachment one job and say it in the prompt. When only part of a reference should be used, say which part ("use Video 1 for the movement only, not its people or place"). Never rely on a name written inside an image.

**Pre-flight check (before any clip prompt of a scene)**

Before writing the prompts for a scene, in the pilot and in every chapter, check every asset the scene's clips will use. A prompt that calls a missing or wrong image wastes a generation.

1. **List** every name the clip plan needs: each character in the right state, the location in the right view and state, props, groups, voice samples, and the previous clip's `_end` frame where a clip continues.
2. **Find** each one with the Higgsfield tools (reading only, no cost):
   - Elements: `elements_search` in the movie's Elements library and folder (saved in `movie-bible.md`), with `query` set to the name. It must exist, with exactly that name, and with status `completed`.
   - The image itself: in the movie's project folder (`list_project_assets` with the folder id saved in `movie-bible.md`), so the user can upload it when the Attach method is `upload`.
   - Voices: the sound file in the movie's `assets/` folder (and its copy in the Higgsfield folder). A saved Higgsfield voice is optional and never blocks a scene.
3. **Look** at each image (`show_reference_elements` with `element_id`, or its image link). Compare it with `cast.md`, `world.md` and the last **Carries over** line:
   - right character, outfit and wound or dirt state for this scene
   - right place, view, time of day, weather and damage
   - right prop, in the state the story has reached
   - the art style matches the movie's style
4. **Report** to the user before writing prompts, as a short table: Element name, found or missing, looks right or what is wrong (for example "`ash_ch01_sena_c` missing", "`ash_loc02_forge_night` shows day light", "`ash_ch01_sena_b` has no bandage, but she was hurt in 03-06"). Also say if an image is in the folder but has no Element, has an Element under another name, or if a speaking character has no voice file.
5. **Wait.** Write prompts only for clips whose Elements all pass. For a missing or wrong asset, offer its fix prompt (or the user saves the right image) and check again.

If the Higgsfield tools cannot be reached, say so and ask the user to confirm each Element by hand. Never assume an Element exists.

Write the result in the chapter file's **Pre-flight** line for the scene.

Limits: Seedream 5.5 takes up to 10 images. Seedance 2.5 takes up to 30 images, 10 videos and 10 audio clips, but works best with few: one to five subjects in a clip.

## 5. Start-frame prompt (Seedream 5.5 or 5.0 Pro)

Use the start-frame model saved in the bible (the pilot decides; Seedream 5.5 until then). The prompt is the same for both.

The templates and examples below use the upload form. With Attach method `elements`, write `@name` in place of `Image N (name)`.

Film aspect ratio, 2k. The start frame is the first moment of the clip, composed like a film still.

```text
Image 1 ([location element]) is the location [name]. Image 2 ([Character A element]) is [Character A] (character sheet). Image 3 ([Character B element]) is [Character B] (character sheet). Image 4 ([code]_style) sets the art style only. Create one film frame in exactly the art style of Image 4: [start-frame block from the style sheet, word for word]. [Light block, word for word]. [Shot size and angle], camera at [position in the layout]. [Character A, state, lock line] is [where in frame, pose, facing, what the body and face are doing]. [Character B ...]. [Objects that matter]. Light from [source and direction], [time of day, colour]. Keep each character's face, hair, outfit and relative height exactly as in their sheet, and the place exactly as in Image 1. A single frame, not a sheet, no panels, no text, no watermark.
```

**Check:** right characters in the right state; faces match the sheets; positions match the plan and the written layout; light matches the location image; style matches; no text, extra people or extra limbs.

## 6. Video prompt (Seedance 2.5)

Structure: one visual rule at the top, references, setting, who is where, the shots in order with seconds, how it ends, sound last, and a short avoid line. Write the shots as plain sentences in the order things happen.

```text
[Clip block from the style sheet, word for word; it starts with "Style:"]. [Light block, word for word]. [Mood of this scene].
References: Image 1 is the first frame. Image 2 ([Character A element]) is [Character A]: keep the face, hair, outfit and height exactly. Image 3 ([Character B element]) is [Character B]: keep the face, hair, outfit and height exactly. Audio 1 is [Character A]'s voice. Audio 2 is [Character B]'s voice.
Setting: [place], [time, weather], light from [source].
Positions: [A] is on the left by [thing], [B] on the right at [thing]. [A] is a head taller than [B]. [States: outfit, wounds, what each holds].
Shot 1 (0-6s) [wide shot, slow push in]: [what happens, in order].
Hard cut.
Shot 2 (6-13s) [medium close-up on A, over B's shoulder]: [behaviour]. [A], [how], says: "[line]"
Hard cut.
Shot 3 (13-20s) [close-up on B]: [behaviour, the reaction]. [B], [how], says: "[line]"
Ending: [where everyone is and what the frame shows at the last second].
Sound: spoken lines in [language], only as written, with matching mouth movement; characters who are not speaking keep their mouths closed. [Ambience]. [Effects tied to actions]. 
Music: [the scene's Music bed line, word for word]. [Optional music moment for this clip].
Avoid: subtitles, on-screen text, watermark, extra people, changes to faces or outfits.
```

Guidelines:
- Seconds in whole numbers with no gaps, adding up to the clip length.
- Put the shot type and camera move in brackets after the shot label.
- Describe actions one after another, never as happening at once.
- Say what is wanted. Keep "Avoid" for the few things that negatives help with: subtitles, text, music, extra people.
- State relative heights and left/right positions in words; the model does not infer them reliably.
- One clip, one idea. If the prompt is fighting itself, split the clip.
- For a **Continue** clip, attach the previous clip as Video 1 and its `_end` frame as Image 1, and start the References line with: "Video 1 is the previous clip. Continue the scene from its last moment: same place, light, camera style, people and positions, and carry its motion on smoothly. Do not repeat what happens in Video 1. Image 1 is its last frame and the first frame of this clip." Then describe only what happens next. If the site refuses a long Video 1, trim it to its last 10 seconds.
- For a clip made by **Extend**, drop the references and setting and write: "Extend Video 1 forward: [what happens next, shots with seconds counted from the start of the new part]", then the Sound and Avoid lines.

**Check for every video:** faces and outfits hold from first to last frame; the right person speaks each line and the words are right; the music bed is there, same style as the last clip and low under words; no subtitles; action happens in the planned order; the ending matches the planned end state; hands and limbs are correct; nothing jumps across the screen direction.

## 7. Camera language

Choose each shot for what the viewer should feel, and name it plainly. For a rare term, add a short explanation in the prompt ("rack focus: the focus shifts from the cup to her face").

**Shot sizes**
| Shot | Shows | Use for |
|---|---|---|
| Extreme wide | The land, tiny figures | Scale, loneliness, arrival |
| Wide | Whole bodies and the place | Geography, start of a scene or fight |
| Medium | Waist up | Conversation, gesture |
| Medium close-up | Chest up | Most dialogue |
| Close-up | The face | Decision, realisation, the turn |
| Extreme close-up | Eyes, a hand, an object | The detail that matters |
| Over the shoulder | One person past another | Two people linked or opposed |
| Point of view | What a character sees | Putting the viewer in their place |
| Insert | An object or small action | A clue, a setup |

**Angles:** eye level (neutral), low angle (power, threat), high angle (weakness, being watched), overhead (fate, pattern), tilted frame (unease; use rarely).

**Moves:** still camera (weight, calm), slow push in (growing importance), pull back (reveal, isolation), pan and tilt (following a look), tracking or follow (travelling with someone), orbit (a moment of awe or decision), crane up or down (opening or closing a scene), handheld (urgency, fear), dolly zoom (the world shifting; once per movie at most).

**Rules that keep scenes readable**
- **Establish, then go closer.** Open a scene wide enough to show where everyone is.
- **Stay on one side.** Imagine a line between two characters and keep the camera on one side of it, so each stays on their side of the screen. Cross it only on purpose.
- **Match eyelines.** If A looks right toward B, B looks left toward A.
- **Keep direction of travel.** Someone moving left to right keeps moving left to right until a shot shows them turn.
- **Closer means more important.** Save the closest framing for the turn of the scene.
- **Motivate movement.** Move the camera because someone moves, looks or realises something, not for decoration.
- **A still camera is a choice.** Quiet scenes often play best with almost no movement.

**Camera side and screen positions** (Ayman, 2026-12-13): before writing any shot, use the `cinematic-spatial-continuity` skill. One scene map per scene in `scene-ledgers/`, run its checker for each camera, and put only the short result in the prompt (camera side, who is screen-left/right, who is nearer, facing). Screen-left/right comes from the camera, never copied from the last shot. After each clip, check its frames against the map.

**One step at a time** (Ayman, 2026-12-13): give one prompt, wait until Ayman says it is made, check it, then write the next. Order per clip: start frame (only on a Cut) -> check -> video -> check first, middle and last frames -> next clip. On a Continue, save the last frame as `_end` and use it as the next start frame. Write each new prompt from what the last clip really shows, and report any drift before writing it.

**Character references in every prompt** (Ayman, 2026-12-13): every named character who appears in a start frame or clip gets three @Elements: base sheet (`_a`), face and turnaround sheet (`_turnsheet`), in that order. Face = the `_face` picture in image prompts, the `_a_expr` expressions clip in video prompts, one character after another. The References line names each one in a few words. Characters with no turnsheet yet (see cast.md) get sheet + face only. Groups get their group sheet.

**Sound bed and sound carry-over** (Ayman, 2026-12-13): each scene card has one Sound bed line (the steady background: wind, room tone, crowd murmur, distant machines). Paste it word for word into every clip's Sound line in that scene, then add only that clip's own sounds. When checking a clip, also pull its sound: check the spoken words with speech-to-text, loudness, and that the music matches the Music bed and stays low under words, and write sound items in "Carries over" (for example the train is heard, so it stays faint). Ayman's ear judges the feel. The edit plan lays one quiet continuous ambience track under each scene to hide jumps at the cuts.

## 8. Light and colour

- Name the source, its direction and its colour in every prompt (window light from the left, cold blue; firelight from below, orange).
- Keep the source consistent within a scene and with the location image.
- Use the chapter's colours from the colour plan in the bible.
- Light the face that matters. Silhouette and shadow hide a face on purpose: use them for threat, secrecy or grief.
- Change the light when the story turns (a door opens, a fire dies, clouds cover the sun).

## 9. Dialogue in prompts

- Write the speaker, then how they say it, then the line: `Mira, barely above a whisper, says: "You came back."`
- Put the manner before the line. Do not repeat words from the line afterwards or attach notes to single words; that tends to produce subtitles.
- Complete sentences, each on its own shot or clearly in sequence.
- State the language once, in the Sound line.
- Attach each speaker's voice sample (`ash_ch01_sena_voice`) and name it in References.
- A voice heard from off screen: `Mira (off screen) says: "..."`.
- If the model turns quotes into subtitles on the user's site, try the brace form used in the official guide: `Mira says: {You came back.}` Record which works in the bible.

## 10. Sound

Sound goes last in the prompt.
- **Voices:** as written, in the set language.
- **Ambience:** the bed of the place (wind, rain on a roof, a distant market).
- **Effects:** name each source and tie it to an action (boots on wet stone, a blade leaving its sheath).
- **Silence** is a choice; ask for near-silence when a moment needs it.
- **Clothes: keep it light** (Ayman, 2026-12-13). Do not paste full clothing descriptions. In each prompt, name only the 2-3 clothing details that matter in that shot (for example the poncho hem flapping, the scarf pulled up, the hat brim shading the eyes). `cast.md` has clothes notes per character to pick these from.
- **Music in clips** (Ayman, 2026-12-13, replaces "no music"): each scene card has a Music bed line: style, 2-3 instruments, tempo and mood, "kept low under the voices and sounds, no vocals". One "Music bed" line per scene, pasted word for word into every clip of the scene, so the style, instruments and tempo stay the same from clip to clip. Each clip may add one short music moment of its own (builds, drops out, hits on the blast). Music stays low under voices and effects, no singing or vocals. Put it on its own "Music:" line after the Sound line. Do not write "no music" in Avoid.

## 11. Continuity record

After each clip in the chapter file, write a **Carries over** line and use it when writing the next clip:
- each character's state (outfit, wounds, dirt, what they hold)
- where each ends up (left, right, standing, on the ground)
- time of day, weather, light
- changes to the place (door broken, lamp out)
- screen direction of any movement

Damage never heals between clips unless the story shows it. When a state changes for good, update `cast.md` or `world.md`.

At the end of every scene, copy the lasting changes into the **How things stand now** table in `movie-bible.md`. Chapter files hold the clip-by-clip record; that table holds the state of the whole movie, so the next scene or chapter (often in another thread) starts right. Read it before every pre-flight check.

## 12. Summary clips

For time passing or distance covered (see story craft, section 5): three to five short shots in one clip, each a different place or moment, joined by hard cuts, with no dialogue or one overheard line. Start from references only. Keep the character's sheet attached so they stay the same across the shots.

## 13. Worked example

An invented scene, to show the level of detail. Scene: a daughter returns to her father's forge after years away. Purpose: he will not forgive her yet. 16 seconds, one clip.

**Clip 02-03-01, start frame**
Save as: `ash_clip_02-03-01_start`.
Model: Seedream 5.5, 16:9, 2k.
Attach (in this order): 1. ash_loc02_forge (the forge). 2. ash_ch01_sena_b (Sena, travel cloak). 3. ash_ch03_orrin_a (Orrin). 4. ash_style (art style only). If Elements work on your site: pick @ash_loc02_forge, @ash_ch01_sena_b, @ash_ch03_orrin_a, @ash_style instead.
```text
Image 1 (ash_loc02_forge) is the location, an old village forge. Image 2 (ash_ch01_sena_b) is Sena (character sheet). Image 3 (ash_ch03_orrin_a) is Orrin (character sheet). Image 4 (ash_style) sets the art style only. Create one film frame in exactly the art style of Image 4: Clean ink lines, flat cel shading with one shadow tone, muted earth palette of rust, ochre and slate, soft paper grain, slightly long proportions, painted backgrounds with simple shapes. Widescreen hand-drawn film frame, everything in sharp focus, gentle contrast, no film grain, no lens effects. Orange firelight in this scene. Wide shot at eye level, camera just inside the doorway looking toward the anvil. Orrin, a broad grey-bearded smith in a leather apron, stands at the anvil on the right with his back half turned, hammer raised. Sena, a lean young woman in a dusty grey travel cloak with a short sword at her hip, stands in the doorway on the left, one hand on the frame, rain behind her. Light from the forge fire on the right, orange, with cold grey daylight from the door on the left. Keep each character's face, hair, outfit and relative height exactly as in their sheet, and the place exactly as in Image 1. A single frame, not a sheet, no panels, no text, no watermark.
```
Check: Sena left, Orrin right; Orrin a head taller; cloak and apron as in the sheets; fire on the right.

**Clip 02-03-01, video**
Save as: `ash_clip_02-03-01`. Comes after: `ash_clip_02-02-04`.
Model: Seedance 2.5, 16:9, 16 seconds, 480p draft then 1080p, audio on.
Attach (in this order): 1. first frame `ash_clip_02-03-01_start`. 2. `ash_ch01_sena_b`. 3. `ash_ch03_orrin_a`. Audio: 1. `ash_ch01_sena_voice`. 2. `ash_ch03_orrin_voice`. If Elements work on your site: pick @ash_ch01_sena_b and @ash_ch03_orrin_a instead of uploading 2 and 3.
```text
Style: Clean ink lines, flat cel shading with one shadow tone, muted earth palette of rust, ochre and slate, soft paper grain, slightly long proportions, painted backgrounds with simple shapes. Widescreen hand-drawn film frame, everything in sharp focus, gentle contrast, no film grain, no lens effects. Orange firelight; quiet, heavy mood.
References: Image 1 is the first frame. Image 2 (ash_ch01_sena_b) is Sena: keep the face, hair, outfit and height exactly. Image 3 (ash_ch03_orrin_a) is Orrin: keep the face, hair, outfit and height exactly. Audio 1 is Sena's voice. Audio 2 is Orrin's voice.
Setting: an old village forge, late afternoon, rain outside, light from the forge fire on the right and grey daylight from the door on the left.
Positions: Sena stands in the doorway on the left. Orrin stands at the anvil on the right, a head taller than her, hammer in his right hand.
Shot 1 (0-5s) [wide shot, still camera]: Orrin brings the hammer down once on the glowing iron, sparks jump. He notices the light change at the door and stops with the hammer low. He does not turn around.
Hard cut.
Shot 2 (5-10s) [medium close-up on Sena, slow push in]: Rain drips from her hood. She starts to step forward, then stays where she is. Sena, quietly, says: "You kept the fire going."
Hard cut.
Shot 3 (10-16s) [close-up on Orrin from the side, still camera]: His jaw tightens. He looks at the iron, not at her. Orrin, flat and tired, says: "Someone had to." He sets the hammer down on the anvil and keeps his hand on it.
Ending: Orrin in close-up, eyes down, hand resting on the hammer, firelight on his face.
Sound: spoken lines in English, only as written, with matching mouth movement; characters who are not speaking keep their mouths closed. Steady rain outside, the low roar of the forge fire, one hammer strike on iron in shot 1, the hammer set down on metal in shot 3. Music: [the scene's Music bed line].
Avoid: subtitles, on-screen text, watermark, extra people, changes to faces or outfits.
```
Check: one strike only; Sena speaks first; Orrin never turns to face her; music bed low and steady; Sena stays on the left.

Carries over: Sena in state B, wet, in the doorway on the left. Orrin at the anvil on the right, hammer down. Rain continues, fire lit.

Notice what the example does: the feeling (he has not forgiven her) is never stated. It is in what he will not do.

## 14. What the pilot must settle

The format above follows the model maker's guide and Higgsfield's guide, and has not been proven on the user's account. Use the pilot scene to answer these, and record the answers under "Lessons learned" in the bible:
- Do quotes or braces give clean speech without subtitles?
- Do faces and outfits hold across a 30-second clip, or should the ceiling be lower?
- Do shot labels with seconds give real cuts?
- Does the music bed stay the same style from clip to clip?
- Do `@` Element names work in Seedream 5.5 and Seedance 2.5 prompts on the user's site? Higgsfield's list says no (December 2026), so test it once in the pilot: if yes, set Attach method to `elements` in the bible; if no, keep `upload`. Also note how the site names uploads (Image 1 or @Image1).
- Does the voice file from the expressions clip hold each voice? Is the saved Higgsfield voice needed?
- Does a last frame carried into the next clip keep its quality?
- Is a Seedream 5.0 Pro start frame (unlimited plan) good enough next to Seedream 5.5? See the pilot's image model test in `SKILL.md`.
