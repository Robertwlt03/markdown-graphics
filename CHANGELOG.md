<p align="center">
  <img src="assets/banner-changelog.svg" alt="Changelog: every release of markdown-graphics, newest first." width="100%">
</p>

All notable changes to this project are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [0.1.0] - 2026-12-01

### Added

- `markdown-graphics banner`: banners in an app theme with the project's icon and a Claude theme
  with a matching footer; asks for everything when started without texts.
- `markdown-graphics icon`: section icons in 23 colors, with a glyph name or own SVG shapes.
- `markdown-graphics pictures`: button, grid, chips, terminal, flow, layers, slideshow and compare,
  each drawn light and dark from a JSON description.
- `markdown-graphics.toml` for the project's name, icon and folders.
- Every banner also draws its theme's footer for the end of a Markdown file, with the project's
  icon, name and a `footer_caption` from `markdown-graphics.toml`.

- `terminal` pictures take a `"width"`, so a narrow one can stand in for a phone; descriptions
  name a width that is no number or below 200.
- Terminal lines: an output's text may be pieces side by side, each in a kind's color or the
  accent's, and a `cursor` line ends with the prompt waiting, its cursor blinking.

[0.1.0]: https://github.com/Robertwlt03/markdown-graphics/releases/tag/v0.1.0

<p align="center">
  <img src="assets/banner-footer.svg" alt="markdown-graphics, free and open source by Robert Walter" width="480">
</p>
