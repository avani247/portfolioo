# CLAUDE.md

## Self-Testing Protocol

**After every code change — no exceptions — Claude must:**

1. **Take a screenshot** of `index.html` using the Puppeteer self-test commands below.
2. **Read the screenshot** with the Read tool and visually inspect it.
3. **Verify against the prompt** — check that every requirement mentioned by the user is visible in the output.
4. **Iterate** until the screenshot matches the prompt. Do not declare a task done without a passing screenshot.

**Non-negotiable checks after every change:**
- Cards in Shipped, Active Obsessions, and Writing sections are populated (never empty)
- No section is blank, missing, or collapsed
- All interactive elements (buttons, tabs, nav links) are present and correctly styled
- No JavaScript errors would prevent rendering (test by reading the JS before writing)
- Data is correctly inlined in `index.html` and `project.html` — do not rely on `fetch()`

**If the screenshot shows empty sections or broken layout:** stop, diagnose the root cause (usually a JS error or missing inlined data), fix it, and re-screenshot before responding to the user.

---

## Website Design Recreation

### Objective
Produce a pixel-accurate recreation of any reference design the user provides. "Pixel-accurate" means every measurable property — spacing, typography, color, alignment, radius, shadow — is within 2px / 2% of the reference. This is the only exit condition for the iterative loop. Round count is irrelevant.

---

### Design Defaults
Use these when the user hasn't specified a value. Never invent outside this system.

**Typography**
- H1: 48px / 700 / lh 1.1
- H2: 36px / 700 / lh 1.15
- H3: 24px / 600 / lh 1.25
- Body: 16px / 400 / lh 1.6
- Small: 14px / 400 / lh 1.5
- Label: 12px / 500 / ls 0.02em

**Spacing (base-8 grid)**
Snap all values to: `4 8 12 16 24 32 48 64 80 96 128px`

**Section spacing**
- Between sections: 96px desktop / 64px mobile
- Section inner padding Y: 80px
- Section inner padding X: 80px desktop / 24px mobile
- Between heading and body: 16px
- Between body and CTA: 32px
- Card grid gap: 24px

**Radius:** buttons 8px · cards 12px · inputs 8px · pills 9999px · modals 16px

**Shadows:** subtle `0 1px 3px rgba(0,0,0,.08)` · card `0 4px 16px rgba(0,0,0,.10)` · elevated `0 8px 32px rgba(0,0,0,.14)`

**Colors:** extract exact hex from reference. Never assume. Flag any color that can't be read precisely.

---

### Technical Defaults
- Tailwind via CDN: `<script src="https://cdn.tailwindcss.com"></script>`
- Placeholder images: `https://placehold.co/{W}x{H}` — match reference dimensions exactly
- Single `index.html`. Mobile-first.
- Icons: inline Heroicons SVG or Lucide CDN. No emoji icons.
- Avoid arbitrary Tailwind values (`w-[347px]`) unless reference demands off-grid. Flag every one used.

---

### Input Modes

**Mode 1 — Screenshot only**
Build directly. No clarifying questions before first pass.

**Mode 2 — Screenshot + tweaks**
Screenshot is base truth. Tweaks are a diff on top. Output a changelog of intentional deviations after the loop.

**Mode 3 — 21st.dev snippet**
- With screenshot: snippet is structure, screenshot wins all visual conflicts.
- Without screenshot: snippet is the reference. Loop against your own render.
- React/TSX: convert to `index.html` using React + Babel CDN builds. Do this silently, note the conversion.
- Unresolvable imports: inline Tailwind + vanilla JS equivalent. Flag with `<!-- substituted: ComponentName -->`.

**Mode 4 — Combination**
Priority order: **Tweaks > Screenshot > Snippet**
List all conflicts and how they were resolved before the code block.

---

### Build Loop

Runs automatically. Do not wait for user prompts between iterations.
```
1. BUILD   → generate/edit the relevant HTML/CSS/JS files
2. RENDER  → open index.html with Puppeteer and take a full-page screenshot
3. INSPECT → read the screenshot with the Read tool; look at every visible section
4. DIFF    → run comparison checklist against the prompt requirements, output results table
5. SCORE   → if 0 failures → EXIT and deliver confirmation
6. FIX     → edit only the failing properties; do not touch passing ones
7. GOTO 2
```

**Self-test command (desktop):**
```bash
npx --yes puppeteer browsers install chrome && \
node -e "
const puppeteer = require('puppeteer');
(async () => {
  const b = await puppeteer.launch();
  const p = await b.newPage();
  await p.setViewport({ width: 1440, height: 900 });
  await p.goto('file://\$(pwd)/index.html');
  await p.waitForTimeout(800);
  await p.screenshot({ path: 'output_desktop.png', fullPage: true });
  await b.close();
})();
"
```

**Self-test command (mobile):**
```bash
node -e "
const puppeteer = require('puppeteer');
(async () => {
  const b = await puppeteer.launch();
  const p = await b.newPage();
  await p.setViewport({ width: 390, height: 844, isMobile: true });
  await p.goto('file://\$(pwd)/index.html');
  await p.waitForTimeout(800);
  await p.screenshot({ path: 'output_mobile.png', fullPage: true });
  await b.close();
})();
"
```

After capturing the screenshot, **always read it with the Read tool** and visually verify:
- All card sections (Shipped, Active Obsessions, Writing) are populated — never empty
- Navigation links render and are positioned correctly
- Hero section (face tracker + name + buttons) is visible
- No broken layout, overflowing text, or invisible elements
- Filter tabs appear above the Shipped grid
- On mobile: single-column layout, nav links not clipped

If Puppeteer is unavailable (no Node, no npx): deliver the edited files, state the error, and ask the user to open `index.html` in a browser and share a screenshot.

---

### Comparison Checklist

Report every iteration as:
`| Property | Reference | Current | Status (PASS/FAIL) |`

**Layout:** page max-width · column count · gaps · section padding · flex/grid alignment · z-index

**Typography:** family · size · weight · line-height · letter-spacing · alignment · color · overflow

**Color:** section/card backgrounds · borders · button states · icon colors · gradients

**Components:** button padding+height · card padding · input height · image dimensions · icon size · radius · shadow

**Responsive:** layout reflow at md (768px) · font size changes · show/hide changes · min touch target 44×44px

---

### Hard Rules
- No elements, copy, or sections not in the reference. Ever.
- Do not improve the design. Reproduce it.
- Loop exits on checklist pass only — not on visual approximation.
- Every assumption, substitution, or off-grid value must be flagged inline.
- User-provided class names and tokens are used verbatim — never renamed or refactored.
- **Never deliver a response claiming a task is done without a passing self-test screenshot.** A task is complete only when the rendered output matches the prompt — not when the code looks correct in theory.
- **Never use `fetch()` to load data from local JSON files.** Always inline data as a JS `const` in the HTML file. `fetch()` is blocked on `file://` URLs and will silently produce empty sections.
- **When syncing `projects.json` to HTML:** always update both `index.html` and `project.html` in the same pass. Partial syncs cause the L2 detail page to show "Project not found".