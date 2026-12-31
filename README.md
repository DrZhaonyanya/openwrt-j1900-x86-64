# OpenWrt x86_64 · J1900 软路由固件

适用于 Intel Celeron J1900 双网口工控小主机的个人编译固件。本项目提供已在目标设备启动并完成升级验证的 OpenWrt 镜像、校验值和软件包清单。

[下载固件（GitHub Releases）](../../releases/latest) · [深信校园网自动认证项目](https://github.com/DrZhaonyanya/shenxin-campus-autologin)

## 实机配置

| 项目 | 实机配置 |
| --- | --- |
| 处理器 | Intel Celeron J1900（4 核，x86_64） |
| 内存 | 4 GB |
| 存储 | 32 GB SATA SSD |
| 网口 | 双 Intel I211 千兆网口 |
| 系统 | OpenWrt 25.12.7（r33553-be3d18fc70） |
| 内核 | Linux 6.12.122 |
| 固件类型 | x86/64 Generic，ext4 combined，Legacy BIOS / MBR |
| 包管理 | APK |

实测设备采用上述硬件。其他 x86_64 主机的驱动、启动方式和兼容性需自行确认。本镜像未验证 UEFI 启动。

## 下载

在 [Releases](../../releases/latest) 中下载原始压缩镜像 `openwrt-upgrade.img.gz`（约 103.49 MiB）及 `SHA256SUMS`。

```sh
sha256sum -c --ignore-missing SHA256SUMS
```

Windows PowerShell 可使用 `Get-FileHash .\openwrt-upgrade.img.gz -Algorithm SHA256`，将结果与校验文件比对。

SHA-256：
```text
2ffd8e06e81047a99c48e4ed4e0f3aeb45e2526d58470dc6d09f276cc897c031
```

## 内置组件

- LuCI 中文界面、Argon 主题、APK 软件包管理。
- Docker 和 dockerd 29.6.1-r2，支持自行部署容器应用。
- block-mount、parted、curl、ext4 文件系统及 Intel 网卡驱动。
- 与本内核配套的 nftables queue、tproxy 模块。
- UA3F 3.7.0-r1，镜像默认关闭该服务的功能开关。请遵守接入网络的规则。
- 完整软件包名称、版本及许可证字段见 [packages.tsv](packages.tsv)。[apk-world.txt](apk-world.txt) 为镜像中 APK 的 world 清单。

镜像不包含校园网个人认证配置、Playwright 容器镜像及已部署的自动登录脚本。校园网自动认证另见上面的项目链接。

## 装机工具（可选）

Release 同时提供用户授权分享的原始第三方工具文件，工具各自保留原有版权及许可证，未修改、未重新授权。可直接从原作者网站获取官方版本，优先使用可信来源。此处校验值只用于确认文件与上传件一致，未对 EXE 运行或进行恶意代码检测。

| 文件 | 用途 | 原作者入口 |
| --- | --- | --- |
| `WePE_64_V2.3.exe` | 微PE工具箱 2.3（64 位），制作维护 U 盘 | [微PE官网](https://www.wepe.com.cn/download.html) |
| `Rewriter.exe` | 原始磁盘镜像写入工具（文件中版本标识为 physdiskwrite 0.5.3） | [physdiskwrite](https://m0n0.ch/wall/physdiskwrite.php) |

全新安装时，可先在 Windows 上使用微PE制作可启动 U 盘（**制作过程可能清空 U 盘**），将压缩固件及写盘工具放入可访问的独立存储位置。在目标工控机上选择 Legacy BIOS 启动 PE，核对待写入硬盘的型号和容量，再使用可信的磁盘镜像工具写入固件。写入会覆盖整盘；绝不能选择存放个人文件的硬盘或 PE 启动盘。完成后移除启动 U 盘，从工控机的目标硬盘启动。

## 刷写与升级

**操作前备份路由器的配置、磁盘分区和重要数据。全盘写入会覆盖目标磁盘上的现有数据。**

- 新装时需使用支持 gzip 镜像的磁盘写入工具（或先解压），确认目标磁盘无误。此镜像为 Legacy BIOS / MBR，启动方式应与设备一致。
- 已安装同类 OpenWrt x86 ext4 combined 固件的设备，可在 LuCI 的「系统 → 备份与更新」尝试上传压缩镜像。核对 SHA-256 与设备兼容性提示，无错误时再继续；不要强制刷写不兼容的镜像。
- 镜像分区布局为 16 MiB 启动分区和 2 GiB 根分区。其余磁盘空间不在镜像内。已有自建数据分区的设备须单独备份，并在升级后核对分区和挂载情况，避免格式化已有数据。
- 首次启动后使用 LAN 连接管理界面（默认通常为 `192.168.1.1`），立即设置强 root 密码，再根据实际网口配置 WAN、LAN。不要将管理面板或 SSH 暴露到 WAN。
- 若要使用 Docker，先确保单独的数据盘已正确挂载，并核对 DockerRootDir，再部署镜像。
- 自编译内核具有独立的 ABI 标识（见软件包清单）。安装额外内核模块时须与此固件的内核 ABI 匹配，不能直接混用官方仓库中哈希不同的 kmod。

## 源码与许可证

这是独立的个人编译版本，非 OpenWrt 官方发行镜像。固件内组件由各自上游项目提供，保留其原许可证。软件包清单的许可证字段供追溯参考。上游入口如下：

- [OpenWrt 源码](https://github.com/openwrt/openwrt)（固件记录修订号为 be3d18fc70）
- [OpenWrt packages](https://github.com/openwrt/packages)
- [LuCI](https://github.com/openwrt/luci)
- [Linux 内核](https://www.kernel.org/)
- [Docker/Moby](https://github.com/moby/moby)
- [UA3F](https://github.com/SunBK201/UA3F)

本仓库原创说明文档采用 [MIT](LICENSE-DOCS) 许可，不改变固件组件和第三方 EXE 的许可证。当前仓库记录了二进制镜像中提取的软件包和校验值。此次上传未提供原构建目录的准确 .config、各 feed 修订号、补丁或完整对应源码，需从原编译环境补充，以便复现构建并满足相关组件的源码分发义务。

## 关联项目

[深信校园网自动认证](https://github.com/DrZhaonyanya/shenxin-campus-autologin) 提供 Playwright 门户认证脚本、OpenWrt 定时重连和 Docker 部署说明。请仅使用本人获授权的校园网账号。
