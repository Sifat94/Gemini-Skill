---
name: motion-ad-studio
description: Creates professional commercial motion graphics ads as MP4 video in phone (9:16) and desktop (16:9) versions, with light, dark, and animated dark-light mix themes. Use whenever the user asks for an ad video, promo video, commercial, motion graphics, reel or product video ad, in English or Bangla (e.g. "amar product er ad video baniye dao").
---

# Motion Ad 

Turn a short product description into finished MP4 ads using the renderer at the end of this file. Before the first run, save that Python code block exactly as `scripts/render.py`, without rewriting or shortening it, so results stay consistent.

## Look and feel
Editorial, hand-crafted studio style: left-aligned type that rises word by word, film grain, lit 3D spheres and rings with contact shadows, a perspective phone mockup, a hand-drawn marker line, and a cursor that clicks the button.

| Theme | Colours | Good for |
|---|---|---|
| `light` | warm paper, vermilion, forest green | food, education, lifestyle, services |
| `dark` | near-black, amber, sage | tech, fashion, premium products |
| `mix` | dark, paper and vermilion scenes with sweeping colour sheets | launches, offers, social |

Scenes: hook, product, 3 features, offer, call to action.

**Brand rule:** the company is **HS Gadget Hut**. Its name (or logo) appears only on the last scene. Never put it in the kicker, hook, product, feature, offer or ticker text.

## Viral templates (rotate every video)
| Style | Text entrance | Transition | Extra |
|---|---|---|---|
| `punch` | bouncy pop | zoom punch + flash | speed lines |
| `glitch` | side slide | RGB glitch | scan bar, sound bars |
| `whip` | side slide | whip pan | scrolling ticker |
| `spot` | blur to sharp | circle reveal | sparkles |
| `doors` | flip | split doors | pulse rings |
| `blinds` | tumbling drop | blinds | confetti |
| `classic` | word rise | colour sheet | none (calm ads) |

Default is `auto`: each scene gets a different template and each new video gets a new order (history is kept in the output folder, so reuse the same `--out`). Do not ask the user to pick a style. Offer it only as a change after delivery. The offer scene always gets a confetti burst.

"Viral template" means the editing style only. Do not copy another creator's footage, music or branded template.

## Workflow
Ask the three choices below in order, **one per message**, and wait for the answer before the next. Show each as a numbered menu so the user can reply with just a number. Write in the user's language (Banglish if they write Banglish). If the user already stated a choice, confirm it in one line and skip that phase. Do not render until all three are settled.

### Phase 1 of 3: Theme
> 🎨 **Step 1/3: Theme bechhe nin**
> 1. ☀️ Light Professional: sada, clean, corporate
> 2. 🌙 Dark Professional: navy, premium
> 3. ✨ Motion Mix: dark + light, beshi animation
> 4. 🎁 3 tai

### Phase 2 of 3: Screen
> 📐 **Step 2/3: Kothay chalaben?**
> 1. 📱 Phone (9:16, 1080×1920): Reels, TikTok, Shorts, Story
> 2. 🖥️ Desktop (16:9, 1920×1080): YouTube, website
> 3. 🔁 Duitai

### Phase 3 of 3: Frame rate
> 🎞️ **Step 3/3: Video koto FPS?**
> 1. 30 FPS: standard, taratari render
> 2. 60 FPS: beshi smooth, render-e pray digun somoy

### After the three phases
Show a one-line summary, for example `✅ Mix · Phone · 60 FPS`, then:
1. Get the facts in one friendly message: brand, what is sold, who buys it, offer, call to action. Ask for a logo, a product photo (transparent PNG) or an app screenshot; real images make the biggest difference to quality.
2. **Pick a concept.** Offer 3 different hook lines as a numbered menu, each with a one-line idea of its angle (for example the customer's problem, the result they get, a bold plain statement). Let the user choose, mix or rewrite.
3. Save the JSON under "Brief template" as `brief.json` and fill it in. Do not invent prices, discounts, ratings or claims. If there is no offer, put a short true benefit in `offer_big`.
4. **Storyboard preview.** Run
   `python scripts/render.py --brief brief.json --theme THEME --format FORMAT --preview --out out`
   Check for clipped or overlapping items, show the image, and ask: "1. Render 2. Change text 3. Change colour 4. Change theme". Render only after the user says yes.
5. Render:
   `python scripts/render.py --brief brief.json --theme THEME --format FORMAT --fps FPS --out out`
   THEME is `light`, `dark`, `mix` or `all`. FORMAT is `phone`, `desktop` or `all`. FPS is `30` or `60`.
   Render one theme and one format per run if time is limited.
6. Deliver the MP4 with its seed number, then offer quick changes: "1. Notun animation style 2. Onno hook 3. Brand colour 4. Longer or shorter 5. Other screen size".

## Work faster
- **Returning user:** if a `brief.json` exists, reuse it and ask only what changed. If the user says "same as before", reuse theme, format and FPS too.
- **Quick mode:** if the user says "taratari" or gives all facts at once, use Mix · Phone · 30 FPS and state that in one line.
- **Draft first:** add `--draft` to check motion quickly before the final render.
- **Variants:** `--variants 3 --draft` makes 3 different looks; the user picks one, then render it with `--seed NUMBER` without `--draft`.
- **Fixed look:** `--style punch` (or any name above). Same `--seed` gives the same video again.
- **After delivery:** give a short caption and 5 hashtags for Facebook, TikTok or Reels, using only the facts in the brief.

## Copy that sounds human
- Write the way a shop owner or founder talks to a customer. Short, concrete, specific to this product.
- Avoid stock phrases such as "unlock", "elevate", "revolutionize", "seamless", "game-changer", and their Bangla equivalents.
- Hook up to 6 words, each feature up to 4 words, one idea per scene. No emoji inside the video.
- Change the sample text completely; never ship it.

## Brief fields
- `product_image` (cut-out photo, replaces the phone mockup), `screenshot` (shown inside the phone), `logo`, `music`: file paths relative to the brief, or empty.
- `kicker`: small line above the hook, such as who it is for.
- `accent`, `accent2`: brand colours as hex, or empty for theme colours.
- `font`, `font_bold`: path to a .ttf, useful for Bangla.
- `ticker`: scrolling strip text (empty uses `offer_small`). `style`, `seed`: see Viral templates.
- `duration` in seconds (10 to 30 works well), `fps`.

## Requirements and limits
- Python 3.10+, Pillow, and ffmpeg (or `pip install imageio-ffmpeg`, or OpenCV).
- If the environment cannot encode MP4, say so plainly and give the user the filled brief and the command to run on a computer. Never claim a video was made when it was not.
- Video is silent unless `music` is set (needs ffmpeg). Use only music the user has the right to use.
- Bangla needs a Bangla font and Pillow built with raqm.

## Brief template
```json
{
  "brand": "HS Gadget Hut",
  "kicker": "For your home",
  "hook": "Dark room? Not anymore.",
  "sub": "A light that notices you first.",
  "product_title": "Sensor night light",
  "product_text": "Walk past and it switches on by itself.",
  "features": [
    "Turns on with motion",
    "Stick it anywhere",
    "Switches off itself"
  ],
  "offer_big": "Order today",
  "offer_small": "Message us to order",
  "cta": "Order now",
  "website": "",
  "ticker": "",
  "style": "auto",
  "seed": 0,
  "duration": 15,
  "fps": 30,
  "product_image": "",
  "screenshot": "",
  "logo": "",
  "music": "",
  "accent": "",
  "accent2": "",
  "font": "",
  "font_bold": ""
}
```

## Renderer: scripts/render.py
```python
#!/usr/bin/env python3
"""Motion graphics ad renderer -> MP4. 3 themes, phone (9:16) and desktop (16:9).
Usage: python render.py --brief brief.json --theme all --format all --out out/
"""
import argparse, json, math, os, random, shutil, subprocess, sys
from functools import lru_cache
from PIL import Image, ImageDraw, ImageFont, ImageFilter, ImageColor, ImageChops, features

FORMATS = {"phone": (1080, 1920), "desktop": (1920, 1080)}
THEMES = {
    "light": dict(bg="#F1ECE2", ink="#171614", muted="#6E675C", accent="#D9512C", accent2="#1F5A49", paper="#FBF8F2"),
    "dark":  dict(bg="#111113", ink="#EFE9DE", muted="#9C958A", accent="#E9A23B", accent2="#4F8A76", paper="#1D1D20"),
    "pop":   dict(bg="#D9512C", ink="#FFF6EA", muted="#FFE0CF", accent="#171614", accent2="#F2C14E", paper="#FBF8F2"),
}
MIX_ORDER = ["dark", "light", "dark", "pop", "light"]
TIMELINE = [("hook", .20), ("product", .23), ("features", .25), ("offer", .16), ("cta", .16)]

DEFAULT = dict(
    brand="HS Gadget Hut", kicker="For your home", hook="Dark room? Not anymore.", sub="A light that notices you first.",
    product_title="Sensor night light", product_text="Walk past and it switches on by itself.",
    features=["Turns on with motion", "Stick it anywhere", "Switches off itself"],
    offer_big="Order today", offer_small="Message us to order", cta="Order now", website="", ticker="", style="auto", seed=0,
    duration=15, fps=30, product_image="", screenshot="", logo="", music="", accent="", accent2="", font="", font_bold="")

clamp = lambda x: max(0.0, min(1.0, x))
out3 = lambda x: 1 - (1 - clamp(x)) ** 3
expo = lambda x: 1 - 2 ** (-10 * clamp(x)) if x < 1 else 1.0
inout = lambda x: 4*x**3 if (x := clamp(x)) < .5 else 1 - (-2*x+2)**3/2
def back(x):
    x = clamp(x) - 1
    return 1 + 2.2*x**3 + 1.2*x**2
rgb = lambda c, a=255: ImageColor.getrgb(c)[:3] + (a,)
def is_bangla(t): return any("\u0980" <= c <= "\u09ff" for c in t)

FONT_DIRS = ["/usr/share/fonts", "/usr/local/share/fonts", os.path.expanduser("~/.fonts"),
             "C:/Windows/Fonts", "/System/Library/Fonts", "/Library/Fonts"]
CFG = {}

@lru_cache(maxsize=None)
def font_index():
    found = {}
    for d in FONT_DIRS:
        for root, _, files in os.walk(d):
            for f in files:
                if f.lower().endswith((".ttf", ".otf", ".ttc")):
                    found[f.lower()] = os.path.join(root, f)
    return found

@lru_cache(maxsize=None)
def font_path(bold, bangla):
    custom = CFG.get("font_bold" if bold else "font")
    if custom: return custom
    b = bold
    if bangla:
        names = ["notosansbengali-bold.ttf" if b else "notosansbengali-regular.ttf",
                 "nirmalab.ttf" if b else "nirmala.ttf", "nirmala.ttc", "freeserifbold.ttf" if b else "freeserif.ttf",
                 "kalpurush.ttf", "solaimanlipi.ttf"]
    else:
        names = ["poppins-bold.ttf" if b else "poppins-regular.ttf", "segoeuib.ttf" if b else "segoeui.ttf",
                 "arialbd.ttf" if b else "arial.ttf", "liberationsans-bold.ttf" if b else "liberationsans-regular.ttf",
                 "dejavusans-bold.ttf" if b else "dejavusans.ttf"]
    idx = font_index()
    if bangla:   # bold first, then regular: some bold files have no Bangla letters
        names += ["notosansbengali-regular.ttf", "nirmala.ttf", "nirmala.ttc", "freeserif.ttf"]
    for n in names:
        if n in idx and (not bangla or has_bangla(idx[n])): return idx[n]
    if bangla: sys.exit("No Bangla font found. Set 'font' and 'font_bold' in the brief to a Bangla .ttf file.")
    return None

def has_bangla(path):
    f = ImageFont.truetype(path, 40)
    return bytes(f.getmask("\u0995")) != bytes(f.getmask("\uffff"))

@lru_cache(maxsize=None)
def font(size, bold, bangla):
    p = font_path(bold, bangla)
    return ImageFont.truetype(p, size) if p else ImageFont.load_default(size)

# ---------- type ----------
@lru_cache(maxsize=512)
def layout(text, size, max_w, bold, max_lines):
    bn = is_bangla(text)
    while True:
        f = font(size, bold, bn)
        lines, cur = [], []
        for word in text.split():
            if cur and f.getlength(" ".join(cur + [word])) > max_w: lines.append(cur); cur = [word]
            else: cur.append(word)
        lines.append(cur)
        if (len(lines) <= max_lines and max(f.getlength(" ".join(l)) for l in lines) <= max_w) or size <= 14: break
        size = int(size * .93)
    lh = int(size * (1.42 if bn else 1.08))
    pos, space = [], f.getlength(" ")
    for i, l in enumerate(lines):
        x, width = 0, f.getlength(" ".join(l))
        for word in l:
            pos.append((word, x, i*lh, f.getlength(word), width)); x += f.getlength(word) + space
    return f, pos, lh, size, len(lines)*lh

@lru_cache(maxsize=2048)
def word_img(word, size, color, bold):
    f = font(size, bold, is_bangla(word))
    pad = int(size*.2)
    im = Image.new("RGBA", (int(f.getlength(word)) + pad*2, int(size*1.6) + pad*2), (0, 0, 0, 0))
    ImageDraw.Draw(im).text((pad, pad), word, font=f, fill=rgb(color))
    return im, pad

# ---------- viral templates: one bundle = text entrance + transition + overlay ----------
TEMPLATES = {
    "punch":   ("pop",   "zoom",   "speedlines"),
    "glitch":  ("slide", "glitch", "scanbar"),
    "whip":    ("slide", "whip",   "ticker"),
    "spot":    ("blur",  "circle", "sparkle"),
    "doors":   ("flip",  "doors",  "rings"),
    "blinds":  ("drop",  "blinds", "confetti"),
    "classic": ("rise",  "sheet",  "none"),
}
ANIM = {"text": "rise"}      # set per scene by frame()

def word_anim(c, im, pad, left, top, size, p, mode, i):
    """Draw one word at progress p (0..1) in the chosen entrance style."""
    q = out3(p)
    cx, cy = left - pad + im.width/2, top - pad + im.height/2
    if mode == "pop":
        k = max(.05, back(p))
        put(c, im.resize((max(1, int(im.width*k)), max(1, int(im.height*k))), Image.BILINEAR), cx, cy, alpha=clamp(p*3))
    elif mode == "slide":
        put(c, im, cx + (1-q)*size*(2.5 if i % 2 else -2.5), cy, alpha=q)
    elif mode == "drop":
        put(c, im, cx, cy - (1-back(p))*size*1.6, angle=round((1-q)*(12 if i % 2 else -12), 1), alpha=clamp(p*3))
    elif mode == "blur":
        r = round((1-q)*size*.18)
        put(c, im.filter(ImageFilter.GaussianBlur(r)) if r else im, cx, cy, alpha=q)
    else:  # flip
        put(c, im.resize((im.width, max(1, int(im.height*max(.04, back(p))))), Image.BILINEAR), cx, cy, alpha=clamp(p*3))

def transition(old, new, p, kind, color, W, H):
    e = inout(p)
    if kind == "zoom":
        def zoom(img, z):
            return img.transform((W, H), Image.AFFINE, (1/z, 0, W*(1-1/z)/2, 0, 1/z, H*(1-1/z)/2), Image.BILINEAR)
        out = Image.blend(zoom(old, 1 + 1.4*e), zoom(new, 1.6 - .6*e), clamp((p-.3)/.4))
        flash = max(0.0, 1 - abs(p-.5)*6)
        return Image.blend(out, Image.new("RGB", (W, H), "white"), flash*.6) if flash else out
    if kind == "glitch":
        base = (old if p < .5 else new).copy()
        power = math.sin(math.pi*p)
        r, g, b = base.split()
        d = int(W*.03*power)
        base = Image.merge("RGB", (ImageChops.offset(r, d, 0), g, ImageChops.offset(b, -d, 0)))
        rnd = random.Random(int(p*14))
        for _ in range(9):
            y, h = rnd.randrange(H), rnd.randrange(H//60, H//14)
            band = base.crop((0, y, W, min(H, y+h)))
            base.paste(ImageChops.offset(band, int(rnd.uniform(-.12, .12)*W*power), 0), (0, y))
        return base
    if kind == "whip":
        out = Image.new("RGB", (W, H))
        x = int(W*e)
        out.paste(old, (-x, 0)); out.paste(new, (W-x, 0))
        k = 1 + int(14*math.sin(math.pi*p))       # motion blur: squash then stretch sideways
        return out.resize((max(1, W//k), H), Image.BOX).resize((W, H), Image.BILINEAR)
    m = Image.new("L", (W, H), 0)
    d = ImageDraw.Draw(m)
    if kind == "circle":
        r = math.hypot(W, H)*e
        d.ellipse([W/2-r, H/2-r, W/2+r, H/2+r], fill=255)
        old = old.copy()
        old.paste(new, (0, 0), m)
        if 0 < r: ImageDraw.Draw(old).ellipse([W/2-r, H/2-r, W/2+r, H/2+r], outline=rgb(color)[:3], width=max(2, W//70))
        return old
    if kind == "doors":
        out = new.copy()
        half = W//2
        x = int(half*e)
        out.paste(old.crop((0, 0, half, H)), (-x, 0))
        out.paste(old.crop((half, 0, W, H)), (half+x, 0))
        return out
    if kind == "blinds":
        n = 8
        for i in range(n):
            q = inout(p*1.6 - i*.085)
            if q > 0: d.rectangle([0, i*H/n, W*q, (i+1)*H/n], fill=255)
        old = old.copy()
        old.paste(new, (0, 0), m)
        return old
    # sheet: a colour sheet leads, the next scene follows
    slant = W*.18
    def sheet(q):
        m = Image.new("L", (W, H), 0)
        x = q*(W + slant)
        ImageDraw.Draw(m).polygon([(0, 0), (x, 0), (x - slant, H), (0, H)], fill=255)
        return m
    old = old.copy()
    old.paste(color, (0, 0), sheet(inout(p/.75)))
    old.paste(new, (0, 0), sheet(inout((p-.25)/.75)))
    return old

def overlay(c, kind, name, t, W, H, th, u):
    """Extra movement on top of a scene. Kept to the edges or brief so text stays readable."""
    d = ImageDraw.Draw(c)
    rnd = random.Random(7)
    cols = [rgb(th["accent"]), rgb(th["accent2"]), rgb(th["ink"])]
    if name == "offer" and kind != "confetti": burst(d, t - .35, W, H, cols, u)
    if kind == "confetti":
        burst(d, t - .35, W, H, cols, u)
    elif kind == "speedlines" and t < .9:
        for i in range(36):
            a = rnd.random()*math.tau
            r0 = max(W, H)*(.45 + .3*out3(t/.9) + rnd.random()*.1)
            r1 = r0 + max(W, H)*.18*(1 - t/.9)
            d.line([(W/2+math.cos(a)*r0, H/2+math.sin(a)*r0), (W/2+math.cos(a)*r1, H/2+math.sin(a)*r1)], fill=cols[i % 3], width=max(1, int(7*u)))
    elif kind == "scanbar":
        y = (t*.55 % 1.2)*H
        d.rectangle([0, y, W, y + 6*u], fill=cols[0])
        for i in range(5):
            x = W*.05 + i*26*u
            h = (20 + 40*abs(math.sin(t*5 + i)))*u
            d.rectangle([x, H-60*u-h, x+14*u, H-60*u], fill=cols[1])
    elif kind == "ticker":
        text = CFG["ticker"] or CFG["offer_small"]
        f = font(int(34*u), True, is_bangla(text))
        unit = text + "   \u2022   "
        step = f.getlength(unit)
        y = H - 100*u
        d.rectangle([0, y, W, y + 70*u], fill=cols[0])
        x = -(t*160*u % step)
        while x < W:
            d.text((x, y + 12*u), unit, font=f, fill=rgb(th["bg"])); x += step
    elif kind == "sparkle":
        for i in range(16):
            x = rnd.choice([rnd.uniform(.02, .12), rnd.uniform(.88, .98)])*W
            y = rnd.random()*H
            r = max(0.0, math.sin(t*3 + i*1.7))*26*u
            if r > 2: d.polygon([(x, y-r), (x+r*.22, y-r*.22), (x+r, y), (x+r*.22, y+r*.22), (x, y+r), (x-r*.22, y+r*.22), (x-r, y), (x-r*.22, y-r*.22)], fill=cols[i % 2])
    elif kind == "rings":
        for i in range(3):
            q = (t*.45 + i/3) % 1
            r = q*max(W, H)*.35
            w = int(8*u*(1-q))
            if w and r > w: d.ellipse([W-r, -r, W+r, r], outline=cols[i % 2], width=w)

def burst(d, t, W, H, cols, u):
    if not 0 < t < 2.2: return
    rnd = random.Random(11)
    for i in range(90):
        a, v = rnd.uniform(-math.pi, 0), rnd.uniform(.35, 1.0)
        x = W/2 + math.cos(a)*v*W*.75*out3(t/1.4)
        y = H*.46 + math.sin(a)*v*H*.34*out3(t/1.0) + H*.22*t*t
        s, spin = rnd.uniform(9, 20)*u, t*9 + i
        dx, dy = math.cos(spin)*s, math.sin(spin)*s*.5
        d.polygon([(x-dx, y-dy), (x+dy, y-dx*.5), (x+dx, y+dy), (x-dy, y+dx*.5)], fill=cols[i % 3])

def plan(style, seed):
    """One template per scene. 'auto' shuffles, so neighbouring scenes never match."""
    if style != "auto": return [style]*len(TIMELINE)
    names = [n for n in TEMPLATES if n != "classic"]
    random.Random(seed).shuffle(names)
    return names[:len(TIMELINE)]

def next_seed(outdir):
    """Pick a seed whose opening style and order differ from earlier runs in this folder."""
    path = os.path.join(outdir, ".style_history.json")
    used = json.load(open(path)) if os.path.exists(path) else []
    recent = [plan("auto", s) for s in used[-4:]]
    for _ in range(300):
        seed = random.randrange(1, 100000)
        p = plan("auto", seed)
        if all(p != r and p[0] != r[0] for r in recent): break
    json.dump(used + [seed], open(path, "w"))
    return seed

def kinetic(c, text, size, color, x, y, max_w, t, delay=0, bold=True, align="left", max_lines=3, stagger=.09):
    """Words rise out of an invisible mask one by one. (x, y) = top edge. Returns height and last word box."""
    f, pos, lh, size, height = layout(text, size, int(max_w), bold, max_lines)
    last = (x, y, 0, lh)
    for i, (word, wx, wy, ww, lw) in enumerate(pos):
        left = x + wx - (lw/2 if align == "center" else 0)
        last = (left, y + wy, ww, size)
        p = expo((t - delay - i*stagger)/.8)
        if p <= 0.001: continue
        im, pad = word_img(word, size, color, bold)
        mode = ANIM["text"]
        if mode != "rise" and size >= 30:
            word_anim(c, im, pad, left, y + wy, size, clamp((t - delay - i*stagger)/.6), mode, i)
            continue
        drop = int((1-p)*size*1.3)
        visible = im.height - drop
        if visible > 0:
            part = im.crop((0, 0, im.width, visible))
            c.paste(part, (int(left - pad), int(y + wy - pad + drop)), part)
    return height, last

def stroke(c, pts, color, width, p):
    """Hand-drawn marker line, revealed up to progress p, thinner at both ends."""
    n = int(len(pts)*clamp(p))
    d = ImageDraw.Draw(c)
    for i in range(1, n):
        q = i/len(pts)
        w = width*(.45 + .55*math.sin(math.pi*clamp(q*.9 + .05)))
        d.line([pts[i-1], pts[i]], fill=rgb(color), width=max(1, int(w)))
        r = w/2
        d.ellipse([pts[i][0]-r, pts[i][1]-r, pts[i][0]+r, pts[i][1]+r], fill=rgb(color))

def underline(x, y, w, u):
    return [(x + w*i/60, y + math.sin(i/60*2.6 + .4)*7*u - i/60*9*u + math.sin(i*.45)*1.4*u) for i in range(61)]

def loop(cx, cy, rx, ry, u):
    pts = []
    for i in range(121):
        a = -2.7 + i/120*6.9
        k = 1 + .06*i/120 + .015*math.sin(a*3)
        pts.append((cx + math.cos(a)*rx*k, cy + math.sin(a)*ry*k - i/120*10*u))
    return pts

# ---------- lit 3D objects (computed once, then moved) ----------
LIGHT = (-.45, -.65, .61)
def shade(color, n):
    d = max(0.0, n[0]*LIGHT[0] + n[1]*LIGHT[1] + n[2]*LIGHT[2])
    hz = max(0.0, n[0]*-.25 + n[1]*-.36 + n[2]*.9) ** 34
    rim = (1 - max(0.0, n[2])) ** 3 * .18
    k = .30 + .78*d
    return tuple(min(255, int(v*k + 255*(hz*.55 + rim))) for v in rgb(color)[:3]) + (255,)

@lru_cache(maxsize=32)
def solid(kind, color):
    S = 420
    im = Image.new("RGBA", (S, S), (0, 0, 0, 0))
    px = im.load()
    if kind == "sphere":
        for y in range(S):
            for x in range(S):
                nx, ny = (x - S/2)/(S*.47), (y - S/2)/(S*.47)
                q = nx*nx + ny*ny
                if q <= 1: px[x, y] = shade(color, (nx, ny, math.sqrt(1-q)))
    else:  # tilted torus, z-buffered surface splat
        zbuf, R, r = {}, S*.33, S*.115
        ct, st, cr, sr = math.cos(.95), math.sin(.95), math.cos(-.5), math.sin(-.5)
        def rot(x, y, z):
            y, z = y*ct - z*st, y*st + z*ct
            return x*cr - y*sr, x*sr + y*cr, z
        for i in range(900):
            a = i/900*math.tau
            for j in range(220):
                b = j/220*math.tau
                n = (math.cos(b)*math.cos(a), math.cos(b)*math.sin(a), math.sin(b))
                x, y, z = rot(R*math.cos(a) + r*n[0], R*math.sin(a) + r*n[1], r*n[2])
                key = (int(x + S/2), int(y + S/2))
                if z > zbuf.get(key, -1e9):
                    zbuf[key] = z
                    px[key] = shade(color, rot(*n))
    return im.filter(ImageFilter.SMOOTH)

@lru_cache(maxsize=256)
def sized(kind, color, d, blur=0):
    im = solid(kind, color).resize((d, d), Image.LANCZOS)
    return im.filter(ImageFilter.GaussianBlur(blur)) if blur else im

@lru_cache(maxsize=64)
def soft_shadow(w, h, alpha):
    m = h*2
    im = Image.new("RGBA", (w + m*2, h + m*2), (0, 0, 0, 0))
    ImageDraw.Draw(im).ellipse([m, m, m+w, m+h], fill=(0, 0, 0, alpha))
    return im.filter(ImageFilter.GaussianBlur(h*.6))

def put(c, im, x, y, angle=0, alpha=1.0):
    if alpha <= .004: return
    if angle: im = im.rotate(angle, Image.BICUBIC, expand=True)
    mask = im.getchannel("A")
    if alpha < 1: mask = mask.point(lambda a: int(a*alpha))
    c.paste(im, (int(x - im.width/2), int(y - im.height/2)), mask)

def prop(c, kind, color, x, y, d, t, delay, u, blur=0, phase=0.0):
    p = back((t - delay)/.9)
    if t <= delay: return
    bob = math.sin(t*1.3 + phase)*14*u
    put(c, soft_shadow(int(d*.7), max(4, int(d*.13)), 60), x, y + d*.68)
    put(c, sized(kind, color, int(d), int(blur*u)), x + (1-p)*200*u*(1 if phase > 2 else -1), y + bob, alpha=clamp((t-delay)/.3))

# ---------- device and images ----------
@lru_cache(maxsize=8)
def load_image(path, maxw, maxh):
    im = Image.open(path).convert("RGBA")
    k = min(maxw/im.width, maxh/im.height)
    return im.resize((max(1, int(im.width*k)), max(1, int(im.height*k))), Image.LANCZOS)

@lru_cache(maxsize=4)
def screen(w, h, accent, accent2):
    if CFG["screenshot"]:
        im = Image.open(CFG["screenshot"]).convert("RGBA")
        k = max(w/im.width, h/im.height)
        im = im.resize((math.ceil(im.width*k), math.ceil(im.height*k)), Image.LANCZOS)
        return im.crop(((im.width-w)//2, 0, (im.width-w)//2 + w, h))
    im = Image.new("RGBA", (w, h), rgb("#FBF8F2"))
    d = ImageDraw.Draw(im)
    R = lambda a, b, x, y, col, al=255, r=.045: d.rounded_rectangle([a*w, b*h, x*w, y*h], r*w, fill=rgb(col, al))
    R(.08, .085, .50, .11, "#171614"); R(.80, .07, .92, .125, accent, r=.06)
    R(.08, .155, .92, .39, accent2); R(.14, .19, .45, .21, "#FFFFFF", 150)
    R(.14, .25, .58, .31, "#FFFFFF"); R(.14, .34, .80, .355, "#FFFFFF", 80)
    for i in range(4):
        y = .43 + i*.125
        R(.08, y, .92, y+.105, "#EFE9DE")
        d.ellipse([.13*w, (y+.025)*h, .13*w+.052*h, (y+.077)*h], fill=rgb(accent if i % 2 == 0 else accent2))
        R(.30, y+.028, .76 - .07*i, y+.047, "#171614", 210, .02); R(.30, y+.064, .60, y+.078, "#6E675C", 130, .02)
    return im

def coeffs(dst, src):
    """Perspective coefficients mapping output points dst to input points src."""
    m = []
    for (x, y), (u, v) in zip(dst, src):
        m.append([x, y, 1, 0, 0, 0, -u*x, -u*y, u]); m.append([0, 0, 0, x, y, 1, -v*x, -v*y, v])
    for i in range(8):
        piv = max(range(i, 8), key=lambda r: abs(m[r][i])); m[i], m[piv] = m[piv], m[i]
        for r in range(8):
            if r != i:
                k = m[r][i]/m[i][i]; m[r] = [a - k*b for a, b in zip(m[r], m[i])]
    return [m[i][8]/m[i][i] for i in range(8)]

@lru_cache(maxsize=96)
def device(h, turn, accent, accent2):
    """Phone with side thickness, glass glare and perspective; turn in degrees."""
    w = int(h*.49)
    rad, bez, depth = int(w*.15), int(w*.032), int(w*.055)
    face = Image.new("RGBA", (w, h), (0, 0, 0, 0))
    d = ImageDraw.Draw(face)
    d.rounded_rectangle([0, 0, w-1, h-1], rad, fill=(12, 12, 13, 255), outline=(150, 145, 138, 255), width=max(2, w//150))
    sw, sh = w - bez*2, h - bez*2
    m = Image.new("L", (sw, sh), 0)
    ImageDraw.Draw(m).rounded_rectangle([0, 0, sw-1, sh-1], rad - bez, fill=255)
    face.paste(screen(sw, sh, accent, accent2), (bez, bez), m)
    d.rounded_rectangle([w*.36, bez*1.8, w*.64, bez*1.8 + w*.07], w*.035, fill=(12, 12, 13, 255))
    glare = Image.new("L", (w, h), 0)
    ImageDraw.Draw(glare).polygon([(w*.52, 0), (w*.9, 0), (w*.28, h), (0, h), (0, h*.82)], fill=20)
    glare = ImageChops.multiply(glare.filter(ImageFilter.GaussianBlur(w*.02)), face.getchannel("A"))
    face.paste((255, 255, 255, 255), (0, 0), glare)
    body = Image.new("RGBA", (w + depth, h), (0, 0, 0, 0))
    edge = Image.new("RGBA", (w, h), (0, 0, 0, 0))
    ImageDraw.Draw(edge).rounded_rectangle([0, 0, w-1, h-1], rad, fill=(72, 69, 66, 255))
    lean = 1 if turn >= 0 else -1
    for i in range(int(depth*min(1, abs(turn)/18)), 0, -1):
        body.paste(edge, (depth//2 + i*lean//2, 0), edge)
    body.paste(face, (depth//2, 0), face)
    W2, H2 = body.size
    s = math.sin(math.radians(turn))
    nw, k = W2*math.cos(math.radians(turn)), H2*.09*s
    x0 = (W2 - nw)/2
    dst = [(x0, max(0, k)), (x0+nw, max(0, -k)), (x0+nw, H2-max(0, -k)), (x0, H2-max(0, k))]
    return body.transform((W2, H2), Image.PERSPECTIVE, coeffs(dst, [(0, 0), (W2, 0), (W2, H2), (0, H2)]), Image.BICUBIC)

# ---------- backdrop ----------
@lru_cache(maxsize=8)
def backdrop(W, H, color, dark):
    base = Image.new("RGB", (W, H), color)
    glow = Image.radial_gradient("L").resize((int(W*1.7), int(H*1.5)))
    fall = glow.crop((int(W*.55), int(H*.45), int(W*.55) + W, int(H*.45) + H))  # light from upper left
    other = Image.new("RGB", (W, H), "#000000")
    return Image.composite(other, base, fall.point(lambda v: int(v*(.34 if dark else .11))))

@lru_cache(maxsize=8)
def grain(W, H, seed):
    rnd = random.Random(seed)
    sw, sh = W//2, H//2
    n = Image.frombytes("L", (sw, sh), bytes(122 + int(rnd.random()*13) for _ in range(sw*sh)))
    return n.resize((W, H), Image.BILINEAR).convert("RGB")

@lru_cache(maxsize=16)
def pill(w, h, color):
    im = Image.new("RGBA", (w*3, h*3), (0, 0, 0, 0))
    ImageDraw.Draw(im).rounded_rectangle([0, 0, w*3-1, h*3-1], h*3//2, fill=rgb(color))
    return im.resize((w, h), Image.LANCZOS)

def cursor(c, x, y, s):
    pts = [(0, 0), (0, 62), (15, 49), (26, 72), (39, 66), (28, 44), (47, 43)]
    d = ImageDraw.Draw(c)
    p = [(x + a*s, y + b*s) for a, b in pts]
    d.polygon([(a+6*s, b+9*s) for a, b in p], fill=(0, 0, 0))
    d.polygon(p, fill=(255, 255, 255))
    d.line(p + [p[0]], fill=(20, 20, 20), width=max(2, int(3.5*s)), joint="curve")

# ---------- scenes ----------
def scene(name, t, dur, W, H, th, dark):
    c = backdrop(W, H, th["bg"], dark).copy()
    port = H > W
    u = min(W, H)/1080
    S = lambda v: int(v*u)
    ink, muted, a1, a2 = th["ink"], th["muted"], th["accent"], th["accent2"]
    M = S(90) if port else S(130)                       # page margin
    top = S(230) if port else S(200)

    def label(text, x, y, delay, color=None, size=34, **kw):
        kinetic(c, text, S(size), color or muted, x, y, W - 2*M, t, delay, False, max_lines=1, stagger=.04, **kw)

    if name != "cta":                                   # progress bars only, no brand until the end
        n = [s for s, _ in TIMELINE].index(name)
        d = ImageDraw.Draw(c)
        hy = S(120) if port else S(70)
        for i in range(5):
            x = M + i*(W - 2*M)/5
            d.rectangle([x, hy, x + (W - 2*M)/5 - S(12), hy + S(7)], fill=rgb(ink if i <= n else muted))

    if name == "hook":
        y = S(560) if port else S(300)
        tw = W - 2*M if port else W*.62
        label(CFG["kicker"], M, y - S(90), .1, a1, 40)
        height, (lx, ly, lw, ls) = kinetic(c, CFG["hook"], S(170 if port else 160), ink, M, y, tw, t, .25)
        stroke(c, underline(lx, ly + ls*(1.45 if is_bangla(CFG["hook"]) else 1.26), lw, u), a1, S(17), inout((t-1.1)/.55))
        kinetic(c, CFG["sub"], S(48), muted, M, y + height + S(90), W*(.7 if port else .48), t, 1.0, False, stagger=.04)
        if port:
            prop(c, "torus", a2, W*.74, H*.79, S(400), t, .5, u, phase=3)
            prop(c, "sphere", a1, W*.27, H*.84, S(170), t, .75, u, phase=1)
            prop(c, "sphere", a2, W*.86, H*.17, S(90), t, .9, u, 3, 4)
        else:
            prop(c, "torus", a2, W*.80, H*.45, S(440), t, .5, u, phase=3)
            prop(c, "sphere", a1, W*.71, H*.75, S(170), t, .75, u, phase=4)
            prop(c, "sphere", a2, W*.92, H*.82, S(90), t, .9, u, 3, 5)

    elif name == "product":
        if port:
            h1, _ = kinetic(c, CFG["product_title"], S(120), ink, M, top, W - 2*M, t, .15, max_lines=2)
            kinetic(c, CFG["product_text"], S(46), muted, M, top + h1 + S(30), W - 2*M, t, .45, False, stagger=.035)
            vx, vy, vh = W*.5, H*.65, S(1080)
        else:
            h1, _ = kinetic(c, CFG["product_title"], S(128), ink, M, S(360), W*.42, t, .15, max_lines=2)
            kinetic(c, CFG["product_text"], S(46), muted, M, S(360) + h1 + S(36), W*.34, t, .45, False, stagger=.035)
            vx, vy, vh = W*.71, H*.55, S(860)
        e = expo((t-.2)/1.3)
        r = int(vh*.39*back((t-.15)/.9))
        if r > 2: put(c, pill(r*2, r*2, a2), vx, vy)
        fy = math.sin(t*1.5)*S(12) + (1-e)*S(520)
        put(c, soft_shadow(int(vh*.42), int(vh*.05), 90), vx, vy + vh*.53)
        if CFG["product_image"]:
            vis = load_image(CFG["product_image"], int(vh*.9), vh)
            put(c, vis, vx, vy + fy, angle=round((1-e)*-10, 1))
        else:
            put(c, device(vh, round(-26 + 12*e + 2*math.sin(t*.7)), a1, a2), vx, vy + fy, angle=round(5 - 9*(1-e), 1))
        prop(c, "sphere", a1, vx - vh*.34, vy + vh*.27, S(150), t, .8, u, phase=1)
        prop(c, "torus", th["accent"], vx + vh*.33, vy - vh*.30, S(170), t, 1.0, u, phase=4)

    elif name == "features":
        items = CFG["features"][:3]
        y0 = S(520) if port else S(300)
        step = S(360) if port else S(210)
        width = W - 2*M if port else W*.64
        d = ImageDraw.Draw(c)
        for i, text in enumerate(items):
            delay, y = .15 + i*.42, y0 + i*step
            line = inout((t-delay)/.7)
            if line > 0: d.rectangle([M, y, M + width*line, y + max(2, S(3))], fill=rgb(muted))
            label(f"0{i+1}", M, y + S(50), delay + .1, a1, 46)
            kinetic(c, text, S(80 if port else 84), ink, M + S(140), y + S(36), width - S(140), t, delay + .18, max_lines=2)
        kind = ["sphere", "torus", "sphere"]
        for i in range(len(items)):
            x, y = (W*(.25 + .27*i), H*.87) if port else (W*.83, y0 + i*step + S(105))
            prop(c, kind[i], a1 if i != 1 else a2, x, y, S(210 if port else 150), t, .3 + i*.42, u, phase=i*2)

    elif name == "offer":
        cx, cy = W/2, H*.47
        f, pos, lh, size, height = layout(CFG["offer_big"], S(270), int(W - 2.6*M), True, 1)
        width = pos[0][4]
        kinetic(c, CFG["offer_big"], size, ink, cx, cy - size*.62, W - 2.6*M, t, .1, align="center", max_lines=1)
        stroke(c, loop(cx, cy + size*(.12 if is_bangla(CFG["offer_big"]) else 0), width/2 + S(55), size*.82, u), a2 if not dark else a1, S(13), inout((t-.75)/.8))
        kinetic(c, CFG["offer_small"], S(56), muted, cx, cy + size*.82 + S(80), W - 2*M, t, 1.0, False, "center", 2, .05)
        for k, (kind, x, y, d_, col) in enumerate([("sphere", .14, .22, 210, a2), ("torus", .84, .76, 320, a1), ("sphere", .86, .20, 110, a1)]):
            prop(c, kind, col if col != th["bg"] else th["accent2"], W*x, H*y, S(d_), t, .2 + k*.15, u, 4 if k == 2 else 0, k*2)

    else:
        y = H*(.27 if port else .17)
        if CFG["logo"]:
            lg = load_image(CFG["logo"], S(620), S(230)); put(c, lg, W/2, y + S(110), alpha=out3(t/.6))
        else: kinetic(c, CFG["brand"], S(210), ink, W/2, y, W - 2*M, t, .05, align="center", max_lines=1)
        by = H*(.55 if port else .59)
        f, pos, lh, size, _ = layout(CFG["cta"], S(60), int(W*.6), True, 1)
        bw, bh = int(pos[0][4] + S(150)), S(150)
        click = 1.55
        press = 1 - .08*math.sin(math.pi*clamp((t-click)/.25))
        e = back((t-.35)/.7)
        if e > .05:
            put(c, pill(int(bw*e*press), int(bh*e*press), a1), W/2, by)
            off = .34 if is_bangla(CFG["cta"]) else .02
            kinetic(c, CFG["cta"], size, th["bg"], W/2, by - size*(.62 + off), W*.6, t, .5, align="center", max_lines=1, stagger=0)
        q = clamp((t-click)/.6)
        if 0 < q < 1:
            g = S(90)*out3(q)
            ImageDraw.Draw(c).rounded_rectangle([W/2-bw/2-g, by-bh/2-g, W/2+bw/2+g, by+bh/2+g], bh/2+g, outline=rgb(a1), width=max(1, int(S(9)*(1-q))))
        kinetic(c, CFG["website"], S(46), muted, W/2, H*(.67 if port else .77), W - 2*M, t, .8, False, "center", 1)
        m = inout((t-.8)/.75)
        if t > .8:
            cursor(c, W/2 + bw*.22 + (1-m)*S(420), by + S(10) + (1-m)*(1-m*.3)*S(520), u*1.25*press)
        prop(c, "torus", a2, W*(.18 if port else .13), H*(.83 if port else .72), S(280), t, .4, u, phase=0)
        prop(c, "sphere", a1, W*(.84 if port else .87), H*(.16 if port else .27), S(170), t, .55, u, phase=4)
    return c

def frame(T, W, H, theme):
    total, start, spans = CFG["duration"], 0.0, []
    for name, share in TIMELINE:
        spans.append((name, start, share*total)); start += share*total
    i = max(k for k, s in enumerate(spans) if T >= s[1] - 1e-9)
    def draw(k, t):
        name, _, dur = spans[k]
        key = MIX_ORDER[k] if theme == "mix" else theme
        th = dict(THEMES[key])
        if key != "pop":
            for a in ("accent", "accent2"):
                if CFG[a]: th[a] = CFG[a]
        text_mode, _, fx = TEMPLATES[CFG["plan"][k]]
        ANIM["text"] = text_mode
        img = scene(name, t, dur, W, H, th, key == "dark")
        overlay(img, fx, name, t, W, H, th, min(W, H)/1080)
        z = 1 + .025*clamp(t/dur)                         # slow camera push
        img = img.transform((W, H), Image.AFFINE, (1/z, 0, W*(1-1/z)/2, 0, 1/z, H*(1-1/z)/2), Image.BICUBIC)
        return img, th
    t = T - spans[i][1]
    img, th = draw(i, t)
    L = .55
    if i and t < L:
        old, _ = draw(i-1, spans[i-1][2] + t)
        color = th["accent2"] if theme != "light" else th["accent"]
        img = transition(old, img, t/L, TEMPLATES[CFG["plan"][i]][1], color, W, H)
    return ImageChops.add(img, grain(W, H, int(T*12) % 4), 1.0, -128)

def find_ffmpeg():
    if shutil.which("ffmpeg"): return shutil.which("ffmpeg")
    try:
        import imageio_ffmpeg
        return imageio_ffmpeg.get_ffmpeg_exe()
    except Exception:
        return None

def render(theme, fmt, outdir, draft, still):
    W, H = FORMATS[fmt]
    if draft: W, H = W//2, H//2
    fps = 15 if draft else CFG["fps"]
    total = CFG["duration"]
    base = os.path.join(outdir, f"ad_{theme}_{fmt}")
    if still:
        times, acc = [], 0
        for _, s in TIMELINE:
            times.append((acc + s*.8)*total); acc += s
        shots = [frame(x, W, H, theme) for x in times]
        sheet = Image.new("RGB", (W*5, H), "white")
        for k, s in enumerate(shots): sheet.paste(s, (k*W, 0))
        sheet.resize((W*5//3, H//3)).save(f"{base}_s{CFG['seed']}_preview.png")
        return print("wrote", f"{base}_s{CFG['seed']}_preview.png")
    path, n = base + (f"_s{CFG['seed']}" if CFG["style"] == "auto" else f"_{CFG['style']}") + ".mp4", int(total*fps)
    ff = find_ffmpeg()
    if ff:
        cmd = [ff, "-y", "-loglevel", "error", "-f", "rawvideo", "-pix_fmt", "rgb24",
               "-s", f"{W}x{H}", "-r", str(fps), "-i", "-"]
        if CFG["music"]:
            cmd += ["-stream_loop", "-1", "-i", CFG["music"], "-map", "0:v", "-map", "1:a",
                    "-c:a", "aac", "-b:a", "192k", "-af", f"afade=t=out:st={max(0,total-1.5)}:d=1.5"]
        cmd += ["-c:v", "libx264", "-preset", "veryfast", "-crf", "20", "-pix_fmt", "yuv420p",
                "-movflags", "+faststart", "-t", str(total), path]
        proc = subprocess.Popen(cmd, stdin=subprocess.PIPE)
        for i in range(n): proc.stdin.write(frame(i/fps, W, H, theme).tobytes())
        proc.stdin.close()
        if proc.wait(): sys.exit("ffmpeg failed")
    else:
        try:
            import cv2, numpy as np
        except ImportError:
            sys.exit("No MP4 encoder. Run: pip install imageio-ffmpeg")
        if CFG["music"]: print("warning: music needs ffmpeg; video will be silent")
        vw = cv2.VideoWriter(path, cv2.VideoWriter_fourcc(*"mp4v"), fps, (W, H))
        if not vw.isOpened(): sys.exit("OpenCV cannot write MP4 here. Run: pip install imageio-ffmpeg")
        for i in range(n): vw.write(np.array(frame(i/fps, W, H, theme))[:, :, ::-1])
        vw.release()
    print("wrote", path)

def main():
    a = argparse.ArgumentParser()
    a.add_argument("--brief", help="JSON file with ad content")
    a.add_argument("--theme", default="all", choices=["light", "dark", "mix", "all"])
    a.add_argument("--format", default="all", choices=["phone", "desktop", "all"])
    a.add_argument("--out", default="out")
    a.add_argument("--fps", type=int, choices=[30, 60], help="overrides the brief")
    a.add_argument("--draft", action="store_true", help="half size, 15 fps, fast")
    a.add_argument("--preview", action="store_true", help="PNG contact sheet only")
    a.add_argument("--style", choices=["auto"] + list(TEMPLATES), help="viral template; auto mixes them")
    a.add_argument("--seed", type=int, help="repeat an earlier look exactly")
    a.add_argument("--variants", type=int, default=1, help="render N different looks in one go")
    args = a.parse_args()
    CFG.update(DEFAULT)
    if args.brief:
        data = json.load(open(args.brief, encoding="utf-8"))
        bad = set(data) - set(DEFAULT)
        if bad: sys.exit(f"Unknown brief keys: {sorted(bad)}")
        CFG.update(data)
        root = os.path.dirname(os.path.abspath(args.brief))
        for k in ("product_image", "screenshot", "logo", "music", "font", "font_bold"):
            if CFG[k]:
                CFG[k] = os.path.join(root, CFG[k])
                if not os.path.exists(CFG[k]): sys.exit(f"File not found for '{k}': {CFG[k]}")
    if args.fps: CFG["fps"] = args.fps
    if any("\u0980" <= ch <= "\u09ff" for ch in json.dumps(CFG, ensure_ascii=False)) and not features.check("raqm"):
        sys.exit("Bangla text needs Pillow with raqm support, otherwise letters break. Use English text or install libraqm.")
    os.makedirs(args.out, exist_ok=True)
    if args.style: CFG["style"] = args.style
    if CFG["style"] != "auto" and CFG["style"] not in TEMPLATES: sys.exit(f"Unknown style: {CFG['style']}")
    early = [k for k in ("kicker", "hook", "sub", "product_title", "product_text", "offer_small", "ticker")
             if CFG["brand"].lower() in CFG[k].lower()]
    if early: print("warning: brand name should appear only at the end; found in:", ", ".join(early))
    fixed = args.seed or CFG["seed"]
    for v in range(max(1, args.variants)):
        CFG["seed"] = fixed + v if fixed else next_seed(args.out)
        CFG["plan"] = plan(CFG["style"], CFG["seed"])
        print(f"variant {v+1}: seed {CFG['seed']} ->", " > ".join(CFG["plan"]))
        for th in (["light", "dark", "mix"] if args.theme == "all" else [args.theme]):
            for f in (["phone", "desktop"] if args.format == "all" else [args.format]):
                render(th, f, args.out, args.draft, args.preview)

if __name__ == "__main__":
    main()
```
