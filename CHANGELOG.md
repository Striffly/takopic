# Changelog

The versions of Takopic, newest first. Before 1.0.0, it was
[Squidge](https://github.com/ainsleyclark/squidge).

## Unreleased

## 1.0.2 – 2026-12-29

- The AVIF quality is 60 by default, not 70: as sharp as the WebP at 80, about 20 % lighter. At 70, most AVIF files
  were as heavy as the WebP, and deleted. The images done at 70 by default are listed as "Older settings":
  `Re-optimise outdated images` makes their AVIF again.
- With `avifenc` 1.2 or 1.3 (e.g. Debian 13), the AVIF of the photos are 7 to 10 % lighter for the same look, encoded
  in the mode for still images (`tune=iq`), as `avifenc` 1.4 does by itself.
- A size without an AVIF is served in WebP by the `<picture>`, no longer in JPG or PNG.

## 1.0.1 – 2026-11-08

- Images no longer listed as "Older settings" for a thumbnail size a plugin registers but never makes:
  `Re-optimise outdated images` puts them back as optimised, without encoding them again.
- WP-CLI prints its welcome first, even when the theme or a plugin holds the output back.
- `wp takopic run` numbers the images it processes, with their ID, e.g. `Processing image 10/256: Sunset (ID 147)`.
- The counts of the images stay right with a persistent object cache that missed a change made elsewhere, e.g.
  by WP-CLI.
- The numbers the settings page updates are written as WordPress writes them, e.g. `1 044` in French, not `1,044`.

## 1.0.0 – 2026-11-08

- Renamed to Takopic, starting again from Squidge 0.1.4: no migration of its data.
- The original images are kept in `uploads/takopic/originals-{key}/`, a folder whose URL cannot be guessed, and every
  optimisation starts again from them.
- WebP and AVIF files keep the extension of their source (`image.jpg.webp`), in `uploads/takopic/formats/`, and can
  be served on the site with `<picture>` or rewrite rules.
- Background optimisation of the media library, with pause and cancel, and re-optimisation when the settings or the
  thumbnail sizes change.
- Clean up: remove the WebP and AVIF files, or restore the original images.
- Status column in the media library and readable error notices.
- CMYK JPG images, AVIF quality settings, CPU limits adjustable by filters.
- Colour profiles kept in every format when the colours need them (Display P3, Adobe RGB).
- WebP and AVIF versions of the photos stored sideways turned the right way up, even where WordPress did not turn them.
- Requires WordPress 6.2 and PHP 8.2.

## 0.1.4 – 2021-12-21

- Squidge: updated how the compressed images are marked in the post meta.

## 0.1.3 – 2021-12-21

- Squidge: marks the compressed images in the post meta, deployment to WordPress.org.

## 0.1.2 – 2021-12-05

- Squidge: escaped shell arguments, only the supported libraries can be run.

## 0.1.1 – 2021-11-27

- Squidge: settings link on the plugins page, readme fixes.

## 0.1.0 – 2021-11-25

- Squidge, initial release.
