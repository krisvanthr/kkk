# 2026 dec des

A plain, blocky web look: large rounded boxes sitting in full-width bands, black Arial text, no shadows, borders or gradients.

## Use it

Link the stylesheet from a page in the main folder:

```html
<link rel="stylesheet" href="2026-dec-des/tokens.css">
```

Then use the values by name, for example `background-color: var(--box-coral)` or `class="nav-link"`.

- `tokens.css` holds the colors, sizes and text styles as CSS.
- `tokens.json` holds the same values with a note on where each is used.

## Building a website

Read [WEBSITE-KIT.md](../WEBSITE-KIT.md) first. It has the build steps, reference sites and animation tools.

## Color

There are two box palettes. Use one per page; do not mix them.

- **Blue palette** (the Digital Domain page). Put `box-blue` boxes on a `band-gray` band. In a split section, use a `band-navy` band with `box-blue-wide` for the wide box and `box-indigo` for the small one.
- **Coral palette** (the shared stylesheet). Put `box-coral` boxes on `band-gray` bands, over a `page-gray` page.

Headers and footers are `band-gray` with `text-black` text in both palettes.

Three pairs have weak contrast. The values are kept exactly as coded:

- `text-white` on `band-gray` (the link hover color) is about 2.4:1, below the 4.5:1 needed for text this size.
- `box-coral` on `band-gray` is about 1.1:1, so the box edges are hard to see.
- `box-blue` on `band-gray` is about 1.3:1, with the same problem.

Do not rely on those edges alone to carry meaning.

## Type

Everything is set in Arial, falling back to the system sans-serif. Set the site name in `logo`, header links in `nav-link` and footer text in `footer-text`. Links have no underline.

## Layout

- The header and footer are full width and `bar-height` tall. The header has `space-50` on its left and right, with the site name on the left and links on the right, `space-20` apart.
- Sections are full width and `section-height` tall, with `space-20` padding and `space-20` above and below.
- A three-box section holds three boxes, each 30% wide. A split section holds one 60% box and one 30% box. Boxes are 80% of the section height and evenly spaced.
- Every box has `radius-box` corners.

## Motion

In the coral palette, boxes grow to 1.05 times their size on hover, over 0.3s with ease-in-out. The blue palette has no hover motion. Turn the effect off for people who have Reduce Motion on.

## Logo and icons

There is no logo image or icon set. Set the site name as plain text in `logo`.

## Not synced

- The header, sections, boxes and footer were not built as components. They are plain markup in `box.html`.
- There are no font files in the repository; Arial comes from the reader's device.
- Line heights are not set in the code, so none are recorded.
- The code has no named variables. The token names here were chosen for this system; the values are the code's own.
