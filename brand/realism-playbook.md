# Realism playbook — prompts that don't look AI

The standard every Luna Upcycles image and clip is written to. The goal is
footage a viewer believes was filmed on a phone in a real garden.

## 1. What gives AI away (and the fix)

| Tell | Why it happens | Fix in the prompt |
|---|---|---|
| Plastic, airbrushed skin | model defaults to "beauty" | *realistic skin with visible pores, light freckles, stray flyaway hairs* |
| Everything spotless and new | nothing says it was used | name the wear: *concrete dust on jeans, paint drips, chipped edges, scuffed bucket* |
| Orange "golden hour" glow, oversaturated | words like *golden hour, cinematic, stunning* | *late-afternoon sun from camera left, true-to-life colors, no color grading* |
| Perfect symmetrical studio composition | no camera described | *real smartphone photo, chest height, about 2 m away, slightly off-centre* |
| Lawn like a carpet, flowers too perfect | idealised garden | *slightly uneven lawn with clover and a few fallen leaves, fence with peeling paint* |
| Floaty, weightless motion | vague verbs | force + weight: *scoops heavy wet concrete, it slumps and sticks, firm tugs* |
| Slow-motion feel | "slowly", "cinematic" | *real-time speed, steady natural pace, natural motion blur* |
| Objects morph or appear | too many actions, no end frame | one action per clip, **start + end frame** |
| Surprise music, voices, captions | not excluded | *No music, no voices, no on-screen text* |
| Over-sharp, noiseless frames | model output is too clean | *slight sensor noise*; plus light grain added in the edit |

**Never write:** cinematic, masterpiece, 8K, ultra-detailed, stunning,
beautiful, perfect, epic, hyper-realistic. They push the glossy AI look.

## 2. Image recipe (Nano Banana 2)

Order matters — camera first, so the model "shoots" the scene instead of
illustrating it:

```
[CAPTURE]  Real smartphone photo, vertical, shot on an iPhone at <height> from <distance>, slightly off-centre handheld framing.
[SUBJECT + STATE]  @Luna <pose> <what she's doing>. <the object, with real size in cm/m, material, and signs of handmade work>.
[SETTING]  Her garden: slightly uneven lawn with clover and a few fallen leaves, weathered white picket fence with peeling paint, lavender bushes.
[LIGHT]  Late-afternoon sun from camera left, soft natural shadows falling to the right, true-to-life colors, no color grading.
[TEXTURE]  Realistic skin with visible pores, light freckles and stray flyaway hairs; <dust / drips / scuffs on the specific things>.
[LOOK]  Natural phone camera look with slight sensor noise and mild lens distortion at the edges.
[EXCLUDE]  No text, no watermark.
```

**Editing an image** — always this opening, then **one** change:

```
Keep everything exactly the same — same camera angle, framing, light, colors, Luna's face and every other object — and change only this: <one change>.
```

Two changes at once is where shapes drift. Big change → two edits.

**Never edit an edit more than once.** Every re-edit re-renders the whole
picture and adds sharpening: by the 4th generation (003 mushroom, 2026-09-15)
the frames were crunchy HDR with glow and sparkles — obviously AI. Make each
stage image **directly from the hero** (describe the whole target state in
one edit), and at most one more edit on top for a pose. Add to the lock
sentence: *"keep the natural smartphone-photo look of the original exactly:
same softness, grain and color, no extra sharpening, no HDR, no glow, no
sparkles."*

## 3. Video recipe (Veo 3.1 Fast, Frames with start + end)

```
[CAPTURE]  Vertical smartphone video <on a tripod, fixed framing | the camera glides smoothly and steadily …>, real-time speed, one continuous shot.
[ACTION]  <who> <one physical action with force and weight verbs>, <what the material does>, <how it ends — matching the end frame>.
[STABILITY]  <the things that must not change>, e.g. "The dome stays exactly the same shape and size."
[LOOK]  Natural motion blur on fast movements, true-to-life colors, no color grading, late-afternoon sun from camera left.
[AUDIO]  SFX: <2–3 specific sounds>. Ambient: birds, light breeze.
[EXCLUDE]  No music, no voices, no on-screen text. (Moving shots add: No camera equipment in the frame.)
```

- **Tripod** for build steps — it's how real DIY creators film, and a still
  camera hides small glitches. The only moving shot is the **ending**: a smooth
  steady camera move through the place. **Never handheld shake.**
- **Never name camera gear in a video prompt** (gimbal, stabiliser, rig, phone on a stick): Veo shows it in the shot (019 C8, 2026-11-14). Describe only how the view moves: "the camera glides smoothly …".
- Describe **the end state** in the action so it agrees with the end frame.
- Keep the prompt under ~120 words. Longer prompts get ignored in places.
- Download **1080p**.
- If the budget allows, spend **Veo 3.1 Quality (100 credits)** on the payoff
  shot only — it's the one people rewatch.

## 4. Check before spending credits

**Image**
- [ ] Hands: five fingers, gloves on both hands, tools held properly
- [ ] Object size makes sense next to Luna
- [ ] Contact shadows under the object and her knees (no floating)
- [ ] Light comes from the same side as the previous image
- [ ] No garbled text or extra logos
- [ ] It matches the image it was edited from (shape, colour, position)

**Video** (Claude checks frame grids)
- [ ] Nothing appears, vanishes or duplicates
- [ ] Faces, hands and objects keep their shape
- [ ] Motion has weight; nothing floats
- [ ] Ends close to the end frame
- [ ] No voice or music in the audio

## 5. In the edit (Claude)

- Light moving grain (`"grain": 3` in `edit.json`) — takes the clean AI sheen off
- 1–2 s shots, cut before any glitch
- **No music**: keep Flow's own sound (cuts, taps, pours, birds) as generated; loudness to −14 LUFS

## 6. Quality: settings that decide sharpness (2026-11-12)

**At generation (this is where most quality is won or lost):**
- **Anchors** (H-hero, B-hero, Pn-H, Pn-B): **Nano Banana Pro**, downloaded at the **largest size offered (2K)**. Stage edits can stay on Nano Banana 2.
- **Video resolution depends on the Flow plan (checked 2026-12-10).** On the **free plan every clip downloads at 720p** and every image at 1K (768×1376), whatever the composer says. That is why 030's clips all arrived at 720p. **1080p clips and 2K images need Google AI Pro**: then switch on "Download videos in 1080p" and "Download images in 2K" in the Flow Connector's Setup tab, with the Flow window maximised (a narrow window falls back to 720p/1K). On free, `assemble.py` upscales 720p with Lanczos and a light sharpen. A real AI upscale (for example Real-ESRGAN) is the only free way to add detail.
- **Veo 3.1 Quality** for the reveal/ending clip and any close-up of the finished piece; **Veo 3.1 Fast** for build steps.
- **Camera language:** 2–3 macro insert close-ups per project (focus pull, shallow depth of field) and a **moving ending** (glide, pull-back, orbit), never a locked last shot (luna-plan §2d).
- **Framing for detail:** AI video loses fine detail in wide shots. Keep the subject large: medium shots for build steps, close-ups for the material moments (pours, textures, glow), at most one wide establishing shot.
- Simple motion keeps detail: one action, steady tripod, no fast whip pans.

**In the edit (`tools/assemble.py` does this automatically):**
- Keep **24 fps** (Veo's native rate); never convert to 30.
- Near-lossless intermediates (CRF 12); one final high-quality encode: H.264 High, CRF 16, preset slow, tune film, about 12–20 Mbps, AAC 256k.
- Lanczos scaling with a light sharpen when a clip is below 1080p.
- **No watermark step.** Clips and images downloaded from Flow have no visible watermark (checked 2026-11-12), so they're used exactly as downloaded. Never crop (it zooms 13.5% and loses detail), patch or delogo them.
- Grain at most 2–3: YouTube's encoder turns heavy noise into blocks.

**Upload:** 1080×1920 H.264 MP4 straight from `output/`. Never upload a re-downloaded or screen-recorded copy.

## 7. Luna looks the same in every frame (2026-12-10)

Luna drifts when a frame is made from the previous frame only: each edit copies the last face a little wrong, so after 6–8 edits she is a different woman. Every plan from 032 on follows these rules:
- **Every frame that shows Luna's face or body attaches `brand/luna-sheet.png`** (`luna` in the Refs line, e.g. `S2-start:S1-end,luna`), edits included, not only the anchors. Close-up hands-only frames and macros don't need it.
- **Every such prompt ends with the identity line:** "Luna's face, freckles, curly ponytail, skin tone and outfit match the attached character sheet exactly."
- **Nano Banana Pro for every frame where her face is large** (heroes, anchors, any medium shot facing the camera). Nano Banana 2 only for hands, close-ups and object-only edits.
- **The logic check compares her face** (a zoom crop) with the sheet on every frame before the user sees the set. A frame whose face has drifted is remade from the sheet, not edited again.
- **In clips**, Veo keeps the face from the start frame for about 6 s and then drifts (and looks at the camera), so trims stay inside the first 6 s.
