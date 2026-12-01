---
name: layout-spacing-responsive
description: Use when setting or fixing margins, padding, gaps, alignment, grids and breakpoints in any UI: a strict spacing scale, shared alignment edges instead of centering everything, and responsive behavior verified at real widths.
---

# Layout, Spacing and Responsive

Most "this UI looks off" problems come from three things: random spacing values, blocks that don't share edges, and layouts that only work at one width. This skill fixes all three with a small set of rules and a way to check them.

## 1. Spacing scale (4 px base)

Use only these values for margin, padding and gap:

`0, 4, 8, 12, 16, 24, 32, 48, 64, 96, 128`

```css
:root {
  --space-1: 4px;   --space-2: 8px;   --space-3: 12px;  --space-4: 16px;
  --space-5: 24px;  --space-6: 32px;  --space-7: 48px;  --space-8: 64px;
  --space-9: 96px;  --space-10: 128px;
}
```

On native platforms, use the same numbers as theme constants (SwiftUI: a `Spacing` enum; Flutter: a `Gaps` class; Android: `dimens.xml`).

**Proximity rule:** space inside a group is smaller than space between groups. Typical steps:

| Relationship | Space |
|---|---|
| Icon to its label | 4–8 |
| Label to its input | 8 |
| Field to field | 16 |
| Group to group inside a section | 24–32 |
| Section to section | 48–96 |

If two things are related, they are closer together than unrelated things. When everything has the same gap, nothing reads as a group.

**Padding rule:** a container's inner padding is greater than or equal to the gap between its children. A card with 12 px padding and 24 px gaps looks broken.

**Ownership rule:** a parent owns the space between its children (`gap` in flex and grid). Components don't set outer margins on themselves, so they can be reused anywhere without double spacing.

## 2. Alignment: shared edges, not a shared center

- Define one content column with a left edge (and a max width). Headings, paragraphs, forms, tables and buttons all start on that edge.
- **Don't center everything on one vertical axis.** Centered blocks of different widths create ragged left and right edges, and the eye can't find where lines start. Center only short, isolated things: an empty state, a modal, a single deliberate hero line.
- Align across components: an icon column, label column and value column line up row after row. Text baselines line up in a row of mixed sizes (`align-items: baseline`).
- Numbers in tables are right-aligned and use tabular figures (`font-variant-numeric: tabular-nums`).
- Primary actions sit in a consistent place (for example bottom-right of dialogs and forms on desktop, full-width at the bottom on mobile).

### Grid

| Width | Columns | Gutter | Outer margin |
|---|---|---|---|
| < 600 px | 4 | 16 | 16 |
| 600–1023 px | 8 | 24 | 24 |
| ≥ 1024 px | 12 | 24 | 32+ |

- Max content width: about 1200–1280 px for app layouts. For reading text, limit lines to 60–75 characters (`max-width: 68ch`).
- Wide screens get more margin, not stretched content.

## 3. Typography rhythm

- Body line-height 1.4–1.6; headings 1.1–1.25.
- Use a type scale with 5–7 steps (for example 12, 14, 16, 18, 22, 28, 36) and nothing in between.
- Space above a heading is larger than the space below it, so the heading belongs to the content it introduces.
- Fluid sizes for large headings only: `font-size: clamp(1.75rem, 1.2rem + 2vw, 2.5rem);`. Keep body text in `rem` so user font settings work.

## 4. Responsive behavior

Work mobile-first: write the base styles for narrow screens, then add `min-width` media queries. Place breakpoints where the content breaks, not at device names.

Checklist:
- **No horizontal scroll** at any width from 320 px up (except inside an intentional scroll container such as a wide table).
- **Touch targets** are at least 44×44 px, with at least 8 px between adjacent targets.
- Anything available on hover is also reachable by tap and keyboard.
- Use **container queries** for components that live in both narrow and wide slots (`container-type: inline-size;`).
- Use `grid-template-columns: repeat(auto-fill, minmax(16rem, 1fr));` for card and tile lists instead of fixed column counts.
- Use `min-height: 100dvh` instead of `100vh` on mobile. Respect safe areas: `padding: env(safe-area-inset-top) ...`.
- Images: `max-width: 100%; height: auto;`, `aspect-ratio` set to prevent layout shift, `srcset` for different resolutions.
- Tables: on small screens, either scroll horizontally inside a wrapper with a visible hint, or turn each row into a stacked label/value block.
- Navigation collapses deliberately (a tab bar or menu button), not by wrapping into two broken rows.
- Long words and URLs don't break the layout (`overflow-wrap: anywhere;` on user content). Truncate with an ellipsis only where the full text is available elsewhere.

## 5. Verify it (don't eyeball one width)

On the web, take screenshots at several widths and check for overflow:

```js
// verify-layout.mjs: run with `node verify-layout.mjs http://localhost:3000`
import { chromium } from 'playwright';
const url = process.argv[2];
const widths = [320, 375, 414, 768, 1024, 1280, 1440, 1920];
const browser = await chromium.launch();
const page = await browser.newPage();
for (const w of widths) {
  await page.setViewportSize({ width: w, height: 900 });
  await page.goto(url, { waitUntil: 'networkidle' });
  await page.screenshot({ path: `shot-${w}.png`, fullPage: true });
  const overflow = await page.evaluate(() =>
    document.documentElement.scrollWidth > window.innerWidth);
  const offScale = await page.evaluate(() => {
    const ok = new Set([0,4,8,12,16,24,32,48,64,96,128]);
    const bad = new Set();
    for (const el of document.querySelectorAll('body *')) {
      const s = getComputedStyle(el);
      for (const p of ['marginTop','marginBottom','marginLeft','marginRight',
                       'paddingTop','paddingBottom','paddingLeft','paddingRight',
                       'rowGap','columnGap']) {
        const v = parseFloat(s[p]);
        if (!isNaN(v) && v > 0 && !ok.has(Math.round(v))) bad.add(`${p}:${v}`);
      }
    }
    return [...bad].slice(0, 30);
  });
  console.log(w, overflow ? 'HORIZONTAL OVERFLOW' : 'ok', offScale.length ? offScale : '');
}
await browser.close();
```

Then **look at the screenshots** and check: left edges line up, groups read as groups, nothing is cramped at 320 px, and nothing is stretched thin at 1920 px. On native, run the smallest and largest simulator plus one tablet, in both orientations and with the largest accessibility text size.

## Done when

- Every spacing value comes from the scale (the off-scale list is empty, or each exception is explained).
- There is no horizontal overflow at any tested width.
- Content blocks share left edges, and only deliberate elements are centered.
- Touch targets are at least 44 px.
- Screenshots at every tested width have been reviewed.
