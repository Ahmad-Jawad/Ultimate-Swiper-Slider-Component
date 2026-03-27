# Your Swiper.js Webflow Setup — Complete Step-by-Step

## What You're Building
5 slider types (Gallery, Products, Testimonials, Hero, Blog) that work with both static and CMS content, with all features enabled: autoplay, arrows, dots, loop, fade, and responsive breakpoints.

---

## STEP 1: Set Up Your CMS Collections (for CMS sliders)

Open the Webflow Designer and go to the **CMS panel** (the database icon on the left).

Create a Collection for each CMS-powered slider you need. For example:

**"Gallery Slides" Collection** — fields:
- Image (image field)
- Caption (plain text)

**"Products" Collection** — fields:
- Product Image (image field)
- Product Name (plain text)
- Price (plain text)
- Description (plain text)

**"Testimonials" Collection** — fields:
- Quote (plain text)
- Author Name (plain text)
- Author Photo (image field)
- Role/Company (plain text)

**"Blog Posts"** — you likely already have this collection.

Add a few items to each collection so you have content to test with.

> Skip this step for any slider that will be static/hardcoded (like a hero slider with fixed content).

---

## STEP 2: Add the CSS to Your Page

1. In the Webflow Designer, click the **gear icon** (⚙️) in the top-left for the page you're working on
2. Scroll down to **Custom Code**
3. In the **"Inside <head> tag"** box, paste this entire block:

```html
<!-- Swiper CSS -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/swiper@12/swiper-bundle.min.css" />

<style>
  /* ============ UNIVERSAL SWIPER STYLES ============ */
  .cs-swiper {
    width: 100%;
    position: relative;
    overflow: hidden;
    padding-bottom: 50px;
  }
  .cs-swiper .swiper-slide {
    height: auto;
    display: flex;
    align-items: stretch;
  }

  /* Arrows */
  .cs-swiper .swiper-button-next,
  .cs-swiper .swiper-button-prev {
    color: #333;
    background: rgba(255,255,255,0.9);
    width: 44px;
    height: 44px;
    border-radius: 50%;
    box-shadow: 0 2px 8px rgba(0,0,0,0.12);
    transition: opacity 0.2s, transform 0.2s;
  }
  .cs-swiper .swiper-button-next:hover,
  .cs-swiper .swiper-button-prev:hover {
    transform: scale(1.08);
  }
  .cs-swiper .swiper-button-next::after,
  .cs-swiper .swiper-button-prev::after {
    font-size: 18px;
    font-weight: 700;
  }

  /* Pagination Bullets */
  .cs-swiper .swiper-pagination-bullet {
    width: 10px;
    height: 10px;
    background: #ccc;
    opacity: 1;
    transition: background 0.3s, transform 0.3s;
  }
  .cs-swiper .swiper-pagination-bullet-active {
    background: #333;
    transform: scale(1.3);
  }

  /* Slide Card (for products, testimonials, blog) */
  .cs-slide-card {
    background: #fff;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 1px 6px rgba(0,0,0,0.08);
    width: 100%;
  }
  .cs-slide-card img {
    width: 100%;
    height: 240px;
    object-fit: cover;
  }
  .cs-slide-card .cs-slide-body {
    padding: 20px;
  }
  .cs-slide-card .cs-slide-title {
    font-size: 18px;
    font-weight: 600;
    margin-bottom: 8px;
  }
  .cs-slide-card .cs-slide-text {
    font-size: 14px;
    color: #666;
    line-height: 1.5;
  }

  /* Hero-specific: full width, taller images */
  .cs-slider-hero .swiper-slide img {
    height: 500px;
    object-fit: cover;
    width: 100%;
  }

  /* Gallery-specific */
  .cs-slider-gallery .swiper-slide img {
    height: 400px;
    object-fit: cover;
    width: 100%;
    border-radius: 8px;
  }

  /* Hide arrows on mobile (touch swipe instead) */
  @media (max-width: 767px) {
    .cs-swiper .swiper-button-next,
    .cs-swiper .swiper-button-prev {
      display: none;
    }
    .cs-swiper { padding-bottom: 40px; }
    .cs-slider-hero .swiper-slide img { height: 300px; }
    .cs-slider-gallery .swiper-slide img { height: 250px; }
  }
</style>
```

4. Click **Save**

---

## STEP 3: Build the Slider Structure on Your Page

You'll do this differently for static vs CMS sliders.

### 3A — Static Slider (e.g., Hero Section)

1. Drag an **HTML Embed** element onto your page where you want the hero slider
2. Paste this inside the Embed:

```html
<div class="swiper cs-swiper cs-slider-hero">
  <div class="swiper-wrapper">

    <div class="swiper-slide">
      <img src="YOUR-IMAGE-URL-1" alt="Hero slide 1" />
    </div>

    <div class="swiper-slide">
      <img src="YOUR-IMAGE-URL-2" alt="Hero slide 2" />
    </div>

    <div class="swiper-slide">
      <img src="YOUR-IMAGE-URL-3" alt="Hero slide 3" />
    </div>

  </div>
</div>
```

3. Replace `YOUR-IMAGE-URL-1` etc. with your actual image URLs (upload to Webflow Assets and copy the URL)

### 3B — CMS Slider (e.g., Products, Testimonials, Blog, Gallery)

Do this **in the Webflow Designer** (NOT in an HTML Embed):

1. Drag a **Div Block** onto the page
2. Give it these classes: `swiper` then add combo classes `cs-swiper` and `cs-slider-products` (or `cs-slider-testimonials`, `cs-slider-gallery`, `cs-slider-blog` depending on which one)
3. Inside that Div Block, drag a **Collection List**
4. Bind it to the appropriate CMS Collection (e.g., "Products")
5. Select the **Collection List** element (the `<ul>`) and add class: `swiper-wrapper`
6. Select a **Collection Item** (the `<li>`) and add class: `swiper-slide`
7. Inside the Collection Item, add your content elements:
   - For **Products**: Image (bound to Product Image) + Text elements for name/price/description
   - For **Testimonials**: Text (bound to Quote) + Image (Author Photo) + Text (Author Name)
   - For **Gallery**: Just an Image element (bound to your image field)
   - For **Blog**: Image + Heading (title) + Paragraph (summary)

**Important:** Do NOT add padding, flex, or gap styles to the Collection List (`.swiper-wrapper`). Swiper controls the layout.

---

## STEP 4: Add the JavaScript

1. Go back to **Page Settings → Custom Code**
2. In the **"Before </body> tag"** box, paste this entire block:

```html
<script src="https://cdn.jsdelivr.net/npm/swiper@12/swiper-bundle.min.js"></script>

<script>
document.addEventListener('DOMContentLoaded', function () {

  /* =============================================
     SLIDER CONFIGS — One per slider type
     Duplicate and rename for additional sliders
     ============================================= */

  var SLIDERS = [

    // ---- HERO SLIDER ----
    {
      selector:       '.cs-slider-hero',
      slidesPerView:  1,
      spaceBetween:   0,
      speed:          700,
      loop:           true,
      autoplay:       true,
      autoplayDelay:  5000,
      pauseOnHover:   true,
      navigation:     true,
      pagination:     true,
      paginationType: 'bullets',
      keyboard:       true,
      grabCursor:     false,
      centeredSlides: false,
      effect:         'fade',      // fade works great for hero
      responsive:     false,       // hero is always 1 slide
      breakpoints:    {},
    },

    // ---- GALLERY SLIDER ----
    {
      selector:       '.cs-slider-gallery',
      slidesPerView:  1,
      spaceBetween:   16,
      speed:          500,
      loop:           true,
      autoplay:       true,
      autoplayDelay:  4000,
      pauseOnHover:   true,
      navigation:     true,
      pagination:     true,
      paginationType: 'bullets',
      keyboard:       true,
      grabCursor:     true,
      centeredSlides: true,
      effect:         'slide',
      responsive:     true,
      breakpoints: {
        480:  { slidesPerView: 1, spaceBetween: 16 },
        768:  { slidesPerView: 2, spaceBetween: 20 },
        1024: { slidesPerView: 3, spaceBetween: 24 },
      },
    },

    // ---- PRODUCTS SLIDER ----
    {
      selector:       '.cs-slider-products',
      slidesPerView:  1,
      spaceBetween:   24,
      speed:          500,
      loop:           true,
      autoplay:       true,
      autoplayDelay:  6000,
      pauseOnHover:   true,
      navigation:     true,
      pagination:     true,
      paginationType: 'bullets',
      keyboard:       true,
      grabCursor:     true,
      centeredSlides: false,
      effect:         'slide',
      responsive:     true,
      breakpoints: {
        480:  { slidesPerView: 1, spaceBetween: 16 },
        768:  { slidesPerView: 2, spaceBetween: 20 },
        1024: { slidesPerView: 3, spaceBetween: 24 },
        1280: { slidesPerView: 4, spaceBetween: 30 },
      },
    },

    // ---- TESTIMONIALS SLIDER ----
    {
      selector:       '.cs-slider-testimonials',
      slidesPerView:  1,
      spaceBetween:   30,
      speed:          600,
      loop:           true,
      autoplay:       true,
      autoplayDelay:  7000,
      pauseOnHover:   true,
      navigation:     true,
      pagination:     true,
      paginationType: 'bullets',
      keyboard:       true,
      grabCursor:     false,
      centeredSlides: true,
      effect:         'fade',     // fade feels good for testimonials
      responsive:     false,
      breakpoints:    {},
    },

    // ---- BLOG SLIDER ----
    {
      selector:       '.cs-slider-blog',
      slidesPerView:  1,
      spaceBetween:   24,
      speed:          500,
      loop:           true,
      autoplay:       true,
      autoplayDelay:  5000,
      pauseOnHover:   true,
      navigation:     true,
      pagination:     true,
      paginationType: 'bullets',
      keyboard:       true,
      grabCursor:     true,
      centeredSlides: false,
      effect:         'slide',
      responsive:     true,
      breakpoints: {
        480:  { slidesPerView: 1, spaceBetween: 16 },
        768:  { slidesPerView: 2, spaceBetween: 20 },
        1024: { slidesPerView: 3, spaceBetween: 24 },
      },
    },

  ];

  /* =============================================
     INITIALIZATION ENGINE — Don't edit below
     ============================================= */

  SLIDERS.forEach(function (CONFIG) {
    var swiperEl = document.querySelector(CONFIG.selector);
    if (!swiperEl) return; // skip if slider not on this page

    var opts = {
      slidesPerView:  CONFIG.slidesPerView,
      spaceBetween:   CONFIG.spaceBetween,
      speed:          CONFIG.speed,
      grabCursor:     CONFIG.grabCursor,
      centeredSlides: CONFIG.centeredSlides,
    };

    if (CONFIG.loop) opts.loop = true;

    if (CONFIG.autoplay) {
      opts.autoplay = {
        delay: CONFIG.autoplayDelay,
        disableOnInteraction: false,
        pauseOnMouseEnter: CONFIG.pauseOnHover,
      };
    }

    if (CONFIG.effect && CONFIG.effect !== 'slide') {
      opts.effect = CONFIG.effect;
      if (CONFIG.effect === 'fade') opts.fadeEffect = { crossFade: true };
      if (CONFIG.effect === 'coverflow') {
        opts.coverflowEffect = { rotate: 30, stretch: 0, depth: 100, modifier: 1, slideShadows: true };
      }
    }

    if (CONFIG.keyboard) opts.keyboard = { enabled: true };

    if (CONFIG.responsive && CONFIG.breakpoints) {
      opts.breakpoints = CONFIG.breakpoints;
    }

    opts.a11y = {
      prevSlideMessage: 'Previous slide',
      nextSlideMessage: 'Next slide',
    };

    // Inject pagination dots
    if (CONFIG.pagination) {
      var pagEl = document.createElement('div');
      pagEl.className = 'swiper-pagination';
      swiperEl.appendChild(pagEl);
      opts.pagination = { el: pagEl, clickable: true, type: CONFIG.paginationType };
    }

    // Inject arrows
    if (CONFIG.navigation) {
      var prevBtn = document.createElement('div');
      prevBtn.className = 'swiper-button-prev';
      var nextBtn = document.createElement('div');
      nextBtn.className = 'swiper-button-next';
      swiperEl.appendChild(prevBtn);
      swiperEl.appendChild(nextBtn);
      opts.navigation = { nextEl: nextBtn, prevEl: prevBtn };
    }

    new Swiper(CONFIG.selector, opts);
  });

});
</script>
```

3. Click **Save**

---

## STEP 5: Publish and Test

1. Click **Publish** in the top-right of the Webflow Designer (or use Preview with Custom Code enabled)
2. Open your published site and verify each slider works
3. Test on mobile — arrows should hide and touch swipe should work

**Remember:** The sliders will NOT render inside the Webflow Designer canvas. This is normal. You must preview or publish to see them working.

---

## STEP 6: Customize Per Slider

To change any slider's behavior, find its config block in the `SLIDERS` array and toggle values:

| To do this... | Change this in the config |
|---|---|
| Turn off autoplay for Hero | Set `autoplay: false` in the Hero block |
| Show fewer products on tablet | Change `768: { slidesPerView: 2 }` to `slidesPerView: 1` |
| Use slide instead of fade for testimonials | Set `effect: 'slide'` |
| Make blog slider faster | Lower `autoplayDelay` to `3000` |
| Remove arrows from gallery | Set `navigation: false` |
| Use fraction pagination (1/5) instead of dots | Set `paginationType: 'fraction'` |

---

## STEP 7 (Optional): Add a New Slider Type

1. Build the HTML structure (static embed or CMS Collection List) with a unique class like `.cs-slider-team`
2. Add a new object to the `SLIDERS` array in the JS, set `selector: '.cs-slider-team'`
3. Configure features as needed
4. Add any type-specific CSS in the head code

---

## Important Webflow Gotchas

- **Fade effect only works with `slidesPerView: 1`** — don't combine fade with responsive breakpoints showing multiple slides
- **Loop needs enough slides** — if you show 3 slides at once, you need at least 6 total slides for loop to work smoothly
- **Don't style `.swiper-wrapper`** — no padding, no flex, no gap. Swiper handles it.
- **CMS limit:** Free Webflow plans have a 25-item CMS limit. Paid plans go higher.
- **Page-level vs site-level code:** If you want these sliders on multiple pages, put the CSS and JS in **Site Settings → Custom Code** instead of Page Settings. That way it loads globally.
