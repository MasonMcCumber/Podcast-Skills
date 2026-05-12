---
name: quote-cards
description: >
  Generates branded quote card images from podcast episode quotes. Use this skill
  whenever the user asks for quote cards, episode images, social graphics, or
  Phase 3 of the podcast pipeline. Also triggers on: "make quote cards",
  "generate quote images", "create social graphics from the transcript",
  "podcast quote images", "Instagram quote cards", "TikTok quote cards".

  Produces 9 JPG files per episode (3 quotes × 3 canvas sizes):
    16:9  (1200×628px)  — blog, show notes, podcast platforms
    1:1   (1080×1080px) — Instagram feed
    9:16  (1080×1920px) — TikTok, Instagram Reels, Stories

  Requires: transcript or quote list, logo PNG upload.
---

# Quote Cards Skill — Phase 3

## Step 0 — Gather Inputs

1. **Quotes** — either extracted from an uploaded transcript, or provided directly
   by the user. Select the 3 strongest, most standalone guest quotes.
2. **Logo PNG** — uploaded watermark file
3. **Guest name and company** — for attribution line

**Selecting quotes:** Choose lines that are punchy, self-contained, and quotable
out of context. Avoid quotes that depend on the surrounding conversation to make
sense. Prioritize bold claims, memorable analogies, and counterintuitive takes.

---

## Step 1 — Generate Images (Python + Pillow)

### Fonts — CRITICAL
**Never use PIL's default bitmap font.** It renders at ~10px and is unreadable.
Always load TrueType fonts explicitly:

```python
from PIL import Image, ImageDraw, ImageFont
FONT_BOLD = "/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf"
FONT_REG  = "/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf"
f_quote = ImageFont.truetype(FONT_BOLD, 42)
f_attr  = ImageFont.truetype(FONT_REG,  28)
f_mark  = ImageFont.truetype(FONT_BOLD, 90)
```

Verify fonts exist before running: `ls /usr/share/fonts/truetype/dejavu/DejaVuSans*.ttf`
If missing, abort and notify the user.

### Canvas sizes

```python
SIZES = {
    "16x9": (1200,  628),
    "1x1":  (1080, 1080),
    "9x16": (1080, 1920),
}
```

### Colors

```python
BG_TOP = (14,   6,  12)   # #0E060C — gradient top
BG_BOT = (22,  12,   8)   # #160C08 — gradient bottom
PINK   = (255,  45, 120)  # #FF2D78 — opening quote mark
WHITE  = (245, 240, 248)  # #F5F0F8 — quote body text
GOLD   = (255, 184,  48)  # #FFB830 — attribution line
```

### Background gradient

```python
def make_gradient(w, h):
    img = Image.new("RGB", (w, h))
    draw = ImageDraw.Draw(img)
    for y in range(h):
        t = y / h
        r = int(BG_TOP[0] + (BG_BOT[0] - BG_TOP[0]) * t)
        g = int(BG_TOP[1] + (BG_BOT[1] - BG_TOP[1]) * t)
        b = int(BG_TOP[2] + (BG_BOT[2] - BG_TOP[2]) * t)
        draw.line([(0, y), (w, y)], fill=(r, g, b))
    return img
```

### Text wrapping (pixel-width, not character count)

```python
def wrap_text(text, font, max_width, draw):
    words = text.split()
    lines, current = [], []
    for word in words:
        test = " ".join(current + [word])
        if draw.textlength(test, font=font) <= max_width:
            current.append(word)
        else:
            if current:
                lines.append(" ".join(current))
            current = [word]
    if current:
        lines.append(" ".join(current))
    return lines
```

### Layout

- Horizontal padding: 8% of canvas width each side
- `max_text_w = w - pad_x * 2`
- Opening curly quote mark (`\u201c`) centered horizontally
- All text centered horizontally
- Entire block (quote mark + quote lines + attribution) **vertically centered** on canvas:
  ```python
  total_h = mk_h + 8 + q_block_h + 28 + a_line_h
  start_y = (h - total_h) // 2
  ```
- Line gap between quote lines: 14px
- Attribution gap below last quote line: 28px
- Attribution prefix: em dash — `f"\u2014 {attribution}"`

### Watermark

```python
def paste_watermark(img, logo_src, size=120, margin=24):
    logo = logo_src.copy().convert("RGBA")
    logo = logo.resize((size, size), Image.LANCZOS)
    r, g, b, a = logo.split()
    a = a.point(lambda x: int(x * 0.5))   # 50% opacity
    logo = Image.merge("RGBA", (r, g, b, a))
    img.paste(logo, (img.width - size - margin, img.height - size - margin), logo)
```

### No decorative elements
No bars, borders, boxes, lines, or shapes. Text and watermark only.

### Save

```python
img.save(path, "JPEG", quality=94)
```

---

## Step 2 — File Naming

Pattern: `[quote-slug]_[format].jpg`

- `quote-slug`: 3–5 word kebab-case summary of the quote content
- `format`: `16x9`, `1x1`, `9x16`

Example: `compound-effect-marketing_1x1.jpg`

**Filename, alt text, and title text must all relate to the quote but not be
identical to each other.**

---

## Step 3 — Output Summary

Print after completing:

| Quote | 16:9 | 1:1 | 9:16 |
|-------|------|-----|------|
| Quote 1 slug | ✓ | ✓ | ✓ |
| Quote 2 slug | ✓ | ✓ | ✓ |
| Quote 3 slug | ✓ | ✓ | ✓ |

Present all 9 files with `present_files`.
