# Shared Wine DXVK releases

The catalog adds 19 Windows-DLL components: 11 official DXVK and 8 GPLAsync releases. Selection is limited to 2.x/3.x, using the latest stable patch/revision of each major.minor series. GPLAsync 2.2-4 is byte-identical across all eight x86/x64 DLLs to the existing native-dxvk-gplasync-2.2 component, so it is not uploaded again. The legacy 2.2 component retains its native-only layout.

`releases.json` pins upstream URLs, source checks, sizes, SHA-256 and archive/PE checks. Each namespaced `upstream-dxvk-*` Release preserves the original tar.gz name and bytes, with SHA256SUMS and upstream-mirror.json alongside. All 19 uploads were checked against GitHub's server SHA-256 digest and size before publication. No existing Release or runtime default is replaced.

The `shared-dxvk-*` IDs require the companion App installation/launch support; raw archives do not contain a top-level glibc directory. The App validates both PE architectures before glibc activation. glibc publishes into `$PREFIX/glibc/components/<id>/x64` and `x32`; PRoot freezes the immutable installed source and binds it to `/opt/games-runtime/<id>/system32` and `syswow64`. Multiple versions coexist, with exact per-profile selection. Reinstall refreshes matching PRoot snapshots and uninstall removes only the selected component's source and native publication.

Windows DXVK DLLs can be shared by both backends when the selected Wine/Vulkan implementation meets that upstream version's requirements. This does not make ELF Turnip/Mesa drivers interchangeable. Game rendering and audio compatibility are not established by catalog/archive validation; no device or game was interrupted for this synchronization.
