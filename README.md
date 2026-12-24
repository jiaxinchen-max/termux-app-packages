# Termux App Packages

Versioned runtime components for [Termux App](https://github.com/jiaxinchen-max/termux-app).
This repository was renamed from `termux-box-packages`; existing releases and assets retain their names and contents.

- `catalog-v1.json`: current component catalog, synchronized with the App's bundled index.
- `repository/index-v1.json`: published catalog with explicit download URLs, sizes, and SHA-256 values.
- [`repository/wine-opengl/`](repository/wine-opengl/README.md): independently downloadable WineD3D, Mesa VirGL client and VirGLRenderer host resources, with ABI/source checks and explicit pending App integration status.
- [`repository/box64/gstreamer-20261119/`](repository/box64/gstreamer-20261119/README.md): source locks and verification records for the GStreamer GLib dependency backport to Native/PRoot Box64 0.2.8, 0.3.8 and 0.4.4, using existing release tags and filenames.
- [`repository/hyprland/`](repository/hyprland/README.md): independent Hyprland compositor/theme assets, verified on-demand delivery, source locks and candidate validation. r8 themes reuse the unchanged r7 native runtime.
- [`repository/android-api/`](repository/android-api/README.md): APK-matched API companion CLI/deb assets for verified on-demand initialization; Android API host code stays in the APK.
- [`repository/gnome/`](repository/gnome/README.md): GNOME 50 / Ubuntu Resolute core, glibc adapters, and Native Ubuntu appearance integration releases with pinned sources and validation scope.
- `repository/gnome-usb-20261030-r1.json`: pinned GNOME, Mutter, USB bridge, and GIO asset manifest.
- `repository/embedded-termux-api-0.60.0-r1.json`: APK-matched embedded API CLI packages, async UPower component, pinned sources and SHA-256 values. These are initialization components, not selectable Wine runtime profiles.
- `legacy-termux-app-*` releases: historical runtime components copied from App releases. These are archival assets and are not automatically selected by the current catalog.

KWin, Xserver, and third-party upstream releases continue to use their dedicated repositories.
The App repository publishes APKs; runtime assets are maintained here.

The manually dispatched **Verify and publish package catalog** workflow downloads every declared payload, verifies its size and SHA-256, and publishes the catalog without synthesizing or substituting URLs.

To copy historical runtime assets from another release repository, use explicit source and target arguments:

```sh
python3 tools/migrate-app-release-assets.py \
  --source jiaxinchen-max/termux-app \
  --target jiaxinchen-max/termux-app-packages \
  --work-dir /tmp/termux-package-migration
```

The migration tool verifies all uploaded SHA-256 values and retains source assets.

## Source-built Hangover 11.16

`rootfs_hangover_11.16-v2` publishes IDAP's source-built Wine
`11.16~trixie+idap.pdb2` with unchanged pinned FEX/Box64/DXVK inputs.
The 100,485,120-byte runtime tar replaces the 293,099,520-byte v1 input;
the superseded v1 runtime asset was removed during the 2026-11-13 cleanup. PE PDBs and ELF dbgsym are separate developer
artifacts and are not downloaded by the App.

Build inputs and symbol identities are recorded in
`repository/hangover/11.16-pdb2/candidate-manifest.json`; subsequent device
results and remaining limitations are in `runtime-validation.json` beside it.
The original build-time status is retained unchanged. App initialization,
Winfile rendering, 32/64-bit smoke tests and safe exit passed. Full ABI,
physical controllers, the integrated APK fresh-download path and full
backup/restore acceptance remain pending. Build recipes and validators live
in the App repository under `distribution/termux-app-packages/`.

## Obsolete binary cleanup

On 2026-11-13, 55 superseded binary assets (1,335,265,389 bytes) were removed.
Current App and repository catalog references, source materials and verification records were retained.
The current Hyprland runtime remains r7; the r8 theme release depends on it.
Deletion identities, digests and preservation checks are recorded in
`repository/deleted-obsolete-component-assets-20261113.json`.
Historical SHA256SUMS and release evidence describe their original publications and may list removed binaries.

## Wine Vortek r1

[`wine-vortek-20261223-r1`](https://github.com/jiaxinchen-max/termux-app-packages/releases/tag/wine-vortek-20261223-r1) provides an ARM64 GLIBC client for the App's matching built-in Vortek broker. It uses Android system Vulkan and supports glibc Wine, ordinary PRoot Wine and ARM64 Hangover without adding an external Box64 to Hangover. Minimum GLIBC: 2.34. It requires an APK with the matching broker integration; OpenGL/WineD3D and external Xlorie are unsupported.

The release includes the corresponding source, patches, build recipe, LGPL-2.1 license, provenance and checksums. Binary and source anonymous downloads were verified before catalog publication; see [`repository/wine-vortek/20261223-r1.json`](repository/wine-vortek/20261223-r1.json). Two independent builds produced the same binary archive.

Xiaomi 11 / Adreno 660 rendered isolated Vulkan and DXVK 1.10.3 samples. Modern DXVK requirements exceed this device's system-driver capabilities (including shaderInt64 or VK_EXT_robustness2); no automatic downgrade is performed. Ordinary PRoot 64-bit samples rendered but exited 137, also reproduced with the Turnip control. Actual user games and the newly installed APK flow remain unverified.

## DXVK 1.10.3 Async float fix (revision 2)

The existing `native-dxvk-async-1.10.3.tar.xz` asset in
[`native-graphics-components`](https://github.com/jiaxinchen-max/termux-app-packages/releases/tag/native-graphics-components)
now contains complete PE32/PE64 DLLs with the upstream D3D9 Exp/ExpP overflow correction backported.
The component ID, display name and asset filename are unchanged; catalog revision is 2.
Package size: 2,936,128 bytes. SHA-256:
`c9cd5f69e6f074dce3f1897b1ad2bdcbe8266b3f62d22050f993273478213b4b`.

Built from DXVK `e4fd5e9e8d335e8a2c0814829207cbd421f7e40e` with pinned Sporif Async,
and float fix `e9a0fec5b3f03c460a8945a6599c99374d6ea614`. The outer tar preserves `glibc/opt/libs/d3d/dxvk-async-1.10.3.7z`; the inner archive contains `system32/syswow64`. The archive includes licenses,
source provenance, toolchain versions and per-file checksums. Both architecture GPU probes
and two actual GuJian2 save loads passed on Mi11 with glibc Wine10 and Vortek r1;
PRoot, ARM64 Hangover and Mali are not verified for this replacement.
Source/build recipe is in the App repository under `tools/dxvk/`.

## dxvk_verteck_1.10.3 shared float fix

`dxvk_verteck_1.10.3` is an additional selectable component for glibc Wine,
ordinary PRoot Wine and ARM64 Hangover (Windows x86/x64 translation).
Its ID is `shared-dxvk-verteck-1.10.3`. The existing `dxvk_1.10.3`
(`rootfs_dxvk_1.10.3`) remains the unpatched upstream release; its asset,
version and catalog metadata are unchanged. The existing glibc Async asset is
also preserved.

The new asset [dxvk_verteck_1.10.3.tar.gz](https://github.com/jiaxinchen-max/termux-app-packages/releases/download/native-graphics-components/dxvk_verteck_1.10.3.tar.gz)
contains the same verified Async + D3D9 Exp/ExpP float-fix DLLs as the revision 2
native package above, repackaged with `x32`/`x64`, licenses, provenance and
per-file checksums. It contains Windows DLLs, not Linux GPU drivers.
Size: 8,708,144 bytes. SHA-256:
`2393d31e8f795264a7cfb38adab16da9feb1a67dbb494182657d57970fbea79d`.

Two repackaging runs produced identical bytes. Real glibc prefix-copy scripts
and production PRoot/Hangover PE validators passed; the anonymous published
download was verified in full. Game rendering on other devices, PRoot,
Hangover and Mali remains unverified. No automatic component selection or
profile migration is added. Repackaging recipe: `tools/dxvk/package-shared.py`
in the App repository.
