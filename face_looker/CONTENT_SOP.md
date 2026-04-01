# Content SOP — Avani's Portfolio Website

## The one rule

**Edit `projects.json`. Run the sync. Done.**

Everything on the website — cards, writing, obsessions, L2 detail pages — is driven by `projects.json`. The HTML files are just templates with a data snapshot baked in.

---

## Why do you need to sync? (Architecture critique)

Short answer: because the site runs as a local `file://` URL, and browsers block `fetch()` on `file://` URLs for security reasons.

In a production deployment (e.g. served via GitHub Pages, Vercel, or any web server), the right fix would be:

```html
<script>
  fetch('projects.json')
    .then(r => r.json())
    .then(data => renderSite(data));
</script>
```

This would mean `projects.json` → auto-updates → no sync step needed ever.

**Why we don't do this today:** The site is opened directly as `index.html` in a browser (`file://` protocol). `fetch()` is blocked by the browser's same-origin policy on `file://`. So the data must be inlined.

**The workaround:** A Python sync script reads `projects.json`, serializes it to a single-line JSON string (no literal newlines), and replaces the `const data = {...};` line in both `index.html` and `project.html`.

**The risk to watch:** If `const data = ...` is ever written with a literal newline inside a string value, the browser's JS parser will throw a silent syntax error and the entire page goes blank. The sync script guards against this with `assert '\n' not in inline`.

---

## How to sync after editing projects.json

Run this from inside the `face_looker/` folder:

```bash
python3 - <<'EOF'
import json

with open('projects.json', encoding='utf-8') as f:
    data = json.load(f)

inline = json.dumps(data, ensure_ascii=False, separators=(',', ':'))
assert '\n' not in inline, "Literal newline in JSON — aborting"
new_const = 'const data =' + inline + ';'

for fname in ['index.html', 'project.html']:
    with open(fname, encoding='utf-8') as f:
        html = f.read()
    start = html.find('    const data =')
    if start == -1:
        print(f'ERROR: marker not found in {fname}'); continue
    start += 4
    line_end = html.find('\n', start)
    with open(fname, 'w', encoding='utf-8') as f:
        f.write(html[:start] + new_const + html[line_end:])
    print(f'{fname} synced OK')
EOF
```

Or use Claude Code — just ask "sync projects.json" and it will run this.

---

## Content reference: projects.json structure

```
{
  "meta": {
    "favicon": "images/favicon.png",   ← path to favicon image
    "siteTitle": "Avani Shitole — Product Manager"
  },
  "projects": [ ... ],     ← Shipped section cards
  "obsessions": [ ... ],   ← Active Obsessions section cards
  "writing": [ ... ]       ← Thoughts & Writing section rows
}
```

---

## Adding / editing a project card (Shipped section)

Each entry in `"projects"` renders one card in the Shipped grid.

```json
{
  "id": "my-project",                          ← URL-safe unique ID (no spaces)
  "icon": "🤖",                                ← Emoji icon (not shown on card, used internally)
  "thumbnail": "images/thumbnails/foo.png",    ← Card image (180px tall, full-width)
  "title": "My Project Title",
  "description": "One or two sentences shown on the card.",
  "category": "corporate",                     ← "corporate" | "experiments" | "clients"
  "tags": ["AI", "Product"],                   ← Array of tag strings
  "linkType": "l2",                            ← "l2" = opens detail page | "url" = opens external URL | "" = not clickable
  "url": "",                                   ← External URL (only used when linkType = "url")
  "l2": {
    "coverImage": "images/covers/foo.png",     ← Full-width image at top of detail page
    "blocks": [ ... ]                          ← Content blocks (see Block Types below)
  }
}
```

**Thumbnail images** go in `images/thumbnails/`. Recommended size: 800×400px.
**Cover images** go in `images/covers/`. Recommended size: 1600×600px.

---

## Adding / editing an obsession card (Active Obsessions section)

Same structure as a project card, but without `category` and `l2`:

```json
{
  "id": "my-obsession",
  "icon": "🧠",
  "thumbnail": "images/thumbnails/foo.png",
  "title": "What I'm Into",
  "description": "A sentence about it.",
  "tags": ["AI", "Research"],
  "linkType": "url",    ← "url" = clickable and opens external URL | "" = not clickable
  "url": "https://..."
}
```

---

## Adding / editing a writing entry (Thoughts & Writing section)

```json
{
  "id": "my-article",
  "tags": "AI · Product",            ← String (not array) — shown as tag label
  "title": "Article Title",
  "excerpt": "One sentence teaser.",
  "linkType": "l2",                  ← "l2" = opens detail page | "url" = opens external URL
  "url": "",                         ← External URL (only for linkType = "url")
  "l2": {
    "blocks": [ ... ]                ← Content blocks for the article detail page
  }
}
```

---

## Block types (for l2.blocks in projects and writing)

All blocks go inside the `"blocks"` array in order. They render top-to-bottom on the detail page.

### `heading` — Section label (small caps, blue)
```json
{ "type": "heading", "text": "The Problem" }
```

### `text` — Body paragraph
```json
{ "type": "text", "text": "Your paragraph here.\n\nUse \\n\\n for paragraph breaks." }
```
Note: Use `\n\n` (two characters: backslash-n) in the JSON — NOT an actual line break. Actual line breaks in JSON strings will break the site.

### `bullets` — Unordered list
```json
{ "type": "bullets", "items": ["Point one", "Point two", "Point three"] }
```

### `images` — One or more images in a 2-column grid
```json
{ "type": "images", "srcs": ["images/screenshots/foo.png", "images/screenshots/bar.png"] }
```
Single image: `"srcs": "images/screenshots/foo.png"` (string also works)
Images go in `images/screenshots/`.

### `image-slider` — Auto-scrolling horizontal carousel
```json
{ "type": "image-slider", "images": ["carousels/img1.png", "carousels/img2.png", ...] }
```
Images go in `carousels/`. Hover to pause.

### `linkedin` — Link preview card with hover screenshot
```json
{
  "type": "linkedin",
  "url": "https://chatgpt.com/g/...",
  "title": "Display title for the card",
  "excerpt": "One-sentence description shown on the card.",
  "thumbnail": ""
}
```
Despite the name, works for any URL (ChatGPT, LinkedIn, GitHub, etc.). The source label is auto-detected from the hostname. Hovering shows a live Microlink screenshot preview.

### `pdf` — Inline PDF embed
```json
{ "type": "pdf", "src": "files/MyDoc.pdf", "label": "Read the proposal" }
```
PDFs go in `files/`. Renders as a full-width scrollable viewer (600px tall desktop, 400px mobile).

---

## Favicon

To change the favicon:
1. Drop your favicon file into `images/` (e.g. `images/favicon.png`)
2. Update `meta.favicon` in `projects.json`
3. Run the sync (only needed if you also changed other content — the favicon path in the HTML is hardcoded separately in the `<link>` tags)

To update the hardcoded favicon paths in the HTML directly:
- `index.html` line ~7: `<link rel="icon" type="image/png" href="images/favicon.png">`
- `project.html` line ~7: same

---

## Adding a new writing article with an L2 page

1. Add a new entry to `"writing"` in `projects.json`:
```json
{
  "id": "my-new-article",
  "tags": "AI · Design",
  "title": "My Article Title",
  "excerpt": "One sentence teaser for the card.",
  "linkType": "l2",
  "url": "",
  "l2": {
    "blocks": [
      { "type": "text", "text": "Opening paragraph." },
      { "type": "heading", "text": "Section one" },
      { "type": "text", "text": "Body of section one." }
    ]
  }
}
```

2. Run the sync script.
3. Open `index.html` — the new card appears in Thoughts & Writing.
4. Click it — navigates to `project.html?id=my-new-article&section=writing`.

---

## Quick cheatsheet

| I want to... | Edit this in projects.json | Then sync? |
|---|---|---|
| Change a card title/description | `projects[].title` or `.description` | Yes |
| Add a new project card | Add object to `projects[]` | Yes |
| Add a writing article with full page | Add to `writing[]` with `linkType: "l2"` and `l2.blocks` | Yes |
| Make an obsession card clickable | Set `linkType: "url"` and `url: "https://..."` | Yes |
| Change favicon | Update `meta.favicon` and replace the image file | Only if changing other content too — otherwise just edit the `<link>` tag directly |
| Add a cover image to a project | Set `l2.coverImage` to the image path | Yes |
| Add content to a project detail page | Add blocks to `l2.blocks` | Yes |

---

## Safe string rules (critical)

These rules prevent the "blank website" bug:

1. **No literal line breaks inside JSON string values.** Write `\n` (the two characters `\` and `n`), not an actual newline.
2. **No trailing commas** after the last item in an array or object. JSON does not allow trailing commas.
3. **Validate your JSON** before syncing: paste it into [jsonlint.com](https://jsonlint.com) or run `python3 -c "import json; json.load(open('projects.json'))"`.
