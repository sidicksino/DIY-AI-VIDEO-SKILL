# 033 — make the clips in Flow by hand

**Video:** I Turned an Old Tyre Into a Luxury Aquarium 🐠

Claude makes and reviews the frames first (14 images). When Claude says they're approved, make these 9 clips.

**Settings for every clip:** Video → **Frames** · **Veo 3.1 Fast** (use **Veo 3.1 Quality** for **C7** if the budget allows) · **9:16** · **x1** · 8 s. **Resolution:** on the free plan Flow gives 720p whatever you pick. If you move to Google AI Pro, switch on "Download videos in 1080p" in the Flow Connector's Setup tab and keep the Flow window maximised.
Pick **Start** and **End** from this project's `frames/*.png`. Clips marked *start frame only*: leave End empty. Save as **`clips/raw/<clip>.mp4`** (or leave them in Downloads), then tell Claude "clips ready".

---

### C1 — cutting the fill hole
**Start:** `S1-start` · **End:** `S1-end` · save as **`clips/raw/C1.mp4`**
```
CAPTURE: Vertical smartphone video on a tripod at chest height, fixed framing, real-time speed, one continuous shot.
ACTION: The hole saw whines down through the top of the tread, black shavings flying; a round rubber plug drops out onto the cloth and Luna lifts the drill away.
STABILITY: The tyre stays upright, the same size and in the same spot; nothing else moves.
LOOK: Natural motion blur on the shavings, true-to-life colors, no color grading, afternoon sun from the left.
AUDIO: SFX: drill whine, rubber grinding, plug thud. Ambient: birds.
EXCLUDE: No music, no voices, no on-screen text.
```
---

### In1-drill — macro: saw in the rubber
**Start:** `In1-drill` · **End:** *(leave empty)* · save as **`clips/raw/In1-drill.mp4`**
```
CAPTURE: Vertical smartphone macro close-up on a tripod, camera still, shallow depth of field, real-time speed, one continuous shot.
ACTION: The spinning hole saw sinks into the black rubber, shavings spraying out round it.
STABILITY: Nothing else moves in. No zoom, no shake.
LOOK: True-to-life colors, no color grading.
AUDIO: SFX: close drill whine, rubber grinding.
EXCLUDE: No music, no voices, no on-screen text.
```
---

### C2 — running the silicone round the opening
**Start:** `S2-start` · **End:** `S2-end` · save as **`clips/raw/C2.mp4`**
```
CAPTURE: Vertical smartphone video on a tripod from a high angle looking down at the flat tyre, fixed framing, real-time speed, one continuous shot.
ACTION: Luna squeezes the caulking gun and runs a neat bead of clear silicone all the way round the rim of the centre opening, then lowers the gun.
STABILITY: The tyre keeps its size and spot; the bead stays on the rim.
LOOK: True-to-life colors, no color grading, afternoon sun.
AUDIO: SFX: caulking gun clicks, soft squeeze. Ambient: birds.
EXCLUDE: No music, no voices, no on-screen text.
```
---

### C3 — pressing the glass in
**Start:** `S3-start` · **End:** `S3-end` · save as **`clips/raw/C3.mp4`**
```
CAPTURE: Vertical smartphone video on a tripod from a high angle, fixed framing, real-time speed, one continuous shot.
ACTION: Luna lowers the round glass disc onto the silicone ring and presses its edge down all round with both palms until it sits flat, a little silicone squeezing out.
STABILITY: The tyre and the glass keep their size and shape; the glass stays clear.
LOOK: True-to-life colors, no color grading, reflections of the sky on the glass.
AUDIO: SFX: soft glass press, faint squelch. Ambient: birds.
EXCLUDE: No music, no voices, no on-screen text.
```
---

### C4 — standing it in the brass cradle (middle reveal)
**Start:** `S4-start` · **End:** `S4-end` · save as **`clips/raw/C4.mp4`**
```
CAPTURE: Vertical smartphone video on a tripod at chest height, fixed framing, real-time speed, one continuous shot.
ACTION: Luna lowers the glazed tyre into the brushed-brass cradle; it settles upright with a soft thud and the hedge shows clearly through both round windows; she rests her hand on the tread.
STABILITY: The tyre and the cradle keep their size and shape; the glass stays in place and clear.
LOOK: True-to-life colors, no color grading, afternoon sun from the left.
AUDIO: SFX: rubber settling into metal, soft thud. Ambient: birds.
EXCLUDE: No music, no voices, no on-screen text.
```
---

### C5 — filling it with the hose
**Start:** `S5-start` · **End:** `S5-end` · save as **`clips/raw/C5.mp4`**
```
CAPTURE: Vertical smartphone video on a tripod at chest height, fixed framing, real-time speed, one continuous shot.
ACTION: Water gushes from the hose into the fill hole and rises steadily behind the round glass, swirling with bubbles, until the tank is full.
STABILITY: The tank, the cradle and the hose stay in the same place; the water stays inside the tank.
LOOK: True-to-life colors, no color grading, afternoon sun.
AUDIO: SFX: hose water gushing, filling glug. Ambient: birds.
EXCLUDE: No music, no voices, no on-screen text.
```
---

### In2-water — macro: water rising behind the glass
**Start:** `In2-water` · **End:** *(leave empty)* · save as **`clips/raw/In2-water.mp4`**
```
CAPTURE: Vertical smartphone macro close-up on a tripod, camera still, shallow depth of field, real-time speed, one continuous shot.
ACTION: Clear water rises up behind the glass, swirling with bubbles, catching the light.
STABILITY: The glass and the brass ring stay still. No zoom, no shake.
LOOK: True-to-life colors, no color grading.
AUDIO: SFX: water filling and bubbling.
EXCLUDE: No music, no voices, no on-screen text.
```
---

### C6 — living room: feeding the fish
**Start:** `H-feed` · **End:** *(leave empty)* · save as **`clips/raw/C6.mp4`**
```
CAPTURE: Vertical smartphone video on a tripod at seat height, fixed framing, real-time speed, one continuous shot.
ACTION: Luna sprinkles a pinch of food into the fill hole and the neon tetras rise in a glowing shoal toward the top, the angelfish gliding after them; she smiles and puts the brass cap back.
STABILITY: The aquarium, the sofa and the room stay still and the same; the fish stay inside the tank.
LOOK: Warm recessed light and soft daylight, the tank glowing gently, true-to-life colors, no color grading.
AUDIO: SFX: soft water plink, faint aquarium bubbling. Ambient: quiet room.
EXCLUDE: No music, no voices, no on-screen text.
```
---

### C7 — ending: slow arc round the aquarium (Veo 3.1 Quality if budget allows)
**Start:** `H-hero` · **End:** *(leave empty)* · save as **`clips/raw/C7.mp4`**
```
CAPTURE: Vertical smartphone video, the camera moves smoothly in a slow arc round the aquarium at seat height, real-time speed, one continuous shot.
ACTION: The camera circles slowly round the glowing tank, the shoal of neon tetras turning together behind the glass; Luna, on the sofa beside it, watches the fish and smiles.
STABILITY: The aquarium, the fish shoal, the sofa and Luna stay the same; nothing appears or vanishes. Smooth and steady, no shake, no zoom.
LOOK: Warm recessed light and soft daylight, the tank glowing gently, true-to-life colors, no color grading.
AUDIO: SFX: faint aquarium bubbling. Ambient: quiet room.
EXCLUDE: No music, no voices, no on-screen text. No camera equipment in the frame.
```
---
