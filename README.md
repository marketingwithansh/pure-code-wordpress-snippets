# Pure-Code WordPress Snippets (95-99 Mobile PageSpeed)

A lightweight, open-source collection of zero-bloat **HTML5, scoped CSS3, and Vanilla JS** components built specifically for WordPress Custom HTML blocks.

Every snippet is engineered to replace heavy Elementor/Divi widgets so your WordPress pages stay under 300 KB and consistently score **95 to 99 on Mobile PageSpeed Insights**.

Built and maintained by **Ansh Garg** at [MarketingWithAnsh](https://marketingwithansh.com/).

---

## Why Pure-Code Inside WordPress?

| Metric | Typical Elementor / Divi Page | Pure-Code WordPress Snippet |
| :--- | :--- | :--- |
| **Mobile PageSpeed** | 38 - 55 | **95 - 99** |
| **DOM Nodes (per section)** | 40 - 80 nested `<div>`s | **4 - 8 semantic tags** |
| **Extra JS Loaded** | 150 KB - 600 KB | **0 KB - 2 KB** |
| **Plugin Update Breakage** | Frequent | **Zero** |

---

## 1. Zero-KB Pure CSS FAQ Accordion (No JavaScript)

Replaces heavy accordion plugins with native semantic `<details>` elements.

```html
<style>
.mwa-faq {
  background: #FFFFFF;
  border: 1px solid rgba(29, 29, 31, 0.1);
  border-radius: 16px;
  padding: 16px 20px;
  margin-bottom: 12px;
  font-family: -apple-system, BlinkMacSystemFont, sans-serif;
}
.mwa-faq summary {
  font-weight: 700;
  cursor: pointer;
  list-style: none;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.mwa-faq summary::-webkit-details-marker { display: none; }
.mwa-faq summary::after { content: '+'; font-size: 20px; color: #007AFF; }
.mwa-faq[open] summary::after { content: '-'; }
.mwa-faq p { margin: 12px 0 0; color: #6E6E73; line-height: 1.6; }
</style>

<details class="mwa-faq" open>
  <summary>Why remove page builders on key WordPress landing pages?</summary>
  <p>Removing page-builder wrappers cuts DOM size by 70%+ and eliminates render-blocking CSS and JS on mobile.</p>
</details>
```

---

## 2. 60fps Infinite Logo / Trust Marquee (Pure CSS)

GPU-accelerated infinite ticker with zero layout shift (0 CLS).

```html
<style>
.mwa-marquee {
  overflow: hidden;
  width: 100%;
  background: #1D1D1F;
  color: #FFFFFF;
  padding: 14px 0;
}
.mwa-marquee-track {
  display: flex;
  gap: 40px;
  width: max-content;
  animation: mwaScroll 18s linear infinite;
  will-change: transform;
}
.mwa-marquee-track span {
  font-weight: 800;
  font-size: 13px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  white-space: nowrap;
}
@keyframes mwaScroll {
  from { transform: translate3d(0, 0, 0); }
  to { transform: translate3d(-50%, 0, 0); }
}
@media (prefers-reduced-motion: reduce) {
  .mwa-marquee-track { animation: none; }
}
</style>

<div class="mwa-marquee">
  <div class="mwa-marquee-track">
    <span>99 Mobile PageSpeed</span>
    <span>Zero Elementor Bloat</span>
    <span>Clean Semantic HTML5</span>
    <span>4-5 Day Async Sprints</span>
    <span>99 Mobile PageSpeed</span>
    <span>Zero Elementor Bloat</span>
    <span>Clean Semantic HTML5</span>
    <span>4-5 Day Async Sprints</span>
  </div>
</div>
```

---

## 3. Invisible Mobile Performance & Tap Boost CSS

Add this to long WordPress landing pages to skip off-screen rendering until scroll and remove mobile tap delay.

```css
@media (max-width: 768px) {
  .your-page-wrapper {
    overflow-x: clip;
    -webkit-tap-highlight-color: transparent;
  }
  .your-page-wrapper a,
  .your-page-wrapper button {
    touch-action: manipulation;
  }
  .below-the-fold-section {
    content-visibility: auto;
    contain-intrinsic-size: 1px 700px;
  }
}
```

---

## Free Live WordPress Performance Tools

Test your current WordPress build or convert heavy hero images locally in your browser:

- **Live WordPress Speed & Plugin Bloat Auditor:** [marketingwithansh.com/wordpress-speed-without-plugins](https://marketingwithansh.com/wordpress-speed-without-plugins/)
- **Browser-Only WebP Image Converter & LCP Tag Generator:** [marketingwithansh.com/webp-image-converter-for-wordpress](https://marketingwithansh.com/webp-image-converter-for-wordpress/)

## Need a Full Pure-Code WordPress Build or Redesign?

- **WordPress Website Redesign Service:** [marketingwithansh.com/wordpress-website-redesign-service](https://marketingwithansh.com/wordpress-website-redesign-service/)
- **White-Label Agency Partner (NDA):** [marketingwithansh.com/white-label-wordpress-partner](https://marketingwithansh.com/white-label-wordpress-partner/)
- **Studio Homepage:** [marketingwithansh.com](https://marketingwithansh.com/)

## License

MIT License. Free to use in personal and client WordPress builds.
