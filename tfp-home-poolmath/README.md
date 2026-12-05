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

## What not to touch

The section also uses three shared theme classes: `tfp_section`, `tfp_section--hasWaves` and
`tfp_section__inner`. They give it the blue background, padding and wave edges, and other
homepage sections use them too. `index.html` copies their styles only so the preview looks right;
they are not part of the handoff.

## How the preview finds images

The markup keeps the real WordPress paths (`/blog/wp-content/themes/tfp2026/assets/img/...`), so it
can be pasted back unchanged. The preview looks for each image in this folder's `assets/` first,
using the same path after `assets/img/`, and falls back to the copy on troublefreepool.com.
