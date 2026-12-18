# WineD3D 与 VirGL 独立资源

本批已发布 15 个独立二进制附件，按职责和 ABI 分开记录；源文件名和字节保持不变。**资源镜像已发布不代表当前 APK 已能安装或选择这些版本。**

| 家族 | 版本 | 内容与边界 |
|---|---|---|
| WineD3D | 4.13、4.21、7.2、7.8、7.21、8.0.2、8.20、10.0 | 8 个独立包，每个都校验 system32 的 x86_64 PE 与 syswow64 的 x86 PE；可作为 GLIBC/PRoot Wine 适配候选，仍需运行验证 |
| Mesa VirGL 客户端 | 18.3.0-devel、19.1.8、22.1.7、23.1.9、24.0.0-devel | 5 个 AArch64/GLIBC 客户端包；23.1.9 至少引用 GLIBC_2.38 符号，其余至少引用 GLIBC_2.34，需匹配各后端依赖和 vtest 服务 |
| VirGLRenderer 宿主端 | 1.1.0-19、1.1.1-5 | 2 个 AArch64/Bionic Termux .deb；独立版本共存需私有库路径、进程和 socket 适配，直接 dpkg 安装会覆盖同名系统包 |

发布页： https://github.com/jiaxinchen-max/termux-app-packages/releases/tag/wine-opengl-resources-20261218-r1

- [resources.json](resources.json)：全部来源、父归档成员、SHA-256、Git blob/资产摘要、ELF 依赖和 PE 架构；包括被排除的重复资源。
- [SOURCE-NOTICE.md](SOURCE-NOTICE.md)：上游项目、许可和适配范围。
- publication-receipts.json：发布后的服务端摘要核验。
- public-download-verification.json：匿名公开下载的完整内容复核。

## 本次去重与已有资源

原有 wined3d.tar.xz 已包含 6 个 WineD3D 版本，virgl-mesa.tar.xz 已包含 4 个 Mesa VirGL 版本。这里把内部 .7z 原样发布为独立附件，并补入 WineD3D 4.21/10.0、Mesa VirGL 23.1.9 和两个宿主端版本。Winlator 7.8 的 20 个 DLL 与原有 7.8 完全相同，保留一个原始 .7z，不再上传另一个压缩格式。

## 接入约束

客户端 Mesa VirGL 与宿主 VirGLRenderer 是不同组件；它们也不是远程 OpenGL 项目 VirtualGL。WineD3D 可以独立于 Wine 引擎提供多个实现，但实际选择需要把整组 DLL 一致应用到 prefix，并在切换回内置或 DXVK 时清理相应覆盖；仅展示目录不能使其生效。

GLIBC 与 PRoot 的兼容性仍取决于 loader、libGL/libglapi、Wine OpenGL 桥和宿主 vtest 协议。原始 Windows DLL 的双架构校验不代表所有 Wine 版本或游戏通过验证。含 d3d12.dll 的历史包也不表示已支持独立 D3D12 配置。

本批不修改 APK、活动组件索引、设备或运行中程序。仓库没有可执行的 Harness bootstrap/strict gate；以归档内容、二进制头、逐文件摘要、服务端摘要和匿名下载核验作为本批发布证据，不声称 Harness 或设备测试通过。
