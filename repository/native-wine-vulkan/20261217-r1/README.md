# Native Wine Vulkan 与 Mesa Turnip 修订版

本组组件配套更新 `glibc_wine_10.0` revision 2、`native_prefix_wine_10.0` revision 2，并新增独立的 Mesa27 开发版驱动。旧 Mesa24.1 资产和现有游戏配置保留；默认驱动不变，不提供自动回退或 prefix 迁移。

Wine10的X11模块显式启用Vulkan，完整WoW64包保留PE原字节；prefix元数据与该Wine资产SHA256绑定。Turnip来自 `lfdevs/mesa-for-android-container@406c855703729224ee9eb2cbe9334f687167f99d`，标签 `mesa-27.0.0-devel-20261129-r1`，目标为AArch64/glibc/KGSL/X11。

小米11 Ultra（Adreno660）正常应用域中，Wine32/64 Vulkan窗口表面和交换链通过；Mesa27与Mesa24.1分别通过两种架构的DXVK2.3四象限纹理GPU读回和Present。新驱动在该GPU实际枚举API1.3.368，不宣称支持完整Vulkan1.4。游戏黑地板、Wine10游戏及输入/声音尚未完成场景验收。

三个组件已发布到 `native-wine-vulkan-20261217-r1`，均经匿名完整下载核对大小和SHA256。发布地址与摘要见 `package-manifest.json`，来源锁定见 `source-lock.json`，分层验证与验收边界见 `validation.json`。配方在应用仓库 `termux-ui/scripts/native-wine-vulkan/`。主APK未在测试手机安装。
