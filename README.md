# DG2 Maps Catalog

Public Catalog package release surface for DG2 Community Maps Manager.

This repository hosts versioned Catalog package ZIPs as GitHub Release assets.
It does not host Manager app binaries, installers, source Catalog databases, or
Catalog package binaries in the git tree.

## Current Contract

Catalog packages use the canonical full-package shape:

```text
catalog/
  manifest.json
  catalog.sqlite
  previews.pack
```

Each release asset is named:

```text
catalog-<packageVersion>.zip
```

Each release tag is named:

```text
catalog-<packageVersion>
```

During the bridge migration, shipped apps still read:

```text
https://dg2maps.eu/catalog/feed.json
https://dg2maps.eu/catalog/packages/catalog-<packageVersion>.zip
```

The `dg2maps.eu` package URL may redirect to a stable GitHub Release asset in
this repository after a separately approved bridge publish/redirect operation.
The feed SHA-256 and byte size remain the integrity authority.

## Release Notes

Each Catalog release should record:

- package version
- package SHA-256
- package byte size
- manifest package version
- total, published, and active beta-only counts
- `previews.pack` SHA-256
- rollback/fallback note
- readback packet reference

## Boundaries

- Do not commit Catalog ZIPs or package binaries to this repository.
- Do not use GitHub Pages for ZIP hosting.
- Do not use this repository for Manager app releases.
- Do not publish or replace release assets without an explicit operator Go.
- Do not change `dg2maps.eu` Feed/Package or redirect state from this
  repository alone.
