# Treezify — SuperHive product page assets

## Files

- `index.html` — the visual, hosted version. Screenshots are used as section backgrounds with dark gradient overlays and overlaid text. Each background is tilted at a different angle. All four workflow steps use a fixed 195px height with vertically centered text; the three image-backed steps scale their images slightly beyond the full section width and center them vertically. Step 02 (Import) uses a solid `#3f3f3f` background under the same gradient as the other steps. This is the version to publish on GitHub Pages.
- `product_description.html` — the original flat version, kept as a WYSIWYG-safe fallback (no background images, no gradient overlays). It is no longer kept in sync with `index.html`.
- `images/` — the workflow and feature screenshots used by both versions.
- `videos/` — looping effector previews plus the workflow demo. The Directional Force, Point Force and Collider panels each use their own animated WebP (`directional_force.webp`, `point_force.webp`, `collider_force.webp`), and `earth_waves.webp` is the full-width loop below the hero. `demo_01.webm` is the 26-second workflow demo played in a `<video>` element before step 01.
- `text_draft.md` — source copy.

## Hosting `index.html` on GitHub Pages

1. Commit the `store_page` folder (including `images/` and `videos/`) to the repository.
2. Enable GitHub Pages for the repository.
3. Open `https://<user>.github.io/<repo>/store_page/` (or `.../store_page/index.html`).

All asset paths in `index.html` are relative (`images/...`, `videos/...`), so the page works as long as `index.html`, `images/` and `videos/` stay together.

## Using it in SuperHive

Background images and CSS gradients may be stripped by the SuperHive editor. If that happens:

- Use `product_description.html` instead, or
- Host `index.html` on GitHub Pages and link to it from the product page.

If you paste a version of this HTML into SuperHive and want the images to load, replace the relative URLs with the full GitHub Pages image URLs, for example:

`https://<user>.github.io/<repo>/store_page/images/export_step_background.jpg`

The dark panels also have solid `bgcolor`/`background-color` fallbacks, so the text stays readable if only the image layers are removed.

## Image map

- `images/export_step_background.jpg` → step 01, Export
- `images/map_motion_step_background.jpg` → step 03, Map Motion
- `images/animate_step_background.jpg` → step 04, Animate
- `images/animation_panel_background.jpg` → Plant Dynamics / Keep art-directing
- `images/geometry_nodes_power_background.jpg` → Geometry Nodes / Do more with Geometry Nodes
- `videos/directional_force.webp` → Directional Force panel background
- `videos/point_force.webp` → Point Force panel background
- `videos/collider_force.webp` → Collider panel background
- `videos/earth_waves.webp` → full-width loop below the hero
- `videos/demo_01.webm` → workflow demo video above step 01

The effector previews are animated WebPs, so they loop natively in an `<img>` tag. To swap one for a WebM clip instead, replace its `<img>` with `<video src="videos/....webm" autoplay loop muted playsinline style="position:absolute; z-index:0; top:0; left:0; width:100%; height:100%; object-fit:cover;"></video>`.

Step 02 (Import) has no screenshot in the folder, so it uses a gradient panel with a small SpeedTree XML → Blender diagram. Replace it with a background image if one becomes available.

## Notes

- Content width is fixed at 832px.
- All styling is inline; there are no classes or scripts.
- `index.html` is a complete page for hosting. `product_description.html` is a paste-ready fragment for the SuperHive editor.
