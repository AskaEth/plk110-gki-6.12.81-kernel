# OnePlus 15 (PLK110) / crDroid 13.1 GKI 6.12 内核适配流程

> **2026-12-25 更新**：已适配 crDroid 13.2 / Android Common Kernel 新基线 `04fc93f4380de0a5e13ba3c94ba2ba927422d57a`，目标版本串为 `6.12.81-android16-6-g04fc93f4380d-4k`；下文保留的 `13.1` / `f4c1a270b` 内容为旧基线记录，流程与工具链仍适用。

本文记录在 **OnePlus 15 (PLK110 / SM8850) + crDroid 13.1 (Android 17)** 上，为 Android Common Kernel 6.12.81 增加 **Droidspaces + NTsync + KernelSU Next + SUSFS** 支持的完整流程、关键配置和验证方法。

- 目标内核版本：`6.12.81-android16-6-gf4c1a270b7b0-4k`
- 源码基线：AOSP `kernel/common` 标签 `android16-6.12-2026-06_r46`
- 基线提交：`f4c1a270b7b0f9ecd80ce9585d2e12ab77fa2b52`
- 架构：arm64，4K page size，GKI KMI `android16-6.12`

---

命令中的路径变量约定：

- `KERNEL_SRC`：内核源码目录
- `KERNEL_OUT`：内核构建输出目录
- `STOCK_BASE` / `STOCK_OUT`：原始基线源码/输出目录
- `RELEASE_DIR`：发布产物目录
- `SUSFS_MOD_DIR`：SUSFS 外部模块目录
- `BUILD_ROOT`：构建机工作根目录（如 `$HOME`）
- `TOOLCHAIN_DIR`：Android 内核工具链目录
- `REF_DIR`：参考仓库目录
- `BACKUP_DIR` / `WORK_DIR`：设备备份与临时工作目录

---

## 1. 目录与参考仓库

### 测试设备（Android / Termux）

- 内核源码：`$KERNEL_SRC`
- 原始源码备份：建议自行保留基线源码归档
- 参考仓库：
  - `Droidspaces-OSS`：https://github.com/ravindu644/Droidspaces-OSS
  - `Droidspaces_Kernel_patch`：https://github.com/Goldzxcbug/Droidspaces_Kernel_patch
  - `KernelSU-Next`：https://github.com/KernelSU-Next/KernelSU-Next（v3.4.2）
  - `KernelSU-Next-kernel_patches`
  - `mkbootimg`：AOSP `platform/system/tools/mkbootimg`

### Linux 编译机（WSL2 / Ubuntu）

- 环境脚本：`$BUILD_ROOT/kernel-env.sh`
- 内核源码：`$KERNEL_SRC`（git 分支 `droidspaces-ksunext`）
- 编译输出：`$KERNEL_OUT`
- 产物目录：`$RELEASE_DIR`
- 原始基线对照：`$STOCK_BASE` + `$STOCK_OUT`
- Android 临时目录：`$TMPDIR`

---

## 2. 编译工具链

Android GKI 6.12 使用 Kleaf/预编译工具链；直接 `make` 时需要手动准备：

| 组件 | 版本/路径 |
|------|-----------|
| clang | 19.0.1 r536225（Android 构建号 14043575） |
| Rust | 1.82.0.p2（`android-kernel-tools/rust-repo/linux-x86/1.82.0.p2`） |
| bindgen | 0.69.4（中科大 crates 源安装，`$BUILD_ROOT/.cargo/bin/bindgen`） |
| pahole | **AOSP 预编译版**（避免 Ubuntu 自带 pahole 生成 0 字节 `.BTF`） |

`$BUILD_ROOT/kernel-env.sh` 关键内容：

```sh
export ANDROID_KERNEL_CLANG=$TOOLCHAIN_DIR/clang-repo/clang-r536225
export ANDROID_KERNEL_RUST=$TOOLCHAIN_DIR/rust-repo/linux-x86/1.82.0.p2
export LIBCLANG_PATH="$ANDROID_KERNEL_CLANG/lib"
export PATH="$TOOLCHAIN_DIR/bin:$ANDROID_KERNEL_RUST/bin:$ANDROID_KERNEL_CLANG/bin:$HOME/.cargo/bin:$PATH"
export LOCALVERSION=
```

其中 `$TOOLCHAIN_DIR/bin/pahole` 是包装脚本，设置 `LD_LIBRARY_PATH=$TOOLCHAIN_DIR/lib` 后执行 AOSP 预编译 pahole。

Ubuntu 22.04 apt 源已切换到中科大镜像；基础依赖包括 `build-essential bc bison flex libssl-dev libelf-dev libncurses-dev cpio rsync kmod dwarves device-tree-compiler zstd lz4 xz-utils python3 python3-pip unzip zip file curl wget git openssl time libxml2-utils`。注意 `dwarves` 自带的 `pahole` 在本内核上会生成 0 字节 `.BTF`，必须用上面包装脚本覆盖。

---

## 3. 内核源码修改清单

改动位于内核源码分支 `droidspaces-ksunext`。

### 3.1 Droidspaces 官方 6.12 kABI 补丁

来源：`Droidspaces-OSS/Documentation/resources/kernel-patches/GKI/kernel-6.12/001.GKI-6.12-or-above-fix_sysvipc_kabi.patch`

修改文件：`include/linux/sched.h`

作用：把 `sysv_sem` / `sysv_shm` 从原位置移入 `task_struct` 前面的 padding 空位（`__kabi_ignored_0/1` union），保持布局偏移不变；没有该补丁直接开启 `CONFIG_SYSVIPC` 会改变 task_struct 偏移，导致原厂 vendor 模块 CRC 不匹配而 bootloop。

### 3.2 NTsync 完整驱动

原树中的 `drivers/misc/ntsync.c` 只有 247 行且只支持 sem，`drivers/misc/Kconfig` 里 `NTSYNC` 还带 `depends on BROKEN`。

处理：

1. 用 `Droidspaces_Kernel_patch/NTsync/ntsync_base.patch` 中的完整版替换：
   - `drivers/misc/ntsync.c`（1272 行，支持 sem/mutex/event）
   - `include/uapi/linux/ntsync.h`
2. 删除 `drivers/misc/Kconfig` 中 `NTSYNC` 下的 `depends on BROKEN`
3. `gki_defconfig` 增加 `CONFIG_NTSYNC=y`

验证：运行后 `/dev/ntsync` 存在。

### 3.3 KernelSU Next v3.4.2 内置

来源：https://github.com/KernelSU-Next/KernelSU-Next 标签 `v3.4.2`（提交 `4c706b5938665866ebe16944a481a7b91e3396af`）

处理方式（等价于其 `kernel/setup.sh`）：

```sh
# 在内核源码根目录
git clone --branch v3.4.2 --single-branch \
  https://gh-proxy.com/https://github.com/KernelSU-Next/KernelSU-Next.git KernelSU-Next

ln -sfn ../KernelSU-Next/kernel drivers/kernelsu
printf '\nobj-$(CONFIG_KSU) += kernelsu/\n' >> drivers/Makefile
```

`drivers/Kconfig` 的 `endmenu` 前增加：

```kconfig
source "drivers/kernelsu/Kconfig"
```

`arch/arm64/configs/gki_defconfig` 增加 `CONFIG_KSU=y`（依赖 `CONFIG_KPROBES=y`、`CONFIG_EXT4_FS=y`，GKI 已满足）。

当前仓库使用 KernelSU Next dev `32cfed953a`（`v3.4.2-413-g32cfed95`，3768 个提交），版本号为 `30000 + 3768 = 33768`，tag `v3.4.2`，UAPI `7`。由于仓库内 `KernelSU-Next/` 不包含嵌套 `.git`，已在 `KernelSU-Next/kernel/Kbuild` 中固定 `KSU_VERSION_FALLBACK := 33768` 与 `KSU_VERSION_TAG_FALLBACK := v3.4.2`，避免回落到 `1`。管理器必须使用同版本 dev 构建（dev 32cfed953a，版本号 33768，UAPI 7；从上游 KernelSU Next CI 或源码自行构建，本仓库不再分发管理器 APK）；官方 v3.4.2 稳定版管理器 UAPI 为 5，会报管理器版本过低且 `ksud` 拒绝安装模块。

### 3.4 精确对齐内核版本串（重要）

直接 `make` 默认生成 `6.12.81-4k-gf4c1a...-dirty`，与原机 `6.12.81-android16-6-gf4c1a270b7b0-4k` 不一致，会导致：

- 原厂 vendor 模块 vermagic 校验失败
- KernelSU / SUSFS 对 KMI 识别异常

因此修改 `arch/arm64/configs/gki_defconfig`：

```make
CONFIG_LOCALVERSION="-android16-6-gf4c1a270b7b0-4k"
# CONFIG_LOCALVERSION_AUTO is not set
```

并在所有 `make` 调用环境中设置 `LOCALVERSION=`（空字符串）以抑制 `scripts/setlocalversion` 追加 `+`/git hash：

```sh
export LOCALVERSION=
```

生成结果必须为：

```text
6.12.81-android16-6-gf4c1a270b7b0-4k
```

### 3.5 gki_defconfig 配置项

在 `arch/arm64/configs/gki_defconfig` 中加入/修改：

```make
# Droidspaces / NTsync / KernelSU-Next support
CONFIG_SYSVIPC=y
CONFIG_POSIX_MQUEUE=y
CONFIG_IPC_NS=y
CONFIG_PID_NS=y
CONFIG_DEVTMPFS=y
CONFIG_NETFILTER_XT_MATCH_ADDRTYPE=y
CONFIG_USER_NS=y
CONFIG_IP6_NF_NAT=y
CONFIG_IP6_NF_TARGET_MASQUERADE=y
CONFIG_MACVLAN=y
CONFIG_NETFILTER_XT_MATCH_RECENT=y
CONFIG_IP_SET=y
CONFIG_IP_SET_HASH_IP=y
CONFIG_IP_SET_HASH_NET=y
CONFIG_NETFILTER_XT_SET=y
CONFIG_TMPFS_POSIX_ACL=y
CONFIG_TMPFS_XATTR=y
CONFIG_NTSYNC=y
CONFIG_KSU=y
```

原配置已有且保持开启：`NAMESPACES`、`UTS_NS`、`SECCOMP`、`SECCOMP_FILTER`、`CGROUPS`、`CGROUP_SCHED`、`FAIR_GROUP_SCHED`、`CGROUP_FREEZER`、`CGROUP_NET_PRIO`、`MEMCG`、`CFS_BANDWIDTH`、`CPUSETS`、`CPUSETS_V1`、`CGROUP_CPUACCT`、`OVERLAY_FS`、`BLK_DEV_LOOP`、`EXT4_FS`、`FUSE_FS`、`TUN`、`NET_NS`、`VETH`、`BRIDGE`、网络过滤/NAT/IPv6 基础、`IP_NF_TARGET_REJECT`、`IP6_NF_TARGET_REJECT`、`NETFILTER_XT_TARGET_LOG`、`WIREGUARD=y`、`KVM=y`、`VIRTUALIZATION=y`、`VFIO=y` 等。

有意未开启（避免破坏 GKI kABI 或超出安全范围）：

- `CONFIG_CGROUP_PIDS`：官方文档明确会破坏调度/cgroup 结构 kABI；未全量重编并同时刷所有 vendor 模块分区前不要开启。`--pids-limit` 不可用。
- `CONFIG_NF_TABLES`、`CONFIG_BRIDGE_NETFILTER`、`CONFIG_CGROUP_DEVICE` 等：可能改变 `struct net`/cgroup 结构，未在官方 GKI ABI-safe 列表内。
- `CONFIG_VHOST_NET`：当前未开启；依赖 `VHOST=y`、`TUN=y` 已满足，可按需增加 `CONFIG_VHOST_NET=y` 或 `=m`。
- `CONFIG_MEMCG_SWAP` 在 6.12 树中不是独立配置符号；`CONFIG_MEMCG=y`、`CONFIG_SWAP=y` 已存在。

Droidspaces 检测结果说明：`--cpus`（CFS_BANDWIDTH）和 `--cpuset-cpus`（CPUSETS/CPUSETS_V1）具备；`--pids-limit` 因 `CGROUP_PIDS` 关闭不可用。

---

## 4. 编译命令与注意事项

### 4.1 关键编译参数

**必须**带：

```sh
KBUILD_GENDWARFKSYMS_STABLE=1
LOCALVERSION=
```

原因：

- 6.12 Android 使用 `gendwarfksyms` 做模块版本 CRC；只有 `KBUILD_GENDWARFKSYMS_STABLE=1` 时才会识别 `__kabi_ignored_*` 占位字段，保证 Droidspaces 的 `include/linux/sched.h` 补丁不改变导出符号 CRC。不带该参数会导致大量导出符号 CRC 改变，原厂模块加载失败。
- `LOCALVERSION=` 避免 `setlocalversion` 在固定版本串后追加 `+`。

### 4.2 干净编译

```sh
source $BUILD_ROOT/kernel-env.sh
export LOCALVERSION=
cd $KERNEL_SRC
rm -rf $KERNEL_OUT
mkdir -p $KERNEL_OUT
make ARCH=arm64 LLVM=1 LOCALVERSION= O=$KERNEL_OUT gki_defconfig
make -j8 ARCH=arm64 LLVM=1 KBUILD_GENDWARFKSYMS_STABLE=1 LOCALVERSION= \
     O=$KERNEL_OUT Image
```

- 本机编译耗时约：干净 688–718 秒（约 11–12 分钟）；改配置/版本串后的增量编译约 77 秒。
- 输出：`$KERNEL_OUT/arch/arm64/boot/Image`（约 42 MB）和 `vmlinux`（约 213 MB）。
- 仅编 `Image`，没有编全部 `=m` 模块。

### 4.3 固定构建脚本（WSL）

长时间编译建议使用 `tmux`/`screen`/`systemd-run` 后台运行，避免 SSH 断开。

---

## 5. kABI 兼容性验证方法

不能直接和旧的非 stable 构建比较 CRC；需要同参数构建原始基线：

```sh
# 从原始提交创建 worktree
cd $KERNEL_SRC
git worktree add --detach $STOCK_BASE f4c1a270b7b0f9ecd80ce9585d2e12ab77fa2b52
cd $STOCK_BASE
make ARCH=arm64 LLVM=1 KBUILD_GENDWARFKSYMS_STABLE=1 LOCALVERSION= \
     O=$STOCK_OUT gki_defconfig
make -j8 ARCH=arm64 LLVM=1 KBUILD_GENDWARFKSYMS_STABLE=1 LOCALVERSION= \
     O=$STOCK_OUT Image
```

两侧 `vmlinux.symvers` 对比脚本：

```python
def load(p):
    d = {}
    for line in open(p):
        parts = line.split()
        if len(parts) >= 2:
            d[parts[1]] = parts[0]
    return d

stock = load('$STOCK_OUT/vmlinux.symvers')
new = load('$KERNEL_OUT/vmlinux.symvers')
common = set(stock) & set(new)
changed = [k for k in common if stock[k] != new[k]]
is_rust = lambda x: x.startswith('_RN') or x.startswith('_ZN') or x == 'RUST_BINDER_LAYOUT'
c_changed = [k for k in changed if not is_rust(k)]
print('C exported CRC changed:', len(c_changed), c_changed[:50])
```

本项目实测结果：

- **原有 C 导出符号 CRC 变化：0**
- 新增 42 个 C 导出符号（来自 `ip_set`、`macvlan`、`user_ns` 等新开启功能）
- Rust bindings 因启用 SYSVIPC 等重新生成：45 个 Rust 符号 CRC 变化，约 1140 个新增 / 1094 个移除 Rust 符号（原厂 vendor 模块为 C 模块，不受影响）

此外验证：

- 生成镜像字符串精确为 `Linux version 6.12.81-android16-6-gf4c1a270b7b0-4k`
- 刷机后 `dmesg` 无 `disagrees about version` / `version magic` / `Unknown symbol` 报错
- `/dev/ntsync` 存在，SUSFS guard LKM 可加载

---

## 6. SUSFS 集成（LKM 方式）

当前 KernelSU Next v3.4.2 的默认 SUSFS 方案是独立可加载模块 `susfs_guard_lkm.ko`，不修改内核核心源码 → 对 kABI 最安全。

源码位置：`KernelSU-Next/kernel/susfs/`

构建方法（模块目录需放在内核源码树外部，避免 kbuild 路径规则问题）：

```sh
source $BUILD_ROOT/kernel-env.sh
export LOCALVERSION=
rm -rf $SUSFS_MOD_DIR
cp -a $KERNEL_SRC/KernelSU-Next/kernel/susfs $SUSFS_MOD_DIR

# 准备外部模块构建环境
make -C $KERNEL_SRC ARCH=arm64 LLVM=1 \
     KBUILD_GENDWARFKSYMS_STABLE=1 LOCALVERSION= O=$KERNEL_OUT modules_prepare
cp $KERNEL_OUT/vmlinux.symvers $KERNEL_OUT/Module.symvers

# 构建模块：SUSFS 依赖 KernelSU 的 ksud insmod 在加载时重写未导出符号，
# 因此需要 KBUILD_MODPOST_WARN=1 忽略 modpost 的未解析符号警告
make -C $KERNEL_OUT M=$SUSFS_MOD_DIR ARCH=arm64 CC=clang LLVM=1 LLVM_IAS=1 \
     KBUILD_GENDWARFKSYMS_STABLE=1 KBUILD_MODPOST_WARN=1 modules -j4

cp $SUSFS_MOD_DIR/susfs_guard_lkm.ko $RELEASE_DIR/android16-6.12_susfs_guard_lkm.ko
$TOOLCHAIN_DIR/clang-repo/clang-r536225/bin/llvm-strip -d \
     $RELEASE_DIR/android16-6.12_susfs_guard_lkm.ko
```

产物 vermagic 应精确为 `6.12.81-android16-6-gf4c1a270b7b0-4k SMP preempt mod_unload modversions aarch64`。

刷机后加载（**必须用 KernelSU Next 的 `ksud insmod`**，它会解析未导出符号；普通 `insmod` 会失败/崩溃）：

```sh
su -c '/data/adb/ksud insmod /data/local/tmp/android16-6.12_susfs_guard_lkm.ko'
su -c '/data/adb/ksud susfs support'   # Supported
su -c '/data/adb/ksud susfs version'   # v2.3.0 / GKI
su -c '/data/adb/ksud susfs features'
```

实测已启用功能：`SUS_PATH`、`SUS_MOUNT`、`SUS_KSTAT`、`SPOOF_UNAME`、`ENABLE_LOG`、`HIDE_KSU_SUSFS_SYMBOLS`、`SPOOF_CMDLINE_OR_BOOTCONFIG`、`OPEN_REDIRECT`、`SUS_MAP`。

注意：

- SUSFS guard LKM 默认不会出现在 `/proc/modules`（会自隐藏），用 `/sys/module/susfs_guard_lkm` 或 `ksud susfs` 检查。
- 重启后模块丢失，需要重新 `ksud insmod` 或配置 KernelSU Next 自动加载（管理器内置资产可能与本机自定义内核的模块不同，建议手动加载脚本/服务）。
- Droidspaces 官方不支持 SUSFS；如果同时使用，必须在 SUSFS 设置里关闭隐藏 sus mounts 相关选项，否则容器可能无法启动。

---

## 7. 打包 boot 镜像与刷机

### 7.1 分区确认（实测）

设备当前槽位 `_b`（A/B 分区）：

- `boot_b`：100,663,296 字节（96 MiB），存放内核 `Image`
- `init_boot_b`：8,388,608 字节（8 MiB），只存 ramdisk；原 KSU Next LKM 补丁注入了这里
- `vendor_boot_b`：96 MiB

原 `boot_b` 解包信息：`header_version=4`、`os_version=17.0.0`、`os_patch_level=2026-11`、`ramdisk_size=0`、`cmdline` 为空、无 boot signature，`kernel_size=42,646,016`，内含原版版本字符串。

**新的 `Image` 必须放入 `boot_b`，不能放 `init_boot_b`**（分区大小不足，且 init_boot 只放 ramdisk）。

### 7.2 备份当前分区

```sh
su -c 'dd if=/dev/block/by-name/boot_b of=$BACKUP_DIR/boot_b-current.img bs=4M'
su -c 'dd if=/dev/block/by-name/init_boot_b of=$BACKUP_DIR/init_boot_b-current.img bs=4M'
```

建议将备份保存到安全位置（例如 `$BACKUP_DIR/`），不要随源码提交。

### 7.3 重打包 `boot.img`

使用 AOSP `mkbootimg`/`unpack_bootimg`（参考目录 `$REF_DIR/mkbootimg`）：

```sh
# 解包原 boot_b 并还原参数
python3 $REF_DIR/mkbootimg/unpack_bootimg.py \
  --boot_img $BACKUP_DIR/boot_b-current.img \
  --out "$WORK_DIR/unpacked" --format mkbootimg

# 用新 Image 重打包
python3 $REF_DIR/mkbootimg/mkbootimg.py \
  --header_version 4 \
  --os_version 17.0.0 \
  --os_patch_level 2026-11 \
  --kernel $RELEASE_DIR/Image \
  --ramdisk "$WORK_DIR/unpacked/ramdisk" \
  --cmdline '' \
  --output $RELEASE_DIR/boot.img
```

校验：对新 boot.img 再执行 `unpack_bootimg.py`，确认 `kernel_size`、`os_version`、`os_patch_level` 正确，且解包出的 kernel 与 `Image` 的 SHA256 一致。

实测产物 SHA256：

```text
Image                            c52a3c54e0b153cd6412efc59904f83e3eaf8374708c87f29e3175d2457975bf
android16-6.12_susfs_guard_lkm.ko c515ce604845c3649e767124dbc93c7cdf8d8833d62e34c9fd3d0f2666c04c91
boot.img                         33bab01d981fa03434b1a084eeb499b1e55068de61762f110e19039d7a334dbd
```

### 7.4 刷入与 init_boot 说明

```sh
fastboot flash boot boot.img
# 或明确：fastboot flash boot_b boot.img
```

注意：

- 新 Image 已内置 KernelSU Next；当前设备 `init_boot_b` 可能仍带有原 KernelSU Next LKM 补丁。刷入后若出现冲突/异常，应恢复未打补丁的原版 `init_boot_b`（可从 crDroid ROM 提取，或通过 KernelSU Next 管理器卸载/恢复功能）。
- 刷机前务必确认 bootloader 实际解锁状态，并保留原 `boot_b`/`init_boot_b` 备份。
- 实测刷入本 `boot.img` 后设备正常启动；`/proc/modules` 中不再加载外部 `kernelsu` LKM，root 由内置 KSU 提供，原厂 vendor 模块正常加载。

---

## 8. Droidspaces 部署与使用

1. 下载最新 APK（本次使用 v7.5.0）：
   `https://github.com/ravindu644/Droidspaces-OSS/releases`
   本机已放到：`Droidspaces-universal-v7.5.0.apk`
2. 安装后在 KernelSU Next 管理器里给 Droidspaces 授予 root 权限。
3. 打开 App → Get Started → Check Root Access。
4. App 会自动安装：
   - 后端二进制：`/data/local/Droidspaces/bin/droidspaces`
   - 启动模块：`/data/adb/modules/droidspaces`（由 KernelSU Next 开机加载，用于启动 daemon 和容器）
   - 不需要手动找 Droidspaces 专用 KSU 模块。
5. 按提示重启一次，使 SELinux 规则生效。
6. 在 App 的 Settings → Requirements → Check Requirements 查看内核能力；正常情况下 MUST/RECOMMENDED 应全部通过。
7. 创建容器建议使用 **Sparse Image**（ext4 镜像文件），在 crDroid 的 f2fs `/data` 上比目录模式可靠。

如果同时加载了 SUSFS，关闭其隐藏 sus mounts 相关功能，否则 Droidspaces 容器可能无法启动。

---

## 9. 已验证的功能清单

- Droidspaces 内核配置：IPC/PID namespace、SYSVIPC、POSIX_MQUEUE、DEVTMPFS、USER_NS、MACVLAN、IPv6 NAT、ipset、tmpfs ACL/xattr、netfilter/Ufw/Fail2ban 相关扩展
- NTsync 完整驱动：`/dev/ntsync` 可用
- KernelSU Next dev（版本号 33768，UAPI 7）内置：root 正常，需搭配同版本 dev 管理器
- SUSFS guard LKM v2.3.0 GKI：`ksud susfs support` 返回 Supported，特性列表如上
- KVM：`CONFIG_KVM=y` / `VIRTUALIZATION=y` 已编入；实机 `/dev/kvm` 是否生成取决于平台 EL2/pKVM/Gunyah 配置（本机 `/sys/module/kvm` 存在但 `/dev/kvm` 未生成）
- WireGuard：`CONFIG_WIREGUARD=y` 已内置
- TUN/FUSE/OverlayFS/loop/ext4：已内置

---

## 10. 已知限制与后续可做项

- 仅编译了 `Image` 和 SUSFS LKM；GKI 配置里的其他 `=m` 模块未单独构建。
- 未开启 `CGROUP_PIDS`，因此 Droidspaces 的 `--pids-limit` 不可用；`--cpus`、`--cpuset-cpus` 可用。
- 未开启 `NF_TABLES` / `BRIDGE_NETFILTER` / `CGROUP_DEVICE`，如确实需要请在评估 kABI 后单独开启并重新做 CRC 验证。
- 如需 KVM 虚拟机网络加速，可增加 `CONFIG_VHOST_NET=y`（或 `=m`），并重新验证导出符号 CRC（预期为自包含驱动）。
- 若修改了正式导出的 C 函数/结构体，必须重新跑 kABI CRC 对比；如需开启破坏 kABI 的选项（如 `CGROUP_PIDS`），必须把设备上所有 vendor 模块从同源重编并同时刷 `boot`、`vendor_boot`、`vendor_dlkm`、`system_dlkm`。
- 本流程基于 GKI 公共内核树 + crDroid 13.1 现有 vendor 模块；不同 OnePlus 固件版本/槽位/内核标签需重新核对版本串和分区镜像。
