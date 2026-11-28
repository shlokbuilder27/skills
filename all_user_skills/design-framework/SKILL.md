---
name: design-framework
description: Mandatory bespoke graphic and web art-direction framework triggered automatically whenever designing, building, or auditing any website, web app, UI, poster, carousel, brand kit, or visual/graphic artifact. Selects one of 15 distinct graphic design movements tailored to the client's business niche, picks unique Google Fonts, curates a 60/30/10 color palette, engineers 5-6 high-end abstract/editorial visuals, defines 4-5 liquid in/out animations, and enforces a realistic stock/custom photography pipeline with zero generic templates.
---
# design-framework

Bespoke art-direction and graphic-design engine triggered automatically whenever creating, designing, rebuilding, or reviewing any visual, graphic, UI, poster, brand kit, or website. Eliminates generic cookie-cutter templates by anchoring every project in a distinct graphic design movement tailored to the client's exact business niche.

## When to Use

- Automatically triggers on every request to design, build, style, or redesign a website, landing page, web app, UI component, poster, carousel, thumbnail, brand kit, or graphic asset.
- Invoked explicitly via `@design-framework`.

## Step 1: Lock the Niche-Matched Graphic Design Movement (15 Styles)

Analyze the client's exact business type, audience, and emotional tone, then commit to ONE primary design movement (or a deliberate primary + secondary fusion) from these 15 graphic design styles so no two projects ever look like the same template:

1. **Swiss Style (International Typographic Style):** Asymmetric mathematical grids, crisp sans-serif hierarchy, objective photography, zero ornament. Best for clinics, dental studios, diagnostics, engineering tools, and legal/finance.
2. **Kinetic & Editorial Typography:** Oversized expressive type as the primary visual hero, rhythmic baseline shifts, high-contrast ink rules, and dynamic text motion. Best for agencies, educators, media, and personal brands.
3. **Neo-Brutalism:** Raw high-contrast borders, hard offset shadows, utilitarian badges, unvarnished honesty, and bold primary/acid accents. Best for developer tools, youth streetwear, gyms, and bold modern startups.
4. **Bento Grid:** Modular, scannable compartment cards with varied proportions, clear hierarchy, and tactile micro-interactions. Best for SaaS dashboards, superstores, multi-service hubs, and product catalogs.
5. **Risograph & Tactile Print:** Unbleached paper textures, halftone/grain overlays, overprint ink colors, rubber-stamp seals, and serrated receipt edges. Best for kirana/namkin stores, artisanal food, coffee roasters, and local heritage shops.
6. **Surreal Mixed-Media Collage:** Cutout photography layered with botanical/geometric vectors, torn-paper edges, and unexpected scale contrast. Best for creative studios, boutiques, music, and cultural events.
7. **Bauhaus:** Primary geometric primitives (circle, triangle, square), balanced diagonal tension, functional grid discipline, and red/yellow/blue/black accents. Best for workshops, architecture, hardware, and education.
8. **Minimalism (Anti-Slop / Editorial Minimal):** Generous negative space, razor-thin hairlines, quiet monochrome/warm-stone surfaces, and single-focus clarity. Best for luxury clinics, skincare, architects, and high-trust portfolios.
9. **Acid Graphics & Chrometype:** Liquid metallic gradients, wireframe grids, high-energy Y2K/cyber typography, and electric contrast on dark obsidian surfaces. Best for gaming, electronics, music, and experimental tech.
10. **Glassmorphism & Spatial UI:** Translucent frosted layers, subtle specular borders, depth-layered organic blobs, and fluid liquid transitions. Best for modern wellness, fintech, iOS utilities, and spatial apps.
11. **Art Deco:** Symmetrical stepped geometry, sunburst rays, high-contrast gold/brass metallic accents on deep emerald or midnight navy, and vintage glamour. Best for jewellery showrooms, fine dining, hotels, and festive gifting.
12. **Art Nouveau:** Flowing botanical curves, organic whiplash linework, warm pastel-and-ochre palettes, and hand-crafted ornamental frames. Best for bakeries, patisseries, florists, salons, and saree/bridal boutiques.
13. **Ukiyo-e & Japandi:** Warm washi-paper neutrals, muted indigo/terracotta/sage tones, woodblock line rhythm, and serene asymmetrical balance. Best for cafes, tea houses, ceramics, wellness, and minimalist lifestyle brands.
14. **Mid-Century Modern:** Warm teak/mustard/olive/burnt-orange palettes, starburst and boomerang motifs, clean geometric warmth, and optimistic retro-modernism. Best for furniture, interior designers, cafes, and family brands.
15. **3D Claymorphism & Sculptural Renders:** Soft matte tactile volumes, inflated rounded geometry, gentle ambient occlusion lighting, and friendly playful depth. Best for student apps, edtech, kids' brands, and interactive consumer tools.

## Step 2: Select Bespoke Google Fonts (2-Font Cap)

- Pick a unique, niche-appropriate Google Fonts pairing (1 expressive Display/Headline font + 1 high-legibility Body/UI font, plus an optional Monospace font strictly for batch codes, prices, or technical specs).
- Avoid defaulting to generic Inter/Roboto across every project; match letterform personality (e.g., `Fraunces` for artisanal warmth, `Cormorant Garamond` for bridal/jewellery luxury, `Syne` or `Space Grotesk` for modern kinetic/tech, `Playfair Display` for editorial patisseries, `Plus Jakarta Sans` or `DM Sans` for crisp UI).

## Step 3: Hunt & Lock a Custom 60 / 30 / 10 Color Palette

- Define exact `:root` CSS variables tailored to the niche:
  - **60% Dominant Surface:** Background tone matching the physical environment of the business (e.g., warm cotton paper `#FBF6EE`, clinical alabaster `#FAF9F5`, deep obsidian `#0D0F12`).
  - **30% Secondary Structural Surface:** Card/panel/section contrast tone (`1px` or `2px` crisp borders over blurry drop shadows).
  - **10% High-Contrast Action Accent:** Brand signature color + dedicated high-visibility conversion CTA color (such as WhatsApp green `#15803D` or `#1E6F3D` for local service ordering).

## Step 4: Engineer 5 to 6 High-End Abstract & Editorial Visuals

- Never leave pages with sterile empty boxes or generic clip-art icons. Build 5 to 6 custom SVG/CSS visual elements embedded cleanly into the layout:
  1. Hero kinetic watermark, geometric/organic backdrop, or procedural mesh.
  2. Custom brand emblem, monogram, or heritage stamp seal.
  3. Niche-specific custom SVG illustrations or duotone product/category icons.
  4. Tactile section dividers (wave, deckle paper edge, hairline architectural rule, or ornamental filigree).
  5. Status badges, trust seals, or live operational meters.

## Step 5: Choreograph 4 to 5 Liquid In/Out Animations

- Use smooth physical easing (`cubic-bezier(0.22, 1, 0.36, 1)`) for 4 to 5 coordinated motion beats:
  1. **Entrance Curtain / Buffer Reveal:** Smooth shutter, wipe, or fade-scale reveal on page load.
  2. **Hero Staggered Kinetic Entry:** Masked headline reveal + badge settle.
  3. **Scroll-Triggered Intersection Reveals:** Staggered card/section entry as the user scrolls.
  4. **Tactile Interactive Micro-States:** Hover lift, border/ink shift, or liquid pill expansion when adding items or selecting options.
  5. **Drawer / Modal In-Out Transition:** Smooth slide-up sheet, shutter menu, or receipt-tear drawer exit/entry.

## Step 6: Realistic Imagery & Media Pipeline

- **Stock & Web Photography:** Source authentic, high-resolution, orientation-matched photography (or verified direct product/subject URLs) and apply unified CSS color-grading filters so every photo shares consistent lighting and warmth.
- **Resilient Fallbacks:** Always attach clean `onerror` SVG/canvas visual fallbacks so broken external images never render ugly broken-link icons.
- **Local Client Swap Hook:** Keep all brand copy, image URLs, phone numbers, and catalog items inside a top-level `SITE_CONFIG` object so real-world client photos can replace demo stock photos in minutes.

## Gotchas

- Never reuse the exact same layout, font pair, or color palette across two different client niches.
- Never sacrifice mobile legibility, fast load speed, or clear conversion buttons for decorative visual complexity.
- Always declare the chosen Design Movement, Font Pair, Color Palette, 5-6 Visuals, and 4-5 Animations briefly before or alongside building the visual output.
