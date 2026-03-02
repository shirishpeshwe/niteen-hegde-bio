# Niteen Hegde — Tabla Artist Bio Site

A modern, elegant bio website for Tabla artist Niteen Hegde.

## Quick Start

Open `index.html` in a browser — no build step needed. For local development with live reload, use any static server:

```bash
# Python
python3 -m http.server 8000

# Node.js (npx)
npx serve .
```

## Customisation Checklist

### 1. Images

Drop your images into the `images/` folder:

| File                     | Dimensions  | Usage           |
| ------------------------ | ----------- | --------------- |
| `hero-bg.jpg`            | 1920 × 1080 | Hero background |
| `niteen-hero.jpg`        | 600 × 800   | Hero photo      |
| `niteen-portrait.jpg`    | 600 × 800   | About section   |
| `gallery-1.jpg`          | 800 × 500   | Gallery (wide)  |
| `gallery-2.jpg`          | 400 × 400   | Gallery         |
| `gallery-3.jpg`          | 400 × 400   | Gallery         |
| `gallery-4.jpg`          | 400 × 400   | Gallery         |
| `gallery-5.jpg`          | 400 × 800   | Gallery (tall)  |
| `gallery-6.jpg`          | 400 × 400   | Gallery         |
| `gallery-7.jpg`          | 800 × 500   | Gallery (wide)  |
| `gallery-8.jpg`          | 400 × 400   | Gallery         |

### 2. YouTube Videos

In `index.html`, replace `VIDEO_ID_1` through `VIDEO_ID_6` with actual YouTube video IDs (the part after `v=` in a YouTube URL).

### 3. Contact Information

Update email, phone number, and social media links in the Contact section of `index.html`.

### 4. About Text & Stats

Edit the biography paragraphs and stats (years, concerts, students) in the About section.

### 5. Form Backend

The contact form currently simulates submission. To make it functional, integrate with:
- [Formspree](https://formspree.io)
- [Netlify Forms](https://docs.netlify.com/forms/setup/)
- A custom backend API

## Tech Stack

- Pure HTML, CSS, JavaScript — no frameworks or dependencies
- Google Fonts (Playfair Display + Lato)
- Responsive design (mobile, tablet, desktop)
- Gallery lightbox with keyboard navigation
- Scroll-reveal animations via IntersectionObserver
