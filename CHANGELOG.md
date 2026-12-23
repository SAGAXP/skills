# Changelog

All notable changes to the public SAii skills are documented here. Versions
follow the repository git tags.

## [Unreleased]

### Added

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

### Changed

- Scope and safety guidance now covers read and write scopes, destructive
  action confirmation, and owned-resource boundaries instead of the read-only
  V1 boundary.

## [1.0.0] - 2026-12-16

### Added

- Initial `saii` skill for external agents: installation contract, MCP
  connection setup with a personal MCP key, and tool discovery/scoping rules.
