---
name: swiperjs-webflow
description: Use this skill whenever the user wants to create, configure, or troubleshoot Swiper.js sliders — especially for Webflow projects. Trigger on any mention of 'swiper', 'slider', 'carousel', 'slideshow', 'image gallery slider', 'CMS slider', 'touch slider', or requests to build custom sliders with toggleable features. Also trigger when the user wants to integrate a third-party slider library into Webflow, replace Webflow's native slider, or build a configurable slider component with feature flags. If the user mentions 'webflow slider' and wants more control, CMS support, or advanced effects — use this skill. Do NOT use for Three.js, GSAP-only animations, or non-slider UI components.
---

# Swiper.js for Webflow — Skill Guide

## Overview

Swiper.js (v12.x) is the most popular mobile-friendly slider library. This skill helps you build production-ready, configurable Swiper sliders designed to work inside **Webflow** via custom code embeds.

## Webflow-Specific Constraints

Webflow has specific rules around custom code that affect how you implement Swiper:

1. **No npm / no bundler** — Webflow uses CDN links, not module imports. Always use `swiper-bundle.min.js` and `swiper-bundle.min.css` from jsDelivr or unpkg.
2. **Two code injection points:**
   - `Inside <head> tag` — for CSS (Swiper stylesheet + custom styles)
   - `Before </body> tag` — for JS (Swiper script + initialization)
3. **HTML Embed elements** — Swiper's HTML structure goes inside Embed elements in the Webflow Designer. CSS placed in Embed elements renders in the Designer preview; JS does not.
4. **CMS Integration** — Map Webflow's Collection List structure to Swiper's expected classes:
   - `collection-list-wrapper` → add class `.swiper`
   - `collection-list` → add class `.swiper-wrapper`
   - `collection-item` → add class `.swiper-slide`
5. **Designer ≠ Published** — Swiper only initializes on the published/previewed site, not in the Webflow Designer canvas. The Designer will show raw HTML structure.
6. **Don't style `.swiper-wrapper`** — Never add CSS padding, flex, gaps, or grid to the wrapper. Swiper controls its own layout via transforms.
7. **Multiple sliders** — Use combo classes (e.g., `.swiper.swiper-hero`, `.swiper.swiper-testimonials`) to distinguish instances and initialize them separately.

## CDN Links (Latest Stable v12)

```html
<!-- CSS — Inside <head> tag -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/swiper@12/swiper-bundle.min.css" />

<!-- JS — Before </body> tag -->
<script src="https://cdn.jsdelivr.net/npm/swiper@12/swiper-bundle.min.js"></script>
```

## Available Modules

All modules are included in the bundle version. When initializing, you reference them by name:

| Module | What it does |
|--------|-------------|
| Navigation | Prev/Next arrow buttons |
| Pagination | Dots, bullets, fraction, or progressbar |
| Scrollbar | Draggable scrollbar |
| Autoplay | Auto-advances slides with delay, pause on hover |
| Free Mode | Slides freely without snapping |
| Grid | Multi-row slide layouts |
| Loop | Infinite loop of slides |
| Thumbs | Thumbnail gallery linked to main slider |
| Zoom | Pinch-to-zoom on slide images |
| Keyboard | Keyboard arrow key navigation |
| Mousewheel | Scroll through slides with mouse wheel |
| Parallax | Parallax scrolling effect on slide elements |
| Virtual | Virtual slides for performance with 100s of slides |
| A11y | Accessibility: ARIA labels, screen reader messages |
| History | Browser history integration |
| Hash Navigation | Link to specific slides via URL hash |
| Controller | Link two Swipers so one controls the other |
| Effect: Fade | Crossfade transition |
| Effect: Cube | 3D cube rotation |
| Effect: Flip | 3D card flip |
| Effect: Coverflow | 3D coverflow (like old iTunes) |
| Effect: Cards | Stacked cards effect |
| Effect: Creative | Fully customizable transform-based transitions |

## Basic Initialization Pattern

```javascript
document.addEventListener('DOMContentLoaded', function () {
  const swiper = new Swiper('.swiper-hero', {
    slidesPerView: 1,
    spaceBetween: 30,
    loop: true,
    autoplay: {
      delay: 5000,
      disableOnInteraction: false,
    },
    pagination: {
      el: '.swiper-pagination',
      clickable: true,
    },
    navigation: {
      nextEl: '.swiper-button-next',
      prevEl: '.swiper-button-prev',
    },
  });
});
```

## Configurable Component Pattern

For a toggleable feature slider, use a config object that maps feature flags to Swiper parameters. See `references/configurable-component.md` for the full pattern with Webflow embed code.

## Common Webflow Patterns

### Pattern 1: CMS-Powered Slider
Use Webflow's Collection List with Swiper classes. Add navigation/pagination elements via JS after DOM load:

```javascript
// Dynamically append nav elements
document.querySelectorAll('.swiper').forEach(function(el) {
  el.insertAdjacentHTML('beforeend',
    '<div class="swiper-pagination"></div>' +
    '<div class="swiper-button-prev"></div>' +
    '<div class="swiper-button-next"></div>'
  );
});
```

### Pattern 2: Multiple Independent Sliders
Initialize each with its own selector and config:

```javascript
const heroSwiper = new Swiper('.swiper-hero', { /* config */ });
const testimonialsSwiper = new Swiper('.swiper-testimonials', { /* config */ });
```

### Pattern 3: Responsive Breakpoints
```javascript
const swiper = new Swiper('.swiper-products', {
  slidesPerView: 1,
  spaceBetween: 16,
  breakpoints: {
    480: { slidesPerView: 2, spaceBetween: 20 },
    768: { slidesPerView: 3, spaceBetween: 24 },
    1024: { slidesPerView: 4, spaceBetween: 30 },
  },
});
```

## Troubleshooting Checklist

1. **Slider not initializing** — JS runs before DOM is ready. Wrap in `DOMContentLoaded`.
2. **Slides stacked vertically** — `.swiper-wrapper` missing or wrong class name.
3. **Navigation not working** — Elements must exist in DOM before init, or use Swiper's `navigation.nextEl` / `prevEl` with correct selectors.
4. **Loop mode glitchy** — Need enough slides. Swiper duplicates slides for loop; if `slidesPerView` >= total slides, loop breaks.
5. **CMS items not sliding** — Collection List classes not mapped correctly. Verify `.swiper`, `.swiper-wrapper`, `.swiper-slide` are on the right elements.
6. **Pagination bullets not showing** — Need both the `pagination` config AND the `.swiper-pagination` element in the DOM.

## Reference Files

- `references/configurable-component.md` — Full toggleable Swiper component code for Webflow with feature flags, ready to copy-paste.
