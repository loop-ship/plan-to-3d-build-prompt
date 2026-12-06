# Plan to 3D build prompt

A prompt for an AI coding agent that turns a real 3D project into a "plan to build" animation. The video starts in black, drafts the scene as a plan, grows every object out of its footprint, paints in the colour, brings up the light, and lands on a real frame from your own engine.

Every frame is rendered by the project itself. The animation is added from outside at run time, so the project's files are never changed.

## Example

[![Example build animation](example/preview.gif)](example/example-build.mp4)

Full clip: [example/example-build.mp4](example/example-build.mp4) (25 seconds, 720p, no sound). It was made with this prompt from Swamp Fox 1780, a browser game built on three.js, and shows the ford on the Blackwater road.

## How to use it

1. Copy the prompt below.
2. Fill in the parts in **[BRACKETS]** and delete the options you don't need.
3. Paste it into a coding agent that can run your project and write files.

The notes under the dividing line are for whoever runs the prompt. Keep them in: they record what worked and what went wrong on earlier runs.

## The prompt

````markdown
I want an animated "plan to 3D build" piece for **[PROJECT NAME]**. It starts in total blackness, drafts the scene as a plan, then builds it for real in 3D until it lands exactly on a target frame. It should be accurate and detailed but artistically presented, like watching a drawing become the place.

**Project**
- Project folder or repo: **[PATH OR REPO]**. READ ONLY. Never modify, commit or push anything in it. If you need to install dependencies or build, do it in a separate copy.
- Branch or version to use: **[BRANCH / "find the newest one and tell me which"]**
- How it runs: **[e.g. Vite dev server, Unity build, Blender file, "work it out"]**

**Target frames**
- **[N]** shots. For each: **[SCREENSHOT PATH / "pick the best N views of X and show me before building" / "pick the single best one yourself and tell me why"]**
- If the project can render the view itself, take a fresh, clean (no HUD or UI) frame at the exact camera and use that as the target. Record the camera settings.
- If the screenshot contains things that are not there on a fresh load (characters, vehicles, weather, time of day), recreate them with the project's own systems and tell me what you staged.

**Method (this matters most)**
- Render every frame with the project's own engine and real scene. Do not build the stages by filtering or layering a finished still.
- Add the animation from outside the project at run time (for example by patching shaders as they are compiled or served, or by driving the scene through its debug hooks). The project's files stay untouched.
- If the project can't be driven that way, stop and tell me before falling back to layered stills.

**Stages, in order**
1. **Black.** A faint survey grid fades in.
2. **Plan.** Camera looks straight down. A drafted plan of the real geometry draws itself outward from **[FOCUS: a landmark / a line such as a river or road / the centre]**: footprints, roof lines, kerbs, water. Line colour **[#7FD6E3]**, glow **[#A9E8F2]**, on near-black.
3. **Rise.** The camera makes a real move from plan view to the target angle while every object grows out of its footprint as a blueprint solid (dark faces, drawn edges), focus first.
4. **Colour.** The real colours and materials spread outward from the focus with a crisp, slightly ragged painted edge, flat-lit.
5. **Light.** The scene's own sun and shadows come up gradually.
6. **Life and atmosphere.** Moving things (people, vehicles, effects, haze) arrive last.
7. **Hold.** At least 2 seconds on the untouched engine frame. It must match the target pixel-close; report the measured difference.

**Rules for the reveals**
- Reveals travel through the scene by real world position (distance from the focus, height, along a line). No whole-frame crossfades.
- Build order follows the place: **[e.g. "outward from the main building", "outward from the river's centre line"]**.

**Drafting details**
- Title block: **[TITLE]** / **[SUBTITLE]**
- Landmark tags with leader lines, pinned to real positions: **[LIST, or "suggest some and flag any wording that is yours"]**
- Scale bar and range rings sized to the view. All of this fades out as colour arrives.

**Output**
- **[16:9, 1080p, 30 fps]**, **[20–30]** seconds, no sound. If the engine can only capture at a fixed size, tell me and use that.
- Render to **[OUTPUT FOLDER]**. Work only in a lab folder at **[LAB FOLDER]**; don't touch **[ANYTHING ELSE OFF LIMITS]**. Disk notes: **[e.g. "the D: drive is nearly full"]**

**Process**
1. Plan first: show me the picked shots and the stage plan before writing code. Ask me anything you need. **[or: "Don't wait for approval; show me what you picked and carry on."]**
2. Before any full render, show me a low-fps test and a contact sheet of the stages for one shot so I can redirect early.
3. Then the full video for each shot plus a small share copy (720p, under 30 MB).
4. At the end tell me: what was verified, anything that differs from the target, and anything left running.

---

## Notes for whoever executes this

**Driving the engine**
- Look for a deterministic capture mode first (seeded randomness, a frame function you can call by hand, a frozen clock). Stepping the project's own frame loop yourself is what makes the camera move, the growth and the final frame repeatable.
- Time one frame at each quality setting before planning the length. Software rendering can be seconds per frame, which decides resolution and frame count.
- Capture moving things by running the project's own simulation for the last stage only, so they walk or drive into their final positions.

**Growth without touching files**
- Check first whether the scene is merged or batched into large chunks. If it is, objects can't be animated one by one and the growth has to happen in the vertex shader.
- A reliable place to patch is the graphics API itself: wrap shader compilation in the page before the project loads, add a growth function and a world-position output to every scene program, and set the extra uniforms when each program is bound. This catches custom materials that an engine-level patch would miss.
- Each object needs a base to grow from. Use the instance or batch matrix where there is one, a per-blade or per-card offset attribute where the project has one, and the object's own origin otherwise. Leave terrain and water alone. Merged pieces with no base of their own can only appear when the front reaches them.
- With the patch switched off, the patched code must leave positions and colours exactly as the engine computed them, so the hold frame is genuinely untouched.

**The plan drawing**
- Take it from top-down renders of the real scene that record world position, not from a screenshot. Splat the pixels into a world-aligned grid so perspective doesn't distort it.
- Render a second pass cut off at about head height, like an architectural section. That shows trunks, posts and walls as outlines instead of roofs and tree crowns.
- Use the second difference of height for edges, so sloped roofs and banks don't fill in solid.
- Height contours, the waterline and section outlines carry a natural scene; footprints and roof lines carry a built one.

**The blueprint look**
- A per-frame world-position and face-normal pass from the same renderer gives the edges, the ground grid and the reveal masks, all anchored in world space.
- Foliage and other alpha-cut detail turns into a solid mass of edge lines. Scale edge strength down where edges are dense so it reads as tone and lone outlines stay crisp.
- Bring the camera down below the canopy or rooflines before nearby tall objects grow, or it flies through them.

**Light, atmosphere and life**
- Ramp the engine's own sun, fog and volumetric settings rather than fading between renders. Apply the ramp straight after the engine's own per-frame lighting update so it isn't overwritten.
- Hold back effects that are not solid geometry (glows, mist sheets, sprites, particles) until the last stage.

**Checking the hold**
- Capture the target in a second session with no patch loaded at all, following the same schedule of simulation steps and frames, and compare it with the hold frame. Report the mean difference and the share of pixels that differ.
- Level-of-detail swaps, streaming and moving things can make the final frame differ slightly between sessions; measure it and say so.

**Housekeeping**
- Render shots one at a time. Two loaded copies of a heavy scene can exhaust the machine.
- Stopped scripts can leave headless browsers and local servers running; check and stop them at the end.
- Intermediate passes are large (several GB per shot at 720p). Say where they are and whether they can be deleted.
````

## License

The prompt and this README are free to use, change and share for any purpose under the [MIT No Attribution](LICENSE) license. Credit is not required, but a link back to this repo is appreciated.

The clip and preview in `example/` are footage from the author's own game, Swamp Fox 1780. They are here to show the result and are not covered by that license.
