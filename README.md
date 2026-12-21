# shadow-story-film

A Claude skill that turns a scene-by-scene script into a finished vertical (9:16) story short. It draws blocky Roblox-style characters in a small real-3D engine, adds a moving camera and projected shadows, records expressive narration with free offline voices, burns in captions, and mixes synthesised music and sound effects. Everything runs free and offline in the Claude sandbox.

Made for the "The Boy Whose Shadow Wasn't His" horror shorts. The engine is reusable for any story set in simple rooms.

## What you get
- **3D look**: jointed avatars (arms, elbows, legs, knees, head), plastic shading, lighting, fog, soft projected shadows, glow effects.
- **Natural motion**: run and walk cycles, breathing, blinking, head turns, trembling, handheld camera drift and shake on scares.
- **Expressive voice**: per-phrase speed and loudness for scene intensity, a whisper effect, a phone-speaker filter, a doubled echoing ghost voice, pitched-up laughs.
- **Captions**: large white text, key words in yellow, three-word chunks with a pop-in.
- **Sound**: drone, music-box notes, heartbeat, footsteps, doors, phone ring, risers and hits, all synthesised (no samples).
- **Outputs**: `final.mp4` (1080x1920, 24 fps, about -14 LUFS), a poster frame, and an `.srt`.

## Requirements
| Need | Why |
|---|---|
| Claude with Skills and code execution | runs the workflow |
| The **Lemo-Opuscar** skill | supplies the render, voice (Kokoro TTS), mux tools and fonts. Not bundled here; it keeps its own license |
| ffmpeg 7 or newer | muxing and loudness. If the sandbox has 6.x, see Troubleshooting |
| About 1 GB of free disk for the voice model | downloaded by Lemo-Opuscar's `setup.sh deps voice` |

## Install
1. Get `shadow-story-film.zip` (the repo as a ZIP, or the file from Releases). The zip must contain a `shadow-story-film` folder with `SKILL.md` at its top.
2. In Claude: **Settings, Capabilities, Skills, upload the zip**, then switch it on.
3. Install the **Lemo-Opuscar** skill the same way.
4. Start a new chat.

## Use it
Paste a script and ask, for example:

> Make a story short from this script. Roblox-style blocky characters, young male suspenseful narrator, eerie music, captions in white with key words in yellow.

A script works best as timed scenes with short sentences:

```
[HOOK 0:00-0:05]
I thought having two shadows was terrifying... until one of them disappeared.

[SCENE 2 0:05-0:12]
I ran to my parents' bedroom, but they were gone. Their bed was cold.
```

Claude will plan the shots, record the voice, write the scenes, show you test frames, render in parts, mix the sound and deliver the video. Expect several minutes: rendering is about 4.5 seconds of work per second of video at full size.

## How it works
1. **Phrases**: the narration is cut into short breaths and voiced one by one (`voice/lines.json`).
2. **Timeline** (`timeline.json`): scene cut times, when each phrase starts, and caption text.
3. **Scenes** (`index.html`): one function per shot builds a room, characters, shadows and a camera.
4. **Mix** (`mix.py`): voice effects, ducked music bed, and effects placed at hand-set times.
5. **Render**: headless Chromium draws each frame, in 14.5-second parts, then FFmpeg joins and masters the audio.

## Project layout
```
shadow-story-film/
  SKILL.md                 the workflow Claude follows
  README.md
  LICENSE                  MIT, for the code in this repo
  engine/
    index.html             3D engine plus the part 2 scenes
    mix.py                 voice effects and sound design
  examples/
    part1/                 2D version: script lines, timeline, mix, page
    part2/                 3D version: lines.json and timeline.json
  scripts/build.sh         local build for a prepared project folder
```

## Project files
**`voice/lines.json`**: a list of `{ "id", "text", "voice", "speed" }`.
- Voices: `am_puck` (narrator), `af_sarah` (mother, phone effect), `af_nicole` (girl, laughs).
- `speed` carries intensity: 0.7 to 0.8 slow and dark, 1.0 normal, 1.1 to 1.15 panicked.

**`timeline.json`**
```json
{
  "dur": 58,
  "cuts": [0, 5.0, 9.2],
  "start":  { "h1": 0.4 },
  "dur_s":  { "h1": 2.242 },
  "caps":   { "h1": "I thought having *two shadows* was terrifying." }
}
```
`dur_s` is printed by the voice step. `*word*` makes a word yellow. Leave gaps between phrases so shots can breathe.

## Engine reference (`engine/index.html`)
Scenes are functions `S[n](lt)`, where `lt` is local time. `MAP` maps each cut in `timeline.json` to a scene function, so one scene can cover several shots.

- **Start a scene**: `begin({ amb, dirs, pts, fog, bg, dark })`: ambient colour, directional lights `{d, c, i}`, point lights `{p, c, i, r}`, fog, background colour, brightness factor.
- **Set dressing**: `room({w,d,h,zf,wall,floor,front})`, `windowAt(x,y,z,w,h)`, `bed(x,z,color)`, `table(x,z)`, or any box with `B(pos, size, color, {R, emi, a, rim})`.
- **Characters**: `addRig({ ...BOY, x, y, z, yaw, s, pose, face })`. `BOY` and `GIRL` are colour presets (`pig:true` adds pigtails).
  - `pose`: `bob, sway, twist, lean, hy, hp, hr` (head yaw, pitch, roll), `A` and `B` arms as `[swing, abduct, elbow]`, `lA` and `lB` legs as `[swing, knee]`. Angles are in radians.
  - `face`: `eyes` (`n`, `wide`, `close`, `glow`), `mouth` (`smile`, `frown`, `flat`, `o`, `grin`), `blink`, `lx`, `ly` (pupil offset).
  - Helpers: `walkPose(phase, intensity, run)`, `idle(t, seed)`, `blinkAt(t)`.
  - Returns hand, head and chest positions so you can attach props (the phone does this).
- **Shadows**: push groups to `SC.groups`: `{ l: lightDirection, plane: 'floor' | 'wall', zw, a: alpha, boxes }`. Use `SC.casts` for real characters, or build an independent shadow with `ghost(rigOptions, group)`. `figure(t, x, z, scale, yaw)` makes a black shadow-person with glowing eyes and grin.
- **Camera**: `setCam(position, target, fov, t, handheld, shake, roll, distanceMultiplier)`. Cameras are pushed back by a default factor of 1.3.
- **Effects**: glows with `GL(pos, radius, [r,g,b], alpha)`; flashes, glitch slices and cut dips are listed near `render()`.

## Local build
On your own machine (not the sandbox), with Lemo-Opuscar installed:
```
LIB=$HOME/lemo-opuscar sh scripts/build.sh path/to/project
```
The project folder needs `index.html`, `mix.py`, `timeline.json`, `voice/lines.json`, `fonts.css` and the `.woff2` fonts from Lemo-Opuscar's `core/fonts`.

## Troubleshooting
- **Frames look empty or one character fills the screen**: pull the camera back (larger z, larger fov) and re-check with test stills before rendering.
- **`ffmpeg 7+ missing`**: `pip install imageio-ffmpeg --target /tmp/iff`, make the binary in `imageio_ffmpeg/binaries` executable, symlink it as `ffmpeg` in a folder placed first on `PATH`.
- **A render call times out**: render shorter parts (14.5 s each, two per call), then join them.
- **Blank black frames at the bottom**: a floor or wall box does not reach the camera view; extend it.
- **Speech-to-text check fails offline**: the checker downloads a model from huggingface.co; skip it or use a mirror.
- **Captions drift slightly**: word timing is estimated from phrase length, not measured.

## Limits
- Simple room scenes built from boxes; no cloth, hair physics or detailed faces.
- Rendering is slow in a sandbox.
- TTS laughter and whispers are effects on synthetic speech and may not sound natural. The author could not listen to the audio, so check the sound yourself.
- Sound cue times in `mix.py` are written by hand per story.

## Content note
The characters are generic blocky figures, not any game's official avatars. Do not use real people's likenesses or copyrighted characters.

## Credits and licenses
- Code in this repo: MIT (see `LICENSE`).
- Voices: Kokoro-82M via kokoro-onnx (Apache-2.0).
- Fonts: Lilita One and Fredoka (SIL Open Font License 1.1), supplied by Lemo-Opuscar.
- Render and mux tools: the Lemo-Opuscar library, headless Chromium, FFmpeg (each under their own licenses).

## Contributing
Issues and pull requests are welcome: new rooms and props, more poses, a measured-timing caption step, and per-story sound cue files.
