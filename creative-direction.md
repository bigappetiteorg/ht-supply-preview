# HT Supply for Business — Creative Direction Sheet

**Project:** Hungry Tum Supply for Business
**Site:** ht-commercial-preview
**Purpose:** Define creative direction for all site images to ensure visual consistency across the storefront.

---

## Brand Reference

| Token | Value | Usage |
|---|---|---|
| Brand Orange | `#ff8c42` | CTA buttons, accents, links |
| Dark Green | `#173f2d` | Footer, dark sections, logo |
| Warm Cream | `#fdfdf9` | Page background |
| Ink | `#111827` | Primary text |
| Orange Light | `#fff0e5` | Card backgrounds, tints |

**Fonts:** DM Sans (body) · Oswald (display headings)
**Tone:** Commercial foodservice — real kitchens, working ingredients. Not food-blog precious. Bold, warm, appetite-driving. Aimed at restaurant and street food operators, not home cooks.

---

## Overall Photography Style

- **Subject:** Commercial food photography — ingredients, finished dishes, packaging
- **Lighting:** Natural-leaning, warm tones. Avoid overly clinical studio white. Some texture and shadow welcome.
- **Colour temperature:** Warm. Aligns with orange brand palette.
- **Composition:** Bold. Images must read clearly when cropped small (tile cards are ~230px tall).
- **Background:** Warm natural surfaces — rustic wooden boards, light marble, cream linen, kraft paper. Avoid dark slate or studio-black backgrounds; the site palette is warm and light. The CSS adds its own dark gradient overlay at the bottom of each tile for text legibility, so images should be bright and vibrant.
- **NO text overlays** — the site CSS adds all labels. Supply clean images only.

---

## 1. Cuisine Sprite Sheet — `assets/cuisines.png`

**Priority:** Critical
**File:** `assets/cuisines.png`
**Current state:** Placeholder exists — needs replacing

### Technical Spec

This is a **single image used as a CSS sprite** across the entire site. The CSS slices it into a 3×3 grid using `background-position` percentages. Every cuisine tile, the hero section right-panel, and all collection banners pull from this one file.

- **Recommended output size:** 3000px × 2000px (3:2 ratio per cell = 1000×667 each)
- **Format:** PNG or high-quality WebP
- **Grid layout:** 3 columns × 3 rows — each cell must work independently as a standalone image

### Grid Layout — What goes where

```
┌──────────────────┬──────────────────┬──────────────────┐
│  [0,0]           │  [1,0]           │  [2,0]           │
│  Burger &        │  Fried Chicken   │  Breakfast &     │
│  Smashburger     │  & Wings         │  Brunch          │
├──────────────────┼──────────────────┼──────────────────┤
│  [0,1]           │  [1,1]           │  [2,1]           │
│  Wraps, Pitas    │  Indian &        │  Asian           │
│  & Grills        │  South Asian     │                  │
├──────────────────┼──────────────────┼──────────────────┤
│  [0,2]           │  [1,2]           │  [2,2]           │
│  Caribbean       │  Mexican         │  Desserts &      │
│                  │                  │  Bakery          │
└──────────────────┴──────────────────┴──────────────────┘
```

### Per-Cell Creative Direction

| Cell | Cuisine | Key Subjects | Mood |
|---|---|---|---|
| Top-left | **Burger & Smashburger** | Stacked smash patty, melted cheese pull, sesame bun, gherkin | Indulgent, close-up, slightly moody dark background |
| Top-centre | **Fried Chicken & Wings** | Crispy coated wings, sauce drizzle, dipping pot | High contrast, golden-brown on dark slate |
| Top-right | **Breakfast & Brunch** | Stacked muffin sandwich, egg, sausage, hash brown | Warm morning light, golden tones |
| Mid-left | **Wraps, Pitas & Grills** | Flatbread wrap split open, grilled meat visible, fresh veg | Mediterranean warmth, terracotta tones |
| Mid-centre | **Indian & South Asian** | Curry in karahi/pan, naan on side, coriander garnish | Rich, deep colour — turmeric/saffron yellows |
| Mid-right | **Asian** | Noodle bowl, sesame seeds, chopsticks, steam | Dark bowl, broth sheen, moody overhead angle |
| Bot-left | **Caribbean** | Jerk chicken, rice and peas, plantain | Vibrant, warm, street food energy |
| Bot-centre | **Mexican** | Loaded taco or burrito, salsa, jalapeños | Bold red/green colour contrast |
| Bot-right | **Desserts & Bakery** | Brownie stack or muffin cross-section, crumb detail | Warm brown tones, soft focus background |

### Important: Seam Tolerance
Cells do not need to stitch seamlessly — each is independently cropped. However, overall colour temperature should feel consistent across the full grid so the homepage tiles look like a cohesive set.

---

## 2. Packaging Tile — `assets/packaging.webp`

**Priority:** High
**File:** `assets/packaging.webp`
**Current state:** Placeholder exists — needs replacing
**Usage:** Background image for the Packaging & Consumables cuisine tile (10th tile on homepage grid)

### Spec
- **Size:** 1000px × 667px minimum
- **Format:** WebP
- **Subject:** Commercial food packaging — takeaway boxes, sauce pots, paper bags, food containers — arranged as a styled flat lay or hero shot
- **Colour:** Neutral/kraft tones. Avoid any branding visible on the packaging (should be blank/generic stock).
- **Composition:** Works cropped from centre — keep key subjects in the middle third

---

## 3. Hero Section — right-side decorative panel

**Priority:** High
**File:** Reuses `assets/cuisines.png` (top-left cell, `0% 0%` position)
**Usage:** The hero section shows the top-left cell of the sprite as a right-panel image with rounded corners and a drop shadow

No separate file needed — this will be resolved when `cuisines.png` is updated. The Burger & Smashburger cell will appear here. Ensure it works as a standalone appetising image at roughly 30% viewport width.

---

## 4. Product Detail Page — Magna Premium Smash Patty

**Priority:** Medium
**File:** None currently — placeholder text reads "EXACT PRODUCT IMAGE PENDING"
**Page:** `/products/magna-premium-smash-patty/index.html`

### Spec
- **Size:** 800px × 600px minimum
- **Format:** WebP or PNG
- **Subject:** Raw or packaged 3oz smash patty — ideally a single patty on a dark surface or in context (grill/prep board). Can use a pack shot if supplier image is available.
- **Style:** Clean product focus. Dark or neutral background. Matches site tone.

---

## 5. Product Catalogue — 55 Missing Product Images

**Priority:** Medium (site degrades gracefully with "PRODUCT IMAGE PENDING" text)
**Usage:** Catalogue grid cards — displayed at 190px height, `object-fit: contain` on white/light background

### Style Spec for All Product Images
- **Size:** 800×800px square, or at minimum 500×500px
- **Format:** WebP preferred (PNG acceptable)
- **Background:** White or very light neutral — these render inside a white card
- **Style:** Clean pack shot. Product centred. No complex backgrounds.
- **Source:** Supplier/manufacturer pack shots acceptable if available

### Missing Products by Category

**Meat (3)**
- Big Al's Lightly Coated Chicken Wings (1×1kg)
- Frontier Chicken Karaage (5×1kg case)
- JJ Halal Whole Muscle Spicy Chicken Bites (1×2kg)
- Meadowvale Crispy Hot Wings (5×2kg case)

**Dry Stock (13)**
- Aroy-D Coconut Milk (Can) 400ml
- Baeksul Spicy Bulgogi Sauce for Pork 290g
- Biona Organic Chickpeas 400g
- Bold Bean Co Queen Butter Beans 570g
- DE Thai Jasmine Rice (AAA) 1kg
- Hikari Savoury White Miso 300g
- Huong Sen Saigon Rice Vermicelli 400g
- Korean Belly Glass Noodles 500g
- Lee Kum Kee Premium Light Soy Sauce 500ml
- Lobo Green Curry Paste 50g
- Maeploy Red Curry Paste 400g
- Master Teriyaki Sauce 340g
- Miyatake Sanuki Udon (180g × 3)
- Otoki Sesame Oil 160ml
- Shirley Coconut Biscuits 105g
- Soldanza Pepper/Sweet Plantain Chips 71g
- Soldanza Ripe Plantain Chips 71g
- Sysco Classic Madras Curry Powder 500g
- Walkerswood Green Seasoning 280g
- Walkerswood Hot & Spicy Jerk Seasoning 280g

**Buns & Bakery (7)**
- Billionaire Brownie (1×16ea)
- Millionaire Shortbread (1×16ea)
- Oreo Brownie (1×16ea)
- Raspberry Jam Brownie (1×16ea)
- Walnut Chocolate Cookie (1×16ea)
- Pitta Bread (6×6)

**Fries & Sides (5)**
- Kimchi In Jar (Whole Cabbage Kimchi) 2.5kg
- Pickled Radish Slice (350g × 30 packs)
- Blue Ville Pickled Radish Slice 10×350g
- Potato Puffs (10kg case)
- Potato Puffs (4×2.5kg case)
- Royal Umbrella Thai Hom Mali Jasmine Rice 10kg

**Sauces (4)**
- Cook Asia Thai Sweet Chilli Dipping Sauce 2L
- Lemongrass Sriracha 455ml
- Santa Maria Memphis Hickory BBQ Sauce 1100g
- Vegan Garlic Mayonnaise 1L

**Drinks (5)**
- D&G Cream Soda Bottle 355ml
- D&G Ginger Beer Bottle 355ml
- Ting Grapefruit 330ml
- Ting Pineapple 330ml

**Veg (4)**
- Red Chilli Peppers (1×3kg)
- Red Onions (1×1kg)
- Sliced Red Onions (1×1kg)

**Vegan (1)**
- Falafel (60×25g)

**Dry Stock — Confectionery (4)**
- Pringles Buffalo Ranch (14×156g)
- Reese's Peanut Butter Cups (36×42g)
- Reese's Pieces Theatre Box (12×113g)
- Sour Patch Kids Original (12×102g)
- Sour Patch Watermelon (12×102g)

**Packaging (2)**
- Plain White Greaseproof Paper 350×225mm (1×1920ea)
- Express Sticker Service (pack shot / service illustration)

---

## 6. Favicon / Browser Icon

**Priority:** Low (cosmetic)
**Files needed:** `favicon.ico` or `favicon.svg` + `apple-touch-icon.png`

### Spec
- **Mark:** "HT" monogram or a simplified version of the Hungry Tum Supply wordmark
- **Colour:** White mark on `#173f2d` (dark green) background, or orange `#ff8c42` on dark
- **Sizes:** 32×32px (favicon), 180×180px (apple touch icon)
- **Style:** Bold, legible at tiny sizes — no fine detail

---

## Priority Order Summary

| # | Asset | File | Priority |
|---|---|---|---|
| 1 | Cuisine sprite sheet (3×3 grid) | `assets/cuisines.png` | Critical |
| 2 | Packaging tile background | `assets/packaging.webp` | High |
| 3 | Magna Smash Patty product shot | *(new file, referenced in HTML)* | Medium |
| 4 | 55 missing catalogue product images | *(uploaded to Supabase storage)* | Medium |
| 5 | Favicon / browser icon | `favicon.ico` + touch icon | Low |

---

*Creative direction by HT Supply · Last updated December 2026*
