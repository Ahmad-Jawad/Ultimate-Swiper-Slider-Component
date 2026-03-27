# Universal Swiper Component for Webflow — V2
## One component. Any slider type. Thumbnails. Custom slide widths. Data-attribute driven.

---

## How It Works

Add `cs-swiper` class to any slider. Control features with `data-` attributes. Control slide width with a custom Webflow class. Buttons, pagination, and thumbnails are separate elements placed anywhere, connected by name.

---

## STEP 1: Head Code (CSS)

Page Settings → Custom Code → **Inside `<head>` tag**

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/swiper@12/swiper-bundle.min.css" />

<style>
  /* =============================================
     WEBFLOW OVERRIDES
     ============================================= */
  .w-embed {
    display: block;
    width: 100%;
    max-width: 100%;
    margin: 0;
    padding: 0;
  }
  .cs-swiper .swiper-wrapper {
    display: flex !important;
    grid-column-gap: 0 !important;
    grid-row-gap: 0 !important;
    gap: 0 !important;
  }

  /* =============================================
     SWIPER RESET
     ============================================= */
  [class^="cs-prev"],
  [class^="cs-next"] { cursor: pointer; }
  .swiper-button-next::after,
  .swiper-button-prev::after { display: none !important; }
  .swiper-button-next,
  .swiper-button-prev {
    position: static;
    margin: 0; width: auto; height: auto;
    color: inherit; background: none;
  }
  .swiper-pagination { position: static; width: auto; }
  .swiper-scrollbar { position: static; }

  /* =============================================
     CORE
     ============================================= */
  .cs-swiper {
    overflow: hidden;
    position: relative;
    width: 100%;
    max-width: 100%;
    min-width: 0;
    min-height: 0;
    flex-shrink: 1;
    flex-grow: 0;
  }
  .cs-swiper .swiper-slide {
    flex-shrink: 0;
    box-sizing: border-box;
    overflow: hidden;
  }
  .cs-swiper .swiper-slide img {
    display: block;
    width: 100%;
    height: auto;
    max-width: 100%;
    object-fit: cover;
  }

  /* =============================================
     SLIDE WIDTH CLASSES (vw for stability)
     ============================================= */
  .slide-gallery       { width: 45vw; }
  .slide-products      { width: 30vw; }
  .slide-testimonials  { width: 50vw; }
  .slide-hero          { width: 100%; }

  /* =============================================
     THUMBNAILS — style these in Webflow Designer
     
     The JS only adds/removes the class 'active'.
     Everything else is your design.
     ============================================= */
  .cs-thumb {
    cursor: pointer;
  }
</style>
```

---

## STEP 2: Build Your Slider

### Static (HTML Embed)

```html
<div class="swiper cs-swiper"
  data-cs-name="gallery"
  data-cs-slides="auto"
  data-cs-gap="20"
  data-cs-loop="true"
  data-cs-speed="500"
>
  <div class="swiper-wrapper">
    <div class="swiper-slide slide-gallery"><!-- content --></div>
    <div class="swiper-slide slide-gallery"><!-- content --></div>
    <div class="swiper-slide slide-gallery"><!-- content --></div>
  </div>
</div>
```

### CMS (Collection List)

1. Div Block → class: `swiper cs-swiper` + `data-cs-*` attributes
2. Collection List inside → class: `swiper-wrapper`
3. Collection Item → class: `swiper-slide` + combo class
4. Bind CMS fields inside each item

### Wrapper for Grid Layouts

```
Grid Cell (spans columns)
  └─ Div Block (width: 100%, overflow: hidden)
       └─ .swiper.cs-swiper
```

---

## STEP 3: Place Controls Anywhere

| Control | Class | Example (name="gallery") |
|---------|-------|--------------------------|
| Prev button | `cs-prev-{name}` | `cs-prev-gallery` |
| Next button | `cs-next-{name}` | `cs-next-gallery` |
| Pagination | `cs-pagination-{name}` | `cs-pagination-gallery` |
| Scrollbar | `cs-scrollbar-{name}` | `cs-scrollbar-gallery` |

---

## STEP 4: Thumbnails (Optional)

Thumbnails are NOT a Swiper — they're plain Webflow elements you style however you want. The JS only adds/removes the `active` class.

### How to set up

1. Add a **Div Block** anywhere on the page
2. Add attribute: `data-cs-thumbs-for="gallery"` (matching your slider's `data-cs-name`)
3. Inside, add child elements (Div Blocks, Link Blocks, etc.) with class `cs-thumb`
4. First thumbnail should also have class `active`
5. Put images or any content inside each `.cs-thumb`

### Structure

```
Div Block (attribute: data-cs-thumbs-for="gallery")
  ├─ Div Block (class: cs-thumb active) → Image
  ├─ Div Block (class: cs-thumb) → Image
  ├─ Div Block (class: cs-thumb) → Image
  └─ etc.
```

### What the JS does

- Click a thumbnail → main slider goes to that slide
- Main slider changes (arrows, swipe, autoplay, loop) → active thumbnail updates
- The `active` class is added/removed — you style it in Webflow

### Styling in Webflow

Create styles for `.cs-thumb` (default state) and `.cs-thumb.active` (active state). For example:

- Default: `opacity: 0.4`, `border: 2px solid transparent`
- Active: `opacity: 1`, `border-color: white`

You have full control — size, border-radius, spacing, layout (flex, grid, wrap), hover states, transitions.

### CMS Thumbnails

For CMS-powered thumbnails, use a Collection List:

1. Div Block → attribute: `data-cs-thumbs-for="gallery"`
2. Collection List inside → bind to same CMS Collection as the slider
3. Collection Item → class: `cs-thumb`
4. Image inside → bind to CMS image field

**Important:** The thumbnail order must match the slide order.

---

## STEP 5: Data Attributes

| Attribute | Default | Options |
|-----------|---------|---------|
| `data-cs-name` | (required) | Unique name |
| `data-cs-slides` | `1` | `auto` or number (e.g. `1`, `1.35`, `3`) |
| `data-cs-gap` | `0` | Space between slides in px |
| `data-cs-speed` | `500` | Transition speed in ms |
| `data-cs-loop` | `false` | `true` / `false` |
| `data-cs-autoplay` | `false` | `false` or delay in ms |
| `data-cs-pause-hover` | `true` | `true` / `false` |
| `data-cs-effect` | `slide` | `slide`, `fade`, `cube`, `flip`, `coverflow`, `cards`, `creative` |
| `data-cs-pagination-type` | `bullets` | `bullets`, `fraction`, `progressbar` |
| `data-cs-direction` | `horizontal` | `horizontal` / `vertical` |
| `data-cs-centered` | `false` | `true` / `false` |
| `data-cs-grab` | `true` | `true` / `false` |
| `data-cs-keyboard` | `true` | `true` / `false` |
| `data-cs-mousewheel` | `false` | `true` / `false` |
| `data-cs-freemode` | `false` | `true` / `false` |
| `data-cs-breakpoints` | — | JSON string with single quotes (see below) |

### Breakpoints (Responsive)

Swiper breakpoints are **mobile-first going up** — your base `data-cs-slides` and `data-cs-gap` values are the mobile defaults. Breakpoints override upward only, never downward.

**Example config:**

Base attributes:
- `data-cs-slides` = `1.2`
- `data-cs-gap` = `8`

Breakpoints attribute:
- `data-cs-breakpoints` = `{'720':{'slidesPerView':1.4,'spaceBetween':10},'912':{'slidesPerView':2.2,'spaceBetween':10},'1280':{'slidesPerView':2.4,'spaceBetween':10}}`

| Screen width | Slides | Gap | Source |
|---|---|---|---|
| 0 – 719px | 1.2 | 8px | Base values |
| 720 – 911px | 1.4 | 10px | Breakpoint |
| 912 – 1279px | 2.2 | 10px | Breakpoint |
| 1280px+ | 2.4 | 10px | Breakpoint |

**Important:** Use single quotes in the JSON — Webflow doesn't allow double quotes in custom attribute values. The JS converts them automatically.

**Only these parameters work inside breakpoints:** `slidesPerView`, `spaceBetween`, `slidesPerGroup`, `grid.rows`. Parameters like `loop`, `effect`, and `speed` cannot change per breakpoint.

### Slide Width Control

**Option A: `data-cs-slides="auto"` + CSS class** — vw-based combo class on slides

**Option B: Numeric `data-cs-slides`** — Swiper calculates internally. Decimals for peek (e.g. `1.35`)

---

## STEP 6: Body Code (JavaScript)

Page Settings → Custom Code → **Before `</body>` tag**

```html
<script src="https://cdn.jsdelivr.net/npm/swiper@12/swiper-bundle.min.js"></script>

<script>
(function () {
  'use strict';

  function parseBool(val, fallback) {
    if (val === undefined || val === null) return fallback;
    return (val === 'true' || val === '1') ? true :
           (val === 'false' || val === '0') ? false : fallback;
  }

  function parseNum(val, fallback) {
    if (val === undefined || val === null) return fallback;
    var n = Number(val);
    return isNaN(n) ? fallback : n;
  }

  function parseSPV(val) {
    if (!val) return 1;
    if (val === 'auto') return 'auto';
    var n = Number(val);
    return isNaN(n) ? 1 : n;
  }

  var swiperInstances = {};

  function initAllSwipers() {
    document.querySelectorAll('.cs-swiper').forEach(function (el) {
      var d    = el.dataset;
      var name = d.csName;
      if (!name) return;

      var spv          = parseSPV(d.csSlides);
      var gap          = parseNum(d.csGap, 0);
      var speed        = parseNum(d.csSpeed, 500);
      var wantsLoop    = parseBool(d.csLoop, false);
      var autoplay     = d.csAutoplay && d.csAutoplay !== 'false' ? parseNum(d.csAutoplay, false) : false;
      var pauseOnHover = parseBool(d.csPauseHover, true);
      var effect       = d.csEffect || 'slide';
      var pagType      = d.csPaginationType || 'bullets';
      var direction    = d.csDirection || 'horizontal';
      var centered     = parseBool(d.csCentered, false);
      var grab         = parseBool(d.csGrab, true);
      var keyboard     = parseBool(d.csKeyboard, true);
      var mousewheel   = parseBool(d.csMousewheel, false);
      var freeMode     = parseBool(d.csFreemode, false);

      var wrapper = el.querySelector('.swiper-wrapper');
      if (!wrapper) return;

      var originalSlides = wrapper.querySelectorAll(':scope > .swiper-slide');
      var originalCount  = originalSlides.length;

      /* CLONE-TO-LOOP (Swiper v9+ fix) */
      var didClone = false;
      var minTotal = Math.max(originalCount * 3, 9);

      if (wantsLoop && originalCount > 0 && originalCount < minTotal) {
        var currentCount = originalCount;
        while (currentCount < minTotal) {
          for (var s = 0; s < originalCount && currentCount < minTotal; s++) {
            var clone = originalSlides[s].cloneNode(true);
            clone.setAttribute('data-cs-clone', 'true');
            wrapper.appendChild(clone);
            currentCount++;
          }
        }
        didClone = true;
      }

      /* ROUND SLIDE WIDTHS (anti-drift fix) */
      function roundSlideWidths() {
        wrapper.querySelectorAll(':scope > .swiper-slide').forEach(function (slide) {
          slide.style.width = '';
          slide.style.width = Math.round(slide.getBoundingClientRect().width) + 'px';
        });
      }

      if (spv === 'auto') {
        roundSlideWidths();
      }

      // Build options
      var opts = {
        slidesPerView:  spv,
        spaceBetween:   gap,
        speed:          speed,
        roundLengths:   true,
        direction:      direction,
        grabCursor:     grab,
        centeredSlides: centered,
        observer:       true,
        observeParents: true,
      };

      if (wantsLoop) {
        opts.loop = true;
        opts.loopAdditionalSlides = originalCount;
      }

      if (autoplay) {
        opts.autoplay = {
          delay: autoplay,
          disableOnInteraction: false,
          pauseOnMouseEnter: pauseOnHover,
        };
      }

      if (effect !== 'slide') {
        opts.effect = effect;
        if (effect === 'fade')      opts.fadeEffect      = { crossFade: true };
        if (effect === 'coverflow')  opts.coverflowEffect = { rotate: 30, stretch: 0, depth: 100, modifier: 1, slideShadows: true };
        if (effect === 'creative')   opts.creativeEffect  = { prev: { shadow: true, translate: [0, 0, -400] }, next: { translate: ['100%', 0, 0] } };
      }

      if (keyboard)   opts.keyboard   = { enabled: true };
      if (mousewheel)  opts.mousewheel = { forceToAxis: true };
      if (freeMode)    opts.freeMode   = { enabled: true, sticky: false };

      opts.a11y = { prevSlideMessage: 'Previous slide', nextSlideMessage: 'Next slide' };

      if (d.csBreakpoints) {
        try { opts.breakpoints = JSON.parse(d.csBreakpoints.replace(/'/g, '"')); }
        catch (e) { console.warn('cs-swiper: bad breakpoints JSON on "' + name + '"'); }
      }

      // External controls
      var prevBtn = document.querySelector('.cs-prev-' + name);
      var nextBtn = document.querySelector('.cs-next-' + name);
      var pagEl   = document.querySelector('.cs-pagination-' + name);
      var scrEl   = document.querySelector('.cs-scrollbar-' + name);

      if (prevBtn && nextBtn) opts.navigation = { prevEl: prevBtn, nextEl: nextBtn };

      if (pagEl) {
        opts.pagination = { el: pagEl, clickable: true, type: pagType };
        if (didClone) {
          opts.pagination.renderBullet = function (index, className) {
            return index < originalCount ? '<span class="' + className + '"></span>' : '';
          };
        }
      }

      if (scrEl) opts.scrollbar = { el: scrEl, draggable: true };

      // Initialize
      var swiper = new Swiper(el, opts);

      // Fix pagination for cloned slides
      if (didClone && pagEl) {
        swiper.on('slideChange', function () {
          var real = swiper.realIndex % originalCount;
          pagEl.querySelectorAll('.swiper-pagination-bullet').forEach(function (b, i) {
            b.classList.toggle('swiper-pagination-bullet-active', i === real);
          });
        });
      }

      // Re-round widths on resize
      var resizeTimer;
      window.addEventListener('resize', function () {
        clearTimeout(resizeTimer);
        resizeTimer = setTimeout(function () {
          if (spv === 'auto') roundSlideWidths();
          swiper.update();
        }, 200);
      });

      setTimeout(function () { swiper.update(); }, 150);

      swiperInstances[name] = swiper;
      el._swiper = swiper;
    });

    /* =============================================
       THUMBNAIL LINKING
       
       Any element with data-cs-thumbs-for="name"
       becomes a thumbnail container for that slider.
       Children with class .cs-thumb are clickable
       and sync with the slider via the 'active' class.
       
       - Click thumb → slider navigates to that slide
       - Slider changes → active thumb updates
       - Works with loop (uses realIndex)
       - Not a Swiper — full design control
       ============================================= */
    document.querySelectorAll('[data-cs-thumbs-for]').forEach(function (container) {
      var targetName = container.dataset.csThumbsFor;
      var swiper = swiperInstances[targetName];
      if (!swiper) return;

      var thumbs = container.querySelectorAll('.cs-thumb');
      var thumbCount = thumbs.length;
      if (thumbCount === 0) return;

      function updateActive(realIndex) {
        var idx = realIndex % thumbCount;
        thumbs.forEach(function (t, i) {
          t.classList.toggle('active', i === idx);
        });
      }

      // Set initial active state
      updateActive(swiper.realIndex);

      // Click thumb → navigate slider
      thumbs.forEach(function (thumb, i) {
        thumb.addEventListener('click', function () {
          swiper.slideToLoop(i, swiper.params.speed);
        });
      });

      // Slider changes → update active thumb
      swiper.on('slideChange', function () {
        updateActive(swiper.realIndex);
      });
    });
  }

  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', initAllSwipers);
  } else {
    initAllSwipers();
  }
})();
</script>
```

---

## STEP 7: Publish and Test

1. Publish or Preview with custom code enabled
2. Test arrows, swipe, keyboard, thumbnail clicks
3. Verify loop wraps correctly in both directions
4. Verify active thumbnail stays in sync
5. Resize browser to verify responsive behaviour

---

## Adding Another Slider

1. New `.cs-swiper` with unique `data-cs-name`
2. Slide width class or numeric `data-cs-slides`
3. Controls: `cs-prev-{name}` / `cs-next-{name}`
4. Optional thumbnails: `data-cs-thumbs-for="{name}"` with `.cs-thumb` children
5. No JS editing needed

---

## Webflow-Specific Notes

- **`w-embed` wrapper** — CSS resets it to `display: block; width: 100%`
- **Grid gap inheritance** — CSS forces `gap: 0 !important` on `.swiper-wrapper`
- **Use `vw` for slide widths** — stable across grid/flex parents
- **Grid parents** — wrap slider in a Div Block (width: 100%, overflow: hidden)
- **Fade effect** only works with `data-cs-slides="1"`
- **Loop with few slides** — auto-clones for smooth looping
- **Thumbnails** — plain elements, not a Swiper. Full design control. `active` class only.
- **Don't style `.swiper-wrapper`** — our CSS handles it
