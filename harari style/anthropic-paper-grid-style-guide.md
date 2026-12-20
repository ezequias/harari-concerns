# Paper Grid Style Guide

Visual system from the "Karpathy Playbook" slides and the "Harari Warnings" page.
Use it to reproduce the same look in later pages, decks and dashboards.

**Mood:** warm paper, faint engineering grid, one hot orange accent, heavy tight headlines, white cards with soft shadows. Editorial and technical at once. Calm, not loud.

---

## 1. Core rules

1. One accent color: orange. Other colors only mark categories.
2. Headlines are very bold and tightly spaced. Body text is quiet gray.
3. Everything sits on white cards over a paper grid.
4. Small uppercase labels with wide letter spacing name every block.
5. Mono font for anything "technical": tags, timestamps, file names.
6. One serif italic line per page for a human voice.
7. Motion is slow and purposeful. Hover states always respond.

---

## 2. Color tokens

Define all colors as variables on `:root`. Never hard-code colors in components.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | `#FBF9F5` | `#171513` | Page |
| `--grid` | `#EFEBE4` | `#201D1A` | Grid lines, code bar |
| `--card` | `#FFFFFF` | `#1F1C19` | Cards, pills |
| `--ink` | `#141414` | `#F3EFE9` | Headlines, strong text |
| `--mute` | `#7A736B` | `#A39B90` | Body, captions |
| `--line` | `#E9E4DC` | `#34302B` | Borders, dividers |
| `--or` | `#E5672E` | same | Accent |
| `--orsoft` | `#FDF4EE` | `#2A1D16` | Accent card fill |
| `--bl` | `#3C78D8` | same | Blue category, timestamps |
| `--gr` | `#2A9D6E` | same | Green category |
| `--pu` | `#8B5CF6` | same | Purple category |
| `--go` | `#D4A017` | same | Gold category |

Soft accent borders: orange `#F2B79A`, blue `#A9C3EE`, green `#9AD3BA`, purple `#CDBBF7`, gold `#E8D08A`.

Shadow: `--sh: 0 1px 2px rgba(60,40,20,.05), 0 8px 24px rgba(60,40,20,.06)` (dark: `0 8px 24px rgba(0,0,0,.35)`).

```css
:root{--bg:#FBF9F5;--grid:#EFEBE4;--card:#fff;--ink:#141414;--mute:#7A736B;--line:#E9E4DC;
--or:#E5672E;--orsoft:#FDF4EE;--bl:#3C78D8;--gr:#2A9D6E;--pu:#8B5CF6;--go:#D4A017;
--sh:0 1px 2px rgba(60,40,20,.05),0 8px 24px rgba(60,40,20,.06);color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){
--bg:#171513;--grid:#201D1A;--card:#1F1C19;--ink:#F3EFE9;--mute:#A39B90;--line:#34302B;
--orsoft:#2A1D16;--sh:0 8px 24px rgba(0,0,0,.35);color-scheme:dark}}
:root[data-theme="dark"]{/* same values as above */}
```

---

## 3. Typography

| Role | Font | Weight | Size | Notes |
|---|---|---|---|---|
| Display / H1 | Inter | 800 | `clamp(52px,9vw,112px)` | line-height `.92`, letter-spacing `-.045em` |
| H2 | Inter | 800 | `clamp(36px,5vw,60px)` | line-height `.98`, letter-spacing `-.04em` |
| Card title | Inter | 800 | 22px | letter-spacing `-.02em` |
| Body | Inter | 400 | 16–17px | color `--mute` |
| Lede | Inter | 400 | 19px | `max-width: 30ch` |
| Eyebrow / kicker | Inter | 800 | 13px | UPPERCASE, letter-spacing `.14–.16em` |
| Serif line | Instrument Serif | italic 400 | `clamp(26px,3.4vw,40px)` | One per page. Accent words in orange |
| Pull quote | Instrument Serif | italic 400 | 21px | Orange left border, 3px |
| Mono | JetBrains Mono | 700 | 12–15px | Tags, timestamps, code bars |

Google Fonts link:

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;800&family=Instrument+Serif:ital@1&family=JetBrains+Mono:wght@500;700&display=swap">
```

Always add fallbacks: `Inter, system-ui, sans-serif` / `"Instrument Serif", Georgia, serif` / `"JetBrains Mono", monospace`.

Use typographic punctuation in visible text: ’ “ ” –.

---

## 4. Background grid

```css
body{
  background:var(--bg);
  background-image:
    linear-gradient(var(--grid) 1px,transparent 1px),
    linear-gradient(90deg,var(--grid) 1px,transparent 1px);
  background-size:48px 48px;
}
```

---

## 5. Layout

- Container: `max-width:1180px`, side padding `28px`.
- **Slide section:** two columns, `5fr / 7fr`, gap `48px`, padding `64px 0`, bottom border `1px solid var(--line)`.
  - Left column is sticky (`top:24px`): kicker, H2, lede, tag.
  - Right column is a stack of cards, gap `18px`.
- **Hero:** two columns `1.25fr / 1fr`: text left, diagram right.
- **Media block:** `7fr / 5fr`, image left, text right.
- Under `860px`: all grids go to one column, sticky is removed, padding drops to `44px`.

Page rhythm: hero → media/source → numbered sections → closing action card → footer.

---

## 6. Components

### Eyebrow
Orange uppercase label with a filled square before it.
```css
.eyebrow{font:800 13px/1 Inter;letter-spacing:.16em;text-transform:uppercase;color:var(--or);display:flex;gap:10px;align-items:center}
.eyebrow:before{content:"";width:11px;height:11px;background:var(--or)}
```
Text pattern: `AI Lectures / The <Name> Playbook`.

### Kicker
Numbered section label above each H2: `01 / REALITY`. Dark gray, uppercase, wide spacing.

### Chips (header tags)
Mono text, 12px radius, 1px soft colored border, white fill. Each chip uses one category color. They are links. Hover: lift `-3px`, add shadow, fill `--orsoft`.
Naming pattern: `/reality`, `/power`, `/truth`.

### Tag pill
Uppercase, bold, orange text, 1px soft-orange border, 10px radius. One per section, under the lede. It states the one-line takeaway.

### Card
```css
.card{background:var(--card);border:1px solid var(--line);border-radius:22px;box-shadow:var(--sh);padding:24px 26px}
```
Structure: title row (H3 left, timestamp right), then body paragraph, then optional pull quote.

### Timestamp tag
Mono, 12px, blue text, 1px soft-blue border, 8px radius. Link to the source at that second. Hover: blue fill, white text.

### Rule card
Accent card for the one big idea: fill `--orsoft`, border soft orange, no shadow. Small orange uppercase label, then a bold 24px statement.

### Pull quote
Serif italic, 3px orange left border, 14px left padding.

### Numbered steps
46px circle, 1px soft-orange border, orange number, white fill. Bold uppercase 15px title and gray description. Two columns, gap `20px 26px`. Place under a gray mono "file name" bar (e.g. `./actions.md`).

### Bar comparison
Rounded-top bars in category colors, big white number inside, mono label under the number, gray caption row below, baseline `1px solid var(--line)`.

### Orbit diagram
A circle of linked nodes around an orange core.
- Core: orange circle, white bold text, double ring `box-shadow: 0 0 0 14px var(--orsoft), 0 0 0 15px #F2B79A`, soft pulse animation (`scale 1.04`, 4s). Links to the closing section.
- Nodes: six pills on a circle at angles −90°, −30°, 30°, 90°, 150°, 210° (radius 40% of the box). Each has a mono number and a label, an orange 1.5px border, and links to a section.
- Lines: SVG `line` from center to each node, orange, `stroke-width:.9` in a 100×100 viewBox, `stroke-dasharray:2.2 2.2`, animated `stroke-dashoffset` (1.6s linear).
- Motion: ring rotates 70s linear. Pills counter-rotate so text stays upright. Hover pauses everything. Pill hover: orange fill, white text.
- Pill needs a wrapper: wrapper holds position and `translate(-50%,-50%)`, the inner link holds the counter-rotation.

### Media block (video)
Thumbnail with 24px radius, border, shadow. Orange round play button (84px) with a soft 10px halo. Hover: image zooms to `1.04`, button scales `1.12`. Next to it: eyebrow, H2, lede, outline button.

### Outline button
```css
.btn{font:800 13px Inter;letter-spacing:.12em;text-transform:uppercase;color:var(--ink);border:2px solid var(--ink);border-radius:14px;padding:14px 20px}
.btn:hover{background:var(--ink);color:var(--bg)}
```

### Theme switch
Fixed top right, pill shape, card fill, 1px border, icon + label (`☾ Dark` / `☀ Light`). Sets `data-theme` on `<html>` and stores it in `localStorage` inside `try/catch`. Default follows the system setting.

### Footer
Uppercase 12px gray row, wide spacing, source on the left, note on the right. Orange for key words.

---

## 7. Motion

| Where | Effect |
|---|---|
| Hero load | Fade up 14px, 0.7s, second column delayed 0.15s |
| Chips, cards, buttons | Hover lift or fill, 0.2–0.25s |
| Orbit | Slow spin, moving dashes, core pulse |
| Media | Image zoom on hover |
| Anchors | `scroll-behavior:smooth` |

Always add:
```css
@media (prefers-reduced-motion:reduce){*{animation:none!important}}
```

---

## 8. Copy style

- Headlines are short, concrete and slightly provocative: "Gods do not stay slaves".
- Ledes are one sentence, plain words, under 30 characters wide per line.
- Cards use 2–3 short sentences. One idea each.
- Tags and kickers use nouns, not sentences.
- Footer states the source and any limits (for example, inferred speakers).

---

## 9. Build rules for published HTML pages in Claude

- One self-contained `.html` file.
- Scripts only from `cdnjs.cloudflare.com`, `cdn.jsdelivr.net/npm/`, `cdn.tailwindcss.com`, `code.jquery.com`. Pin exact versions.
- Styles only from `fonts.googleapis.com`. Fonts from `fonts.gstatic.com`.
- No remote images. Embed images as `data:` URIs. Resize first (about 720px wide, JPEG quality 72).
- Include `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">` and safe-area padding on `:root`.
- Define colors as tokens. Redefine them for dark mode in three places: media query guarded with `:not([data-theme="light"])`, and `[data-theme="dark"]`.
- Add `<meta name="claude:search" content="...">` after `<title>`.
- `localStorage` works but wrap it in `try/catch`.
- No `alert`, `confirm`, `prompt` or `window.print()`.

---

## 10. Reusable prompt

> Build a page in the **Paper Grid** style: warm paper background (`#FBF9F5`) with a 48px faint grid, one orange accent (`#E5672E`), Inter 800 headlines with tight negative letter spacing, Instrument Serif italic for one subtitle, JetBrains Mono for tags and timestamps. Use white cards (22px radius, soft shadow, 1px warm border), uppercase wide-spaced eyebrows with an orange square, numbered kickers (`01 / TOPIC`), a two-column slide layout with a sticky left column, link chips in the header, a rotating orbit diagram with bold dashed lines, a pull-quote with an orange left border, and a closing numbered-steps card. Include a light/dark switch, hover states on every link, and respect reduced motion.
