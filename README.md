# VASTRA AI

### Your Style. Your Identity. Your AI Designer.

VASTRA AI is a personal styling website prototype that helps people discover their style, coordinate colours, create outfits and make better use of their wardrobe. It brings style consultation, outfit planning and brand suggestions together in one place.

> **Prototype status:** Outfit recommendations are rule-based, and the mannequin is an illustration. AI chat, photo analysis, photorealistic outfit generation, live shopping and real virtual try-on are not connected in this standalone version.

The main page, [`index.html`](index.html), now uses the supplied ATELIER studio lookbook, renamed VASTRA AI. The original VASTRA prototype described below remains available at [`classic.html`](classic.html). Both are prototypes; neither provides photorealistic virtual try-on.

## The problem

Choosing an outfit involves many decisions: what suits the occasion, which colours work together, which shoes to wear and how to stay within a budget. Inspiration is often scattered across social media and shopping websites, and users still need to adapt it to their own wardrobe.

## The idea

VASTRA AI aims to be a digital fashion assistant. A user shares their preferences, receives head-to-toe outfit ideas, explores colour combinations and saves looks for later. The longer-term vision is to combine this with realistic outfit visualisation, conversational AI and verified product recommendations.

The prototype is designed for students, professionals, people exploring their personal style and anyone looking for everyday or occasion-specific outfit ideas. It includes Western and Indian style options.

## How it works

1. **Take the style quiz:** Choose aesthetics, occasions, colour moods, preferred fit, budget and goals.
2. **Explore outfits:** View three suggested combinations of tops, bottoms, footwear and accessories. Regenerate pieces or adjust their illustrated colours.
3. **Dress the mannequin:** Pick an occasion and customise clothing, colours, outerwear, accessories and the illustrated mannequin.
4. **See brand suggestions:** Find suggested brands by garment and budget tier below the outfit. These are general suggestions, not verified product listings.
5. **Save and plan:** Save outfits and assign them to days in the weekly planner.
6. **Use your wardrobe:** Add your own items, track wears and create a combination from existing clothes.

## Features

| Feature | What it does | Status |
| --- | --- | --- |
| Style consultation | Builds a basic profile from six preference questions. | Working |
| Outfit generator | Suggests head-to-toe looks using predefined options and rules. | Working |
| Mannequin dressing room | Displays and customises an illustrated outfit for different occasions. | Working illustration; not a fit simulation |
| Brand suggestions | Suggests brands for garment categories and budget tiers. | Working; not live products or prices |
| Colour studio | Displays complementary, analogous, triadic and monochromatic palettes; supports text download. | Working |
| Digital wardrobe | Stores items, tracks wears, calculates cost per wear and suggests combinations. | Working in the local browser |
| Weekly planner | Assigns saved outfits to upcoming days. | Working |
| Design studio | Customises a simple T-shirt mock-up. | Demo |
| Weather styling | Suggests clothing from manually entered conditions. | Demo; no live weather |
| Shopping assistant | Shows sample items that can be added to the wardrobe. | Demo; no live catalog, prices or purchase links |
| Virtual try-on | Applies a colour tint to a region of an uploaded photo. | Demo; not real try-on |
| Outfit analyser | Intended to assess outfit coordination from a photo. | Interface only; requires AI integration |
| Designer chat | Intended to answer styling questions. | Interface only; requires AI integration |

### Cost per wear

When an item has a price and a wear count, the wardrobe calculates:

**Cost per wear = item price ÷ number of wears**

For example, an item costing ₹1,000 worn 10 times has a cost per wear of ₹100.

## Realistic outfit vision

The intended future experience is closer to a fashion lookbook: a realistic mannequin or model wearing a complete coordinated outfit, accompanied by colour guidance and suggested brands. Ideally, the image would change as the user changes garments or colours.

The current SVG mannequin does **not** do this. Achieving realistic, changeable visuals would require an image-generation or virtual-try-on service. Showing actual branded products would also require reliable product data and appropriate rights or authorised access to product images. AI-generated images should be clearly distinguished from real product photos.

## Privacy and limitations

- Style preferences, wardrobe items and saved outfits are stored in the browser on the current device. There is no login or cloud sync.
- Outfit suggestions are rule-based, not AI-generated. Brand suggestions are illustrative and do not guarantee availability, price or an exact product match.
- The photo-tint demo runs locally in the browser and is not a simulation of garment fit.
- The standalone site does not connect designer chat or photo analysis. If an AI service is added, relevant prompts and photos may need to be sent to that provider; users should be informed and consent obtained.
- Live weather, shopping links and prices are not connected.

## Run locally

Open [`index.html`](index.html) in a modern web browser for the studio, or [`classic.html`](classic.html) for the original prototype. No build step is required. The studio loads Tailwind CSS and fonts from external services and needs an internet connection for its intended appearance.

## Technology

- **HTML, CSS and JavaScript** in a single standalone page.
- **SVG** for the illustrated mannequin and clothing mock-ups.
- **Browser localStorage** for preferences, wardrobe, saved outfits and plans.
- **GitHub** for source control.

## Possible next steps

1. Improve the mobile interface and outfit presentation.
2. Connect an AI provider through a secure backend for chat and photo analysis.
3. Integrate realistic image generation or virtual try-on.
4. Add authorised product catalogs with real images, availability and prices.
5. Add accounts, cloud sync and live weather, with appropriate privacy controls.

## Example

A student preparing for an interview selects smart casual, interview and a budget in the quiz. VASTRA suggests a shirt, trousers, shoes and an accessory. The student adjusts the colours, checks the suggested brands, saves the look and adds it to the planner. In a future version, they could also ask the AI designer for feedback and view a realistic rendering.
