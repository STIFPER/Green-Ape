# GreenApe Flower Menu — Design Brief for Designers & Design Agents

Hand this file (plus `HANDOFF.md` for engineering rules) to a designer or an AI design agent before they touch anything. It describes the visual system as it actually exists today, the constraints the site must respect, and how to deliver work so it can be shipped without rework.

**Live site:** https://greenape.pages.dev/ · **Repo:** https://github.com/STIFPER/GreenApe (branch `main`)

---

## 1. What this product is

A single-page, mobile-first **flower menu** for the Green Ape cannabis shop. Customers open it on their phones (mostly) to see which strains are in stock and at which weight (1G / 3.5G). It is updated monthly from a stock spreadsheet. The client is Thai-speaking; all on-site copy is English.

Design goals, in priority order:
1. **Glanceable stock:** a customer must see in one second which sizes of a strain are available.
2. **Readable on a small phone** (390px wide) with one hand, no pinch-zoom (zoom is deliberately disabled).
3. **On-brand and playful** — the mascot is a sleepy ape wearing goggles; the tone is cheeky, not corporate.
4. **Seasonal themes must be temporary and removable** without touching strain data (see §9).

## 2. Brand tokens (source of truth: `index.html` Tailwind config + `<style>`)

| Token | Value | Use |
|---|---|---|
| Background `bg` | `#2a1962` | page background (deep purple) |
| Primary `primary` | `#c6dc3b` | lime: titles, in-stock weight labels, accents |
| Tertiary | `#e8246e` | hot pink: date pill (default), Offers button, promo accents |
| Outline navy | `#1b1040` | outline colour for all mascot-style vector art |
| SATIVA header | `#9e9e5e` | olive |
| INDICA header | `#4a5585` | slate blue |
| HYBRID header | `#9e7b5e` | tan/brown |
| COMPOUND GENETICS | card bg `#112237`, text `#c8c7c7` | premium navy card, light-grey text, white prices |
| Halloween accents (temporary) | orange `#ff7518`, lime glow `#c6dc3b`, goggle lens `#a6d93b` | only while the seasonal theme is on |

**Terpene pill colours** (white bold text on each): myrcene `#2b398c`, caryophyllene `#77823d`, humulene `#fd8b03`, limonene `#7bc70f`, ocimene `#009282`, phellandrene `#fd0106`, pinene `#08a152`, terpinolene `#4b5e3d`, terpineol `#ee5a29`, linalool `#9094d8`, bisabolol `#e6c122`. Unknown terpene → grey `bg-gray-600`. If you add a terpene, add its colour to the Tailwind config **and** keep contrast ≥ 4.5:1 for the white label.

**Typography** (files in `assets/fonts/`):
- **BD Supper Bold** (`BDSupper-Bold.woff2`) — display font: logo area titles, strain names, weight labels, prices on cards. Chunky, quirky; always uppercase.
- **Yellix Regular** (`Yellix-Regular.woff2`) — small UI text: THC/CBD pills, terpene pills, SOLD OUT pill, small prices. Used up to bold/semibold via synthesized weight.
- **Fredoka** (Google Fonts) — fallback only.
- Do not introduce new typefaces without asking; the page loads two local fonts on purpose to stay fast on mobile data.

**Logos & art:** `assets/Green Ape Logo.png` (white wordmark on transparent, 290×67, header), `assets/logo.png` (800×800 mascot, PWA icon), promo art `promo-popup.png` (1080×1350), `promo-1/2/3.png`, `preolls-greenape.png`, `ato-cbd.png`. The mascot style: thick navy outline, flat fills, sleepy half-closed eyes, white goggles with lime-green lenses pushed up on the head, a small gold ear-ring.

## 3. Layout

- Max content width 1400px, centred, 16px side padding.
- **Mobile (<768px): one column**, section order is fixed: SATIVA → INDICA → HYBRID → COMPOUND GENETICS. **Desktop (≥768px): two balanced columns** (CSS multi-column; each section card must never split across columns).
- Below the menu: Party Pack promo → Pre-Rolls promo → CBD Oil promo (full-width blocks, their own palettes — keep them visually distinct from the strain cards).
- A promo popup opens on load (image `promo-popup.png`); a floating pink **Offers** button re-opens it. Both sit above everything else (z-40+), so nothing decorative may depend on being above them.
- Header, top to bottom: (optional seasonal tagline) → wordmark logo → `FLOWER MENU` (lime, 40/48px) → date pill (auto-generated "MONTH YEAR").

## 4. Component anatomy — the strain card

Each strain is one row inside a section card. Left to right:

1. **Badge slot** — fixed 36px (mobile) / 50px (desktop) wide on *every* row so names always align, whether or not a badge exists. Holds the NEW / BEST SELLER / BUY-1-GET-1 vector badge when the strain has one; empty otherwise.
2. **Info block** — strain name (BD Supper, 16/18px, uppercase, 1–2 lines) → optional type chip (COMPOUND GENETICS only: SATIVA/HYBRID/INDICA) → THC and CBD pills → **exactly two** terpene pills with the note in brackets, e.g. `MYRCENE (MUSK)`.
3. **Weight columns** — two fixed-width columns (52px mobile / 68px desktop) separated by a hairline: small price on top, big weight label (`1G`, `3.5G`) underneath.

**Stock states (per weight, independent):**
- In stock: grey price over a lime (white on COMPOUND) weight label.
- Out of stock: the price is replaced by a thin-outlined **SOLD OUT** pill and the weight label dims to ~25% opacity. The strain row stays visible.
- Out of stock in **both** sizes: the strain is hidden from the menu entirely (data is kept for restocking). Never design a "fully sold out" row state.

**Sorting inside a section** (design must tolerate any of these appearing first): BEST SELLER → NEW → strains with both sizes → 1G only → 3.5G only.

**Hard layout rules learned the hard way:**
- The SOLD OUT pill must fit inside its 52px/68px column. A pill wider than the column collides with the divider — we shipped that bug once (a ghost icon inside the pill). Any new pill content must be re-tested at 390px.
- The info block loses width as the weight columns/badge slot grow; THC/CBD/terpene pills then wrap into tall stacks that look "fat". Keep pill text ≤ 9–10px and padding tight; test with a long name like `PINEAPPLE XPRESS 2.0` and a long terpene like `CARYOPHYLLENE (PEPPER)`.
- Name wraps are fine (2–3 lines on mobile) but the price columns must stay top-aligned to the first line.

## 5. Interaction & motion

- Hover (desktop) tints the whole row and recolours the name; tap shows the same on mobile. Rows are clickable (reserved for a future detail view — don't add navigation).
- Existing motion is minimal. New motion must be subtle, loop-safe, GPU-friendly (`transform`/`opacity`/`filter` only) and **must stop under `prefers-reduced-motion: reduce`**.
- No auto-playing audio, no parallax, no scroll-jacking, no full-screen overlays other than the existing promo popup.

## 6. Technical constraints a designer must design within

- **No build step.** Tailwind comes from the CDN `<script>`; React is loaded from unpkg. All components are hand-compiled `React.createElement` calls inside `index.html` (see `HANDOFF.md` §1 — every change is made twice, in `index.html` and in the JSX copies).
- Visuals must be **inline SVG strings or CSS** — no new raster images unless unavoidable (every image costs mobile data). If you must add one, deliver it ≤ 100 KB, with a transparent background, in `assets/`.
- Tailwind arbitrary values (`w-[52px]`, `bg-[#ff7518]/40`) are fine; classes must exist in the Tailwind CDN build.
- The page must never scroll horizontally. Decorative layers must be `pointer-events: none` and clipped (`overflow-hidden`) so they can't create horizontal scroll or block taps.
- Pinch-zoom is locked by design (`user-scalable=no`). Type must therefore be readable at its default size — don't go below 8px for secondary pills, 9px for pill text on mobile.
- Test viewports: **390×844** (primary), 360×740 (smallest realistic), 768×1024, 1280×800.

## 7. Content rules the design must not break

- Strain names, tags, terpene labels: UPPERCASE English. Prices are baht with the `฿` prefix and thousands comma (`฿1,100`).
- Regular flower is always ฿350 (1g) / ฿1,100 (3.5g). Compound Genetics is always ฿700 / ฿2,500. Prices are data, not design — never restyle them to look discounted.
- THC/CBD are ranges as supplied (`24-28%`, `<1%`). Don't reformat.
- Cannabis-industry context: keep imagery stylised/illustrative. No photorealistic product shots, no health claims in any new copy.

## 8. How to deliver design work

Preferred handoff, in order:
1. **Annotated mockups** at 390px and 1280px (Figma/PNG/PDF), covering default, hover, in-stock, one-size-out, and a long-name row.
2. **Vector assets as standalone `.svg` files**: explicit `viewBox`, no fixed `width`/`height`, no external fonts, no filters that Safari renders poorly, outline `#1b1040` at roughly 2.5–4 units on a 100-unit-wide canvas, flat fills (the existing icons are the reference — see `components/halloween/Halloween.js` and `components/icons/`).
3. A short **change list**: which components change, which tokens are new, what must be hidden/removed later.

Don't deliver: full-page screenshots as the only spec, fonts we don't own, or art with baked-in text that needs translating.

**Before any change goes live** the implementer previews it locally (`python3 -m http.server`), checks 390px and desktop, then waits for the client's explicit "push". Never publish a design change without that confirmation.

## 9. Seasonal / festival themes (temporary by definition)

Seasonal looks are decoration added on top of the standard menu, never a re-skin of the data.

- **Switch + expiry:** every theme sits behind a `SHOW_<THEME>` flag with a hard end date, so the site reverts by itself even if nobody removes it. Strain data, prices and stock logic are never touched by a theme.
- **Brand-specific, not clip-art.** The client explicitly asked that the Halloween look *not* resemble another dispensary's site (The Dispensary). So: no stock bats, cobwebs, spiders or candy corn. Use the mascot's goggles, the lime "slime" colour, jungle motifs, glowing eyes, a green cauldron, etc.
- **Don't crowd the menu.** The client already pushed back once on decorating every row (small icons in each strain's badge slot were removed). Decorate the header, section headers and dividers; leave the strain rows clean. Keep any per-row effect to hover/badges.
- **No hard-edged translucent layers.** A fog band with hard top/bottom edges looked like a rendering bug. Use radial/soft gradients or masks so overlays fade to nothing.
- **Removability:** all theme code lives between `HALLOWEEN START/END` markers plus marked usage comments; document removal steps in `HANDOFF.md` §6 whenever a theme is added.
- Past/current theme reference: **"Ape-loween" (Halloween 2026, ends 2026-11-03 Bangkok time)** — mascot-goggle pumpkins (tappable, say "BOO!"), ghost/skull with goggles, lime slime drips under every section header and across the page top, hanging jungle vines, witch hat on the title, blinking glowing eyes, lime glow on cards, orange date pill. Use it as the quality bar for the next festival (e.g. Loy Krathong, Christmas, New Year, Songkran).

## 10. Review checklist (copy into every design PR / handoff)

- [ ] 390px: no horizontal scroll, no overlapping text, SOLD OUT pill inside its column
- [ ] Long name + long terpene row still readable; pills don't stack into tall blobs
- [ ] Badge slot reserved on rows without a badge (names aligned)
- [ ] COMPOUND GENETICS card is legible (light text on navy; shadows not lost)
- [ ] Section order on mobile is SATIVA → INDICA → HYBRID → COMPOUND GENETICS
- [ ] Decorative layers are `pointer-events: none`, clipped, and respect `prefers-reduced-motion`
- [ ] Nothing above the promo popup / Offers button z-index
- [ ] Theme (if any) has a flag, an expiry date, and removal notes
- [ ] No new raster images > 100 KB; no new fonts
- [ ] Strain data and prices untouched
