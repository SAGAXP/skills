# Changelog

All notable changes to the public SAii skills are documented here. Versions
follow the repository git tags.

## [Unreleased]

### Added

- Interactive touch-screen playlists: element interactions (`goTo` targets are
  slide UUIDs, mirrored in `goTo` and `interaction.target`, so jump buttons
  need a two-pass publish after `create_slide`; `link` and `tooltip` shapes),
  per-element hit-testing for buttons, `Qr` element structure and
  decode-verification, `Browser` iframe limits (`X-Frame-Options`), slide
  `duration` autoplay semantics (seconds below 1000, milliseconds at or above,
  `0` waits; the last slide wraps to the first) and a kiosk publishing
  checklist.
- No-wrap text rule: SAii renders one line per explicit `\n` and never
  word-wraps or shrinks `Textbox` / `TextboxPlaceholder` text; size every line
  (including dynamic placeholder samples and column values) against the real
  font file, and use `white-space: pre` in local facsimiles. Corrected earlier
  wrapping advice in the dynamic product group section.
- Public preview caveat: the preview page loads the catalogue fonts but its
  page CSS applies Poppins to SVG `<text>`, so preview screenshots are not a
  typography check; rely on `window.__SAII_PREVIEW_WARNINGS__` and a local
  facsimile with the real fonts.
- Font-resolution and render-verification learnings: SAii player/preview
  renderers resolve `fontFamily` through the font catalogue by name (an empty or
  file-less family entry yields `missing_font` and default-font fallback); check
  `/api/saii-fonts/name/<family>` and SAii's public preview
  (`window.loadPreview(scene)` → `window.__SAII_PREVIEW_WARNINGS__`) for
  `missing_font` / `missing_media`; prefer single-style font names whose entry
  has a `file.url`; re-open the playlist to regenerate stale thumbnails.
- List-variable media check: image variable values pointing to `/uploads/...`
  files missing on the current `MEDIA_URL` host break hydrated placeholders;
  verify each value URL, switch `listSelectorUuid` items to resolving files and
  recompute layout frames from the new natural aspect ratios.
- Write tools and extended scopes: playlist and slide create/update/delete and
  reorder, data source and variable reads, media reads, and `POST /mcp/media`
  upload.
- Authoring reference for playlists, slides, scene documents, and user
  variables.
- Image authoring rule: prefer `ImagePlaceholder` frames over bare `Img`
  elements and resize images through the frame or uniform scales instead of
  rewriting `width`/`height`.
- Language rule: after a copied "Tell your agent" install prompt, agents reply
  in the user's conversation language while skill files stay in English.
- Authoring guidance from real slide builds: replacing the seeded slide after
  resizing the canvas, the `get_slide` document wrapper, element shape
  fidelity, reusing an existing theme or template, product data in data
  sources, relative `/uploads/...` asset URLs and natural dimensions, and a
  local HTML preview workflow when no renderer is available.
- Reused-shape fidelity: scale decorative `Path` shapes uniformly on both axes,
  wrap copy instead of stretching panels, and verify text ink keeps clear of
  curved panel edges in the rasterized preview.
- Connection troubleshooting: use the exact `/mcp` URL with no query string
  (OpenCode remote MCP example with `codemode: false`), and never print
  resolved harness configuration or debug dumps that can expose the key.
- Brand consistency and intake: auditing existing playlists for palette,
  typography, canvas, logo and layout tokens; separating brand-core invariants
  from campaign themes; canonical multi-support matrices; element mapping for
  final vs template slides; grouped clarifying questions with defaults; and
  `faithful` / `balanced` / `bold` creativity levels with fixed invariants and
  quality gates.

- Dynamic product groups: binding product-driven text, image and price
  placeholders to one data-source row through `userVariables.group` and
  `userVariables.productGroup` (with `userVariables.price` and
  `secondarySideBar` for prices), inner-element centring geometry, live-value
  hydration for previews, and designing for column-wide value variability.
- Multi-product catalogue pages: one dynamic group per product card, a
  distinct `price.uuid` per price placeholder, separate hero/cover groups on
  the same row, measured line counts with a fixed card grid, logo and official
  picto placeholders without a group, `Circle`-based vector pictos only as a
  fallback, crop checks before selecting photos, and leaving inconsistent
  strike-through price columns out.
- Brand pictos and icons: check the media library and legacy account slides
  for official assets before drawing anything, reuse them as static
  `ImagePlaceholder` elements, and only generate pictos when the user asks.
- Establishment variables: bind agency/repiquage details, address, phone,
  hours and logo to computed `est_*` variables on variable placeholders, harvest
  the resolved value objects from existing slides (not listed by
  `list_variables`), reject per-establishment custom variable UUIDs, and avoid
  hardcoded agency details or inline variable runs in dense footers.
- Existing-back-cover placeholder attributes: generic `TextboxPlaceholder
  placeholder` / `ImagePlaceholder placeholder` outer names, `maxFontSize: 120`
  on text, `variables` + `secondarySideBar: "variables"`; no static fallback
  copies or mask `Rect` layers, since agency fields stay hidden until an
  establishment is selected.
- Catalogue art direction: inspect the account's existing catalogues first and
  reuse their grammar (organic cover shape, date pill, stacked category bars,
  rounded space band, open product tiles with leaf price badges instead of
  bordered card grids, editorial back cover with official pictos and
  variable-driven agency block including hours).
- Reusable catalogue shape components and partner list variables: price badges
  reuse normalised legacy `Path` badge geometry (uniform scale, fill in theme
  palette); back covers reserve a six-slot partner row bound to the
  organization-scoped multi-value image variable with distinct
  `listSelectorUuid` values, aspect-fit frames and a white band when logos have
  opaque backgrounds; establishment placeholders resolve only after choosing
  an establishment in the editor's top-bar `Vue établissement` selector.
- Partner logo layout: the six partner placeholders sit inside a `Rect` layout
  frame (`userVariables.layout` grid 6×1, `preserveRatio: true`) and carry
  `userVariables.group.layoutId = layout.groupId`, so resizing the frame
  auto-arranges the logos; stored frames match the layout result.

- Palette-only variants: duplicate approved scenes into a new playlist, remap semantic colour roles (canvas, shapes, text, editor background) while preserving photos, official assets, dynamic groups, variable bindings and layout frames, and verify contrast plus round-trip.

- Four-page flipbook delivery: self-contained HTML flipbook embedding rasterized pages with inline page-flip library (cover/spread/back, mobile single-page mode, keyboard/deep-link), plus 4-page A4 PDF ready for hosted flipbook import.

### Changed

- Scope and safety guidance now covers read and write scopes, destructive
  action confirmation, and owned-resource boundaries instead of the read-only
  V1 boundary.

## [1.0.0] - 2026-12-16

### Added

- Initial `saii` skill for external agents: installation contract, MCP
  connection setup with a personal MCP key, and tool discovery/scoping rules.
