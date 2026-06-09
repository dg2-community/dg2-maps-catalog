# Release Policy

## Purpose

This repository separates DG2 Manager app releases from Catalog package
releases.

Manager app releases live in:

```text
dg2-community/dg2-maps-manager
```

Catalog package releases live here:

```text
dg2-community/dg2-maps-catalog
```

## Naming

Use the package version as the release identity.

```text
Tag:   catalog-<packageVersion>
Title: DG2 Maps Catalog <packageVersion>
Asset: catalog-<packageVersion>.zip
```

Example:

```text
Tag:   catalog-2026.06.04.174122
Title: DG2 Maps Catalog 2026.06.04.174122
Asset: catalog-2026.06.04.174122.zip
```

## Asset Contract

The release asset must be a full Catalog package ZIP with this internal layout:

```text
catalog/manifest.json
catalog/catalog.sqlite
catalog/previews.pack
```

The release notes must state the reviewed package SHA-256 and byte size.

Feed values remain authoritative:

```text
packagePath: packages/catalog-<packageVersion>.zip
packageSha256: <sha256>
packageByteSize: <bytes>
```

GitHub headers, ETags, and redirect backend URLs are not integrity authority.

## Publication Gates

Before a Catalog release asset is used by the bridge:

1. Candidate package identity is reviewed.
2. GitHub Release asset is publicly downloadable without login.
3. GitHub API readback shows the expected tag, asset name, and asset size.
4. Downloaded GitHub asset SHA-256 and byte size match the reviewed package.
5. `dg2maps.eu` package URL readback resolves to the intended stable GitHub
   Release asset URL when the redirect is separately approved.
6. GET through the app-visible `dg2maps.eu` URL downloads bytes matching feed
   SHA-256 and byte size.
7. Windows native smoke proves redirect-follow, validation, install, restart,
   thumbnails, and already-current refresh behavior when that smoke is
   separately approved.

## Release State

For public dependency, the release must not be a draft.

Use GitHub `Latest` semantics in this repository to mean latest Catalog
release. Do not use this repository for Manager app `Latest` semantics.

Pre-release marking is normally unnecessary for the public Catalog bridge. If
an experimental Catalog release is needed, keep it out of Feed/redirect
dependency unless a separate dry-run plan explicitly authorizes it.

## Retention

Keep at least:

- the current public Catalog package
- one previous known-good Catalog package when available

Do not delete release assets that are still referenced by Feed, redirect,
rollback, or operator evidence.

## Rollback And Fallback

Bad GitHub asset or redirect before feed dependency:

- do not point Feed or redirect at it
- publish corrected GitHub evidence only after separate Go

Bad redirect after feed dependency:

- serve the same expected package bytes locally at the same `dg2maps.eu` URL
  after separate server mutation Go
- leave Feed unchanged only if SHA-256 and byte size match

Bad package identity:

- move Feed only to a package version that is actually available and separately
  approved

## Non-Goals

- no app release publication
- no app auto-updater
- no installer/signing workflow
- no GitHub Pages ZIP hosting
- no committed Catalog package binaries
- no GitHub-native app trust change from this repository policy alone
