# Lenovo-YZGD19-bootloader
# Lenovo YZGD19 解锁 Bootloader + GSI 刷机完整复盘

> 设备：Lenovo YZGD19（`YZGD19_PRC`，学习平板/ZUI）
> 目标：解锁 bootloader，刷入原生 Android，最终获得可用的 Google 服务
> 主机：macOS；所有备份在 `~/yzgd19_backup/`
> 最终系统：**LineageOS 21 GApps（Android 14，arm64_bgN）** + Lawnchair 15 + Lawnicons + 全面屏手势
> 结论：已解锁；官方 GMS GSI 在这台设备上 bootloop，不可用；AOSP GSI 可启动，LineageOS 21 GApps 可启动并已作为最终系统。

---

## 0. 最终结论（TL;DR）

1. **官方解锁不可用**：联想学习机系统没有开发者选项/USB 调试/OEM 解锁开关，官方解锁申请也没有回应。最终通过**修改 LK（bootloader）**完成解锁。
2. **解锁的关键**：LK 里有联想解锁流程（`lenovolock` / SN 镜像校验 / 解锁提示）。打三个补丁并重签 LK，再用 DA 的 `CMD:WRITE-PARTITION` 写入 `lk_a`，最后执行 `fastboot flash unlock`，设备变为 `unlocked: yes`、`unlock_ability: true`。
3. **DA 原始写入 `lk_a` 会被拒绝**：DA 安全策略表只列出了 `lk`，没有 `lk_a`/`lk_b`；改用 `CMD:WRITE-PARTITION`（按分区名）并处理 `FILE-SYS-OPERATION EXISTS → ack_value(1) → CMD:DOWNLOAD-FILE` 握手后成功。
4. **AOSP GSI 可行**：官方 Android 14 AOSP GSI（`aosp_arm64`，UP1A.231005.007）刷入 `system` + GSI 主 `vbmeta` 后正常启动；硬件（Wi-Fi、触摸、显示、摄像头、传感器、音频、蓝牙）都可用，但没有 GMS。
5. **官方 Google GMS GSI 不可行**：`gsi_gms_arm64`（UP1A.231005.007）刷入后反复 bootloop，屏幕显示解锁橙色警告 "OS not being verified or not custom OS"。发现 GMS system 的 AVB footer 签名 key 与 AOSP system 不同；尝试把 GMS system 自带的 vbmeta（flags=0x2）刷成主 vbmeta，仍 bootloop。最终结论：**官方 GMS GSI 在这台非 GMS 认证的联想学习机上不兼容，未完全定位到单一原因；不要继续在这条路上耗时间。**
6. **LineageOS 21 GApps 可行**：Andy Yan 的 `lineage-21.0-...-arm64_bgN-signed`（Android 14，带 GApps）刷入后正常启动，Play Store/GMS/Google 应用都在，成为最终系统。
7. **当前状态**：LineageOS 21 GApps；AOSP 主 `vbmeta`（flags=0x2）；原厂 `vendor`/`product`/`system_ext` 和 stock `boot`/`init_boot` 未动；bootloader 解锁；LK 为打过补丁的 `lk_a_unlock_auto.bin`；原厂 `super` 9GB 已完整备份。
8. **不要重新锁 bootloader**；不要刷 TB375FC 的 ROM；Google 服务需要能访问 Google 的网络（VPN/代理）；Play Integrity 在解锁状态下不会通过。

---

## 1. 设备/平台底层画像

### 1.1 设备与固件

| 项目 | 值 |
|---|---|
| 型号/产品 | Lenovo YZGD19 / `YZGD19_PRC` |
| 软件版本 | `YZGD19_S0000009_261126_JFY` |
| 系统 Build | `Lenovo/YZGD19_PRC/YZGD19:14/UP1A.231005.007/chijiang1_ZUI_16.0.361_261126_PRC:user/release-keys` |
| Android | 14（API 34） |
| 内核 | `6.1.112-android14-11-g7b2b6c0f358a-ab12670093` |
| SoC | MediaTek MT6897（Dimensity 8300 Ultra）；HW code `0x1203` |
| 平台代号 | `chijiang1`（Build 中可见） |
| Bootloader 版本 | `P98300GA1_dde43158229_202611252101` |
| 序列号 | `HA2BP444`（备份文件 `sn_HA2BP444_old.img` 也以此命名） |
| 官方固件 | **未找到**；公网 ROM 库/联想 API 查不到 YZGD19（MTM `ZAFE0000CN`） |
| 官方解锁 | 申请后无回应；系统无开发者选项/USB 调试/OEM 解锁开关 |

> 关键点：这是一台**定制学习平板**，不是 TB375FC（小新 Pad Pro 12.7 2025），也不是 TB335FC。它和 TB375FC 共用 MT6897 平台，但内核、显示/触控/音频/传感器/基带等硬件和分区布局都不同。

### 1.2 分区、A/B 与动态分区

`fastboot getvar` 确认：

```
product: YZGD19
version-os: 14
version-vndk: 34
current-slot: a
slot-count: 2
super-partition-name: super
is-userspace: yes / no（fastbootd / bootloader）
```

物理分区（GPT 里可见）：

| 分区 | 大小/说明 |
|---|---|
| `super` | 9 GB（`0x240000000`），偏移 `0x6c800000`；内含动态逻辑分区 |
| `system_a` / `system_b` | 原厂 `system_a` 约 2.98 GB（`0xB1DB3000`） |
| `vendor_a` | 约 1.17 GB |
| `product_a` | 约 1.11 GB |
| `system_ext_a` | 约 366 MB |
| `system_dlkm_a` / `vendor_dlkm_a` / `odm_dlkm_a` | 小分区 |
| `system_a-cow` 等 | **Virtual A/B 的 COW 分区** |
| `boot_a/b` | 64 MB |
| `vendor_boot_a/b` | 64 MB |
| `init_boot_a/b` | 8 MB |
| `vbmeta_a/b` | 8 MB（物理分区，带槽位） |
| `vbmeta_system_a/b` | 8 MB |
| `vbmeta_vendor_a/b` | 8 MB |
| `userdata` | `0x38D87F8000`，约 227 GB |
| `sdc` | 256 GB 存储 |
| `frp` | 偏移 `0x8508000`，1 MB |
| `vbmeta_a` | 偏移 `0x12e08000`，8 MB |

`super` 是 **Virtual A/B**，有 `system_a-cow`、`product_a-cow` 等 COW 分区；`snapshot-update-status: none`。

- 动态分区逻辑分区：`system_a`、`vendor_a`、`product_a`、`system_ext_a`、三个 dlkm 分区和 COW 分区。
- `system` 是 **logical partition**；`vbmeta` 是 **physical partition**。
- `fastboot getvar all` 的 `partition-size:*_a-cow` 证明是 VAB。
- 当前是 **slot a**。

### 1.3 启动链与 AVB

- Bootloader 是 MTK **LK**（Lenovo 定制），支持 fastboot；此外还有 **fastbootd**（userspace fastboot）。
- `fastboot flash system`（动态分区）必须在 **fastbootd**（`is-userspace: yes`）执行。
- `vbmeta` 是物理分区，需要在 **bootloader fastboot**（`is-userspace: no`）执行；bootloader 中 `has-slot:vbmeta: yes`，`fastboot flash vbmeta` 实际写入 `vbmeta_a`。
- 机器是 **A/B**；但只操作了 slot a，slot b 未动。
- **AVB**：主 `vbmeta` 有 chain descriptor（tag 4）和 flags；AOSP/GMS 的主 `vbmeta.img` **完全相同**（4096 字节，flags `0x2`，sha256 `b3281c527ecf2a6a743b37f5b9e118f492d2038e0a82e6777d292d1c5b42601a`）。
- AOSP/GMS/LineageOS 的 system 内嵌 AVB footer 签名 key 不同（见 §2.7）。
- 解锁后 `ro.boot.verifiedbootstate=orange`、`ro.boot.flash.locked=0`；解锁的橙色警告 "OS not being verified or not custom OS" 会在每次启动出现，**不是**一定代表启动失败。
- 使用 AOSP 主 vbmeta 的 `flags=0x2` 可以启动 AOSP GSI 和 LineageOS 21 GApps；官方 GMS GSI 不行（见 §2.7）。

### 1.4 关键安全机制：LK、DA、SEJ、解锁链

这是本设备最特别、最容易踩坑的部分。

#### DA（Download Agent）

- 平台：MediaTek MT6897，**DA XML/V6**（`damode=6`），BROM/preloader/DA stage2。
- 使用的 DA：`DA_BR.bin`（1,204,700 字节），`da.auth`（2,272 字节，"MMM" FILE_INFO/MTK auth）；preloader `preloader_P98300DA2.bin`（来自 TB375FC 同平台包）。
- 目标配置：**BROM `0xe5`**（SBC/DAA/root cert/mem auth），**preloader `0x5`**。
- 设备使用 **DAA/SBC/SLA**、**HUK/HUID/SEJ/HACC** 硬件加密、`seccfg SECCFG_V4`、`lenovolock`。
- **DA 安全策略表**：位于 VA `0x400662A8`，每项 0x40 字节；名称在 +0x8/+0x10/+0x18/+0x20；四个状态策略字节在 +0x28..+0x2b（状态由 sboot_state/lock_state 决定）；bit0=`dl_forbidden`、bit1=`img_auth_required`、bit2=`hash_binding`。
- 策略表里只有 `lk` 条目，**没有 `lk_a`/`lk_b`**；这就是 raw `WRITE-FLASH` 写 `lk_a` 被拒的原因。
- 相关分析记录在 `~/tb335fc-unlock/docs/da-reverse-engineering-retrospective.md`（**注意：那份文档主要是 TB335FC/MT6835 的研究，YZGD19 只是复用其 DA 安全策略分析方法**）。

#### 联想的 LK 解锁流程（逆向地址）

- 解锁提示：`0xb158`，检查全局 `0x105634`（RAM 里的状态），做按键检查（`0x2f0ac`），分支 `0xb2ac`。
- 解锁流程：`0xb2ac` → `0xb000`（`unlock_ability` 返回 true）、`0x2f550`、`0xafc4`、`0xb694`（wipe 用户数据）、`0x2f508`（设置 lock state）、`0x2f50c`、`0xb0b0`。
- SN 镜像校验：`0xa428`；magic `1a2blenovo3c4d5e`；字段 +0x10=0、+0x14=1、+0x20=1；64 字节 bootloader SN hash 在 +0x24..+0x63；signature 在 +0x64；成功会写全局状态并返回 0。
- 解锁 SN 镜像：`~/sn_HA2BP444_old.img`（5386 字节，旧格式联想 SN 镜像）。原版会报 `Invalid unlock image header`；绕过校验后接受。

#### 实际使用过的 LK 补丁

文件 `~/yzgd19_backup/lk_a_unlock_auto.bin`（16 MB，当前 LK）包含：

| 地址 | 原逻辑 | 补丁 | 字节 |
|---|---|---|---|
| `0xb000` | `unlock_ability` 返回 0/读取全局 | `mov w8,#1; str w8,[x0]; ret` | `28008052080000b9c0035fd6` |
| `0xa438` | SN 镜像校验 | `b 0xa59c` | `59000014` |
| `0xb220` | 解锁按键确认 | 无条件跳 `0xb2ac` | `23000014` |

- 重签：`~/pwnage24mtk/sign_mtk_cert.py -w`，用 **CERT2 覆盖/A0 hash override** 绕过 MTK 镜像认证。
- 其它中间版本备查：`lk_a_patched_4m.bin`、`lk_a_patched_signed.bin`、`lk_a_validator_bypass.bin`。
- 原厂 LK：`lk_a.bin` / `lk_b.bin`（16 MB；原厂 `lk_a` 仅到 `0x334662` 有非零数据）。
- **注意：当前 LK 是打过补丁的版本，不是原厂 LK。** 原厂 LK 已备份。

#### DA 写入 LK 的问题与解决

现象：

- 用 DA raw `WRITE-FLASH` 向 `lk_a` / `lk_b` 写入时，DA 回复 `Security deny for [lk_a]`，最终 `CMD:END` 带 `Security deny`。
- 原因：DA 策略表只有 `lk`，没有 `lk_a`/`lk_b`；raw write 按存储分区名查策略，因此被拒。

解决：

1. 修改本地 mtkclient：
   - `~/.mtkclient/mtkclient/Library/DA/xmlflash/xml_cmd.py`：`cmd_write_partition` 从 `WRITE-FLASH` 改为 `WRITE-PARTITION`。
   - `xml_lib.py`：`writeflash(..., partitionname=None)`；按名字路径使用 `cmd_write_partition`。
   - `writeflash` 处理 `EXISTS`：`ack_value(1)`，然后处理 `CMD:DOWNLOAD-FILE`。
   - `mtk_daloader.py` / `mtk_da_handler.py`：通过环境变量 `MTK_BYNAME`（传 partitionname）和 `MTK_ALLINONE`（`SECURITY-SET-ALLINONE-SIGNATURE`）控制。
2. 使用 `CMD:WRITE-PARTITION`（按分区名），走 `FILE-SYS-OPERATION EXISTS → ack_value(1) → CMD:DOWNLOAD-FILE` 握手，写入 `lk_a` 成功。
3. 用这个办法把打补丁的 LK 写入 `lk_a`；重启后 `unlock_ability` 为 true，`fastboot flash lk`、`fastboot flash unlock` 才可用。

失败的替代尝试：

- 直接 patch DA 策略表（在 DA 里加上 `lk_a`/`lk_b` 名称并改指针）→ 上传 DA 时 `DeviceClass - USBError(5)` / `Cannot Reinit daconfig`；DA2 签名/完整性检查失败。产物 `DA_BR_patched.bin` 保留但不可用。
- `da peek` 访问 SEJ MMIO → DA 挂起。
- `seccfg unlock` → SEJ/HACC `CRYPTO_DEINIT_FAIL`。
- `SECURITY-SET-ALLINONE-SIGNATURE` + `da.auth` → 显示 "Successfully uploaded allinone signature"，但**没有**覆盖安全策略。
- `frp` 尾部写入 → 显示成功但会回退；preloader/LK 会恢复 tail。
- 结论：**DA/SEJ 路线走不通，最终靠 LK 打补丁 + `WRITE-PARTITION` 写 LK 解决。**

### 1.5 为什么不能刷 TB375FC 的 ROM/LineageOS 23.2

- TB375FC（联想小新 Pad Pro 12.7 2025）也是 MT6897，但：
  - TB375FC 内核 `6.1.138` / Android 15/16；YZGD19 内核 `6.1.112` / Android 14。
  - 屏幕、触控、音频、传感器、基带、分区布局不同。
  - TB375FC 的 LineageOS 23.2（Android 16）设备树只适用于 TB375FC。
- 直接刷 TB375FC 的 LineageOS/ROM **极大概率不能启动或大量硬件失效**；本设备没有专属的 LineageOS 设备树。
- 唯一可行的是**通用 GSI**：保留 stock `boot`/`vendor`/`product`/`system_ext`，只替换 `system`，使用 Android 14、VNDK 34 的 GSI。

---

## 2. 时间线与关键尝试

### 2.1 官方解锁不可用

- 学习机系统没有开发者选项、没有 USB 调试、没有 OEM 解锁开关。
- 官方解锁申请没有回应。
- 机器是 `ro.boot.flash.locked=1` 的锁定状态；只能走 LK 漏洞。
- 解锁会 wipe 用户数据（已接受）。

### 2.2 LK 分析与打补丁

- 逆向 LK（AArch64）得到解锁校验、提示、SN 镜像校验的地址（见 §1.4）。
- 用 Capstone/ADRP/ADD xref 分析；LK 字符串地址有段偏移（+0x200、-0xe00 等）。
- 原厂 LK 16 MB；`lk_a.bin` 备份。
- 先做 validator bypass（`0xa438`）→ `lk_a_validator_bypass.bin`。
- 再做 unlock_ability（`0xb000`）、auto-confirm（`0xb220`）→ `lk_a_unlock_auto.bin`。
- 重签 LK：CERT2 override，`sign_mtk_cert.py -w`。
- 中间失败：直接改 DA 策略表失败；改用 LK 方案。

### 2.3 用 DA 写 LK（关键一步）

- 设备进 BROM（音量上+音量下）。
- DA 用 `DA_BR.bin` + `da.auth` + `preloader_P98300DA2.bin`。
- raw `WRITE-FLASH` 到 `lk_a` → 被拒（见 §1.4）。
- 改 mtkclient 走 `CMD:WRITE-PARTITION`，写入 `lk_a` → 成功。
- 重启后进入 bootloader；此时 `unlock_ability=true`，后续 `fastboot flash` 可用。

### 2.4 解锁动作

1. `fastboot flash unlock sn_HA2BP444_old.img`：
   - 最初：`Invalid unlock image header`（validator 未过）。
   - validator bypass 后：`Writing 'unlock' OKAY`。
2. `fastboot oem unlock`：
   - 提示需要按键确认；没人按键时超时变 "No"，结果 `unlocked: no`。
   - 重启后 RAM 全局 `0x105634` 被清，出现 `ERROR: Sn Image Auth fail`。
   - 打 `0xb220` 自动确认（无条件跳 `0xb2ac`）后：
     `Start unlock flow` → `unlocked: yes`。
3. 结果：
   - `fastboot getvar unlocked` → `yes`
   - `flashing get_unlock_ability` → `true`
   - `seccfg` lock_state=3（解锁）持久化
   - 用户数据被 unlock 流程 wipe。
4. 解锁后 `fastboot flash lk`、`fastboot flash unlock` 都能用了（`unlock_ability=true`）。

### 2.5 备份

在 `~/yzgd19_backup/` 里有：

- 物理分区：`boot_a/b`（64 MB）、`init_boot_a/b`（8 MB）、`vbmeta_a/b`、`vbmeta_system_a/b`、`vbmeta_vendor_a/b`（各 8 MB）、`seccfg`（8 MB）、`frp`（1 MB）、`frp_unlock`、`frp_verify2/3`、`lenovolock`（512 KB）、`lenovoraw`（16 MB，全零/空）、`proinfo`、`nvram`、`persist`、`metadata`、`misc`、`para`、`sec1`、`dram_para`、`boot_para`。
- LK：`lk_a.bin`、`lk_b.bin`（原厂），以及多个补丁版本；最终补丁 `lk_a_unlock_auto.bin`。
- 解锁 SN：`sn_HA2BP444_old.img`。
- `super`：**9 GB 完整备份** `super_0.bin` ~ `super_8.bin`，合并为 `super.bin`；sha256 见 §7。
- GSI：`gsi_up1a/`（AOSP system+vbmeta）、`gsi_gms_up1a/`（GMS system+vbmeta）、`lineage-21.0-...img`（LineageOS GSI）。
- 其它：`gms_system_vbmeta_flags2.img`（GMS 尝试用的修改版 vbmeta）、`apks/`（Lawnchair、Lawnicons）、`dl_lineage21.sh`、`flash_system*.log`、截图。

`super` 备份细节：

- 用 DA 的 `multi "ro <offset> <length> <file>; ..."`，分 9 段，每段 1 GB（`0x40000000`），覆盖 `super` 的全部 9 GB。
- 校验过 LP metadata：在 `super_0.bin` 偏移 `0x1000` 处是 geometry magic，`0x3000` 是 header，`0x3168`/`0x3204` 能看到 `system_a`/`vendor_a` 名字；最后 1 GB 是全零。
- `super.bin` 合并后大小 9,663,676,416 字节。
- **恢复原厂系统只有这份 `super.bin` 可作为完整 stock system/vendor/product/system_ext 来源。**

### 2.6 第一次 GSI：AOSP Android 14（成功）

- 选用官方 **AOSP GSI**：`aosp_arm64`，Android 14，**UP1A.231005.007**（与 stock vendor 构建完全一致）。
- 文件：`aosp_arm64-exp-UP1A.231005.007-10754064-68dd726a.zip`（933,248,486 字节）；内容 `system.img`（2,051,186,688 字节，ext4）和 `vbmeta.img`（4096 字节，flags=0x2）。
- 下载源：`dl.google.com`（约 7 MB/s）；`googledownloads.cn` 没有这个 UP1A 文件（404），只有 UQ1A QPR1。
- 步骤：
  1. `adb reboot bootloader` → bootloader
  2. `fastboot reboot fastboot` → fastbootd
  3. `fastboot flash system gsi_up1a/system.img`
     - `Resizing 'system_a' OKAY`
     - 警告 `Invalid sparse file format at header magic` 但继续以 sparse 分块发送，最终 `Finished`
  4. `fastboot -w`（擦 userdata/metadata；cache 分区不存在，提示可忽略）
  5. `fastboot reboot bootloader` → 刷主 `vbmeta`（只刷 system 时主 vbmeta 还是原厂，所以需要换）
  6. `fastboot flash vbmeta gsi_up1a/vbmeta.img`（bootloader 中；此时 `has-slot:vbmeta: yes`，写入 `vbmeta_a`）
  7. `fastboot reboot`
- 结果：AOSP 启动成功。
  - `ro.build.fingerprint = Android/aosp_arm64/generic_arm64:14/UP1A.231005.007/10754064:user/release-keys`
  - `ro.product.system.brand=Android`，`ro.product.system.model=mainline`；`ro.product.model` 为 "AOSP on ARM64"
  - `ro.vndk.version=34`，`ro.treble.enabled=true`
  - `ro.boot.verifiedbootstate=orange`
  - 分辨率 1840×2944，密度 340
  - 硬件实测：Wi-Fi 扫描正常、触摸（NVT 触摸屏 + touch-pen）、2 个摄像头、17 个传感器、显示/音频/蓝牙正常
- 问题：没有 GMS/Play Store；主屏/桌面是 AOSP Launcher3；`ro.setupwizard.mode=DISABLED`、设备已 provisioned。

### 2.7 官方 GMS GSI（失败，重点教训）

- 文件：`gsi_gms_arm64-exp-UP1A.231005.007-10754064-77f9c9df.zip`（1,459,202,983 字节）；`system.img` **3,131,486,208 字节**（2.92 GB）；`vbmeta.img` 4096 字节。
- 步骤与 AOSP 相同：`fastboot flash system` → `fastboot -w` → bootloader `fastboot flash vbmeta` → reboot。
- 结果：**bootloop**。屏幕显示解锁橙色警告 "OS not being verified or not custom OS"，然后不断重启；USB 不枚举，无法 adb/fastboot。
- 分析：
  - AOSP 和 GMS 的 `vbmeta.img` **完全相同**（4096 字节，flags=0x2，sha 相同）。
  - system 内嵌 AVB footer 的签名 key 不同：
    - AOSP system：vbmeta 2432 字节，alg 2（RSA-4096），pk 1032，pk_sha `553567f1e900d7487b69b45c76f872c5`
    - GMS system：vbmeta 2432 字节，alg 2（RSA-4096），pk 1032，pk_sha `089d9abee285dcb7ad12315292e441f1`
    - LineageOS system：vbmeta 1728 字节，alg 1（RSA-2048），pk 520，pk_sha `630c4f67dc8128ebdcb67a5327c2500a`
  - 主 vbmeta 相同，所以 GMS system 的 key 与 AOSP 不同；这是可疑点。
  - 尝试 1：把 GMS system 自带的 AVB footer vbmeta 提取出来，改 flags 为 0x2，生成 `gms_system_vbmeta_flags2.img`（2432 字节），刷到主 `vbmeta`（`vbmeta_a`），再重启。
  - 结果 1：**仍然 bootloop**。
  - 注意：LineageOS 的 system 签名 key 也和 AOSP 不同（630c vs 5535），但是 LineageOS 用 AOSP 主 vbmeta 却能启动；所以单纯“system key 不同”不能完全解释 GMS 失败。GMS 的具体根因未完全证明；可能是 GMS 运行时/认证/非 GMS 设备兼容性问题。
- 恢复：刷回 AOSP `system` + AOSP 主 `vbmeta` + `-w`，AOSP 恢复启动。
- 结论：**官方 GMS GSI 不可用；不要再把时间花在它上面。** 想要的 Google 服务应改用 **LineageOS GApps GSI**（见 §2.8）。

### 2.8 LineageOS 21 GApps（成功，最终系统）

- 选型：Andy Yan 的 **LineageOS 21 GApps**，文件 `lineage-21.0-20261220-UNOFFICIAL-arm64_bgN-signed.img.gz`，Android 14、GApps、arm64、VNDK 34 兼容。
  - `ro.lineage.version = 21.0-20261220-UNOFFICIAL-arm64_bgN`
  - `ro.build.fingerprint = google/lineage_arm64_bgN/tdgsi_arm64_ab:14/UQ1A.240205.004/eng.crossg.20261220.105726:userdebug/release-keys`
  - system 内嵌 vbmeta：1728 字节，flags 0，RSA-2048，key `630c4f67...`。
- 下载：
  - SourceForge（`andyyan-gsi`）非常慢，单连接约 5 KB/s；换镜像也没明显改善。
  - 用 16 个连接分段下载（`dl_lineage21.sh`），总速度提升到约 200–750 KB/s；最终 1,435,057,560 字节 `.img.gz`，解压后 3,205,677,056 字节（约 3.0 GB）。
  - GitHub Releases（Ponces、crDroid、Evolution X）、F-Droid、APKMirror、APKPure 在当前网络都不可达（http=000）；IzzyOnDroid 可用（用于 Lawnchair/Lawnicons）。
  - 经验：**SourceForge 的慢是当前网络/线路问题，不是文件问题**；16 连接分段 + 耐心是可行的；其他 GSI 备选源基本被网络阻断。
- 刷入：
  1. `adb reboot bootloader` → `fastboot reboot fastboot` → fastbootd
  2. `fastboot flash system lineage-21.0-...img`（3.0 GB，system_a 从 1.91 GB 扩到 3.0 GB；`Resizing 'system_a' OKAY`；`Finished`）
  3. `fastboot -w`
  4. `fastboot reboot bootloader` → 刷 AOSP 主 `vbmeta`（与上一步相同；LineageOS system 的 key 虽然不同，但 AOSP 主 vbmeta 的 flags=0x2 下可启动）
  5. `fastboot reboot`
- 结果：**启动成功**。
  - LineageOS 21（Android 14，userdebug，GApps）
  - Play Store `com.android.vending`、GMS `com.google.android.gms`、GSF、Google SetupWizard、LineageOS 应用全部存在
  - 系统设置向导（LineageOS setup wizard），Wi-Fi 里能看到网络
  - `ro.product.system.brand=google`；`ro.setupwizard.mode=OPTIONAL`
  - AOSP/Lineage 的 stock `boot`/`vendor`/`product`/`system_ext` 仍保留；只替换了 `system`
- 问题：
  - Wi-Fi 图标显示 "!"，提示“已连接但无法访问互联网”。
  - 实际是 `PARTIAL_CONNECTIVITY`：`connectivitycheck.gstatic.com`（Google 联网校验）在中国网络不可达；实际 `ping 8.8.8.8`、`www.baidu.com` 都通，`www.google.com` 不通。
  - 解决：把系统的 captive portal/联网校验地址改为国内可达的 204 服务：
    - `captive_portal_http_url=http://connect.rom.miui.com/generate_204`
    - `captive_portal_https_url=http://connect.rom.miui.com/generate_204`
    - `captive_portal_use_https=0`
    - `captive_portal_mode=1`
    - 重新连 Wi-Fi 后 `dumpsys connectivity` 出现 `VALIDATED`，状态栏 "!" 消失。
  - 这**只修复“无互联网”误报**，不解决 Google 被墙：Play Store/GMS 仍需要一个能访问 Google 的网络（VPN/代理）。
- 最终系统选择：LineageOS 21 GApps 保留为日常使用（而不是 AOSP）。

### 2.9 桌面/手势/主题（Lawnchair 15 + Lawnicons）

- 默认桌面是 LineageOS Launcher3/Trebuchet；为了更多手势和 Pixel 风格，安装 **Lawnchair 15 Beta 3**。
  - 来源：**IzzyOnDroid**（`apt.izzysoft.de`）；F-Droid/APKMirror/APKPure/GitHub Releases 不可达。
  - `app.lawnchair_1500020300.apk`（17,314,003 字节）；`minSdk=26`、`targetSdk=35`、versionName `15.Beta 3`。
  - `adb install -r` 成功；`cmd package set-home-activity app.lawnchair/.LawnchairLauncher` 设为默认。
  - `Lawnchair` 设置入口：`app.lawnchair/com.android.launcher3.settings.SettingsActivity`；根设置也可通过 `app.lawnchair/.ui.preferences.PreferenceActivity`。
  - 设置分类：通用（颜色、图标包、通知圆点）、主屏幕（订阅源、网格、图标）、资讯一览、Dock 栏、应用抽屉、搜索栏、文件夹、手势、关于。
- 系统手势导航：
  - `settings put secure navigation_mode 2`；但仅改设置不够，需切换 overlay。
  - `cmd overlay enable-exclusive --category com.android.internal.systemui.navbar.gestural`；确认 `threebutton` 关闭、`gestural` 启用。
  - 结果：底部出现手势条；上滑=桌面、上滑停顿=最近任务、边缘=返回、顶部下滑=通知/快捷设置。
  - 注意：此操作不需要重启平板；只重启 Lawnchair（`am force-stop app.lawnchair` + 回桌面）即可让图标包生效。
- **Lawnicons** 图标包：
  - `app.lawnchair.lawnicons_27.apk`（18,700,742 字节），version `2.19.0`；IzzyOnDroid 下载很慢（约 15–20 KB/s，约 15 分钟）。
  - 安装成功，包名 `app.lawnchair.lawnicons`。
  - 应用：Lawnchair 设置 → 通用 → 图标包 → Lawnicons；Lawnchair 会自动重启桌面应用。
- 其它：
  - 用户 APK `tyty-3.12.1.apk`（33 MB）安装成功，包名 `com.wieifjyr.ty2`；与刷机无关，记录在此以免遗忘。
  - `Lawnchair` 的 At a Glance / 通知圆点 / 正在播放 需要通知使用权；弹窗选择“更改设置”开启，或在“资讯一览”关闭“正在播放”。
- **图标文字大小**：
  - Lawnchair 桌面标签字号不是独立设置，它由图标大小按比例决定（代码里是 `iconTextSizeFactor` / `iconTextSize`）；系统“字体大小”通常不会明显改变桌面标签。
  - 解决：
    - Lawnchair 设置 → 主屏幕 → 图标 → 图标大小（调大；标签一起变大）；或主屏幕 → 网格，减少列数（如 5→4）。
    - 系统设置 → 显示 → 显示大小（调大；整个界面、状态栏、图标、标签一起放大）。
  - 当前系统 `wm density` 显示 **Physical 340 / Override 272**（显示大小被调整过，界面放大约 25%），`font_scale=1.0`；这会让桌面标签变大。
  - 如果只想要“图标不变、只文字变大”，Lawnchair 做不到；需要换启动器（如 Nova 有单独标签字号）或接受整体放大。

---

## 3. 问题—尝试—结果对照表

| 问题 | 尝试/原因 | 结果 |
|---|---|---|
| 官方解锁无回应；无开发者选项/USB 调试/OEM 解锁 | 申请官方解锁、找系统开关 | 不可用；转 LK 漏洞 |
| DA raw 写 `lk_a` 被拒 | DA 回复 `Security deny for [lk_a]`；策略表只有 `lk`，没有 `lk_a`/`lk_b` | 失败 |
| 让 DA 允许 `lk_a` | patch DA 策略表（加名字/指针） | 上传 DA 报 `USBError(5)` / `Cannot Reinit daconfig`，失败 |
| 写 LK 的替代路径 | 用 `CMD:WRITE-PARTITION`（按分区名）+ `FILE-SYS-OPERATION EXISTS → ack_value(1) → CMD:DOWNLOAD-FILE` | 成功写入 `lk_a`，LK 可启动 |
| 解锁 SN 镜像报错 | `Invalid unlock image header`（validator 未过） | 打 `0xa438` 校验 bypass 后 `fastboot flash unlock` OKAY |
| `fastboot oem unlock` 后仍 `unlocked: no` | 没人按音量键，提示超时；重启后 RAM 全局 `0x105634` 被清，`Sn Image Auth fail` | 打 `0xb220` 自动确认；`Start unlock flow` → `unlocked: yes` |
| 解锁后 `unlock_ability` 为 false | 原厂 `unlock_ability` 读 frp/全局 | 打 `0xb000` 返回 true；之后 `fastboot flash lk`/`unlock` 可用 |
| `da peek` 访问 SEJ | 直接读 SEJ MMIO | DA 挂起 |
| `seccfg unlock` | DA/SEJ 路径 | `CRYPTO_DEINIT_FAIL` |
| `SECURITY-SET-ALLINONE-SIGNATURE` + `da.auth` | 以为能覆盖策略 | 接受但未覆盖策略 |
| `frp` 尾部写入 | 想改 unlock 标志 | 显示成功但 tail 被 preloader/LK 恢复 |
| 刷 AOSP GSI | `system` + AOSP 主 vbmeta + `-w` | **成功**；AOSP 14，无 GMS |
| 刷官方 GMS GSI | `gsi_gms_arm64` 原样刷 | **bootloop**（橙色警告反复） |
| GMS bootloop 的 AVB 排查 | 发现 GMS system 的 AVB footer key 与 AOSP 不同；主 vbmeta 相同 | 可疑但未证明根因 |
| 试图绕过 GMS AVB | 用 GMS system 自带 vbmeta，flags 改为 0x2，刷主 vbmeta | **仍 bootloop** |
| GMS GSI 的最终结论 | — | 官方 GMS GSI 在本机不兼容；改走 LineageOS GApps |
| SourceForge 下载极慢 | 单连接约 5 KB/s；换镜像；16 连接分段 | 约 200–750 KB/s；最终 1.43 GB 下载完成 |
| GitHub/F-Droid/APKMirror/APKPure | 想换 GSI/Launcher 来源 | 网络不可达（http=000） |
| LineageOS GApps | `lineage-21.0-...-arm64_bgN-signed.img` + AOSP 主 vbmeta + `-w` | **成功**；GMS/Play Store 可用 |
| Wi-Fi 显示 "!" / 无互联网 | 实际 `PARTIAL_CONNECTIVITY`；Google 校验被墙 | 改 captive portal 为国内 204 服务 → `VALIDATED` |
| Play Store 无法登录/访问 Google | 当前网络直连 Google 不通（ping google 超时） | 需要 VPN/代理；不是 Wi-Fi 故障 |
| 桌面标签很小 | Lawnchair 标签随图标大小；系统字体大小影响有限 | 调 Launcher 图标大小 + 系统显示大小；当前 density override 272 |
| 3 键导航想改手势 | `navigation_mode=2` 后仍显示 3 键 | 切换 `gestural` overlay；手势条出现 |
| Lawnchair 图标包选不到 | 先装 Lawnicons；Lawnchair 需重启桌面识别 | 装 `app.lawnchair.lawnicons`；重启 Lawnchair 后可选 |
| 官方的 GMS/GSI 与 LineageOS 比较 | 官方 GMS 不能启动；LineageOS GApps 能启动 | 最终选 LineageOS GApps |

---

## 4. 最终状态

| 项目 | 结果 |
|---|---|
| Bootloader | `unlocked: yes`；`unlock_ability: true`；`ro.boot.flash.locked=0` |
| `verifiedbootstate` | `orange`（解锁，每次启动有橙色警告） |
| LK | 打过补丁的 `lk_a_unlock_auto.bin`；原厂 LK 仍在备份中 |
| 系统 | **LineageOS 21 GApps**（`21.0-20261220-UNOFFICIAL-arm64_bgN`，Android 14，userdebug） |
| 主 vbmeta | **AOSP 主 vbmeta**（`gsi_up1a/vbmeta.img`，flags=0x2，sha `b3281c...`） |
| vendor/product/system_ext | 原厂 Lenovo（未动） |
| boot/init_boot/vendor_boot | 原厂（未动；kernel 6.1.112） |
| super | 当前 `system_a` 是 LineageOS（3.0 GB）；其余逻辑分区原厂；`super` 9GB 原厂备份完整 |
| GMS/Play Store | 已安装（LineageOS GApps）；需要能访问 Google 的网络 |
| 桌面 | Lawnchair 15 Beta 3；Lawnicons 2.19.0；全面屏手势 |
| 桌面图标/文字 | Launcher 图标大小 + 系统显示大小；当前 `wm density` Override 272（Physical 340），`font_scale=1.0` |
| 其它用户应用 | tyty 3.12.1（`com.wieifjyr.ty2`） |
| Wi-Fi | 已连接；captive portal 改为 MIUI 204，状态 VALIDATED |
| 官方 GMS GSI | 失败，未安装；改回 AOSP/LineageOS |

---

## 5. 备份与恢复

### 5.1 重要文件

- 完整 stock `super`：`~/yzgd19_backup/super.bin`（9,663,676,416 字节）
  - sha256：`2de428e4595f19eac76a4d74fbbf6a13f9b689db243df519f88a61d2787a06f2`
  - 分块：`super_0.bin` ~ `super_8.bin`（9×1GB）
  - 校验：LP metadata 在 `super_0.bin` 的 `0x1000`、header `0x3000`；最后 1GB 为零。
- 原厂 vbmeta：`vbmeta_a.bin`、`vbmeta_b.bin`、`vbmeta_system_*`、`vbmeta_vendor_*`
- 原厂 LK：`lk_a.bin`、`lk_b.bin`
- 原厂 boot：`boot_a.bin`、`boot_b.bin`、`init_boot_a.bin`、`init_boot_b.bin`
- 原厂 seccfg/frp/lenovolock/其它：`seccfg.bin`、`frp.bin`、`lenovolock.bin`、`lenovoraw.bin`、`frp_unlock.bin`、`frp_verify*.bin`、`proinfo.bin`、`nvram.bin`、`persist.bin`、`metadata.bin`、`misc.bin`、`para.bin`、`sec1.bin`、`dram_para.bin`、`boot_para.bin`
- 解锁 SN：`sn_HA2BP444_old.img`
- GSI 文件：
  - `gsi_up1a/system.img`、`gsi_up1a/vbmeta.img`（AOSP）
  - `gsi_gms_up1a/system.img`、`gsi_gms_up1a/vbmeta.img`（GMS）
  - `lineage-21.0-...-signed.img`（LineageOS）
  - `gms_system_vbmeta_flags2.img`（GMS 修复尝试）
- 工具/脚本：`dl_lineage21.sh`、`flash_system*.log`、`apks/`
- 参考目录：
  - `~/.mtkclient`（改过的 mtkclient）
  - `~/tb375_images/TB375FC_ZUX_1.5.10.103_Tool/image/`（TB375FC 的 DA_BR/da.auth/preloader/MT6897 scatter；**只借用 DA/preloader，不要刷其 ROM**）
  - `~/pwnage24mtk/sign_mtk_cert.py`（LK 重签）
  - `~/tb335fc-unlock/docs/da-reverse-engineering-retrospective.md`（DA 安全策略分析参考，注意它是 TB335FC/MT6835 的资料）

### 5.2 恢复路径

#### A. 回到已验证的 AOSP GSI（最容易）

```bash
adb reboot bootloader
fastboot reboot fastboot
fastboot flash system ~/yzgd19_backup/gsi_up1a/system.img
fastboot -w
fastboot reboot bootloader
fastboot flash vbmeta ~/yzgd19_backup/gsi_up1a/vbmeta.img
fastboot reboot
```

- 已验证成功（本流程中做过 AOSP→GMS→AOSP 的来回）。
- 需要 AOSP 主 vbmeta + AOSP system 配对。
- 用户数据会被清（本来已清）。

#### B. 当前 LineageOS GApps（重新刷）

```bash
adb reboot bootloader
fastboot reboot fastboot
fastboot flash system ~/yzgd19_backup/lineage-21.0-20261220-UNOFFICIAL-arm64_bgN-signed.img
fastboot -w
fastboot reboot bootloader
fastboot flash vbmeta ~/yzgd19_backup/gsi_up1a/vbmeta.img
fastboot reboot
```

- 已验证成功。

#### C. 恢复原厂系统（**未完整验证**）

- 目标：把 stock `super` 写回，恢复原厂 system/vendor/product/system_ext；再刷原厂 `vbmeta_a.bin` 和（可选）原厂 LK。
- 可能路径：
  1. **fastbootd 写 `super`**：`fastboot flash super super.bin`（9GB，未实测）。
  2. **DA**：用 `CMD:WRITE-PARTITION` 写 `super`（或分块/专用路径；9GB 写入未实测，需注意 `writeflash` 的整文件内存占用/`UPLOAD-FILE` 长度限制）。
- 原厂 `vbmeta_a.bin`：在 bootloader 中 `fastboot flash vbmeta vbmeta_a.bin`（8MB 原厂；bootloader 映射到 `vbmeta_a`）。
- 原厂 LK：`fastboot flash lk lk_a.bin`（bootloader；当前 `unlock_ability` 仍 true，解锁后可刷；刷原厂 LK 后 `unlock_ability` 可能变为 false，但 seccfg 可能仍是解锁）。
- **恢复原厂 system 必须依赖 `super.bin`；没有找到 YZGD19 官方固件，这是唯一完整 stock 来源。**
- **未验证事项**：`fastboot flash super`/DA 写 super 的 9GB 恢复没有实际执行过；执行前先确认 `super.bin` sha、空间、工具对 9GB 的支持。
- **不要为了“恢复原厂”而直接锁 bootloader**：在自定义 system/vbmeta 状态下锁会启动失败；必须先恢复完整原厂 system + vbmeta + boot/LK，再考虑锁，且解锁状态下操作需谨慎。

---

## 6. 避坑清单（给下一个人）

### 6.1 解锁 / 刷机相关

1. **没有 YZGD19 官方固件**。公网 ROM/联想 API 查不到；唯一 stock 恢复是 `super.bin` 9GB。先备份，再乱刷。
2. **不要刷 TB375FC 的 ROM/LineageOS 23.2**：同一 SoC 不等于同一设备；内核 6.1.138 vs 6.1.112、显示/触控/音频/传感器/基带/分区布局都不同。
3. **不要重新锁 bootloader**：当前是解锁 + 自定义 GSI + 自定义 vbmeta/LK；锁回去会启动失败，恢复麻烦。
4. **原厂 `super` 备份最重要**：9GB，LP metadata 在 0x1000，最后 1GB 为空；用 DA `multi ro` 分 9×1GB 读，校验 LP metadata。`super.bin` sha256 记录在 §5。
5. **DA raw write `lk_a`/`lk_b` 会被策略拒绝**：policy 只有 `lk`，没有带槽位名。必须用 `CMD:WRITE-PARTITION`（按名字）+ `FILE-SYS-OPERATION EXISTS → ack_value(1) → CMD:DOWNLOAD-FILE`。mtkclient 需要相应修改（`cmd_write_partition` 用 `WRITE-PARTITION`，`writeflash` 支持 `partitionname`，`MTK_BYNAME`）。
6. **不要试图 patch DA 策略表**：上传 DA 会 `USBError(5)`/`Cannot Reinit daconfig`；DA2 完整性检查。改用 `WRITE-PARTITION`。
7. **DA/SEJ 路径基本走不通**：`da peek` SEJ MMIO 会挂；`seccfg unlock` 报 `CRYPTO_DEINIT_FAIL`；`SECURITY-SET-ALLINONE-SIGNATURE` 接受但无效；`frp` tail 会被 preloader/LK 恢复。不要在这里耗时间。
8. **解锁 SN 镜像**：原版会 `Invalid unlock image header`；需要 `0xa438` validator bypass；`fastboot oem unlock` 需要按键，打 `0xb220` 自动确认；重启会清 RAM 全局导致 `Sn Image Auth fail`；`unlock_ability` 由 `0xb000` 控制。
9. **刷 LK 后**：`unlock_ability=true` 之后 `fastboot flash lk`/`fastboot flash unlock` 才可用；解锁前是通过 DA 的 `WRITE-PARTITION` 写 `lk_a`。
10. **保留原厂 LK**（`lk_a.bin`/`lk_b.bin`）；当前 LK 是 `lk_a_unlock_auto.bin`。
11. **解锁会 wipe 用户数据**；原厂学习系统/数据在解锁时已清。`super` 不受影响。
12. **`seccfg` lock_state=3 是持久化的**；不要依赖 RAM 里的解锁状态。

### 6.2 fastboot 相关

13. **`fastboot flash system` 用 fastbootd**（`is-userspace: yes`）；`fastboot flash vbmeta` 用 **bootloader**（`is-userspace: no`）。
    - fastbootd 里 `fastboot flash vbmeta`/`vbmeta_a` 会 `No such file or directory`；bootloader 里 `has-slot:vbmeta: yes`，`fastboot flash vbmeta` 写 `vbmeta_a`。
14. **`vbmeta` 是 physical**；`system` 是 logical；混着用会出错。
15. **`fastboot -w` 的提示可忽略**：`File system type raw not supported`、`cache partition not found`；但 userdata/metadata 已擦。
16. **`Invalid sparse file format at header magic` 是正常警告**：raw image 被按 sparse 分块发送，最终 `Finished` 即可。
17. **`Resizing 'system_a' OKAY`** 是 fastbootd 在改逻辑分区大小；AOSP 1.91GB、GMS 2.92GB、LineageOS 3.0GB 都能放下（stock `system_a` 约 2.98GB）。
18. **recovery** 下 `adb devices` 显示 `recovery`；`adb reboot bootloader` 可以进 bootloader。不要只试按键。
19. **`flashing get_unlock_ability` 只在 bootloader 可用**，fastbootd 不可用。
20. **长期 DA 会话**：写完后 mktclient 可能挂起；`.state` 过期先删除；不行就断电/重新 BROM。DA 读 9GB 时保持连接。

### 6.3 GSI / 系统相关

21. **AOSP GSI（Android 14，aosp_arm64，UP1A.231005.007）是可启动的基线**；没有 GMS。
22. **官方 GMS GSI（gsi_gms_arm64）不可用**：bootloop；替换 GMS 自带 vbmeta 仍失败；不要再试。
    - 注意：AOSP 和 GMS 的 `vbmeta.img` 相同，但 system 内嵌 AVB key 不同；LineageOS system 的 key 也不同但能启动，所以 AVB key 不是唯一解释；根因未完全证明，结论是 GMS 官方 GSI 与这台非 GMS 认证设备不兼容。
23. **LineageOS 21 GApps（Andy Yan，arm64_bgN-signed）可用**；Android 14、VNDK 34；AOSP 主 vbmeta（flags=0x2）可启动它。
24. **只需替换 `system`**；stock `vendor`/`product`/`system_ext` 保留；stock `boot`/`init_boot`/`vendor_boot` 不动（kernel 6.1.112）。
25. **`ro.boot.verifiedbootstate=orange` 正常**；橙色警告 “OS not being verified or not custom OS” 每次启动都有，不是启动失败的证据。
26. **Play Integrity 在解锁状态不会通过**；银行/Netflix 等可能有影响。
27. **Google 服务/Play Store 需要能访问 Google 的网络**；中国网络直连 Google 不通（ping 8.8.8.8 可通，ping google 不通）；需要 VPN/代理。
28. **Wi-Fi 的 "!"/无互联网是验证问题**：`connectivitycheck.gstatic.com` 被墙导致 `PARTIAL_CONNECTIVITY`；改 captive portal 到 `http://connect.rom.miui.com/generate_204`、`captive_portal_use_https=0`、`captive_portal_mode=1`，重连后 `VALIDATED`。
29. **GSI 下载**：`dl.google.com` 快（AOSP/GMS）；`googledownloads.cn` 只有 UQ1A 部分文件（UP1A AOSP/GMS 404）；SourceForge 很慢（5KB/s 级），但 16 连接分段可达 200–750KB/s；GitHub Releases/F-Droid/APKMirror/APKPure 当前网络不可达；IzzyOnDroid 可达（Lawnchair/Lawnicons）。
30. **不要用 TB375FC 的 LineageOS 23.2（Android 16）设备树/ROM**；它是另一个设备。

### 6.4 桌面/主题

31. **Lawnchair 15 Beta 3 可用**（minSdk 26，targetSdk 35）；Lawnicons 2.19.0 可用；从 IzzyOnDroid 下载。
32. **手势导航**：`navigation_mode=2` 后还要 `cmd overlay enable-exclusive --category com.android.internal.systemui.navbar.gestural`（或重启）；核对 `threebutton` 已关闭。
33. **图标标签大小**不是独立设置；由图标大小/显示大小决定；Lawnchair 里没有单独“标签字号”。系统“字体大小”对桌面标签效果有限。
34. **图标包**：Lawnchair 设置 → 通用 → 图标包 → Lawnicons；装完 Lawnicons 后重启 Lawnchair（`am force-stop app.lawnchair` + 回桌面）让它识别；不要重启平板。
35. **Lawnchair 的通知圆点/正在播放**需要通知使用权；弹窗里“更改设置”开启；不想要就在“资讯一览”关掉“正在播放”。

---

## 7. 未解决/未验证/风险

1. **官方 GMS GSI 的精确根因未完全定位**：观察到 system AVB key 不同，但 LineageOS system 也不同却能启动；替换 GMS 自带 vbmeta 仍失败。结论仍是“不兼容”，未做更深的 GMS 运行时日志分析（设备不进 adb）。
2. **Play Integrity/SafetyNet**：解锁 bootloader + userdebug GSI，必然失败；银行/流媒体等可能不可用。未做 Magisk/Play Integrity Fix。
3. **原厂 `super` 的 9GB 恢复未实际验证**（fastboot `flash super` 或 DA 写 9GB）；只验证了 stock `super` 备份与 LP metadata 读回。恢复前先确认工具对 9GB 的支持并再次核对 sha。
4. **原厂 LK 恢复后 `unlock_ability`**：刷原厂 LK 后 `unlock_ability` 可能变 false；`seccfg` 不一定回锁；不要误以为刷原厂 LK 等于回锁。
5. **TB375FC 包**：只借用了 DA_BR/da.auth/preloader/P98300DA2 与 MT6897 scatter 信息；**没有刷**其 ROM/LK/boot。
6. **Google 服务**：LineageOS GApps 已装，但账号登录/Play Store 下载需要可访问 Google 的网络；当前网络需要 VPN/代理。
7. **官方学习机系统/应用**：已被 GSI 替代；原厂 `super` 里仍有 system/vendor/product/system_ext，但未恢复；用户数据在解锁时已清。
8. **`tyty` 等用户 APK** 与系统刷机无关，未做兼容性测试。
9. **AOSP/LineageOS 系统** 只替换 `system`；stock vendor/product/system_ext 保留；没有测试所有 Lenovo 专属硬件/学习功能（例如学习机特有按键、传感器组合、基带等）；已验证的硬件见 §2.6。
10. **DA 9GB 备份/恢复**：`super` 备份是 9×1GB 分段；合并 `super.bin` 后 sha 已核对；但 DA 写 9GB 未执行。

---

## 8. 附录：命令/文件/hash/关键值

### 8.1 设备/固件关键值

```
product: YZGD19
version-os: 14
version-vndk: 34
current-slot: a
slot-count: 2
super-partition-name: super
unlocked: yes
flashing get_unlock_ability: true
version-bootloader: P98300GA1_dde43158229_202611252101

ro.vendor.build.fingerprint:
  Lenovo/YZGD19_PRC/YZGD19:14/UP1A.231005.007/chijiang1_ZUI_16.0.361_261126_PRC:user/release-keys
ro.boot.verifiedbootstate: orange
ro.boot.flash.locked: 0
```

### 8.2 最终系统 props

```
ro.lineage.version: 21.0-20261220-UNOFFICIAL-arm64_bgN
ro.build.fingerprint:
  google/lineage_arm64_bgN/tdgsi_arm64_ab:14/UQ1A.240205.004/eng.crossg.20261220.105726:userdebug/release-keys
ro.product.system.brand: google
ro.setupwizard.mode: OPTIONAL
ro.build.version.release: 14
ro.vndk.version: 34
ro.treble.enabled: true
```

AOSP 基线（回退时）：

```
ro.build.fingerprint:
  Android/aosp_arm64/generic_arm64:14/UP1A.231005.007/10754064:user/release-keys
ro.product.system.brand: Android
ro.product.system.model: mainline
ro.product.model: AOSP on ARM64
ro.setupwizard.mode: DISABLED
```

### 8.3 关键文件/hash

- `~/yzgd19_backup/super.bin`
  - 大小 9,663,676,416 字节
  - sha256 `2de428e4595f19eac76a4d74fbbf6a13f9b689db243df519f88a61d2787a06f2`
- `~/yzgd19_backup/gsi_up1a/vbmeta.img`（AOSP 主 vbmeta，也被 LineageOS 使用）
  - sha256 `b3281c527ecf2a6a743b37f5b9e118f492d2038e0a82e6777d292d1c5b42601a`
  - 4096 字节，flags=0x2，chain descriptor tag 4
- GSI：
  - `aosp_arm64-exp-UP1A.231005.007-10754064-68dd726a.zip`（933,248,486 字节）
  - `gsi_gms_arm64-exp-UP1A.231005.007-10754064-77f9c9df.zip`（1,459,202,983 字节）
  - `lineage-21.0-20261220-UNOFFICIAL-arm64_bgN-signed.img.gz`（1,435,057,560 字节）
  - `lineage-21.0-...img`（3,205,677,056 字节）
- system 内嵌 AVB footer：
  - AOSP：vbmeta 2432 字节，alg 2，pk 1032，pk_sha `553567f1e900d7487b69b45c76f872c5`
  - GMS：vbmeta 2432 字节，alg 2，pk 1032，pk_sha `089d9abee285dcb7ad12315292e441f1`
  - LineageOS：vbmeta 1728 字节，alg 1，pk 520，pk_sha `630c4f67dc8128ebdcb67a5327c2500a`
- LK：
  - 原厂 `lk_a.bin`、`lk_b.bin`（各 16 MB）
  - 当前 `lk_a_unlock_auto.bin`（16 MB）
- SN 镜像：`sn_HA2BP444_old.img`（5386 字节）
- 包：
  - Lawnchair `app.lawnchair`（`app.lawnchair_1500020300.apk`，17,314,003 字节；15.Beta 3）
  - Lawnicons `app.lawnchair.lawnicons`（`app.lawnchair.lawnicons_27.apk`，18,700,742 字节；2.19.0）
  - tyty `com.wieifjyr.ty2`（`tyty-3.12.1.apk`，33 MB）

### 8.4 关键命令

#### fastboot 刷入 AOSP/LineageOS

```bash
adb reboot bootloader
fastboot reboot fastboot
fastboot flash system <system.img>
fastboot -w
fastboot reboot bootloader
fastboot flash vbmeta ~/yzgd19_backup/gsi_up1a/vbmeta.img
fastboot reboot
```

#### 恢复 AOSP（已验证）

```bash
adb reboot bootloader
fastboot reboot fastboot
fastboot flash system ~/yzgd19_backup/gsi_up1a/system.img
fastboot -w
fastboot reboot bootloader
fastboot flash vbmeta ~/yzgd19_backup/gsi_up1a/vbmeta.img
fastboot reboot
```

#### DA 读 `super`（备份，已验证）

```bash
# 设备进 BROM：关机后按住 音量上+音量下 再插 USB
rm -f ~/.mtkclient/.state
cd ~/.mtkclient
python mtk.py --stock \
  --loader ~/tb375_images/TB375FC_ZUX_1.5.10.103_Tool/image/DA_BR.bin \
  --auth   ~/tb375_images/TB375FC_ZUX_1.5.10.103_Tool/image/da.auth \
  --preloader ~/tb375_images/TB375FC_ZUX_1.5.10.103_Tool/image/preloader_P98300DA2.bin \
  multi "ro 0x6c800000 0x40000000 ~/yzgd19_backup/super_0.bin;ro 0xac800000 0x40000000 ~/yzgd19_backup/super_1.bin;ro 0xec800000 0x40000000 ~/yzgd19_backup/super_2.bin;ro 0x12c800000 0x40000000 ~/yzgd19_backup/super_3.bin;ro 0x16c800000 0x40000000 ~/yzgd19_backup/super_4.bin;ro 0x1ac800000 0x40000000 ~/yzgd19_backup/super_5.bin;ro 0x1ec800000 0x40000000 ~/yzgd19_backup/super_6.bin;ro 0x22c800000 0x40000000 ~/yzgd19_backup/super_7.bin;ro 0x26c800000 0x40000000 ~/yzgd19_backup/super_8.bin"
```

> 上面 `multi` 里的 `~` 需要展开为绝对路径；实际执行时用的是 `/Users/cc/...`。`super` 起始 0x6c800000；每段 1GB。

#### 解锁关键 fastboot 命令（路径）

```bash
fastboot flash unlock ~/sn_HA2BP444_old.img     # 解锁 SN 镜像
fastboot oem unlock                             # 或依赖补丁的自动确认
fastboot getvar unlocked                        # -> yes
fastboot flashing get_unlock_ability            # -> true
```

#### 手势/网络/Lawnchair 相关

```bash
# 手势导航
adb shell settings put secure navigation_mode 2
adb shell cmd overlay enable-exclusive --category com.android.internal.systemui.navbar.gestural

# Wi-Fi 校验（国内网络）
adb shell settings put global captive_portal_http_url http://connect.rom.miui.com/generate_204
adb shell settings put global captive_portal_https_url http://connect.rom.miui.com/generate_204
adb shell settings put global captive_portal_use_https 0
adb shell settings put global captive_portal_mode 1

# 设 Lawnchair 为默认桌面
adb shell cmd package set-home-activity app.lawnchair/.LawnchairLauncher

# 重启 Lawnchair（不是重启平板）
adb shell am force-stop app.lawnchair
adb shell input keyevent 3
```

### 8.5 LK 逆向地址摘要

- 解锁提示：`0xb158`；全局状态：`0x105634`；按键检查：`0x2f0ac`；分支：`0xb2ac`。
- 解锁流程：`0xb2ac` → `0xb000`、`0x2f550`、`0xafc4`、`0xb694`、`0x2f508`、`0x2f50c`、`0xb0b0`。
- SN 校验：`0xa428`；magic `1a2blenovo3c4d5e`；字段 `+0x10=0`、`+0x14=1`、`+0x20=1`；64 字节 hash `+0x24..+0x63`；signature `+0x64`。
- 补丁：
  - `0xb000` → `28008052080000b9c0035fd6`（`mov w8,#1; str w8,[x0]; ret`）
  - `0xa438` → `59000014`（`b 0xa59c`）
  - `0xb220` → `23000014`（`b 0xb2ac`）
- 重签：`sign_mtk_cert.py -w`（CERT2/A0 hash override）。

### 8.6 DA 安全策略摘要

- 策略表 VA `0x400662A8`；每项 0x40；名称 +0x8/+0x10/+0x18/+0x20；状态字节 +0x28..+0x2b；bit0 dl_forbidden、bit1 img_auth_required、bit2 hash_binding。
- `lk` 条目存在，但 `lk_a`/`lk_b` 不在其名称覆盖内；raw `WRITE-FLASH` 被拒。
- `CMD:WRITE-PARTITION` 按名字 + `FILE-SYS-OPERATION EXISTS` → `ack_value(1)` → `CMD:DOWNLOAD-FILE` 可写 `lk_a`。
- `DA_BR_patched.bin`（patch 策略表的尝试）上传失败；未使用。
- `da.auth`/`SECURITY-SET-ALLINONE-SIGNATURE` 不改变策略；`seccfg unlock`/SEJ 路线失败。

### 8.7 参考目录

```
~/yzgd19_backup/                 # 本次所有备份、GSI、APK、脚本、截图
~/.mtkclient/                    # 改过的 mtkclient（WRITE-PARTITION / MTK_BYNAME / WDBG）
~/tb375_images/TB375FC_ZUX_1.5.10.103_Tool/image/
                                 # 同平台 TB375FC 的 DA_BR/da.auth/preloader/MT6897 scatter（只借用这些）
~/pwnage24mtk/                   # sign_mtk_cert.py 等
~/tb335fc-unlock/docs/da-reverse-engineering-retrospective.md
                                 # DA 安全策略分析参考（TB335FC/MT6835，不是同设备）
```

---

## 9. 一句话给下一个人

> YZGD19 没有官方固件、没有专属 ROM，别再找 TB375FC 的 ROM；解锁靠 LK 三个补丁 + DA 的 `CMD:WRITE-PARTITION` 写 `lk_a`；系统走 **AOSP Android 14 GSI** 或 **LineageOS 21 GApps（AOSP 主 vbmeta）**；官方 GMS GSI 会 bootloop；`vbmeta` 必须在 bootloader 刷、`system` 必须在 fastbootd 刷；先备份 9GB `super`；永远不要重新锁 bootloader。
