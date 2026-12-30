---
name: handmade-videos
description: Make videos and animations that move and look like handmade animation, not AI-generated. Use it whenever the user asks to create a video, animation, animated cartoon, intro, reel or clip.
tier: extended
---

# Handmade videos

In video, movement is what gives AI away most: everything floats smoothly, fades in, and nothing has weight. Handmade animation has few frames, clear poses, weight and an accident.

Use `handmade-images` too, when it is installed, for the visual technique. If a general video skill clashes with the look, this one wins. Not for editing a video the user already recorded.

## Process

1. **A story in one sentence, with a turn.** Someone wants something, something goes wrong, something changes. Example: "The turkey hails the bus, it drives past, and his hat flies off". Even a 4-second logo can have a stumble.
2. **Choose one technique** and respect its limits from start to end.
3. **Write the timing list**: second, what happens, what is heard. Include at least one pause where almost nothing moves.
4. **Draw 8 to 16 key frames on a contact sheet** and look at it before the full render. If the story is not clear without sound or text, fix it here.
5. **Render**, check another contact sheet of the result, and deliver.

Length if not given: 5 to 10 seconds. Format: vertical for reels, square or horizontal for the rest.

## Techniques

| Technique | Rate | How it moves |
|---|---|---|
| Cut paper stop motion | 12 fps | Pieces slide and turn, they do not deform. Now and then they shift 1 px, as if a hand touched them. Short, real shadow |
| Classic painted cartoon | 12 fps, 24 only in fast actions | Still painted background; the character acts with strong poses, stretches and squashes keeping its volume |
| Animated pencil sketch | 12 fps, cycle of 3 drawings | Outline and hatching are redrawn with another seed; construction lines and the ghost of the previous pose remain |
| Boiling line | 12 fps, cycle of 3 drawings | The same drawing traced 3 times; the outline trembles even in a pause |
| Animated riso or screen print | 8 to 12 fps | Each ink shifts differently every 2 or 3 frames |
| Animated linocut | 6 to 8 fps | The grooves change between frames; hard cuts, high contrast |
| Photocopy collage | 8 fps | Jumps between poses, cutouts that get replaced, toner noise |
| Chalkboard or charcoal | 12 fps | It is erased and redrawn; the trace of the previous pose stays |
| Flat shadow puppet | 12 fps | Silhouettes with visible joints on a flat color background |

## Acting

- Always original characters. If the user mentions a studio, take the craft of animation, not its characters or lookalikes.
- **Three key poses** tell the scene: what it wants, what interrupts it, how it reacts. Solve them before the frames in between.
- **It thinks, then it moves**: first the eyes, then the head, last the body.
- **Arcs**: head and hands travel in a curve, not a straight line.
- **Loose parts arrive late**: hat, feathers, cloth.
- **Exaggerate the main gesture.** An arm or wing that points can stretch up to 1.6 times so the silhouette reads.
- **Hold the pose** for 8 to 12 frames with one living detail (a blink, a tapping foot).
- Blinks last 2 to 4 frames and have a reason.
- A deadpan look at the camera after the accident is usually a better ending than another joke.

## Rules of movement

- **Draw at the rate of the technique** and encode at 24 fps repeating frames. Do not interpolate: smoothness erases the handmade look.
- **Weight.** A big movement starts with anticipation to the opposite side; when it stops, the loose part arrives late and bounces.
- **Not everything at once.** One main movement; the rest waits or barely breathes.
- **Uneven timing.** Fast, pause, fast. Never the same duration and curve for everything.
- **Still camera**, as on an animation table. If it moves, it has a reason and moves in steps at the same rate.
- **Hard cuts**, or transitions made of the material: a sheet that covers, an ink stain, paper being torn off.
- **Drawn speed.** Use speed lines drawn by hand behind the object, not motion blur: blur looks digital.
- **Dust and smoke with a scalloped edge**, like clouds of different sizes that grow fast and shrink. Smooth ovals look like eggs.
- **What flies stays in the frame.** If a hat or a bundle shoots off, plan its arc inside the image so the joke reads.
- **Randomness with a fixed seed** and a physical cause. The piece a hand touched trembles, not the whole screen.

## What gives AI away

Avoid it unless asked for:

- A constant slow zoom over a still image
- Elements that fade in and rise 20 px, one after another
- Particles, sparkles, neon, purple gradients and glow
- Motion or lens blur on flat drawings
- Objects that morph or melt between frames
- Word-by-word text with an elastic bounce
- Epic or generic corporate music
- An ending with a centered, shining logo

## Production

Python with numpy, scipy, Pillow and ffmpeg.

### Cut paper (tested)

1. Draw each piece as a mask in its initial position.
2. Compute its rough edge, texture and shadow **once** per piece.
3. In each frame only move the pieces by whole pixels and stack them from back to front. It is fast, and the texture travels with the piece, like real paper.
4. For what turns, prepare a few poses (every 15 degrees) and switch between them.

If an object has several pieces, give them the same offset and add a small delay only to the loose ones.

### Cartoon (tested)

1. Define the character as an ordered list of shapes: name, control points, color. Each shape has flat color, one hard shadow and an outline of varying width.
2. **Move the points, not the pixels.** Group the shapes (body, head, wing, feathers, hat) and give each group rotation, stretch and lean from a logical pivot, with the feet fixed. When `y` stretches by `s`, multiply `x` by `1/sqrt(s)`.
3. Animate each parameter with key frames (`key`) and add bounces with `spring`. Give feathers or cloth a different delay and period.
4. Eyelids: lower or raise their bottom edge. Fright: open eyes and smaller pupils.
5. Paint the background and the large objects once and reuse them.
6. Draw each shape only inside its bounding box, not on the whole canvas: it is much faster.
7. Change the seed of the line every 2 frames in a cycle of 3, so the line barely lives.

For animated pencil, use the same system of points and trace outline and hatching again with each seed.

### Code

```python
import math, subprocess
import numpy as np

def put(img, piece, dx=0, dy=0):
    # piece = (mask HxW, texture HxWx3, shadow HxW), all float32
    H, W = img.shape[:2]; dx, dy = int(round(dx)), int(round(dy))
    if abs(dx) >= W or abs(dy) >= H: return
    a = slice(max(0,dy), min(H,H+dy)), slice(max(0,dx), min(W,W+dx))
    b = slice(max(0,-dy), min(H,H-dy)), slice(max(0,-dx), min(W,W-dx))
    m, t, s = (q[b] for q in piece); r = img[a]
    r *= 1-s[..., None]; r *= 1-m[..., None]; r += t*m[..., None]

def flicker(img, rng):                    # lamp light, very slight; paper only
    return np.clip(img*(1+rng.normal(0, .006)), 0, 255).astype('u1')

def key(f, ks):                           # ks = [(frame, value), ...]
    if f <= ks[0][0]: return ks[0][1]
    for a, b in zip(ks, ks[1:]):
        if f < b[0]:
            u = (f-a[0])/(b[0]-a[0]); u = u*u*(3-2*u)
            return a[1]+(b[1]-a[1])*u
    return ks[-1][1]

def spring(f, f0, amp, period, decay):    # bounce that starts at f0
    return 0 if f < f0 else amp*math.exp(-(f-f0)/decay)*math.cos(2*math.pi*(f-f0)/period)

def rot(c, p, deg):                       # turns Nx2 points around p
    a = math.radians(deg); d = c-np.array(p)
    return np.stack([p[0]+d[:,0]*math.cos(a)-d[:,1]*math.sin(a),
                     p[1]+d[:,0]*math.sin(a)+d[:,1]*math.cos(a)], 1)

def puff(x, y, r, seed):                  # dust cloud with a scalloped edge
    t = np.linspace(0, 2*np.pi, 70); q = r*(.82+.3*np.abs(np.sin(t*2.5+seed)))
    return np.stack([x+q*1.35*np.cos(t), y+q*np.sin(t)], 1)

def encode(frames, w, h, fps, out, wav=None):  # w and h even
    cmd = ['ffmpeg','-y','-v','error','-f','rawvideo','-pix_fmt','rgb24','-s',f'{w}x{h}','-r',str(fps),'-i','-']
    cmd += ['-i', wav] if wav else []
    cmd += ['-r','24','-c:v','libx264','-crf','17','-pix_fmt','yuv420p']
    cmd += ['-c:a','aac','-b:a','160k'] if wav else []
    p = subprocess.Popen(cmd+['-movflags','+faststart',out], stdin=subprocess.PIPE)
    for f in frames: p.stdin.write(f.tobytes())
    p.stdin.close()
    if p.wait(): raise RuntimeError('ffmpeg failed')
```

**Sound.** A few effects that match the action (step, hit, engine, horn) are better than a filler track. They can be synthesized with numpy and saved with `wave`: hit = short decaying sine; engine = smoothed noise plus a low wave that rises and falls as it passes; fall = a dropping tone. Check that it does not clip, and tell the user if you could not listen to it. Do not use copyrighted music. If there is no sound, say so.

**Text.** Made in the same technique; it enters as a physical object and stays long enough to be read twice.

**With a connected video generator**, only if the user asks for it. Describe the physical process, the rate and a single action per shot, with a fixed camera.

Do not animate real people, known characters or other people's works.

## Final review

1. Is the story clear without sound?
2. Is there a pause, weight and an accident?
3. Freeze any frame: does it look like a drawing or a photo of the work table?
4. Does anything move too smoothly or without a reason?
5. Does anything important leave the frame or get mistaken for something else?
6. Does anything from the list that gives AI away appear?

Deliver the video with one line: technique and length. Do not present it as filmed or really made by hand: it is a style.
