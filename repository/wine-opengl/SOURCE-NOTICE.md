# Wine OpenGL 资源来源与许可

所有二进制附件保持原文件名和字节；不执行附件中的代码、安装脚本或批处理。Git blob 校验与下载 SHA-256 只验证来源和字节身份，不表示可复现构建或运行兼容性已经通过。

## WineD3D

- 已有 4.13、7.2、7.8、7.21、8.0.2、8.20 原始 .7z 来自本库已发布、摘要锁定的 wined3d.tar.xz，成员路径和父归档摘要记录在 resources.json。
- 新增 4.21、10.0 原始 .tzst 来自 Winlator 官方资源仓库的固定提交： https://github.com/brunodev85/winlator/tree/21fb449e9792825dfbaa220c307c0da7f18d074d/installable_components/wined3d 。
- Winlator 7.8 .tzst 的 20 个 DLL 与现有 7.8 .7z 全部逐文件 SHA-256 相同，不重复上传。
- WineD3D 源自 Wine，遵循 LGPL-2.1-or-later： https://gitlab.winehq.org/wine/wine 、 https://github.com/wine-mirror/wine/blob/wine-10.0/COPYING.LIB 。对应 Wine 版本源代码见 https://dl.winehq.org/wine/source/ 。第三方二进制的完整下游补丁和构建可复现性未另行验证。
- 另一独立构建来源 WineD3D for Windows： https://github.com/adolfintel/wined3d4win 、 https://wined3d.fdossena.com 。本批不镜像其额外 ZIP，避免重复来源混淆。

## Mesa VirGL 客户端

- 原始 virgl-mesa-18/19/22/24.7z 来自本库已发布、摘要锁定的 virgl-mesa.tar.xz。
- 实际 ELF 中嵌入的版本分别是 Mesa 18.3.0-devel、19.1.8、22.1.7、24.0.0-devel；不把 devel 构建标为稳定版。
- 23.1.9 原始 .tzst 来自 Winlator 官方 App 源码固定提交： https://github.com/brunodev85/winlator-app/tree/dce5d3f6486ad36981ec0d74e780f99e5a0a4530/app/src/main/assets/graphics_driver 。
- Mesa 上游源代码与各文件许可： https://gitlab.freedesktop.org/mesa/mesa 、 https://docs.mesa3d.org/license.html 、 https://archive.mesa3d.org/ 。Mesa 主体为 MIT，具体文件以其版权许可为准。

## VirGLRenderer 宿主端

- 原始 aarch64 .deb 来自 https://github.com/ar37-rs/virgl-angle/releases/tag/old 和 https://github.com/ar37-rs/virgl-angle/releases/tag/latest ，实际包版本是 1.1.0-19、1.1.1-5。
- 包属于 Android/Bionic 宿主端，不是 GLIBC/PRoot 客户端 .so。上游包依赖 libdrm、libepoxy、libglvnd、libx11、mesa。
- VirGLRenderer 上游采用 MIT： https://gitlab.freedesktop.org/virgl/virglrenderer 。Termux 构建配方与依赖见 https://github.com/termux/termux-packages/tree/master/packages/virglrenderer 。包装项目自身的 Apache-2.0 许可不替代二进制及依赖各自的许可。
- 1.1.0 上游资产未给出服务器摘要，只记录本次 HTTPS 下载摘要；1.1.1 的 GitHub 资产摘要已比对。完整 GLIBC、Bionic、PRoot 依赖闭包、进程隔离、socket 协议和设备运行验证均待适配。

## 本批发布边界

本批是可独立下载的资源镜像，不是已接通的 APK 候选列表。resources.json 不替代 catalog-v1.json 或 repository/index-v1.json。当前 APK 尚无 WineD3D 多版本、VirGL 客户端多版本或宿主端私有多版本安装适配；不自动覆盖系统库、不运行 dpkg、不改变现有 Wine prefix 或默认图形配置。
