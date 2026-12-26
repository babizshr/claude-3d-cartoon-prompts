# Make a 3D cartoon with Claude: all the prompts

These are the prompts behind our 64-second robot wedding cartoon. We sent them to Claude Code with Claude Opus 5.6, and Claude wrote all the code with Three.js. We didn't use Blender or AI video, and nobody edited the code by hand.

Video: https://youtu.be/o0YM6pLqlC0

The prompts are word for word, except for the parts in [SQUARE BRACKETS], which replace our own folders and a name.

## What you need

- Claude Code, which comes with the paid Claude plans
- Google Chrome, Node.js and ffmpeg
- `three` and `puppeteer-core`, which Claude can install for you
- Python with numpy, for the sound prompts
- Your own sound effects, or change the sound prompts so that Claude makes every sound in code

You don't need a graphics card. Ours was made on 4 processor cores without one.

## How to use them for your own story

1. Create an empty folder and open Claude Code in it.
2. Start with prompt 1. Change the story table and the characters, and keep the rest.
3. Prompt 1 mentions reference videos in `ref/`. Put your own reference pictures there or delete that paragraph.
4. Look at the stills and write your own notes. Prompts 2, 3, 6 and 8 are notes on our pictures, so use them to see how to write yours.
5. When the short version works, go on to the longer film with prompts 4 to 8.

## What it took

| | Length | Prompts | Claude working | Rendering |
|---|---|---|---|---|
| First version | 13 s, 1280x720 | 3 | 53 min | 31.5 min |
| Full film | 64 s, 1920x1080 | 5 more | about 2 h 45 min | 2 h 32 min |

## Part 1: the 13-second version

One conversation, three prompts.

### Prompt 1: build the film

````markdown
# Prompt 1: build the film and show me stills

Make a 13-second 3D cartoon that looks like a shot from an animated feature film. Three.js only: no Blender, no AI images or video, no downloaded models or textures. Everything is geometry, shaders and canvas textures you write.

Work in this folder: [YOUR PROJECT FOLDER]/ (code in app/, `three` and `puppeteer-core` are installed there, Chrome is [YOUR CHROME]). Two reference videos are in ref/ as stills (`*-sheet.jpg`) with transcripts. Look at them for the quality bar only. Copy nothing from them: no characters, no ink-line toon style.

## Story
A tiny robot wedding is being held on somebody's desk at golden hour. A baby robot appears. Then a person switches it all off. It is funny first, then a small lump in the throat.

| Time | Shot | What happens |
|---|---|---|
| 0.0-2.6 | Close, low, slow push-in | **Frame 0 is the most surprising picture:** a tiny robot has just burst out of the top of the wedding cake, arms up, thrilled, icing and confetti hanging in the air. Bride left, groom right, both leaning back in total shock. They look at the baby, then at each other. |
| 2.6-5.6 | Wide, slow arc | We see where we are: a wedding on a desk, with a flower arch, fairy lights, an aisle, small robot guests hopping with joy, and huge desk things behind (mug, books, lamp, window with low sun). The baby jumps from the cake, the parents catch it, a three-way hug. |
| 5.6-8.6 | Low angle from behind the family, tilting up | A shadow slides over them. The guests freeze. A giant hand comes down out of the light, one finger out, heading for a chunky red power switch beside the stage. |
| 8.6-10.4 | Close on the three faces | They look up. The parents pull the baby in and close their arms around it. The baby gives the hand a tiny, friendly wave. |
| 10.4-11.4 | Close on the switch | The finger presses. Clunk. |
| 11.4-13.0 | Same framing as the close-up of the family | The lights die in sequence: window glow, fairy lights, lamp. Darkness, with only three pairs of glowing eyes. The parents' eyes go out. The baby's stay on, blink twice, look at the camera. Cut to black on the last frame. |

## Characters (original; must not resemble any known film robot)
- **Bride:** a bell-shaped body in warm coral enamel, like a small hand bell that is also a dress. Sheer veil with a scalloped edge that moves, a crown of tiny flowers, thin bendy arms with mitten hands.
- **Groom:** a stout, soft-cornered body in deep teal enamel, like an old radio, with speaker slots on his chest, a cream bow tie, a small top hat worn at an angle and one springy antenna.
- **Baby:** about a third of their height, clearly theirs: a round body, coral on top fading to teal below, one oversized antenna with a glowing tip, a dab of icing on the head, very big eyes.
- **Faces carry the film.** Large eyeballs with depth: iris, pupil, clear glossy cornea, two highlights, body-coloured eyelids that close over the ball, and small brows. The mouth is a real shape that opens and changes. Do not use a black face screen, and do not make a white egg body.
- **The hand:** a cartoon hand in a periwinkle rubber lab glove with a white coat sleeve and one button. One continuous smooth surface, with a real palm, thumb, knuckle bends and wrinkles at the cuff. Build it as blended signed distance shapes turned into a mesh, so no finger looks like a capsule stuck on a ball. It must be far bigger than the robots.

## Look
- Light first. A low warm sun through the window as the key, a cool soft fill, a warm rim on every silhouette, and real contact shadows. Warm practical glow from the fairy lights and the lamp.
- Build your own studio environment map for reflections (PMREM from a small scene of softboxes). Enamel has clearcoat, metal is brushed, petals and veil let light through, wood has grain, the cake has thick soft icing.
- Rounded edges on everything, and fine detail where the camera is close: seams, small screws, stitching, sprinkles, tiny scratches.
- This machine has 4 CPU cores and no graphics card, so Chrome draws in software. Use that patience well: draw each frame several times with small offsets of the light position, the lens position and the pixel grid, and average the results. That gives truly soft shadows, natural depth of field and clean edges. Measure the cost and pick the number of samples that gives **at most 4 s per finished frame at 1280x720**.
- Filmic tone mapping, soft bloom on lights only, a light vignette. Rich colour, no grey haze and no blown-out whites.
- Layers in every shot: something soft in the foreground, the characters, a deep background. No empty floor and no empty backdrop.

## Motion
- 24 fps, 312 frames. The picture is a pure function of the frame number (seeded random only), so any frame can be drawn alone and in any order.
- Animate like an animator: anticipation, squash and stretch that keeps volume, overshoot and settle, overlapping parts (veil, antennas, hat trail behind the body), arcs, eyes move before the head, blinks. Nobody is ever frozen except when the shadow falls, and that stillness is a choice.
- Hands hold what they touch and nothing passes through anything else. The finger lands exactly on the switch and the switch moves with it.
- The camera has weight: eased moves, a very small hand-held drift. Compose so faces are large and clear of the frame edge.

## How to work
1. Structure: `app/film.html` exposing `await window.drawFrame(n, samples)`, with separate modules for look, characters, hand, set, shots. `app/render.mjs` takes `--frames a-b`, `--list 0,40,...`, `--samples`, `--workers`, `--scale`, writes numbered images, skips ones that already exist and logs seconds per frame.
2. Build a character sheet first (each character and the hand, large, in the film's lighting) and look at it. Fix what looks cheap before you build the shots.
3. Then the shots. Draw one still per story beat (at least 10, frame 0 included), open every image yourself and fix what is wrong: faces, intersections, floating objects, framing, exposure.
4. Then a motion check: small frames (480x270, 1 sample, every 2nd frame) into `build/preview.mp4` and a contact sheet of it, and fix pops, jumps and stiff parts.
5. **Stop before the full render.** Save the final stills at 1280x720 with full samples in `stills/`, put them on `build/stills-sheet.jpg`, and write `build/REPORT.md`: what you built, seconds per frame, samples used, what you still think looks weak.

Limits: finish within 30 minutes. Memory is tight, so run one Chrome with one page while building, and close it after each batch. Work in the foreground without background subagents. Do not touch files outside this folder. Never read or print tokens or keys.
````

### Prompt 2: notes on the first try

````markdown
# Prompt 2: director's notes on the stills

The characters, the faces, the colour and the ending are strong. Keep them. These notes are what separates it from a finished film. Do them in this order, 12 minutes in total, and stop before the full render again.

1. **Image quality is the biggest problem.** At full size the stills have stair-stepped, sharpened edges, blocky blurred flowers, repeated vertical ghost lines around the window and fine horizontal stripes on the desk and the wall.
   - Remove the sharpening and rebuild the picture with a smooth filter. Raise the sample size and count: up to **6 s per frame** is fine now.
   - The stripes are shadow-map error: fix the bias and the shadow camera range.
   - Don't get the far background blur from lens samples. Give the window view, the wall, the shelves and the far books their own already-soft look, and keep the lens offsets small so nothing shows double edges. Do the same for the near flowers: soft shapes, no blocks.
   - Test two pages at once on a few frames. Report which is faster in total, one worker or two.
2. **Shot 3 (5.6-8.6) needs a new camera.** From behind we lose every face and the baby, and the hand looks small. New staging: low camera in front of the stage, looking slightly up. The family is in the lower middle with their faces to us, guests on both sides, the switch in the lower right. A hard-edged shadow slides across the stage from left to right and the joy stops as it touches each one: smiles drop, hopping stops, eyes go up. Then the hand comes down from the top of the frame, huge, sleeve and button visible, filling about the upper half, pointing at the switch. The family's eyes follow it.
3. **The hand.** The finger reads as a bulging tube. Make it clearly a human hand in a rubber glove: a slimmer finger that tapers, two soft knuckle bends with fine creases instead of bulges, a flattened fingertip with a nail shape showing through the rubber, a thin glove seam, and the thumb and the curled fingers readable in the same frame. In shot 5, pull the camera back enough to see the curled fingers and all of the word POWER.
4. **The bride must read as a bride at a glance, in every shot.** Bigger flower crown visible from the front, veil falling on both sides of her face, a ruffled petal collar at the neck, a narrower waist and a wider skirt with a scalloped hem.
5. **Shot 2:** show more of the desk at the start, so it is clear how small the wedding is (whole mug, lamp, book stack), then arc in to the hug. The baby must not cover the groom's mouth, and guests should be fully in frame or clearly foreground.
6. **Shot 4:** the groom's arm goes across his own speaker and the baby's mitten touches his mouth. Move the baby down and toward the bride a little so all three mouths are clear.

When done, redraw the 12 stills at final quality into `stills/`, look at every one at full size, redraw the small motion preview for the shots you changed and check it for jumps, and update `build/REPORT.md` with the seconds per frame, the best worker count and the exact command for the full render of frames 0-311. One Chrome at a time apart from the two-page test.
````

### Prompt 3: light and sound

````markdown
# Prompt 3: match the light, then the sound

Much better. The hand, the bride and the new shot 3 work. Two last jobs, 10 minutes in total. Frames 0-205 are already rendering from a copy of the code (build/app-render), so don't change shots 1 to 3 and don't stop that render. Draw as few test frames as you can: the machine is busy.

1. **Light continuity.** Shot 3 ends in the hand's shadow, but shots 4 and 5 (frames 206-272) open in full golden light. Put the family in shade in both: about half the key light, a cooler fill, the warm rim and the fairy lights kept, and a soft moving shadow edge across the scene. Faces must stay easy to read and the eyes bright. Draw frames 206, 240, 262 and 274, look at them, and check that the lights going out in shot 6 still start from the same level. When it is right, write `build/SHADE_DONE`.
2. **Sound.** Write `app/sound.py` (numpy, ffmpeg for decoding; use [YOUR PYTHON]) that builds `build/mix.wav`, exactly 13.0 s, 48 kHz stereo.
   - Read the real event times out of `shots.js` and place every sound on the frame where the thing happens.
   - Effects come from [YOUR SOUND EFFECTS FOLDER] (read its README first: one file is silent, one is very loud). Layer and pitch them: cake burst, confetti, jump, catch, guests hopping, the hand's slow rush of air, finger on rubber, a heavy clunk, one small click per light that dies, two tiny eye-blink ticks.
   - Synthesise the music in code: a small music box playing the opening of Wagner's "Bridal Chorus" (public domain), warm and slightly out of tune. When the shadow touches the family it slows down and drops in pitch, like a toy running out of battery, and one last note hangs. After the clunk there is silence and a low room tone, then one soft high note when the baby looks at the camera.
   - Small robot voices, also synthesised: a gasp for the parents, a happy chirp for the baby, a tiny questioning "hello?" chirp with the wave.
   - Mix to about -16 LUFS, true peak under -1.5 dB. Check the timing against the events in numbers and write the cue list to `build/cues.md`.

Do not start the full render and do not render video. Finish with a short report.
````

## Part 2: the 64-second film

A new conversation that starts from the code of the first version. Inside the prompts the numbering starts at 1 again. `ref/` holds three finished stills, a contact sheet and the report of the first version.

### Prompt 4: the office, work clothes and a sharper picture

````markdown
# Prompt 1: a second place, work clothes, sharper picture

We made a 13-second 3D cartoon in code: a tiny robot wedding on a desk, and a hand that switches it off. Now it becomes a full film of about 65 seconds. The code is in `app/` (Three.js, everything drawn by code). Look at `ref/` first: three finished stills, a contact sheet of the old film and your old report. Keep the robots' faces, the enamel, the hand and the golden wedding light. They work.

This prompt is only about the building blocks. The story comes in the next one.

## 1. Sharper picture
The old film was 1280x720, averaged from 3 smaller drawings, and thin things had stair-steps. The new film is **1920x1080**. Find the best mix of sample size and sample count for at most **11 s per finished frame when two pages draw at the same time**, on this machine with 4 cores and no graphics card. Edges must be crisp at full size: confetti, antennas, eyelashes, wires, eyeball outlines. No sharpening filter. Speed up what costs time but can't be seen. Show me the proof as one image: the same crop of the old frame 0 and the new one, side by side, in `build/edges.jpg`.

Also fix these, they looked cheap:
- The bride has flat vertical stripes on the shaded side of her body.
- The flowers have hard polygon corners when they are close or blurred. Give them more, softer petals.
- The veil and the arch fuse into one pale mass behind her.

## 2. A second location: the office
A tiny office where small robots work. It must look nothing like the wedding: a cool blue-green early morning, tidy, boring and a bit too neat, with a single warm spot at each desk.
- It is built from things a person would have in a drawer: matchbox desks in straight rows, spools as stools, paper-clip lamps, postage-stamp posters (abstract shapes, no words or logos), a wristwatch as the wall clock, a ruler as the floor edge.
- Each desk has a chunky little terminal with a glowing screen (moving dots and bars, no readable text), a keyboard of three big buttons and a paper tape that comes out as they type.
- The wedding guests are the coworkers. About 12 of them sit at the desks. The groom's desk and the bride's desk are neighbours with a gap between them, wide enough for two hands to meet.
- Put it in its own module and its own scene group, so the wedding set isn't drawn when we are in the office and the other way round.

## 3. Work clothes and one extra character
- Bride at work: no veil, no crown, no ruffled collar. A small bell clapper bow on her head and a pencil behind it. She must still be the same robot.
- Groom at work: no top hat, no cream bow tie. A narrow tie and a visor. The spring antenna stays, it is his heart: it will bend, tremble and curl into a heart shape later, so give it those poses.
- **The twin:** a second baby with the colours the other way round, teal on top fading to coral below, green eyes and an antenna that bends to the other side. A viewer must see at once that it is a different baby.

## How to work
- Character sheet first (bride at work, groom at work, both babies side by side), then the office. Draw, open every image yourself, and fix what looks cheap.
- `render.mjs --sheet <name>` keeps working. Add sheets `bride-work`, `groom-work`, `babies`, `office-wide`, `office-desks`.
- Save the final sheets at 1920x1080 in `stills/p1/`. Save your first version of each sheet in `stills/p1-first/` before you fix anything, also when it is ugly. We show both.
- One Chrome at a time, apart from the two-page speed test. Work in the foreground without background agents. Stay inside this folder. Never read or print tokens or keys.
- Limit: 40 minutes. End by writing `build/P1_DONE.md`: the picture settings you chose, seconds per frame, what still looks weak.
````

### Short reply during prompt 4

Claude asked how we meant the speed limit. It also asked one question about our own setup, and we left that answer out.

````markdown
Clear answer on the speed limit: I meant machine time per finished frame, so 17 s for two frames side by side = 8.5 s is fine. Stop optimising, keep the quality, and finish with P1_DONE.md.
````

### Prompt 5: the whole story

````markdown
# Prompt 2: the whole story, 25 shots

Now build the film: **64 seconds, 24 frames per second, 1536 frames, 1920x1080**. Somebody with the sound off and no text to read must understand all of it. Every shot answers one question and raises the next.

## The shots
Times are a plan. Move a cut by up to half a second if the acting needs it, but no shot is longer than 4 seconds.

| # | Time | Where | What we see |
|---|---|---|---|
| 1 | 0.0-2.0 | Wedding | **Frame 0, already at full size:** a baby robot explodes out of the cake straight at the camera. Its face fills half the height of the picture, arms wide, mouth open with joy, icing and confetti flying past the lens. The parents are at both edges, screaming. This baby is **the twin** (teal on top, green eyes). |
| 2 | 2.0-2.7 | Wedding | Rewind: everything flies backwards into the cake, fast, the baby last. The last frames whip sideways into the office. |
| 3 | 2.7-5.5 | Office | Wide, gliding along the rows. Everybody types in the same boring rhythm: click, click, ding. The wristwatch ticks. |
| 4 | 5.5-8.0 | Office | The groom at his desk, half asleep. His eyelids sink, his head drops, his forehead lands on a key, he jerks awake. |
| 5 | 8.0-10.4 | Office | The bride next to him. She types, and sneezes. Her paper tape shoots up into the air. |
| 6 | 10.4-12.8 | Office | The paper sails across the gap and lands over the groom's face. He lifts a corner with one hand and looks out from under it. |
| 7 | 12.8-15.0 | Office | Close on her. She is embarrassed, then she looks at him. Long blink. Small crooked smile. |
| 8 | 15.0-17.4 | Office | Close on him. Pupils go huge. His spring antenna trembles, shoots up straight and curls into a heart. |
| 9 | 17.4-20.0 | Office | The gap between the desks, low camera. Two mittens creep towards each other, stop, and touch. A tiny golden spark. All the screens behind them flicker from blue to pink hearts. |
| 10 | 20.0-22.2 | Office | Every coworker's head turns to them in the same instant. A beat of silence. Then all of them type again, far too fast. |
| 11 | 22.2-25.0 | Office | A folded note goes from hand to hand, desk to desk. It opens towards us: a child's drawing of the two robots, a ring and a sunset. No words. |
| 12 | 25.0-28.2 | Desk, dusk | The secret. Silhouettes against the orange window: the guests tiptoe in a line behind the books, carrying the cake over their heads. The last one trips, the cake wobbles, everyone freezes, then on they go. |
| 13 | 28.2-31.0 | Wedding | The reveal: up over the books and there it is, arch, lights, guests, the whole desk in gold. |
| 14 | 31.0-33.8 | Wedding | She comes down the tape-measure aisle towards us in veil and crown, the guests turning as she passes. |
| 15 | 33.8-36.0 | Wedding | He sees her. His hat pops up on the spring, his eyes go wet, he pulls himself together. |
| 16 | 36.0-38.4 | Wedding | Very close: his mitten slides a shiny hex nut onto hers. It fits. |
| 17 | 38.4-41.0 | Wedding | They lean in for the kiss, eyes closing. Behind them, between their faces, the cake jumps. They stop with their lips almost touching and both slide their eyes to it. |
| 18 | 41.0-42.8 | Wedding | Close on the cake. It bulges, sprinkles bounce, the icing cracks. Two eyes blink inside the crack. |
| 19 | 42.8-45.4 | Wedding | **The burst.** The baby (coral on top, our baby) shoots up and towards us, turning over once in the air. Big, close, fast, and slow for a moment at the top of the jump. |
| 20 | 45.4-48.4 | Wedding | The parents run and dive for it. The catch, a slide across the felt, and the three-way hug. Guests go wild. |
| 21 | 48.4-51.4 | Wedding | The shadow slides over them, the joy stops as it touches each one, and the hand comes down out of the light. |
| 22 | 51.4-54.4 | Wedding | The three faces look up. The parents pull the baby in. The baby gives the hand a tiny wave. The hand stops for a moment, as if it had seen it. Then it goes on. |
| 23 | 54.4-55.8 | Wedding | The finger presses POWER. Clunk. |
| 24 | 55.8-59.4 | Dark | Window, fairy lights and lamp go out one by one. Three pairs of eyes in the dark. The parents' eyes go out. The baby's stay on. It blinks, looks left, looks right, then has an idea and looks down at the switch. |
| 25 | 59.4-64.0 | Dark, then light | A tiny *tap tap tap* of feet in the dark: the eyes walk over to the switch, hop up, and jump. Click. **All the lights come back at once:** the baby stands on the red button, proud, the family wakes up behind it. Then the cake rumbles again. All of them turn to look at it. In the last half second **the twin** bursts out, straight at the camera, and the last frame is one step before frame 0, so the film loops into its own beginning. |

Shots 21 to 24 exist in the old film (its shots 3 to 6). Reuse them, but make them better: more action, the wave clear to read, the finger's landing with weight.

## What makes it feel like cinema
- A different shot size at every cut: wide, close, medium, insert. Never two similar framings in a row. Keep the screen direction: the groom is always on the right, the bride always on the left.
- Faces large. In every close-up the eyes are in the upper third and at least a tenth of the picture high.
- Acting in clear steps: see, think, react. Hold the funny moment for half a second before you cut.
- Squash, stretch, anticipation, overshoot, things that trail behind. Nobody is a statue, nobody floats, feet stay on the ground, hands touch what they hold and nothing passes through anything else.
- Three light moods that anybody can tell apart in a thumbnail: cold office, silhouettes at dusk, golden wedding. Then the dark.
- The camera moves in most shots, with weight, and motivated by what happens.

## How to work
1. Clean structure: one entry per shot (start, end, set, camera, light, acting), so I can change one shot without touching the others. The picture stays a pure function of the frame number.
2. Draw one still per shot at the moment that tells the story, at half size, and two for shots 6, 9, 11, 19, 20, 24 and 25. Save this first set untouched in `stills/p2-first/`. Then open every image and fix faces, framing, intersections, floating things, exposure.
3. Motion check: every 2nd frame at 480x270 with one sample into `build/preview.mp4` (12 fps), plus contact sheets with at least 6 frames per shot. Look at the sheets, fix pops, jumps, dead moments and anything you can't understand without knowing the plan. Keep the first motion check as `build/preview-first.mp4`.
4. Compare the last frame with frame 0. The loop must feel intended.
5. **Stop before the full render.** Save one still per shot at half size in `stills/p2/`, a sheet of all of them in `build/stills-sheet.jpg`, and write `build/P2_DONE.md`: the final cut list with frame numbers, seconds per frame, and an honest list of what is still weak.

One Chrome with one page while building. Work in the foreground without background agents. Stay inside this folder. Limit: 75 minutes.
````

### Short reply during prompt 5

Claude was waiting for permission to delete files.

````markdown
I was away while a question about an rm command was waiting, so about 25 minutes were lost: your 75 minutes start again from now. Do not use rm or anything else that needs my OK. Overwrite files or write to new folders instead.
````

### Prompt 6: director's notes

````markdown
# Prompt 3: director's notes

This is a film now. The dusk procession, the note, the paper over his face, the cake that opens its eyes and the walk through the dark are better than I hoped. Don't touch what isn't listed here. I went through the motion check frame by frame, and these are the things that still hold it back, most important first.

1. **Frame 0 must hit harder.** It is the first thing anybody sees and it is weaker than your own frame 26. Start with the twin already that big: its face at least half the height of the picture, both eyes and the mouth completely free of confetti, arms wide. The parents stay readable at the edges. The last frame of the film must still lead into it.
2. **Shot 4, his head on the key.** When he falls asleep we only see a green lump from above, and nobody will understand it. Keep his face to us: his cheek squashed on the keyboard, one eye shut, mouth pushed sideways, one key pressed down under him. Then the jerk awake.
3. **Glowing noses.** In the office close-ups the desk lamp makes a hard yellow hot spot in the middle of her face and on his chest. It looks like a lamp inside them. Turn it into a wide soft sheen at the side.
4. **Shot 9, the hands.** The two big lamps stand in front of the only thing that matters. Move them out of this shot and go closer, so the mittens are at least a quarter of the picture wide when they touch.
5. **Shot 14, the aisle.** We don't see where she walks. Lower and wider at the start: the tape measure runs towards us, guests on both sides, three on each at least, and she comes down the middle. End on her face as now.
6. **Shot 16, the ring.** The hole of the nut has to be visible, or it is just a block of brass. Show it from the front first, then slide it on.
7. **Shot 22, the wave.** This is the heart of the film and it is hidden: the baby's mitten is in front of its mother's face. Let it wave on the free side, towards the hand, with clear air behind the mitten. Then the finger stops, one full second of nothing, a tiny twitch as if it has doubts, and only then it moves on.
8. **Eyes in the dark.** The eyeballs are flat brown-grey discs. Let the whites glow softly, warm and round, so that they look like living eyes.
9. **After the lights come back** the groom stands with his back to us. Turn him and the bride to a three-quarter view with their faces visible, first confused, then happy, then alarmed by the rumble.
10. **No dead shots.** If anything stands still for more than half a second without a reason, give it one small living thing: a blink, a breath, a trailing antenna.

Then do this:
- Redraw the motion check for the shots you changed, make contact sheets with at least 8 frames per shot, look at them, and look for pops, hands passing through things and feet leaving the ground. Update `build/preview.mp4`.
- Draw frame 0, one frame from each changed shot and the last frame at full 1920x1080 in `stills/p3/`, and look at each one at full size.
- When everything is right, copy the code to `build/app-render/` (link node_modules) for the big render, and write `build/P3_DONE.md`: the final cut list with frame numbers, the exact render command for two pages, the expected time, and what is still weak.

Don't start the big render yourself. Limit: 40 minutes. No rm, nothing that needs my OK.
````

### Prompt 7: the sound

````markdown
# Prompt 4: the sound

The picture is being drawn from a frozen copy of the code in `build/app-render/`, two pages at a time, so the machine is busy. Don't draw frames, don't change the picture code and don't touch that render.

Write a new `app/sound.py` that builds `build/mix.wav`: exactly as long as the film (1536 frames at 24 fps = 64.0 s), 48 kHz stereo. The old `app/sound.py` is the sound of the 13-second film: keep its good parts (music box, voices, robust checks). Python with numpy: [YOUR PYTHON]. Effects: [YOUR SOUND EFFECTS FOLDER] (read its README: one file is silent, one is very loud). Everything else is synthesised in code. Nothing downloaded.

**Events.** Every sound sits on the frame where the thing happens. Read the times from the shot table in `build/app-render/`, don't guess them. Keep in mind that nobody in our team can hear the result before [THE CLIENT] does, so prove it with numbers and pictures.

**Music, one idea that travels through the film.** The opening of Wagner's "Bridal Chorus" (public domain).
- Cold open: a joyful crash of it, then the rewind plays it backwards.
- Office: no tune, only rhythm. The typing, the dings, the watch and the paper tape form a dry little machine groove at a steady tempo. When the two notice each other, the first three notes of the tune appear on a single music-box tooth, hesitant. When the hands touch, a warm chord.
- All heads turn: everything stops dead. Then the groove comes back, twice as fast.
- The secret at dusk: the tune on tiptoe, plucked bass, staccato, with a stop when the last guest trips.
- Reveal and wedding: the full tune, music box with soft bells, warm pad and bass, growing until the kiss. The cake's rumble breaks it off.
- Burst, catch, hug: the happiest version, faster.
- The shadow: tempo and pitch sag like a toy running out of battery. One last note hangs until the clunk.
- Dark: silence and a low room tone. Only small sounds: blinks, tiny feet, a hop.
- The lights come back: the whole band at once, half a bar, then the rumble. The last second must lead straight into the first frame, so the loop works for the ear too.

**Effects.** Office machines, eyelids and the forehead on the key, the sneeze, paper in the air, the spring antenna, mittens touching, the spark, the paper note, tiptoes, wobbling china, the nut sliding on, sprinkles, the crack, the big burst, the jump with a slow-motion dip, the slide on felt, the guests' cheer, the slow air of the hand, rubber on plastic, the heavy clunk, one click per light that dies, the click and the surge when the power returns.

**Voices.** Small robot voices without words: the sleepy groom, the sneeze, two shy "hm?", coworkers' "ooh", a gasp, the baby's laugh, the parents' fear, the tiny "hello?" with the wave, a proud "ta-da", and the twin's laugh, a little higher than the baby's.

**Mix.** About -14 LUFS for the whole film, true peak at or under -1.5 dBTP, no clipped samples. The sound must also work on a phone speaker, so nothing important lives only under 200 Hz. The quiet parts stay quiet. Leave short holes before the big hits.

Check and show: sound against event in milliseconds, loudness per shot, true peak, any gap longer than 1 second that isn't planned, and the join from the last frame to the first. Make one picture of the waveform with the shot numbers on it (`build/sound-map.png`). Write `build/cues.md` and `build/P4_DONE.md` with what you could not check.

Limit: 25 minutes. Foreground only, no rm, stay inside this folder.
````

### Prompt 8: two small repairs

````markdown
# Prompt 5: two small repairs

I looked through the big render and it is beautiful. Only two moments need repair. Everything else stays exactly as it is.

1. **Shot 18, the eyes in the cake.** When the baby blinks inside the crack, both lids close completely for one frame at a time and we only see two bare round shapes. Never let these lids close more than about 70 percent in this shot, so there is always some iris visible and it is always a pair of eyes.
2. **Shot 24, the idea.** From about frame 1409 to the end of the shot the baby's antenna lights up, but its face stays a black mask, and when it blinks (around frame 1418) two slanted glowing slits look evil. Let the tip light its own face warmly from above, so we see the coral cheeks and the smile, and make this blink a short, soft half blink.

Make both changes in `app/` and in `build/app-render/`. Find out exactly which frames differ, draw those frames at full size into `build/fix/` with one page, look at them, and write the list of frame numbers to `build/P5_DONE.md`. Do not touch `build/frames/`, I will copy them over. The big render may still be drawing its last frames next to you. Limit: 12 minutes. No rm.
````
