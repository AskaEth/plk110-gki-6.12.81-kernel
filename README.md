# OnePlus 15 (PLK110) GKI 6.12 内核：Droidspaces + NTsync + KernelSU Next + SUSFS

基于 AOSP `kernel/common` Android 16 GKI 6.12 内核，为 **OnePlus 15 (PLK110 / SM8850)** 增加 Droidspaces 容器支持、完整 NTsync 驱动、内置 KernelSU Next 与独立 SUSFS guard LKM。

> ⚠️ 本仓库中的版本串、配置、分区参数与刷机步骤针对特定机型和固件验证。其他机型、ROM 版本或内核基线需要自行重新核对，刷机有变砖/数据丢失风险。

## 适用环境

| 项目 | 值 |
|---|---|
| 设备 | OnePlus 15（PLK110 / SM8850 / canoe） |
| ROM | crDroid 13.2（Android 17） |
| 内核基线 | AOSP `kernel/common`（`android16-6.12-2026-06`，2026-12 安全更新快照） |
| 基线提交 | `04fc93f4380de0a5e13ba3c94ba2ba927422d57a` |
| 架构 | arm64，4K page size，GKI KMI `android16-6.12` |
| 目标版本串 | `6.12.81-android16-6-g04fc93f4380d-4k` |

## 已实现功能

- **Droidspaces**
  - 应用官方 GKI 6.12 `sysvipc` kABI 补丁：`include/linux/sched.h` 将 `sysv_sem` / `sysv_shm` 放入原有 padding 的 `__kabi_ignored_*` union。
  - `gki_defconfig` 开启：`SYSVIPC`、`POSIX_MQUEUE`、`IPC_NS`、`PID_NS`、`DEVTMPFS`、`USER_NS`、`NETFILTER_XT_MATCH_ADDRTYPE`、`IP6_NF_NAT`、`IP6_NF_TARGET_MASQUERADE`、`MACVLAN`、`NETFILTER_XT_MATCH_RECENT`、`IP_SET` / `IP_SET_HASH_IP` / `IP_SET_HASH_NET`、`NETFILTER_XT_SET`、`TMPFS_POSIX_ACL`、`TMPFS_XATTR` 等。
  - 原有保留：CFS_BANDWIDTH、CPUSETS / CPUSETS_V1、MEMCG、SWAP、NAMESPACES、UTS_NS、SECCOMP、OVERLAY_FS、LOOP、EXT4、FUSE、TUN、VETH、BRIDGE、WireGuard、KVM/VIRTUALIZATION/VFIO 等。
- **NTsync**：替换为完整 1272 行驱动（sem/mutex/event），添加 `include/uapi/linux/ntsync.h`，移除 `NTSYNC` 的 `depends on BROKEN`，启用 `CONFIG_NTSYNC=y`。
- **KernelSU Next（dev 32cfed953a / v3.4.2-413-g32cfed95，版本号 33768，UAPI 7）内置**：`drivers/kernelsu` 接入 `drivers/Makefile` / `drivers/Kconfig`，`CONFIG_KSU=y`，无需外部 `kernelsu.ko`。
- **SUSFS**：使用 KernelSU Next 推荐的独立 guard LKM（版本 v2.3.0 GKI），不修改内核核心，对 kABI 影响最小；通过 `ksud insmod` 加载。
- **其他**：WireGuard 内置，TUN/FUSE/OverlayFS/loop/ext4 可用；`/dev/ntsync` 正常生成。

## 主要修改文件

- `include/linux/sched.h` — Droidspaces kABI 补丁
- `arch/arm64/configs/gki_defconfig` — 功能配置与固定版本串
- `drivers/misc/ntsync.c`、`include/uapi/linux/ntsync.h`、`drivers/misc/Kconfig` — 完整 NTsync
- `drivers/Makefile`、`drivers/Kconfig`、`drivers/kernelsu` → `KernelSU-Next/kernel` — 内置 KernelSU Next
- `KernelSU-Next/` — KernelSU Next dev 32cfed953a 源码（版本号 33768，tag v3.4.2）
- `DROIDSPACES_KSU_SUSFS_ADAPTATION.md` — 完整适配流程、工具链、kABI 验证与排错记录

## 构建

### 工具链

- clang：Android 19.0.1（`clang-r536225`，Android 构建号 14043575）
- Rust：`1.82.0.p2`
- bindgen：`0.69.4`
- pahole：**建议使用 AOSP 预编译版**；Ubuntu 自带 `dwarves` 的 pahole 可能生成 0 字节 `.BTF`，导致 `resolve_btfids` 失败

环境变量示例：

```sh
export KERNEL_SRC=/path/to/kernel_common-6.12.81-android16-6
export KERNEL_OUT=/path/to/out
export TOOLCHAIN_DIR=/path/to/android-kernel-tools
export ANDROID_KERNEL_CLANG="$TOOLCHAIN_DIR/clang-repo/clang-r536225"
export ANDROID_KERNEL_RUST="$TOOLCHAIN_DIR/rust-repo/linux-x86/1.82.0.p2"
export LIBCLANG_PATH="$ANDROID_KERNEL_CLANG/lib"
export PATH="$TOOLCHAIN_DIR/bin:$ANDROID_KERNEL_RUST/bin:$ANDROID_KERNEL_CLANG/bin:$HOME/.cargo/bin:$PATH"
export LOCALVERSION=
```

### 编译命令

**必须同时带上 `KBUILD_GENDWARFKSYMS_STABLE=1` 和 `LOCALVERSION=`**：

- `KBUILD_GENDWARFKSYMS_STABLE=1`：让 6.12 的 `gendwarfksyms` 识别 `__kabi_ignored_*` 占位字段，保持导出符号 CRC 与基线一致。
- `LOCALVERSION=`：避免 `setlocalversion` 在固定版本串后追加 `+` 或 git hash。

```sh
source "$HOME/kernel-env.sh"   # 或按需导出上面的环境变量

mkdir -p "$KERNEL_OUT"
make -C "$KERNEL_SRC" ARCH=arm64 LLVM=1 LOCALVERSION= \
     O="$KERNEL_OUT" gki_defconfig
make -C "$KERNEL_SRC" -j8 ARCH=arm64 LLVM=1 \
     KBUILD_GENDWARFKSYMS_STABLE=1 LOCALVERSION= \
     O="$KERNEL_OUT" Image
```

- 输出：`$KERNEL_OUT/arch/arm64/boot/Image`（约 42 MB）
- 参考耗时：干净编译约 11–12 分钟（`-j8`）
- 只构建了 `Image`，GKI 配置中的 `=m` 模块未单独构建

更多细节见 [DROIDSPACES_KSU_SUSFS_ADAPTATION.md](DROIDSPACES_KSU_SUSFS_ADAPTATION.md)。

## kABI 验证

使用同参数构建原始基线（`KBUILD_GENDWARFKSYMS_STABLE=1` + `LOCALVERSION=`），对比 `vmlinux.symvers`：

- 原有 C 导出符号 CRC 变化：**0**
- 新增 C 导出符号：42 个（来自新启用的 `ip_set`、`macvlan`、`user_ns` 等）
- Rust 符号因 bindings 重新生成有 CRC 变化与增删；原厂 vendor 模块为 C 模块，实测加载无 `version magic` / `Unknown symbol` / `disagrees about version` 报错

如修改正式导出的 C 函数或结构体，必须重新执行 CRC 对比；开启破坏 kABI 的配置（如 `CONFIG_CGROUP_PIDS`）需要同时重编并刷入匹配的 vendor 模块分区。

## SUSFS guard LKM

SUSFS 以独立模块形式构建在源码树外，避免污染内核构建目录：

```sh
# 准备外部模块构建环境
make -C "$KERNEL_SRC" ARCH=arm64 LLVM=1 \
     KBUILD_GENDWARFKSYMS_STABLE=1 LOCALVERSION= O="$KERNEL_OUT" modules_prepare
cp "$KERNEL_OUT/vmlinux.symvers" "$KERNEL_OUT/Module.symvers"

# 在外部目录构建 susfs_guard_lkm.ko
make -C "$KERNEL_OUT" M="$SUSFS_MOD_DIR" ARCH=arm64 CC=clang LLVM=1 LLVM_IAS=1 \
     KBUILD_GENDWARFKSYMS_STABLE=1 KBUILD_MODPOST_WARN=1 modules -j4
```

设备上必须使用 KernelSU Next 的 `ksud insmod` 加载（普通 `insmod` 会因未导出符号失败）：

```sh
su -c '/data/adb/ksud insmod /path/to/android16-6.12_susfs_guard_lkm.ko'
su -c '/data/adb/ksud susfs support'   # Supported
su -c '/data/adb/ksud susfs version'   # v2.3.0 / GKI
su -c '/data/adb/ksud susfs features'
```

重启后模块不会自动保留，需重新加载或配置启动脚本。SUSFS 与 Droidspaces 同时使用时，建议关闭“隐藏 sus mounts”相关选项，避免容器启动异常。

## 刷机与分区

本机实测分区布局：

- `boot_b`：96 MiB — 存放内核 `Image`
- `init_boot_b`：8 MiB — 只存放 ramdisk（不是内核镜像位置）
- `vendor_boot_b`：96 MiB

**新的 `Image` 必须放入 `boot_b`**，不能放 `init_boot_b`。

刷机前务必备份当前分区：

```sh
su -c 'dd if=/dev/block/by-name/boot_b of=/path/to/boot_b-current.img bs=4M'
su -c 'dd if=/dev/block/by-name/init_boot_b of=/path/to/init_boot_b-current.img bs=4M'
```

打包示例（参数需与原 boot 镜像一致）：

```sh
python3 unpack_bootimg.py --boot_img boot_b-current.img --out unpacked --format mkbootimg
python3 mkbootimg.py \
  --header_version 4 \
  --os_version 17.0.0 \
  --os_patch_level 2026-11 \
  --kernel "$KERNEL_OUT/arch/arm64/boot/Image" \
  --ramdisk unpacked/ramdisk \
  --cmdline '' \
  --output boot.img
```

```sh
fastboot flash boot boot.img
# 或明确刷入当前槽位：fastboot flash boot_b boot.img
```

注意：

- 如果 `init_boot` 中曾注入过外部 KernelSU LKM 补丁，而本内核已内置 KernelSU Next，可能存在冲突；出现异常时可恢复未打补丁的原版 `init_boot`。
- KernelSU Next 管理器需使用与内核 UAPI 7 匹配的 dev 构建（dev 32cfed953a，版本号 33768；从上游 KernelSU Next CI 或源码自行构建，本仓库不分发管理器 APK）；官方 v3.4.2 稳定版管理器 UAPI 为 5，会提示管理器版本过低且无法安装模块。
- 刷机前确认 bootloader 解锁状态并保留完整备份。
- 本仓库测试结果：新 `Image` 刷入 `boot_b` 后可正常启动，`/proc/modules` 无外部 `kernelsu` 模块，vendor 模块正常加载。

## Droidspaces 使用

1. 从 [Droidspaces Releases](https://github.com/ravindu644/Droidspaces-OSS/releases) 下载 APK 并安装。
2. 在 KernelSU Next 管理器中授予 root 权限。
3. 打开 App → Get Started → Check Root Access，按提示自动安装后端与启动模块。
4. 重启一次使 SELinux 规则生效。
5. 创建容器建议使用 **Sparse Image**（ext4 镜像文件），在 f2fs `/data` 分区上更可靠。

## 已知限制

- 未开启 `CONFIG_CGROUP_PIDS`：Droidspaces `--pids-limit` 不可用；`--cpus`、`--cpuset-cpus` 可用。
- 未开启 `CONFIG_NF_TABLES` / `CONFIG_BRIDGE_NETFILTER` / `CONFIG_CGROUP_DEVICE`（为避免改变 `struct net`/cgroup kABI）。
- 未开启 `CONFIG_VHOST_NET`；如需可评估后开启并重新做 CRC 验证。
- `CONFIG_KVM=y` / `VIRTUALIZATION=y` 已编入，但 `/dev/kvm` 是否生成取决于平台 EL2/pKVM/Gunyah；测试设备上 `/sys/module/kvm` 存在而 `/dev/kvm` 未生成。
- 仅构建 `Image` 与 SUSFS guard LKM，其他 `=m` 模块未单独构建。
- 仅适用于已验证的机型、ROM 与内核基线；其他版本需要重新核对版本串、分区镜像和 vendor 模块兼容性。

## 参考与致谢

- [AOSP kernel/common](https://android.googlesource.com/kernel/common)
- [Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS)
- [Droidspaces_Kernel_patch](https://github.com/Goldzxcbug/Droidspaces_Kernel_patch)
- [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)
- AOSP `platform/system/tools/mkbootimg`
- crDroid

## License

内核源码遵循 **GPL-2.0**；第三方组件（KernelSU Next、Droidspaces、SUSFS 等）遵循各自上游许可证。
