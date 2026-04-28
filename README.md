# Photography Portfolio — README

A clean, editorial photography portfolio site. Pure HTML/CSS/JS — no build tools, no dependencies, no hosting fees. Free forever on GitHub Pages.

---

## What's in this folder

```
photo-site/
├── index.html       Homepage with auto-advancing slideshow
├── portraits.html   Masonry gallery (with click-to-zoom lightbox)
├── weddings.html    Masonry gallery (with click-to-zoom lightbox)
├── contact.html     Email / phone / socials
├── styles.css       Shared styles
└── README.md        This file
```

---

## Deploying to GitHub Pages (5 minutes, free)

1. Create a free GitHub account at github.com if you don't have one.
2. Create a new repository. If you name it `username.github.io` (replacing `username` with your actual GitHub username), the site will live at `https://username.github.io`. Otherwise it will live at `https://username.github.io/repo-name`.
3. Upload all files in this folder to the repo (drag-and-drop in the GitHub web UI works fine).
4. Go to the repo's **Settings → Pages**. Under "Source," choose `Deploy from a branch` and pick `main` branch, `/ (root)` folder. Save.
5. Wait 30–60 seconds. Your site is live.

---

## Customizing the site

### 1. Change the photographer's name

The placeholder is `Your Name`. Find and replace it in **all four HTML files** and in the page titles. There's also a `© Your Name · 2026` line in each footer.

### 2. Swap out the placeholder photos

The site uses `picsum.photos` placeholder images. To use real photos:

**Option A — Host images in the repo (recommended)**
1. Create a folder called `images/` in your repo.
2. Upload your photos there (e.g., `images/portrait-01.jpg`).
3. In the HTML files, replace each `https://picsum.photos/...` URL with `images/portrait-01.jpg`.

**Option B — Hotlink from elsewhere**
If photos are already hosted on Dropbox, Google Drive (with sharing), or another image host, just paste the direct image URLs in place of the picsum URLs.

### Recommended image sizes

| Page | Orientation | Size |
|---|---|---|
| Homepage slideshow | Landscape | ~2000px wide |
| Gallery pages | Mixed (verticals look great) | ~800–1200px wide |

Keep file sizes under ~400KB each for fast loading. Free tools like squoosh.app compress photos without quality loss.

### 3. Edit contact info

Open `contact.html` and update:
- The email address (`hello@example.com`) — appears twice, in the `mailto:` link and as the visible text
- The phone number (`+1234567890` and `+1 234 567 890`) — same, twice
- The location (`City, Country`)
- The Instagram and Twitter URLs (or remove them — just delete the `<a>` lines)

### 4. Change the slideshow timing

In `index.html`, find `setInterval(advance, 5000);` near the bottom. The `5000` is milliseconds — change to `7000` for slower, `3000` for faster.

### 5. Change the colors or fonts

All visual styling lives in `styles.css`. The top of the file has CSS variables you can tweak:

```css
:root {
  --bg: #fafaf8;       /* page background */
  --fg: #161616;       /* main text */
  --accent: #8b7355;   /* hover color (warm bronze) */
  --font-display: 'Cormorant Garamond', serif;
  --font-sans: 'Manrope', sans-serif;
}
```

To use different fonts, swap the Google Fonts import at the top of `styles.css` and update the variable names. fonts.google.com has hundreds of free options.

### 6. Add another section (e.g., "Events" as its own page)

1. Duplicate `weddings.html` and rename the copy to `events.html`.
2. Update the page title and `<h1>` inside it.
3. Add a new nav link in **all four HTML files**: `<li><a href="events.html">Events</a></li>`

---

## Notes

- **The wordmark in the nav is a text element**, not a logo image. Cleaner, faster-loading, and looks sharp on every screen. If a custom logo is wanted later, swap the `<a class="wordmark">` for an `<img>`.
- **No backend, no contact form submission**. The contact page uses `mailto:` links — clicking the email opens the visitor's mail app. If a proper contact form is needed later, services like Formspree or Netlify Forms add this for free without changing hosts.
- **The lightbox** (click any gallery image) loads a higher-resolution version automatically by swapping `/800/` for `/1600/` in the URL. If using your own images, you may want to host two versions (a thumbnail and a large) and adjust the JS in `portraits.html` and `weddings.html` accordingly.

---

That's it. Have fun.
