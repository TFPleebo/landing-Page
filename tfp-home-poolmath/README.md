# TFP homepage: PoolMath section

The PoolMath block on the troublefreepool.com homepage (https://www.troublefreepool.com/blog/),
pulled out of the `tfp2026` WordPress theme so it can be edited and previewed here, then handed
to the developer to copy back in.

The starting point (first commit of this folder) is an exact copy of what the live site serves,
so `git diff` against that commit shows every change made since.

## Files

| File | What it is | Handed off? |
|---|---|---|
| `poolmath-section.html` | The section's markup | **Yes**: replaces the `<div class="tfp_section ... tfp_section--poolMath">` block in the theme's homepage template |
| `poolmath-section.css` | Every rule that styles the section, all scoped to `.tfp_section--poolMath` | **Yes**: replaces the matching rules in `wp-content/themes/tfp2026/assets/css/tfp2026.css` |
| `assets/` | New images, when there are any | **Yes**: upload to `wp-content/themes/tfp2026/assets/img/` (same subfolders) |
| `index.html` | Preview page | No, preview only |

Preview: https://tfpleebo.github.io/landing-Page/tfp-home-poolmath/

## Handoff checklist

1. **Upload the new screenshots** from `assets/PM2026/` to
   `wp-content/themes/tfp2026/assets/img/PM2026/`:
   `overview.webp`, `free-chlorine.webp`, `summary.webp`.
   The old `PoolMath1.png`, `PoolMath2.png` and `PoolMath3.png` are no longer used.
2. **Replace the section markup** in the homepage template with `poolmath-section.html`.
3. **Replace the `.tfp_section--poolMath` rules** in `tfp2026.css` with `poolmath-section.css`.
4. **Check the live homepage** at desktop, tablet and phone widths, and click all three badges.

The store badges keep using the theme's existing `googleplay.png` and `applestore.png`.

### Links in this section

| Badge | Link | Tracking |
|---|---|---|
| Google Play | `play.google.com/store/apps/details?id=com.troublefreepool.poolmath&referrer=…` | Play Console install referrer: `utm_source=troublefreepool.com`, `utm_medium=website`, `utm_campaign=tfp-home` |
| App Store | `apps.apple.com/app/apple-store/id1228819359?pt=118428848&ct=tfp-home&mt=8` | App Store Connect campaign `tfp-home` (the landing page uses `landing`) |
| Web Browser | `https://web.poolmath.app` | none |

### Background

The section has its own "We do the math" background: dark navy graph paper with a dashed
target-range band and a glowing purple trend line. It is drawn entirely in CSS (no image files) in
an empty `<div class="tfp_homePoolMath__bg">` at the top of the markup. That layer also fills the
curved wave above the section, so `poolmath-section.css` makes the theme's flat-blue top wave
transparent for this section only (`.tfp_section.tfp_section--poolMath::before`).

## What not to touch

The section also uses three shared theme classes: `tfp_section`, `tfp_section--hasWaves` and
`tfp_section__inner`. They give it the blue background, padding and wave edges, and other
homepage sections use them too. `index.html` copies their styles only so the preview looks right;
they are not part of the handoff.

## How the preview finds images

The markup keeps the real WordPress paths (`/blog/wp-content/themes/tfp2026/assets/img/...`), so it
can be pasted back unchanged. The preview looks for each image in this folder's `assets/` first,
using the same path after `assets/img/`, and falls back to the copy on troublefreepool.com.
