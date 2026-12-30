---
name: handmade-images
description: Make images that look handmade with a real technique, not AI-generated. Use it whenever the user asks for an image, illustration, drawing, character, cartoon, poster, cover, banner, icon or graphic.
tier: extended
---

# Handmade images

Images "look AI" when they take the default choices. The fix is not grain on top: it is choosing a physical technique and obeying its limits (how many inks there are, which tool cuts, which material shows).

Not for data charts, technical diagrams or UI screenshots, unless the user asks for that style.

## Process

1. **Idea before style.** Write in one sentence what happens in the image. It needs a situation, a specific detail or a visual joke, not only an object. "An overloaded bus barely making it up the hill" works; "a nice bus" does not.
2. **Choose one technique** from the table, by what the subject needs. Do not repeat the last one used in the conversation. If the user did not choose, decide and say which in one line.
3. **Look at 2 or 3 real references** of that technique if image search is available. Notice how the material behaves: edges, flaws, shadows. Do not copy the composition of any work.
4. **Fix the limits**: exact palette (2 to 6 hex colors), base material, kind of edge, and what can NOT be done in that technique.
5. **Compose** with the section below.
6. **Draw, render and look at the result** at real size. Go through the final review and correct before delivering.

## Techniques

| Technique | Good for | Rules of the material |
|---|---|---|
| Graphite pencil | Sketches, characters, objects, something intimate | No color. Construction lines, the redrawn outline and the paper texture show. Shade is hatching that follows the form, not a gradient. Leave areas unfinished |
| Classic painted cartoon | Characters, humor, stories, mascots | Character with an ink line of varying width, flat color and one hard shadow; background painted with a brush and no outline. Clear silhouette and an exaggerated pose |
| Risograph | Posters, events, tech with warmth | 2 or 3 flat, transparent inks that multiply where they overlap; each ink shifted 2 to 6 px with its own screen angle; tones only with dots; raw paper. Text in one ink |
| Linocut / woodcut | Strong subjects, nature, covers | 1 ink (2 at most). Everything is ink or paper, no grays. Light is carved with grooves that follow the form. A carved halo separates figure and background |
| Cut paper | Stories, children, explanations | Simple shapes with a scissor edge; short shadow in the same direction for every piece; paper fiber; no detail finer than scissors can cut |
| Loom weaving | Local identity, patterns, backgrounds | Visible stitch grid; stepped curves; flat color per yarn; slight variation between yarns |
| Screen-printed poster | Direct messages, one idea | Flat blocks, a single visual metaphor, a lot of empty space, drawn letters |
| Gouache poster | Culture, film, odd humor | Visible brushwork, a figure distorted on purpose, hand lettering inside the drawing |
| Painted shop sign | Shops, food, humor | Glossy enamel, letters with a shadow and an outline, small asymmetries of the hand |
| Photocopy collage | Music, protest, zines | High contrast, crooked cutouts, tape, toner noise, 1 accent color |
| Pen and ink | Objects, editorial | Line of varying width, hatching that follows the volume, unfinished areas |
| Tile / mosaic | Backgrounds, icons, signs | Irregular pieces, visible joints, uneven glaze |

Propose another technique if it is physical and you can name its limits. For textiles, invent your own geometric motifs: the designs of a specific community have meaning and owners, so do not reproduce them or attribute yours to that community.

Do not imitate a living artist or copy a known work, character or logo. Work from the technique or the movement.

## Cartoon characters

If the user mentions an animation studio, take the craft (acting, silhouette, painted backgrounds) and create an original character. Do not draw studio characters, lookalikes, logos or lettering.

1. **Attitude first.** Define what it wants and what annoys it. "A turkey in a hat, fed up with waiting for the bus" gives the pose, the brows and the props.
2. **Line of action**: one single curve through the body.
3. **Basic shapes in contrast**: one large, one medium, one small. Avoid a head, body and eyes that are all round and cute.
4. **Exaggerate one feature** and simplify the rest.
5. **Expression lives in the eyelids and brows.** Pupils look at something concrete, not into space.
6. **Break the symmetry**: a raised foot, a tilted hat, one eye larger.
7. **Silhouette test**: filled in black, it still shows what the character is doing.

Avoid huge shiny eyes, the generic smile with a raised eyebrow, and 3D plastic skin. In code, animals and objects with character come out better than realistic people; say so if a portrait is asked for.

## Composition

- Avoid the centered, symmetrical subject. Use a diagonal, a crop at the edge or a large empty area on one side.
- Exaggerate one proportion on purpose.
- Have an area of rest and a dense area, not the same detail everywhere.
- Include a detail specific to the place or the subject that an outsider would not think of.
- Imperfections have a physical cause (the ink shifted, the gouge slipped). Even noise over everything looks fake.

## What gives AI away

Avoid it unless the user asks for it:

- Purple to blue gradients, neon on black, soft glow, frosted glass
- Floating particles, orbs, sparkles and circuits
- Plastic skin or surfaces, dramatic rim light on everything
- Flat, faceless office characters with long limbs
- Rounded cards with an icon, emojis as illustration
- Everything equally sharp, clean, symmetrical and centered
- Cream with terracotta and an elegant serif as the automatic "handcrafted" look
- Almost correct text: check every letter

## How to make it

**With code (the usual way).** Python with numpy, scipy and Pillow. Draw each element as a 0..1 mask and pass it through the technique. Tested functions:

```python
import math
import numpy as np
from PIL import Image, ImageDraw
from scipy import ndimage as nd

def noise(h, w, cell, seed):
    r = np.random.default_rng(seed)
    a = r.random((max(4, int(h/cell)+3), max(4, int(w/cell)+3))).astype('f4')
    n = np.asarray(Image.fromarray(a).resize((w, h), Image.BICUBIC))
    return (n-n.min())/(n.max()-n.min())*2-1

def rough(m, amp, cell, seed):            # hand-cut edge; mask 0..1
    h, w = m.shape; y, x = np.mgrid[0:h, 0:w].astype('f4')
    d = nd.map_coordinates(m, [y+amp*noise(h,w,cell,seed), x+amp*noise(h,w,cell,seed+1)], order=1, mode='nearest')
    return np.clip((d-.5)*3+.5, 0, 1)

def paper(h, w, rgb, seed, k=7):          # paper fiber
    g = noise(h,w,2,seed)*.6 + noise(h,w,40,seed+1)*.5 + noise(h,w,5,seed+2)*.4
    return np.array(rgb, 'f4')[None, None] + (g*k)[..., None]

def halftone(t, cell, ang):               # 0..1 tone to dots
    h, w = t.shape; y, x = np.mgrid[0:h, 0:w]; a = np.deg2rad(ang)
    u = (x*np.cos(a)+y*np.sin(a))*np.pi/cell; v = (-x*np.sin(a)+y*np.cos(a))*np.pi/cell
    s = (np.cos(u)*np.cos(v)+1)/2
    return np.clip((t-(1-s))*4+.5, 0, 1)*(t > .02)

def ink(img, cov, rgb, seed, dx=0, dy=0): # one pass of transparent ink
    h, w = cov.shape; c = nd.shift(cov, (dy, dx), order=1)
    c = c*(.93+.07*noise(h,w,60,seed))*np.where(noise(h,w,1.6,seed+3) > .62, .72, 1)
    return img*(1-c[..., None]*(1-np.array(rgb, 'f4')/255))

def cut(img, m, rgb, seed, lift=7, amp=3): # one piece of paper with its shadow
    h, w = m.shape; m = rough(m, amp, 30, seed)
    s = nd.gaussian_filter(nd.shift(m, (lift, lift*.7), order=1), lift*.7)*.42
    img = img*(1-s[..., None]); p = paper(h, w, rgb, seed, 9)
    p = p + np.clip(m-nd.shift(m, (1.6, 1.6), order=1), 0, 1)[..., None]*35
    return img*(1-m[..., None]) + p*m[..., None]

def gouge(S, freq, ang, width, seed, warp=.012): # gouge marks, 1 = carved
    y, x = np.mgrid[0:S, 0:S]/S; a = np.deg2rad(ang)
    n = noise(S,S,90,seed)*warp + noise(S,S,18,seed+1)*warp*.18
    t = (x*np.sin(a)+y*np.cos(a)+n)*freq
    return (np.abs((t % 1)-.5)*2 < width*(1+.7*noise(S,S,28,seed+2))).astype('f4')

# --- pencil and cartoon: points in pixels, S x S canvas ---
def spline(p, closed=False, n=26):        # smooth curve through points (Catmull-Rom)
    p = [np.array(a, 'f4') for a in p]; N = len(p); o = []
    g = (lambda j: p[j % N]) if closed else (lambda j: p[min(max(j, 0), N-1)])
    for i in range(N if closed else N-1):
        a, b, c, d = g(i-1), g(i), g(i+1), g(i+2)
        for t in np.linspace(0, 1, n, endpoint=False):
            o.append(.5*(2*b+(c-a)*t+(2*a-5*b+4*c-d)*t*t+(3*b-a-3*c+d)*t**3))
    return np.array(o+[p[0] if closed else p[-1]])

def fill(c, S, Q=2):
    im = Image.new('L', (S*Q, S*Q)); ImageDraw.Draw(im).polygon([(x*Q, y*Q) for x, y in c], fill=255)
    return np.asarray(im.resize((S, S), Image.LANCZOS), 'f4')/255

def stroke(curves, w, S, seed=0, wob=0, taper=.35, Q=2): # line with pressure: thicker in the middle
    im = Image.new('L', (S*Q, S*Q)); d = ImageDraw.Draw(im); r = np.random.default_rng(seed)
    for c in curves:
        ph = r.random(4)*6.28; t = np.linspace(0, 1, len(c))
        c = c + np.stack([np.sin(t*5+ph[0])+.4*np.sin(t*17+ph[1]), np.cos(t*6+ph[2])+.4*np.sin(t*15+ph[3])], 1)*wob
        ww = w*(taper+(1-taper)*np.sin(np.pi*t)**.6)*(1+.15*np.sin(t*9+ph[1]))
        L = np.r_[0, np.cumsum(np.hypot(*np.diff(c, axis=0).T))]; s = np.linspace(0, L[-1], max(2, int(L[-1]*Q/1.2)))
        for x, y, q in zip(np.interp(s, L, c[:,0]), np.interp(s, L, c[:,1]), np.interp(s, L, ww)*Q/2):
            d.ellipse([x*Q-q, y*Q-q, x*Q+q, y*Q+q], fill=255)
    return np.asarray(im.resize((S, S), Image.LANCZOS), 'f4')/255

def graphite(m, p, tooth):                # graphite stays on the peaks of the paper
    return np.clip(m*p*(1+1.1*tooth*(1.25-p)), 0, 1)

def hatch(m, ang, gap, seed, w=.3):       # freehand hatching inside a tone mask
    h, W = m.shape; y, x = np.mgrid[0:h, 0:W]; a = math.radians(ang)
    u = x*math.sin(a)+y*math.cos(a)+noise(h,W,150,seed)*22+noise(h,W,26,seed+1)*1.6
    l = np.clip(1.15-np.abs((u/gap) % 1-.5)*2/w, 0, 1)
    return l*(.62+.38*noise(h,W,38,seed+2))*m
```

- **Riso:** `paper`, then `ink` once per ink from light to dark, with `halftone` at different angles (20, 75, 45). Leave blank what does not carry that ink.
- **Linocut:** a single ink/paper matrix with a `gouge` in a different direction per surface; `rough` at the end with amp 2.
- **Weaving:** reduce the scene to about 125 stitches per side, give each stitch one color, and draw each with light at its center and half a stitch of offset per column.
- **Pencil:** `tooth = noise(S,S,2.2,1)*.6 + noise(S,S,4,2)*.4`. Accumulate graphite in a layer G with `G = 1-(1-G)*(1-new)`. Order: soft construction (double ellipses, axis, line of action), then each shape from back to front. Before each shape, `G *= 1-mask*.93`, so the ghost of what is below stays. Tone with one or two `hatch` passes crossed at about 38 degrees, only on the shadow side. Outline with one strong `stroke` and a thinner, shifted one on top. Dark gray (52,52,58), never pure black.
- **Cartoon:** background first, in layers with `rough` and soft horizontal brushwork, no outline. Then each shape from back to front: flat color, hard shadow (`mask - shifted mask`, multiplied by .68, .62, .74) and an outline with `stroke` in very dark brown. Outer line about 7 px per 1000 px of canvas, inner details half of that. Contact shadow on the ground.
- Scale amp, cell, lift, gap and line widths with the resolution.

**With a connected image generator**, only if the user asks for it or the technique needs a human figure or complex painting. Describe the process, not the adjective: "one-ink black linocut on raw paper, visible gouge marks, no grays" instead of "handcrafted style, beautiful, detailed". Do not use "8k", "cinematic", "masterpiece" or studio names.

**Text.** One typeface with a character that fits the technique, passed through the same process as the drawing. Never clean digital text pasted on top.

## Final review

1. Can the technique be named just by looking at it?
2. Is anything impossible in that technique (a smooth gradient in linocut, six inks in riso)? Remove it.
3. Is there an idea, or only an object with texture?
4. Does anything from the list that gives AI away appear?
5. Does it read as a thumbnail?
6. If there is a character: is it original, and is its mood clear without explaining it?

Deliver the image with one line: the technique and why. Do not present it as made by a person or as an authentic handcrafted piece: it is a style.
