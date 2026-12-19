<div align="center">

# GKI KernelSU SUSFS KPM

**Automated GKI Kernel Builds | SukiSU-Nova (default) + SUSFS + KPM**

[![Kernel](https://img.shields.io/badge/Android%20GKI-12%20%E2%86%92%2017-3DDC84?style=flat-square&logo=android&logoColor=white)](#-supported-kernel-versions)
[![KPM](https://img.shields.io/badge/KPM-Enabled%20by%20default-9B59B6?style=flat-square)](#%EF%B8%8F-kpm-kernel-patch-module)
[![SukiSU-Nova](https://img.shields.io/badge/SukiSU--Nova-Default%20variant-5AA300?style=flat-square)](https://github.com/SukiSU-Nova/SukiSU-Nova)
[![SUSFS](https://img.shields.io/badge/SUSFS-Integrated-E67E22?style=flat-square)](https://gitlab.com/simonpunk/susfs4ksu)
[![License](https://img.shields.io/badge/License-GPL--3.0-blue?style=flat-square)](LICENSE)

**English** | [Tiếng Việt](#ti%E1%BA%BFng-vi%E1%BB%87t)

</div>

## 📖 Introduction

Built upon [AnyKernel3](https://github.com/osm0sis/AnyKernel3), this repository uses GitHub Actions to automatically compile Android GKI kernels with **[SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova)** (default KernelSU variant), **SUSFS** kernel-level hiding, and **KPM (Kernel Patch Module)** support enabled by default, plus practical patches such as ZRAM and BBG.

- Build workflows are adapted from [zzh20188/GKI_KernelSU_SUSFS](https://github.com/zzh20188/GKI_KernelSU_SUSFS), [Wild Kernels](https://github.com/WildKernels/GKI_KernelSU_SUSFS) and [LingLuo17/AnyKernel3](https://github.com/LingLuo17/AnyKernel3)
- Flashing rule: ***It can be flashed as long as the kernel version matches.***
- ⚡ **Default build = SukiSU-Nova + KPM enabled + SUSFS on.** Change everything per-run in the workflow inputs.

## 📦 Supported Kernel Versions

| Android | Kernel Version | Manual Workflow |
|:---:|:---:|:---:|
| 12 | 5.10 | `kernel-a12-5-10.yml` |
| 13 | 5.10 | `kernel-a13-5-10.yml` |
| 13 | 5.15 | `kernel-a13-5-15.yml` |
| 14 | 5.15 | `kernel-a14-5-15.yml` |
| 14 | 6.1 | `kernel-a14-6-1.yml` |
| 15 | 6.6 | `kernel-a15-6-6.yml` |
| 16 | 6.12 | `kernel-a16-6-12.yml` |
| 17 | 6.18 | `kernel-a17-6-18.yml` |
| Custom | Any | `kernel-custom.yml` |

## ✨ Features

| Feature | Description |
|:---|:---|
| 🔐 KernelSU Variants | SukiSU-Nova (default) / BakaSU / FinaSU, selectable at build time |
| ⚡ KPM | **On by default.** In-kernel [KPM](https://github.com/SukiSU-Nova/SukiSU-Nova) (Kernel Patch Module) support — see below |
| 🙈 SUSFS | Kernel-level hiding working with KSU to complete environment spoofing |
| 🔀 Manager Channel | Release: latest **stable** upstream Release (tag commit + same-version manager); Latest: the rolling `manager-ci` APK, with the kernel pinned to the main commit matching its version |
| 💾 ZRAM LZ4 | ZRAM Compression Algorithm Patch |
| 🛡️ BBG (Baseband Guard) | BBG patch to protect the baseband partitions from accidental wipe |
| 🌐 Network enhancement | Optional network stack upgrade: BBRv3 backport where available (defaults to BBR v1 otherwise), full IPSet types up to 65534 sets, fq/fq_codel/cake qdisc, connmark, IPv6 NAT/masquerade, TTL/HopLimit match, WireGuard, CIFS |
| 🔔 Re-Kernel | Optional Re-Kernel driver integration |
| 🧷 NoMount | Optional [NoMount](https://github.com/maxsteeel/nomount) mount metamodule integration (needs the matching module flashed) |
| 🩹 CVE-2026-43499 | Optional automatic application of the rtmutex fix |
| 📱 OnePlus Snapdragon 8 Elite / Gen5 Support | Optional: Add support for OnePlus Snapdragon 8 Elite / Gen5 processor |
| 🐳 Droidspaces | Optional container support with NTSync kernel compatibility patch |

## ⚡ KPM (Kernel Patch Module)

KPM lets the SukiSU-Nova manager load small kernel-space patch modules that live-patch the running kernel (e.g. hiding hooks, tracepoints, behavior tweaks) **without rebuilding or reflashing the kernel**.

- The kernel is built with `CONFIG_KPM=y` (KPM in-kernel support). Runtime patching/loading is done entirely from the **SukiSU-Nova manager** → KPM section.
- **SukiSU-Nova**: fully supported (default variant). Keep `use_kpm = true` to build it in.
- **BakaSU**: supported when the upstream declares `CONFIG_KPM`; otherwise the option is skipped with a warning and the build continues.
- **FinaSU**: does not support KPM — the option is ignored with a warning.
- Get `.kpm` modules from the SukiSU-Nova community and load them in the manager after flashing the kernel.
- Turning `use_kpm` **off** explicitly disables the upstream default (`# CONFIG_KPM is not set`), useful for a stock-behaving kernel.

## 🚀 Usage

1. **Fork this repository** (or use it directly)
2. Go to the **Actions** page and pick the workflow for your kernel version
3. Click **Run workflow** and fill in the parameters as needed:
   - `android_version` / `kernel_version` / `sub_level` / `os_patch_level`
   - `ksu_variant`: KernelSU variant — default **SukiSU-Nova** (required for KPM)
   - `use_kpm`: KPM support — default **on**
   - `build_channel`: manager channel
     - `正式 (Release)`: manager APK taken from the latest **stable** upstream Release (`prerelease=false`) and the kernel pinned to that release tag commit, so manager and kernel versions match exactly; when the upstream only ships rc/pre-releases (e.g. BakaSU), the newest official default-branch build is used and pinned instead
     - `最新 (HEAD)`: SukiSU-Nova uses its rolling `manager-ci` APK and pins the matching main commit; BakaSU/FinaSU use their newest official manager build and pin that build's commit, so kernel and manager never drift apart
     - Both channels print the selected channel, pinned commit and manager version in the logs and the run summary
   - Feature switches: `use_zram`, `use_bbg`, `use_net_enhance`, `use_rekernel`, etc.

> 💡 A few option labels (`正式 (Release)`, `最新 (HEAD)`, `关闭`, `禁用SUSFS`, `禁用KSU`, `仅上传 AnyKernel3.zip`, `上传全部`) are kept in Chinese from upstream because the workflow logic compares those exact strings. Their meaning is explained in each input description.

4. Once the build finishes, download the **Artifacts** from the run page:
   - `AnyKernel3.zip` — flashable zip (recommended; flash via custom Recovery or KSU)
   - `boot.img` / `boot-gz.img` / `boot-lz4.img` — boot images for each compression format

> 💡 Artifacts are uploaded as Actions Artifacts by default and are not auto-published as Releases. Failed runs additionally upload build logs (`Build-Logs`) and patch conflict records (`Rejects`) for troubleshooting.

## 🔧 Custom Commit Configuration

The [`config/config`](config/config) file lets you pin specific commits for SUSFS and SukiSU-Nova.

**What is a commit?**

A commit is a hash string representing the state of a repository at a certain point in time. For example, setting SukiSU-Nova to `4b8644515fe6d87a109129e590ccd9d33a855dca` means the kernel will be built with the SukiSU-Nova version from January 30.

**Why pin a commit?**

- Roll back to a stable version when upstream updates introduce bugs or compatibility issues
- Manually specify a compatible version when SUSFS and SukiSU-Nova are out of sync and the build fails

**How to get a commit hash?**

- SUSFS: [susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu) (GitLab → Repository → Commits); this repo's workflows pull SUSFS from the maintained fork [LingLuo17/susfs4ksu](https://github.com/LingLuo17/susfs4ksu)
- SukiSU-Nova: [SukiSU-Nova](https://git.nya.shirkneko.top:20003/shirkneko/SukiSU) (commit history page)

## 🛠️ Recommended After Installation
### 🔧 Xposed Modules
| Module | Description |
|:---:|:---|
| **FuseFixer** | [Unicode zero-width character fix module](https://github.com/5ec1cff/FuseFixer) |

## 🙏 Acknowledgments

- [osm0sis/AnyKernel3](https://github.com/osm0sis/AnyKernel3)
- [zzh20188/GKI_KernelSU_SUSFS](https://github.com/zzh20188/GKI_KernelSU_SUSFS) / [WildKernels/GKI_KernelSU_SUSFS](https://github.com/WildKernels/GKI_KernelSU_SUSFS)
- [LingLuo17/AnyKernel3](https://github.com/LingLuo17/AnyKernel3) — base of this repository, and [LingLuo17/susfs4ksu](https://github.com/LingLuo17/susfs4ksu) (SUSFS fork used by the workflows)
- [SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova) / [BakaSU](https://bakasu.org/) / [FinaSU](https://github.com/LyraVoid/FinaSU)
- [SUSFS](https://gitlab.com/simonpunk/susfs4ksu)

<div align="center">

## ⚠️ Disclaimer

</div>

- Flashing this kernel will not void your warranty, but there is always a risk of bricking your device. Please make sure to:
- 💾 Back up your data
- 🧠 Understand the risks before proceeding

- Please make sure to back up the original boot image of this system in advance.

- If flashing AnyKernel3 causes your device to enter an infinite boot loop or fail to boot, enter BootLoader and flash the original boot image back.

- I take no responsibility for any issues caused by flashing this kernel.

<div align="center">

# **🚨 Proceed at your own risk!**

</div>

---

<div align="center">

<a id="tiếng-việt"></a>

# GKI KernelSU SUSFS KPM

**Build GKI kernel tự động | SukiSU-Nova (mặc định) + SUSFS + KPM**

[English](#gki-kernelsu-susfs-kpm) | **Tiếng Việt**

</div>

## 📖 Giới thiệu

Dựa trên [AnyKernel3](https://github.com/osm0sis/AnyKernel3), repo này dùng GitHub Actions để tự động build **GKI kernel của Android** với biến thể KernelSU **[SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova)** (mặc định), ẩn root cấp kernel bằng **SUSFS**, và **KPM (Kernel Patch Module)** bật sẵn, kèm các patch thực dụng như ZRAM, BBG.

- Workflow build được phát triển từ [zzh20188/GKI_KernelSU_SUSFS](https://github.com/zzh20188/GKI_KernelSU_SUSFS), [Wild Kernels](https://github.com/WildKernels/GKI_KernelSU_SUSFS) và [LingLuo17/AnyKernel3](https://github.com/LingLuo17/AnyKernel3)
- Quy tắc flash: ***Kernel version khớp là flash được***
- ⚡ **Build mặc định = SukiSU-Nova + KPM bật + SUSFS bật.** Toàn bộ có thể đổi qua input của workflow.

## 📦 Các phiên bản kernel hỗ trợ

| Android | Kernel | Workflow thủ công |
|:---:|:---:|:---:|
| 12 | 5.10 | `kernel-a12-5-10.yml` |
| 13 | 5.10 | `kernel-a13-5-10.yml` |
| 13 | 5.15 | `kernel-a13-5-15.yml` |
| 14 | 5.15 | `kernel-a14-5-15.yml` |
| 14 | 6.1 | `kernel-a14-6-1.yml` |
| 15 | 6.6 | `kernel-a15-6-6.yml` |
| 16 | 6.12 | `kernel-a16-6-12.yml` |
| 17 | 6.18 | `kernel-a17-6-18.yml` |
| Tuỳ chỉnh | Bất kỳ | `kernel-custom.yml` |

## ⚡ KPM (Kernel Patch Module)

KPM cho phép app **SukiSU-Nova manager** nạp các module patch không gian kernel để vá kernel đang chạy trực tiếp (hook ẩn root, tracepoint, chỉnh hành vi...) **không cần build lại hay flash lại kernel**.

- Kernel được build với `CONFIG_KPM=y`. Việc vá/nạp module khi chạy hoàn toàn do **SukiSU-Nova manager** phụ trách (mục KPM).
- **SukiSU-Nova**: hỗ trợ đầy đủ (biến thể mặc định), giữ `use_kpm = true`.
- **BakaSU**: được hỗ trợ khi upstream khai báo `CONFIG_KPM`; nếu không có thì tuỳ chọn bị bỏ qua kèm cảnh báo, build vẫn tiếp tục.
- **FinaSU**: không hỗ trợ KPM — tuỳ chọn bị bỏ qua kèm cảnh báo.
- Tìm module `.kpm` từ cộng đồng SukiSU-Nova và nạp trong manager sau khi flash kernel.
- Tắt `use_kpm` sẽ ghi đè mặc định của upstream (`# CONFIG_KPM is not set`) nếu bạn muốn kernel hành xử "chuẩn".

## 🚀 Cách dùng

1. **Fork repo này** (hoặc dùng trực tiếp)
2. Vào trang **Actions**, chọn workflow đúng phiên bản kernel của máy
3. Bấm **Run workflow** và điền tham số:
   - `android_version` / `kernel_version` / `sub_level` / `os_patch_level`
   - `ksu_variant`: biến thể KernelSU — mặc định **SukiSU-Nova** (bắt buộc nếu muốn KPM)
   - `use_kpm`: bật KPM — mặc định **bật**
   - `build_channel`: kênh manager
     - `正式 (Release)`: APK manager lấy từ Release **ổn định** mới nhất của upstream, kernel lock đúng commit của tag đó → manager và kernel luôn khớp phiên bản
     - `最新 (HEAD)`: SukiSU-Nova dùng APK `manager-ci` rolling và lock commit main tương ứng; BakaSU/FinaSU dùng build manager chính thức mới nhất và lock đúng commit build đó
   - Công tắc tính năng: `use_zram`, `use_bbg`, `use_net_enhance`, `use_rekernel`...

> 💡 Một số nhãn tuỳ chọn (`正式 (Release)`, `最新 (HEAD)`, `关闭`, `禁用SUSFS`, `禁用KSU`, `仅上传 AnyKernel3.zip`, `上传全部`) giữ nguyên tiếng Trung từ upstream vì logic workflow so sánh đúng chuỗi đó. Ý nghĩa được giải thích trong mô tả của từng input.

4. Build xong, tải **Artifacts** ở trang run:
   - `AnyKernel3.zip` — file flash (khuyến nghị; flash qua Recovery tuỳ chỉnh hoặc KSU)
   - `boot.img` / `boot-gz.img` / `boot-lz4.img` — boot image theo từng định dạng nén

> 💡 Sản phẩm mặc định là Actions Artifacts, không tự publish Release. Run lỗi sẽ có thêm log build (`Build-Logs`) và bản ghi xung đột patch (`Rejects`) để debug.

## 🔧 Ghim commit tuỳ chỉnh

File [`config/config`](config/config) cho phép ghim commit cụ thể cho SUSFS và SukiSU-Nova — hữu ích khi upstream update gây lỗi, hoặc khi SUSFS và SukiSU-Nova lệch phiên bản làm build fail. Hash commit lấy từ trang commit history của từng repo (xem phần English ở trên cho link).

## 🙏 Lời cảm ơn

- [osm0sis/AnyKernel3](https://github.com/osm0sis/AnyKernel3)
- [zzh20188/GKI_KernelSU_SUSFS](https://github.com/zzh20188/GKI_KernelSU_SUSFS) / [WildKernels/GKI_KernelSU_SUSFS](https://github.com/WildKernels/GKI_KernelSU_SUSFS)
- [LingLuo17/AnyKernel3](https://github.com/LingLuo17/AnyKernel3) — nền của repo này, và [LingLuo17/susfs4ksu](https://github.com/LingLuo17/susfs4ksu) (fork SUSFS mà workflow đang dùng)
- [SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova) / [BakaSU](https://bakasu.org/) / [FinaSU](https://github.com/LyraVoid/FinaSU)
- [SUSFS](https://gitlab.com/simonpunk/susfs4ksu)

<div align="center">

## ⚠️ Miễn trừ trách nhiệm

</div>

- Flash kernel không làm mất bảo hành, nhưng luôn có rủi ro brick máy. Hãy nhớ:
- 💾 Sao lưu dữ liệu
- 🧠 Hiểu rủi ro trước khi tiếp tục

- Nhớ sao lưu **boot image gốc** của hệ thống trước khi flash.

- Nếu flash AnyKernel3 khiến máy vào bootloop hoặc không boot được, vào BootLoader và flash lại boot image gốc.

- Tôi không chịu trách nhiệm cho bất kỳ vấn đề nào do flash kernel gây ra.

<div align="center">

# **🚨 Tự chịu rủi ro khi sử dụng!**

</div>
