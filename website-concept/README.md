# Steering Wheel Direct Compare – Improvement Concept

This folder contains a **concept implementation** for improving the
[Direct Compare](https://simracing-steeringwheel-hub.com/direct-compare/) page
on the Sim Racing Steering Wheel Hub. The concept targets two main areas:

1. **Mobile responsiveness** – The current page layout doesn't render well on
   smaller screens.
2. **Sound/audio playback** – Audio samples embedded on the page don't play
   reliably on mobile devices.

---

## Problems Identified

### Mobile Layout
| Problem | Root Cause |
|---|---|
| Comparison columns overflow on narrow screens | Fixed widths or desktop-only grid |
| Text and images are too small to read/tap | No responsive font/image sizing |
| Horizontal scrolling required | No breakpoints to reflow columns |

### Sound Playback on Mobile
| Problem | Root Cause |
|---|---|
| Audio doesn't play when tapped | Mobile browsers block `<audio autoplay>` and silent `play()` calls until a user gesture occurs |
| No visible play/pause control | `<audio>` elements may be hidden or rely on browser-default controls that render inconsistently |
| Multiple sounds can overlap | No logic to pause the currently-playing clip when another is started |

---

## Concept Summary

### 1. Mobile-First Responsive Layout

* **CSS Grid with `auto-fit`** – The comparison cards reflow from a
  side-by-side grid on desktop to a stacked layout on mobile.
* **`clamp()` typography** – Font sizes scale smoothly between breakpoints
  without abrupt jumps.
* **Touch-friendly tap targets** – Buttons and interactive elements are at
  least 48 × 48 px, exceeding the WCAG 2.1 AAA minimum of 44 × 44 px.
* **Sticky header row** – On desktop the steering-wheel names stay visible
  while scrolling the spec rows.

### 2. Mobile-Friendly Audio Player

* **Explicit play/pause button per clip** – Every sound sample has a visible,
  tappable button (no reliance on browser-default `<audio controls>`).
* **User-gesture requirement respected** – Audio is only triggered inside
  a `click` / `touchend` handler so mobile browsers allow playback.
* **Single-active-clip logic** – Starting one clip automatically pauses any
  other currently-playing clip, preventing overlapping sounds.
* **Visual progress indicator** – A lightweight progress bar shows the
  current playback position; works on both desktop and mobile.

---

## File Overview

| File | Purpose |
|---|---|
| `index.html` | Self-contained comparison page (HTML + inline CSS + JS) |
| `README.md` | This document |

---

## How to Preview

Open `index.html` in any browser.  
To test the mobile view, use your browser's device toolbar  
(Chrome: **F12 → Toggle device toolbar**, or **Ctrl+Shift+M**).

---

## Migration Notes

To integrate these improvements into the live WordPress / static site:

1. **CSS** – Copy the `<style>` block (or extract it into a `.css` file) and
   enqueue / link it on the compare page. The key parts are the CSS Grid rules,
   the responsive breakpoints, and the audio-player styles.
2. **JavaScript** – Copy the `<script>` block into a `.js` file and enqueue /
   include it. It handles:
   * Toggling play/pause on audio clips.
   * Pausing any other active clip.
   * Updating the progress bar via `requestAnimationFrame`.
3. **HTML structure** – Adjust the existing comparison markup to match the
   class names used in the concept (`compare-grid`, `wheel-card`,
   `audio-player`, etc.) or adapt the CSS selectors to your existing classes.
4. **Audio files** – Ensure sound files are served in both `.mp3` and `.ogg`
   formats for maximum browser compatibility. Use `<source>` elements inside
   `<audio>` tags.
