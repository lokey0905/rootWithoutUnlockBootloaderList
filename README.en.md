# Android Boot Chain & Root Vulnerability Research

**Languages:** [Traditional Chinese](README.md) | English

A maintained Android platform security research knowledge base tracking Linux kernel, GPU, bootloader, verified-boot, and temporary-root vulnerabilities. It collects upstream references, patch information, affected-device and firmware conditions, community reports, and independently verified results.

This project is intended for security research, risk tracking, patch comparison, and defensive assessment. It is not an unlocking service and does not sell exploits.

> Use this information only on devices, firmware, and environments that you own or are authorized to test.
>
> AI-assisted organization: GPT-5.6 sol with daybreak. Technical conclusions remain subject to source and maintainer review.
>
> Last reviewed: 2026-12-19 (Asia/Taipei)

The [Traditional Chinese README](README.md) is the canonical detailed report. This English edition provides the project scope, evidence model, research index, and links to the maintained device matrices without duplicating every fast-changing row.

## Project scope

- Track public CVEs, upstream fixes, public PoCs, and follow-on attack-chain research.
- Record Android device, SoC, kernel, firmware, and patch-level applicability.
- Separate maintainer testing from upstream documentation, community reports, source or firmware analysis, and unverified inference.
- Preserve exact device and firmware boundaries. A support-list entry, matching SoC, or matching kernel major version does not prove exploitability.
- Track temporary root, bootloader state, Verified Boot, Qualcomm ABL / GBL, MediaTek boot chains, AVB, TEE, KeyMint, and attestation-related risks.

## Evidence status

| Status | Meaning |
| --- | --- |
| `Verified / Tested` | The maintainer reproduced the stated result on the recorded device, firmware, and tool combination. |
| `Tested - Not reproduced` | A test was performed but the result was not reproduced. This does not prove that the device or firmware is unaffected. |
| `Upstream documented` | An original project, vendor bulletin, patch commit, or research publication documents the claim; this repository may not have reproduced it. |
| `Community reported` | A third party reported the result. A single report is not treated as confirmation. |
| `Reverse-engineered` | The maintainer independently derived the technical fact from public source, lawfully obtained firmware or applications, or owned devices. It does not mean third-party implementation code was copied. |
| `Potentially affected` | Applicability is inferred from the SoC, kernel branch, component, or code path and still requires exact-version and device validation. |
| `Unverified` | Available evidence is insufficient or the maintainer has not tested the claim. |

## Research methodology

The project primarily uses public CVEs, vendor security bulletins, upstream source and patches, public research, and public PoC documentation. Some interoperability, API, protocol, boot-chain, and device-behavior information comes from independent analysis of maintainer-owned devices or lawfully obtained firmware and applications.

Original links, commits, build conditions, and firmware boundaries are retained where possible. Tested, reported, reverse-engineered, inferred, and unverified results are kept distinct.

## Ongoing maintenance

Maintenance includes:

- new CVE and exploit-technique tracking;
- affected-device and firmware matrix updates;
- upstream patch-status tracking;
- device-test results;
- reference corrections;
- reclassification of community reports after additional evidence appears;
- updates when an upstream project is patched, deprecated, or archived.

## Content provenance

- Unless stated otherwise, the prose, comparisons, table structure, and Mermaid diagrams are this project's own synthesis and arrangement.
- External PoCs, source repositories, articles, product pages, trademarks, and short quotations remain subject to their original licenses and rights. Linking to them does not relicense them.
- This repository currently contains no third-party logos, product photos, screenshots, APKs, boot images, or other binary assets.
- Translated or reformatted upstream lists are explicitly attributed and retain their upstream licensing boundary.

## Related projects

### awesome-temporary-root

- Project: [fynks/awesome-temporary-root](https://github.com/fynks/awesome-temporary-root) (MIT License)
- Web index: <https://awesome-temporary-root.pages.dev>

`awesome-temporary-root` is a community-maintained resource list for current-boot root on locked bootloaders. It indexes DirtyFrag, GhostLock, CVE-2026-98260, CVE-2026-64560, CVE-2026-99491, and CVE-2025-21479 loaders and device-specific ports by brand, together with KernelSU-family managers, compatible modules, firmware and recovery resources, an FAQ, and a separate list of bootloader-unlock and boot-chain tools.

It answers "which loader supports which exact model, build, and `uname -r`", while this project focuses on vulnerability mechanics, attack-chain position, upstream patch boundaries, and evidence classification. Its device tables are upstream claims or user reports; this project uses them only as a discovery index and does not promote them to `Verified / Tested`. The list itself warns that multi-device repacks can bundle extra code, so loaders should be obtained from their original upstream projects.

## 1. Known vulnerabilities and attack chains

This table is an index. See the matching section in the [canonical report](README.md#1-已知漏洞與攻擊鏈總覽) for the detailed analysis, conditions, and references.

| Section | Vulnerability or project | Class | Android relevance | Evidence status |
| --- | --- | --- | --- | --- |
| 1.1 | CVE-2025-21479 | Qualcomm Adreno GPU micronode memory corruption; in CISA KEV since 2025-06-03 | The original `cheese` PoC targets Meta Quest 3 / 3S; phone ports are device-specific. Applicability depends on GPU generation, firmware, and actual patch state, not only the security patch level | `Upstream documented`; device success includes `Community reported` evidence |
| 1.2 | ABL Cmdline Injection | Qualcomm fastboot OEM input propagated into the kernel command line | Can force `SELinux permissive`; normally requires a second privilege-escalation component for complete root | `Upstream documented` patches; some exploit combinations are `Community reported` |
| 1.3 | gbl_root_canoe | Qualcomm GBL / UEFI / ABL / efisp boot-chain manipulation | Targets newer Qualcomm boot chains and provides fake-lock / custom fastboot behavior; the upstream deployment itself requires an unlocked bootloader and root | `Upstream documented`; device applicability remains version-specific |
| 1.4 | oppo-mtk-fastboot-unlock | MediaTek / OPlus Preloader and LK workflow | Can expose fastboot or alter the unlock path on explicitly supported firmware | `Upstream documented` |
| 1.5 | fenrir / kaeru | MediaTek secure-boot-chain control and lock-state spoofing | `fenrir` targets an unverified `bl2_ext` path; `kaeru` injects device-specific LK payloads | `Upstream documented` / `Reverse-engineered` |
| 1.6 | CVE-2022-0847, Dirty Pipe | Linux kernel local privilege escalation | Historical Android temporary-root case; exact kernel and mitigation conditions apply | `Upstream documented` |
| 1.7 | CVE-2026-43499, GhostLock | Linux futex / rtmutex use-after-free | Present since v2.6.39, so 5.10, 5.15, 6.1, 6.6, and 6.12 Android kernels are candidates; Android arm64 adaptation frameworks and exact-firmware profiles are public | `Upstream documented`. Android SPL `2026-11-05` (Locking, High EoP). Public Android device adaptations exist. |
| 1.8 | CVE-2026-46242, Bad Epoll | Linux epoll / eventpoll race and use-after-free | Introduced in v6.4 and backported into stable 5.15.209-5.15.221 and 6.1.175-6.1.177; affected 5.15 / 6.1 / 6.6 / 6.12 kernels require patch-state review; a general Android root chain is not confirmed here | Android SPL `2026-11-05` (Fs, High EoP). `Potentially affected` / `Unverified` for most Android devices. |
| 1.9 | CVE-2026-21385 | Qualcomm Display / Graphics memory corruption | Android and Qualcomm bulletins document the issue; no complete public Android root PoC is confirmed here | `Upstream documented` |
| 1.10 | CVE-2026-43284, DirtyFrag | Linux XFRM / ESP page-cache write | Public Android-oriented chains and KMI-specific tooling exist; the related Fragnesia variant (CVE-2026-46300) has separate fixes | `Upstream documented`. Android SPL `2026-11-05` covers CVE-2026-43284 (Networking, High EoP). CISA added CVE-2026-46300 to KEV on 2026-10-28. |
| 1.11 | CVE-2026-64560 | POSIX CPU timer non-leader exec use-after-free | Public Xiaomi-oriented ports show active N-day adaptation; shares the introducing commit with CVE-2026-98260 but is a separate bug with separate fixes | `Upstream documented`. Android SPL `2026-11-05` (Kernel, High EoP). In-the-wild use remains unconfirmed here. |
| 1.12 | CVE-2026-98260 | POSIX CPU timer cleanup use-after-free after non-leader `exec()` | Public Linux LPE and Android exact-build root / KernelSU chains now exist. The mainline fix shipped in Linux `7.3`. See the table below for stable backports. | `Upstream documented`. Device reports are build-specific. The November and December 2026 Android bulletins do not list this CVE. |
| 1.13 | CVE-2026-99491 | Linux Wacom HID use-after-free caused by a TOCTOU race | Project authors describe specific Android builds. CVE-2026-98499 is a separate information disclosure issue. | The maintainer has not independently reproduced these reports. The November and December 2026 Android bulletins list neither CVE. |
| 1.14 | Qualcomm Hawi | Boot verification, persistent unlocking, and fake relocking | The project identifies both SM8950 and SM8975 platforms. The case discussion focuses on SM8975. | `Upstream documented` features and `Community reported` observations. Hardware attribution and independent reproduction remain `Unverified`. |
| 1.15 | [CVE-2026-143204](#115-cve-2026-143204-use-after-rebirth) | Linux TCP local privilege escalation | Kim and the RebirthRoot author report different starting privileges. All eight ACK base branches include both fixes. | `Upstream documented`. The maintainer has not independently reproduced either result. |
| 1.16 | [CVE-2026-145930](#116-cve-2026-145930-dirty-wrap) | Dirty Wrap, Linux kTLS page-cache corruption | The DirtyWrap-Android author reports temporary root on one OnePlus phone running Android 16. | `Upstream documented`. Independent reproduction and the bootloader state remain unverified. |

### 1.1 CVE-2025-21479 references

- [zhuowei/cheese](https://github.com/zhuowei/cheese) (original target: Meta Quest 3 / 3S)
- [sarabpal-dev/cheese-cake](https://github.com/sarabpal-dev/cheese-cake) (phone port, work in progress)
- [Canonical section](README.md#11-漏洞-1cve-2025-21479qualcomm-adreno-gpu-micronode-記憶體破壞)

### 1.2 Qualcomm ABL command-line injection references

- [set-gpu-preemption upstream fix](https://git.codelinaro.org/clo/la/abl/tianocore/edk2/-/commit/fb8e864254cdc370670233e3cb73a2b18ff33c9f)
- [set-hw-fence-value upstream fix](https://git.codelinaro.org/clo/la/abl/tianocore/edk2/-/commit/78297e8cfe091fc59c42fc33d3490e2008910fe2)
- [Magica](https://github.com/vvb2060/Magica) (archived; Android 10-16 only, as Android 17 enforces UID transitions with SafeSetID)
- [Canonical section](README.md#12-漏洞-2abl-cmdline-injectionfastboot-oem--abl-命令列注入漏洞鏈)

Patch-state note: most Xiaomi devices were observed to be fixed in the February 2026 security update, but some devices on the `2026-02-01` patch level remained exploitable. Treat the exact device, firmware, and ABL build as decisive rather than the patch month alone.

`SELinux permissive` is not equivalent to root. It removes or weakens a mandatory-access-control boundary, but a separate high-privilege service, kernel primitive, vendor component, or comparable second stage is normally required to obtain `uid 0` or equivalent control.

### 1.3 Qualcomm GBL / UEFI references

- [SuperTurtleDev/gbl_root_canoe](https://github.com/SuperTurtleDev/gbl_root_canoe) (formerly `superturtlee/gbl_root_canoe`)
- [Android Generic Bootloader documentation](https://source.android.com/docs/core/architecture/bootloader/generic-bootloader)
- [GBL fastboot documentation](https://android.googlesource.com/platform/bootable/libbootloader/+/refs/heads/main/gbl/docs/gbl_fastboot.md)

### 1.4 MediaTek / OPlus references

- [Shocked-Cat/oppo-mtk-fastboot-unlock](https://github.com/Shocked-Cat/oppo-mtk-fastboot-unlock)
- [Upstream support list](https://github.com/Shocked-Cat/oppo-mtk-fastboot-unlock/blob/main/support_list.md)

The canonical report contains an independently written factual snapshot dated 2026-10-25 and links to the complete upstream support list. It does not reproduce or translate the upstream device and chipset table, and upstream results are labeled `Upstream documented` rather than `Verified / Tested`.

### 1.5 MediaTek secure-boot and fake-lock references

- [R0rt1z2/fenrir](https://github.com/R0rt1z2/fenrir)
- [R0rt1z2/kaeru](https://github.com/R0rt1z2/kaeru)
- [kaeru board source](https://github.com/R0rt1z2/kaeru/tree/main/board)

`fenrir` was archived by its owner on 2026-09-20 and is marked deprecated. Its support information is retained as a historical snapshot. The `kaeru` fake-lock matrix is based on source review at a pinned commit and is not treated as device testing.

### 1.6-1.13 kernel and graphics references

- [Dirty Pipe technical write-up](https://dirtypipe.cm4all.com/)
- [DirtyPipe-Android](https://github.com/polygraphene/DirtyPipe-Android)
- [GhostLock original exploit source](https://github.com/NebuSec/CyberMeowfia/tree/main/IonStack/CVE-2026-43499/exploit)
- [GhostLock Android adaptation framework](https://github.com/Linuxoid-cn/CVE-2026-43499-Poc-Analysis)
- [Root-My-Galaxy](https://github.com/BuSung-dev/Root-My-Galaxy)
- [Bad Epoll](https://github.com/J-jaeyoung/bad-epoll)
- [Android Security Bulletin, March 2026](https://source.android.com/docs/security/bulletin/2026/2026-03-01)
- The [November 2026 Android Security Bulletin](https://source.android.com/docs/security/bulletin/2026/2026-11-01) lists the kernel fixes for sections 1.7, 1.8, 1.10 (CVE-2026-43284) and 1.11 under the 2026-11-05 security patch level (SPL). Check the installed firmware separately to confirm a device received the update.
- [DFRoot](https://github.com/diabl0w/DFRoot)
- [GhostSam](https://github.com/snothin/GhostSam)
- [Fragnesia, CVE-2026-46300](https://www.cve.org/CVERecord?id=CVE-2026-46300)
- [Microsoft’s May 14, 2026 update](https://www.microsoft.com/en-us/security/blog/2026/05/08/active-attack-dirty-frag-linux-vulnerability-expands-post-compromise-risk/) reported no observed exploitation of Fragnesia at that time. Its separate telemetry on possible DirtyFrag or Copy Fail activity did not identify CVE-2026-43284 conclusively.
- CISA added Fragnesia (CVE-2026-46300) to its [Known Exploited Vulnerabilities catalog](https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json) on 2026-10-28. The entry does not establish when exploitation began or confirm exploitation of CVE-2026-43284 or any specific Android device. The November Android bulletin does not list CVE-2026-46300.
- [CVE-2026-64560 analysis](https://nebusec.ai/buglist/CVE-2026-64560/)
- [InfinityCore original CVE-2026-98260 research](https://github.com/V4bel/InfinityCore)
- [CVE-2026-98260 trigger and branch analysis](https://github.com/villager1314/CVE-2026-98260-Analysis)
- [Shark CVE-2026-98260 OnePlus / POCO chain](https://github.com/kpgc10kai/Shark-en)
- [CVE-2026-98260 Xiaomi 17 Pro Max chain](https://github.com/starriv/CVE-2026-98260-Xiaomi-17-Pro-Max)
- [SamTimer CVE-2026-98260 Galaxy S24 chain](https://github.com/Leo141212/SamTimer)
- [o3root Wayback snapshot (repository removed)](http://web.archive.org/web/20261025135217/https://github.com/zsw125/o3root)
- [CVE-2026-98260 record](https://www.cve.org/CVERecord?id=CVE-2026-98260)
- [CVE-2026-98260 mainline fix](https://git.kernel.org/stable/c/acb03d3881818581052924a9bbbe92b8741ed448)
- [CVE-2026-99491 record](https://www.cve.org/CVERecord?id=CVE-2026-99491)
- [CVE-2026-99491 stable fix matrix](https://kernel-team.pages.debian.net/kernel-sec/CVE-2026-99491.html)
- [Linux 5.15.226 changelog](https://cdn.kernel.org/pub/linux/kernel/v5.x/ChangeLog-5.15.226) (the Debian matrix omits the 5.15 branch)
- [CVE-2026-98499 record](https://www.cve.org/CVERecord?id=CVE-2026-98499)
- [CVE-2026-99491 Android 5.15 exploit](https://github.com/woshigenm/CVE-2026-99491)
- [CVE-2026-99491 Android 6.18 / 6.12 ports](https://github.com/Yunnijian/CVE-2026-99491)
- [CVE-2026-99491 YLP-W00 port](https://github.com/Aoki-Shinshi/CVE-2026-99491-FANXIAOCHAO)
- [uhidroot combined CVE-2026-99491 / CVE-2026-98499 tool](https://github.com/aapplle/uhidroot)

**Android security patch levels (§§1.12–1.13)**

As of 2026-12-16, neither the [November 2026](https://source.android.com/docs/security/bulletin/2026/2026-11-01) nor the [December 2026](https://source.android.com/docs/security/bulletin/2026/2026-12-01) Android Security Bulletin explicitly lists CVE-2026-98260, CVE-2026-99491, or CVE-2026-98499. These bulletins alone cannot establish whether a vendor has backported a fix to a particular build. Check the vendor advisory and firmware record for that build.

**Upstream Linux fixes**

The Linux CNA records for [CVE-2026-98260](https://www.cve.org/CVERecord?id=CVE-2026-98260) and [CVE-2026-99491](https://www.cve.org/CVERecord?id=CVE-2026-99491) list the first releases containing each fix by branch. A dash means the record lists no separate stable fix for that branch. Check the vendor's source or advisory for OEM backports.

| Linux branch | CVE-2026-98260 | CVE-2026-99491 |
| --- | --- | --- |
| Stable `5.10.y` | `5.10.275` | `5.10.275` |
| Stable `5.15.y` | `5.15.226` | `5.15.226` |
| Stable `6.1.y` | `6.1.191` | `6.1.193` |
| Stable `6.6.y` | `6.6.158` | `6.6.163` |
| Stable `6.12.y` | `6.12.112` | `6.12.117` |
| Stable `6.18.y` | `6.18.54` | `6.18.61` |
| Stable `7.2.y` | `7.2.8` | — |
| Stable `7.3.y` | — | `7.3.2` |
| Mainline | `7.3` | `7.4-rc1` |

For CVE-2026-98260, a vulnerable version range indicates that the affected code path may be present; it does not prove that a generic Android exploit works on every GKI device. OEM backports, allocator behavior, mitigations, and exact-build offsets remain decisive. Public projects such as `Shark`, the Xiaomi 17 Pro Max chain, and `SamTimer` document exact-build current-boot root and KernelSU chains, while the original researcher reports a Galaxy S26 Ultra `untrusted_app`-to-root result whose Android exploit source has not yet been released. The previously cited `o3root` repository and its owner account returned 404 on 2026-11-30 and are no longer treated as an available public implementation.

The [Linux CNA record for CVE-2026-99491](https://www.cve.org/CVERecord?id=CVE-2026-99491) describes a time-of-check to time-of-use (TOCTOU) race involving concurrent removal and access. Linux introduced the affected change in mainline 3.14 and backported it to 3.13.8. The mainline fix first appeared in `7.4-rc1`. CVE-2026-98499 is a separate Wacom HID out-of-bounds read with its own patch history.

**Android security boundaries and test evidence for §1.13**

- The [Android application sandbox](https://source.android.com/docs/security/app-sandbox) separates apps using user and group identities. [SELinux](https://source.android.com/docs/security/features/selinux/concepts) also restricts access by domain. AOSP's [`shell.te` on main](https://android.googlesource.com/platform/system/sepolicy/+/refs/heads/main/private/shell.te) describes SELinux policy for the `shell` domain. Results from that domain do not establish equivalent access for ordinary apps.
- The [Android 15 / 6.6 arm64 GKI configuration](https://android.googlesource.com/kernel/common/+/refs/heads/android15-6.6/arch/arm64/configs/gki_defconfig) documents UHID and Wacom HID settings for that branch. Kernel configuration alone cannot establish a process's access to a device interface. Compare [GKI release records](https://source.android.com/docs/core/architecture/kernel/gki-release-builds) with the vendor's policy and patch history for the tested firmware.
- [§1.13.3 of the Chinese report](README.md#1133-android-公開利用狀態) distinguishes project authors' reports from community observations. The maintainer has not independently reproduced these results. A model name alone does not identify a kernel build.

### 1.14 Qualcomm SM8975 / Hawi boot-chain verification flaw and fake relocking (gbl_root_hawi / qc-hawi-customloader)

[Qualcomm AI Hub](https://aihub.qualcomm.com/jobs/jgzql0xxg) identifies SM8975 as the Snapdragon 8 Elite Extreme Gen 6 and lists a reference build with the `Hawi.LA` prefix. The [Chinese README for gbl_root_hawi](https://github.com/cvhhji/gbl_root_hawi/blob/d9a0f4b4d864d2e7e8ecf9ffff4d281ec06c56ff/README_zh.md#L18) names **SM8950** and **SM8975** as platforms the project recognizes. This section focuses on SM8975 reports. Platform identification does not establish that every device has been tested or that the two platforms share a root cause, affected firmware range, or patch status.

| Source | What the authors report | Evidence limits |
| --- | --- | --- |
| `gbl_root_hawi` | The authors describe fake relocking in an environment with existing root access and recommend an unlocked device for their project. | That recommendation applies to this project only. It does not establish that a factory-locked device can obtain root directly. |
| [qc-hawi-customloader](https://github.com/XingChenRS/qc-hawi-customloader/blob/689a5ed201ceead5c95f2417c9d6e44ba0be98df/README.md) | The authors report testing with pre-existing temporary root. They describe a boot verification failure and separately report an unlocked state that persisted across reboots. | Initial privileges do not establish the initial bootloader state. The persistence claim concerns the unlock state only. The maintainer has not independently reproduced either result. |

The video linked in the [December 5 community post](https://t.me/MlgmXyysd_bibilailai/3503) discusses whether an unlocked bootloader stays unlocked after a reboot (02:05–02:35). Persistent unlocking concerns the bootloader state. It does not establish that temporary root access also persists. *Fake relocking* describes a previously unlocked device that appears locked again while its boot policy still differs from the expected locked policy.

[Android permits a user-configured root of trust on supported devices](https://source.android.com/docs/security/features/verifiedboot/device-state), so a different signing key alone does not establish spoofing. Evaluate the [attested boot state and key](https://source.android.com/docs/security/features/keystore/attestation) against the expected device policy.

The `qc-hawi-customloader` authors attribute the reported verification issue to TrustZone. The available evidence does not distinguish a silicon defect from a problem in ROM or updatable firmware. As of 2026-12-16, this report has not identified a corresponding Qualcomm advisory, CVE, or first fixed firmware release.

Sharing code with Canoe does not establish a common root cause. The GBL cases in [§1.3](README.md#13-漏洞-3gbl--uefi-secure-boot-chain-類漏洞鏈gbl_root_canoe) and [§2.4](README.md#24-qualcomm-gbl--uefi-boot-chain-操控與解鎖狀態風險) and the candidate devices in [§3.5](README.md#35-snapdragon-8-elite-gen-5--snapdragon-8-gen-5-gbl-候選裝置) of the Chinese report are tracked separately. See [§1.14 in the detailed report](README.md#114-漏洞-14qualcomm-sm8975--hawi-啟動鏈驗證缺陷與偽回鎖gbl_root_hawi--qc-hawi-customloader).

### 1.15 CVE-2026-143204 (Use-After-Rebirth)

The Linux kernel CVE team published [CVE-2026-143204](https://www.cve.org/CVERecord?id=CVE-2026-143204) on 2026-12-03. When a TCP socket changes between listening and connected roles, the kernel can retain stale state from the previous role. The resulting use-after-free can lead to local privilege escalation.

#### 1.15.1 Android evidence

Both accounts are first-party reports (`Upstream documented`). The maintainer has not independently reproduced either result. The two tests began with different privileges.

| Source and test environment | Starting privileges | Reported result and limits |
| --- | --- | --- |
| [Hyunwoo Kim](https://www.openwall.com/lists/oss-security/2026/12/09/12), Samsung Galaxy S26 Ultra on One UI 9.5 Beta | Ordinary app sandbox (`untrusted_app`) | Kim reported root. The announcement does not establish the initial bootloader state, persistence across reboots, or remote attestation results. |
| [xplicit-dev/RebirthRoot](https://github.com/xplicit-dev/RebirthRoot), Nothing Phone (2) on Android 16 | Previously authorized `shell` context | The author reported temporary root without unlocking the bootloader. Root was lost on reboot. The README lists one test environment and does not establish equivalent privileges for ordinary apps. |

Kim attributes the Android result to `CVE-2026-143204`. The RebirthRoot author explicitly excludes `CVE-2026-143466`, a separate issue in the same study. Neither report establishes that the results apply to other firmware on the same model or to all devices on the same kernel branch.

#### 1.15.2 Linux and Android patches

| Linux branch | First fixed releases in the [Linux CNA record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/143xxx/CVE-2026-143204.json) |
| --- | --- |
| Mainline | `7.4-rc1` (`8cc3aef0cb19`) |
| Stable | `6.1.194`, `6.6.164`, `6.12.120`, `6.18.66`, and `7.3.7` |
| `5.10.y` and `5.15.y` | The CNA lists no fixed release for either branch. Upstream maintenance ended on 2026-12-01 with [5.10.276](https://lkml.iu.edu/hypermail/linux/kernel/2612.0/00234.html) and [5.15.227](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2612.0/00246.html). |

**Android Common Kernel (ACK) maintenance continued.** [AOSP's support schedule](https://source.android.com/docs/core/architecture/kernel/android-common) lists 2027-07-01 for the two 5.10 base branches and 2028-07-01 for the two 5.15 branches. All eight base branches in the table received both fixes.

[Follow-up `404381b4f105`](https://github.com/torvalds/linux/commit/404381b4f1053a271a85679cc76a543b10ae043e) names the original fix `8cc3aef0cb19` in its `Fixes` tag. The table tracks both sets of backports under Android Bug `595327686`. Each date is the UTC merge date for both changes on the listed ACK base branch.

| ACK base branch | Original fix | Follow-up | Merged (UTC) |
| --- | --- | --- | --- |
| `android12-5.10` | [`16ed54c15039`](https://android.googlesource.com/kernel/common/+/16ed54c15039f6afa3e689e138b56cc0de6ae3cd) | [`66c49c558df9`](https://android.googlesource.com/kernel/common/+/66c49c558df972e2fef9c21a0e37863f36d52b11) | 2026-12-10 |
| `android13-5.10` | [`d071475a5e92`](https://android.googlesource.com/kernel/common/+/d071475a5e924c587540d6a6131ff3c5211e3026) | [`0e656aab2eb1`](https://android.googlesource.com/kernel/common/+/0e656aab2eb117e3c0bbe22dfe201314f7c14c8e) | 2026-12-10 |
| `android13-5.15` | [`cba3f5874b98`](https://android.googlesource.com/kernel/common/+/cba3f5874b98a489bea442c2bb59db0115a22b82) | [`4c53d88168e7`](https://android.googlesource.com/kernel/common/+/4c53d88168e727a5a5f0f547bea6ded30539058e) | 2026-12-10 |
| `android14-5.15` | [`009a9e714a8b`](https://android.googlesource.com/kernel/common/+/009a9e714a8b9eac8cdbcd53ac9fa16c6470692c) | [`d93c9fe55230`](https://android.googlesource.com/kernel/common/+/d93c9fe55230e6e1fe16e7b7d4836b9a1fd3f68f) | 2026-12-10 |
| `android14-6.1` | [`f7c985ac7fb5`](https://android.googlesource.com/kernel/common/+/f7c985ac7fb508c9118306008dc9e89b726664ff) | [`bb97189217d6`](https://android.googlesource.com/kernel/common/+/bb97189217d6c9d37199edd0eae0c3960f645e3d) | 2026-12-10 |
| `android15-6.6` | [`1d25b662eb2d`](https://android.googlesource.com/kernel/common/+/1d25b662eb2dc22e9112b061ea0d6289641af00f) | [`17e911df9416`](https://android.googlesource.com/kernel/common/+/17e911df94167eb60af4be8b5523b1eac8eb157b) | 2026-12-14 |
| `android16-6.12` | [`37d6cc3e775e`](https://android.googlesource.com/kernel/common/+/37d6cc3e775e6eca207864b79546b2d4eaf28be7) | [`4ac959efdf56`](https://android.googlesource.com/kernel/common/+/4ac959efdf56eabb2d4bc83fd5f3a5256c734cff) | 2026-12-10 |
| `android17-6.18` | [`49ab5dd7eed5`](https://android.googlesource.com/kernel/common/+/49ab5dd7eed5fb484672a0d4ab9f4b6f98eb3d59) | [`d571e75fd5ca`](https://android.googlesource.com/kernel/common/+/d571e75fd5cad296143a0132689060aa6f70d2bc) | 2026-12-10 |

The [GKI image release](https://source.android.com/docs/core/architecture/kernel/gki-releases) and the vendor's OTA rollout have separate timelines. Check the vendor's release records for the specific firmware to determine its patch status.

#### 1.15.3 Public status

| Item | Evidence as of 2026-12-18 |
| --- | --- |
| Research publication | Kim published the Ubuntu proof of concept. For Android, Kim published only a hash and stated that release would follow a fix on Galaxy devices. RebirthRoot is a separate implementation. |
| Scope of fixes | Kim states that the fixes for the two CVEs in the original study address most issues in the broader class. Remaining issues in that class do not establish that the fix for this CVE failed. |
| Android security patch level (SPL) | Neither the December 2026 [Android Security Bulletin](https://source.android.com/docs/security/bulletin/2026/2026-12-01) nor [Samsung's December update](https://security.samsungmobile.com/securityUpdate.smsb) explicitly lists this CVE. Those bulletins alone cannot establish the first applicable SPL or the patch status of a specific build. |

#### 1.15.4 References

- [Hyunwoo Kim's oss-security announcement](https://www.openwall.com/lists/oss-security/2026/12/09/12) and the `V4bel/UAR` research notes document the original test and publication scope.
- The `xplicit-dev/RebirthRoot` README and the accompanying `xplicit-dev/CVE-2026-143204-UAR-Android` porting notes come from the same author. They do not constitute two independent tests.
- AOSP Gerrit records the [original fix](https://android-review.googlesource.com/q/project:kernel/common+change:If2933615192c53d7501b38f79b370090a4506207) and the [follow-up](https://android-review.googlesource.com/q/project:kernel/common+change:Ie4d7d1be409497344603b3bd838613bfd098b54c) by branch. See also [§1.15 of the Chinese report](README.md#115-漏洞-15cve-2026-143204use-after-rebirthlinux-tcp-本機提權).

### 1.16 CVE-2026-145930 (Dirty Wrap)

> **Evidence as of 2026-12-19** — `Upstream documented`. The author of [HoneyWhiteCloud/DirtyWrap-Android](https://github.com/HoneyWhiteCloud/DirtyWrap-Android) documents one Android hardware test. The maintainer has not independently reproduced the result. The bootloader state during testing remains unverified.

[CVE-2026-145930](https://www.cve.org/CVERecord?id=CVE-2026-145930) was disclosed on 2026-12-16. Incorrect write-position tracking in the Linux kernel TLS subsystem (kTLS) can let an unprivileged local process modify [cached pages of read-only files](https://access.redhat.com/security/cve/cve-2026-145930), compromising data integrity and potentially allowing local privilege escalation.

#### 1.16.1 Android evidence

The author reports temporary root on a OnePlus phone running Android 16 and records a change in SELinux mode from `Enforcing` to `Permissive`. According to the author, rebooting cleared the temporary privileges and restored `Enforcing`. The author compiled builds for other kernel module interface (KMI) versions but did not test those builds on hardware.

This report documents a research demonstration of Android runtime privilege escalation. The author does not specify the bootloader state or remote integrity verdict. The demonstration alone does not establish exploitation in the wild.

#### 1.16.2 Linux and Android patches

The [Linux CNA record](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/145xxx/CVE-2026-145930.json) and [original disclosure](https://www.openwall.com/lists/oss-security/2026/12/16/3) trace the change to mainline `4.20`. [Mainline fix `80a141905909`](https://github.com/torvalds/linux/commit/80a141905909ae1f46938180e7fb8c7291363c9a) first appeared in `7.4-rc6`. The table pairs the first fixed releases on four stable branches with Android Common Kernel (ACK) tags created on 2026-12-15 that include the fix. Linux stable `7.3.9` also includes it.

| ACK branch | First fixed Linux stable release | ACK source tag |
| --- | --- | --- |
| `android14-6.1-lts` | `6.1.195` | [`android14-6.1.195_r00`](https://android.googlesource.com/kernel/common/+/refs/tags/android14-6.1.195_r00) |
| `android15-6.6-lts` | `6.6.165` | [`android15-6.6.165_r00`](https://android.googlesource.com/kernel/common/+/refs/tags/android15-6.6.165_r00) |
| `android16-6.12-lts` | `6.12.122` | [`android16-6.12.122_r00`](https://android.googlesource.com/kernel/common/+/refs/tags/android16-6.12.122_r00) |
| `android17-6.18-lts` | `6.18.68` | [`android17-6.18.68_r00`](https://android.googlesource.com/kernel/common/+/refs/tags/android17-6.18.68_r00) |

**GKI configuration and code fixes are separate.** In [January](https://android.googlesource.com/kernel/common/+/1f6e8eeef37edcf35c217e05cad07dfd3a827240) and [March 2026](https://android.googlesource.com/kernel/common/+/a5d39a82956df4776a1811f2dfca3dbd96e1ea27), AOSP reverted changes that had enabled kTLS as a GKI module. Those configuration changes predate this fix and do not establish the configuration of every vendor build.

#### 1.16.3 Public status

| Item | Evidence as of 2026-12-19 |
| --- | --- |
| Android security patch level (SPL) | The [December 2026 Android Security Bulletin](https://source.android.com/docs/security/bulletin/2026/2026-12-01) was published on December 7, before disclosure, and does not explicitly list this CVE. |
| Vendor firmware | The ACK tags establish source integration. Confirm delivery to a given device against the vendor's advisories and firmware release records. |

## 2. Potential follow-on attack techniques

These sections cover several stages of device and service security. The starting conditions vary by case. For example, §2.2 examines server-side verification, while §2.7 assumes kernel-level access.

| Section | Technique | Required position | Primary risk | Evidence boundary |
| --- | --- | --- | --- | --- |
| 2.1 | Local trust-state spoofing | Existing root, system, or boot-chain control | Local apps may receive a state that differs from the real device state | Server-side hardware verification remains a separate boundary |
| [2.2](#22-remote-key-attestation-rka-and-relay-attacks) | Remote Key Attestation (RKA) relay | An intermediary can influence which device produces the attestation. | A valid, fresh response may describe a different device. | The author reports a demo. The signing environment and the reason for the verdict remain unverified. |
| 2.3 | ADB or agent-assisted forensic acquisition | Authorized device access, debugging, agent installation, or elevated access | Expansion from logical acquisition to app-private or filesystem data | Root does not automatically export hardware-protected keys |
| 2.4 | Qualcomm GBL / UEFI boot-chain manipulation | A vulnerable ABL / GBL / efisp path and device-specific access | Boot state, fastboot behavior, or lock-state presentation may change | SoC family alone is insufficient evidence |
| 2.5 | Qualcomm AVB / NO_AVB state manipulation | Root or another primitive capable of writing boot-chain partitions | Modified ABL / GPT / UEFI paths may produce nonstandard unlock or fake-lock states | OEM RPMB, KeyMint, anti-rollback, and firmware conditions still apply |
| 2.6 | MediaTek LK certificate bypass and unlock-state modification | Root, BROM / Preloader / DA access, or another LK write primitive | A patched LK may expose standard unlock handling or force an unlocked policy | The certificate parser, LK build, anti-rollback, and OEM state storage must match |
| 2.7 | Biometric AuthToken abuse | Kernel-level (EL1) read/write access in the study environment | PIN recovery and potential exposure of credential-encrypted (CE) data | The eight confirmed devices used Gatekeeper. Results depend on the vendor implementation and firmware. |
| 2.8 | TEE / RKP identity extraction or signing abuse | Root, kernel, or boot-chain control plus a vulnerable device-specific path | Keybox or attestation identity compromise and CSR signing abuse | Local access, backend certificate issuance, and later remote acceptance are separate gates |

### High-level attack-chain model

```mermaid
flowchart TD
    A["Public kernel, GPU, service, or boot-chain vulnerability"] --> B{"What control is actually obtained?"}
    B -->|"Runtime root / kernel"| C["Temporary privileged control"]
    B -->|"Boot-chain control"| D["Modified boot or lock-state behavior"]
    B -->|"Trigger only"| E["No confirmed privilege gain"]

    C --> F{"Device-specific second stage available?"}
    D --> F
    F -->|"No"| G["Impact remains bounded to the demonstrated primitive"]
    F -->|"Yes"| H["Attempt persistence, partition access, fake lock, TA access, or forensic acquisition"]

    H --> I{"Independent trust boundary still accepts the result?"}
    I -->|"No"| J["Attack chain stops at AVB, TEE, KeyMint, RKP backend, or remote verification"]
    I -->|"Yes"| K["Expanded device-control or trust-compromise impact"]
```

The diagram intentionally keeps temporary root, boot-chain modification, fake-lock presentation, TEE access, backend issuance, and remote acceptance as distinct stages. Success at one stage does not establish success at the next.

<a name="22-attestation-relay-research"></a>

### 2.2 Remote Key Attestation (RKA) and relay attacks

**Does a valid attestation describe the device that initiated the request?** This section uses [vocolboy/RemoteKeyAttestation](https://github.com/vocolboy/RemoteKeyAttestation/blob/master/README.md) to examine a man-in-the-middle scenario involving an on-device intermediary. It follows the project's use of the term RKA.

#### 2.2.1 Published research and demonstration

The [author's account](https://github.com/vocolboy/RemoteKeyAttestation/blob/master/README.md#L17-L41) dates the test to 2026-02-07 and describes a device with an unlocked bootloader, a customized TrickyStore component, and a remote signing service. The observations below are `Upstream documented`. The maintainer has not independently reproduced them.

| Source | What the author observed | What the observation establishes |
| --- | --- | --- |
| Google Play Integrity API Checker | The author reported only `BASIC` initially and `STRONG_INTEGRITY` later. | These are the author's terms for the displayed results. The corresponding [Google API labels](https://developer.android.com/google/play/integrity/verdicts) are `MEETS_BASIC_INTEGRITY` and `MEETS_STRONG_INTEGRITY`. |
| Key Attestation viewer | The viewer displayed `RemoteKeyProvisioner (RKP)`. | This is a clue to how the attestation certificate was provisioned. The display alone cannot identify the signing device or explain the change in the Play Integrity verdict. |

#### 2.2.2 Relay risk and trust boundaries

The [project's simplified diagram](https://github.com/vocolboy/RemoteKeyAttestation/blob/master/README.md#L45-L75) depicts RKA outside the device and separately from the Play Integrity backend. An intermediary can affect a request before the attestation is generated. If a different secure environment produces the attestation, the signature can be valid even though the attestation describes a different device.

The diagram below shows the verifier's decision. The author did not publish the internal architecture of the remote signing environment.

```mermaid
flowchart TD
    A["Device initiating the action"] --> B["Current request and session"]
    C["Secure environment producing the attestation"] --> D["Signed key and device properties"]
    B --> E{"Does the evidence bind both to the same device?"}
    D --> E
    E -->|"Sufficient evidence"| F["Apply the service's trust policy"]
    E -->|"Unresolved"| G["Correlate other signals or require additional verification"]
```

With [Android Key Attestation](https://developer.android.com/privacy-and-security/security-key-attestation), the verifier examines an X.509 certificate chain for the key. With a [standard Play Integrity request](https://developer.android.com/google/play/integrity/standard), the app sends its backend an integrity token. The app does not receive the underlying attestation certificate chain through that API.

#### 2.2.3 Relay, replay, and response substitution

| Risk | Question for the verifier |
| --- | --- |
| Relay | Even if the response was generated for this request, does it describe the device that initiated the action? |
| Replay | Did the response originate from an earlier request, or has it already been accepted? |
| Response substitution | Does the response belong to this action, app, and session? |

A single-use challenge helps detect stale responses. A relayed response can still contain the current challenge, so freshness and signature checks alone cannot rule out a relay.

#### 2.2.4 How RKP affects relay risk

With [Remote Key Provisioning (RKP)](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/security/rkp/README.md#certificate-provisioning-flow), a secure component on the device generates the attestation key pair. The backend validates the certificate signing request and issues a certificate for the public key. [Short-lived, per-app certificates](https://source.android.com/docs/security/features/keystore/attestation?hl=en#attestation_keys) limit how long a compromised attestation private key can be misused with its certificate. Certificate provenance alone cannot establish which device initiated an action.

[Guardsquare's analysis](https://www.guardsquare.com/blog/bypassing-key-attestation-api) notes that the transition to RKP was still underway at publication. It does not establish that all legacy certificates became invalid. The article uses boot-chain issues to illustrate how trust in the signing environment affects relay risk. The project does not say whether those issues applied to its demonstration. See [§2.8.5 of the Chinese report](README.md#285-社群回報的-google-rkp-部分緩解) for the distinction between boot state at provisioning and later runtime state.

#### 2.2.5 Backend monitoring and defenses

1. For direct key attestation, verify the trust anchor, certificate signatures, revocation status, and challenge. For Play Integrity, check the package name, timestamp, and request binding against [Google's verdict documentation](https://developer.android.com/google/play/integrity/verdicts). Standard requests use `requestHash`. Classic requests use `nonce`.
2. Where these signals are available, Guardsquare recommends checking for sudden spikes in the use of an attestation key, conflicting manufacturer or device attributes associated with that key, and unexpected changes in the environment during a session.
3. [Some older devices share attestation signing keys](https://source.android.com/docs/compatibility/12/android-12-cdd), and RKP certificates rotate. Do not treat a key as a permanent device identifier. [Correlate multiple signals](https://developer.android.com/google/play/integrity/overview) before requiring additional verification, restricting sensitive actions, or revoking the device's trusted status on the server.

#### 2.2.6 Publication status and limitations

- `Upstream documented` — The author published the test date, demonstration results, and a simplified diagram. The two language editions describe the same study.
- `Unverified` — The remote signer's configuration, the role of any particular TEE, and the reason for the Play Integrity backend's verdict remain unknown. One demonstration cannot establish equivalent results across other devices, versions, or services.

**References**

- vocolboy, RemoteKeyAttestation [English notes](https://github.com/vocolboy/RemoteKeyAttestation/blob/master/README.md), [Traditional Chinese notes](https://github.com/vocolboy/RemoteKeyAttestation/blob/master/README.zh.md), and [the author's TrickyStore reference](https://github.com/vocolboy/RemoteKeyAttestation/blob/master/README.md#L79-L94).
- Sergio Castell, Guardsquare, [Bypassing Key Attestation: How Remote Devices Exploit the API](https://www.guardsquare.com/blog/bypassing-key-attestation-api).
- Android Developers, [hardware-backed key attestation](https://developer.android.com/privacy-and-security/security-key-attestation), [standard Play Integrity requests](https://developer.android.com/google/play/integrity/standard), and [integrity verdicts](https://developer.android.com/google/play/integrity/verdicts).

### 2.3 Mobile-forensics references

- [NIST SP 800-101 Rev. 1](https://csrc.nist.gov/pubs/sp/800/101/r1/final)
- [Android Debug Bridge](https://developer.android.com/tools/adb)
- [Android app-specific storage](https://developer.android.com/training/data-storage/app-specific)

### 2.5 Qualcomm AVB / NO_AVB references

- [qualcomm_avb_exploit_poc](https://github.com/atlas4381/qualcomm_avb_exploit_poc) (archived 2026-09-21)
- [qualcomm_noavb_exploit_common](https://github.com/kasnria001/qualcomm_noavb_exploit_common)
- [Mi8G3-Unlocker](https://github.com/Linuxoid-cn/Mi8G3-Unlocker)
- [Mi8G2-Unlocker](https://github.com/Linuxoid-cn/Mi8G2-Unlocker)
- [Mi8sG4-Unlocker](https://github.com/Linuxoid-cn/Mi8sG4-Unlocker)
- [Mi8sG3orMi7pG3-Unlocker](https://github.com/Linuxoid-cn/Mi8sG3orMi7pG3-Unlocker)
- [Mi8E-Unlocker](https://github.com/Linuxoid-cn/Mi8E-Unlocker)

The five Linuxoid-cn `Mi*-Unlocker` repositories were archived on 2026-07-17 and are retained as a historical research snapshot.

### 2.6 MediaTek LK references

- [lkpatcher](https://github.com/R0rt1z2/lkpatcher)
- [cert_bypass.py](https://github.com/R0rt1z2/lkpatcher/blob/master/lkpatcher/cert_bypass.py)
- [CVE-2023-20696](https://nvd.nist.gov/vuln/detail/CVE-2023-20696)
- [CVE-2025-20730](https://www.cve.org/CVERecord?id=CVE-2025-20730)

`pwnage24mtk` lists both CVE-2023-20696 and CVE-2025-20730 as related to its certificate-parsing technique, but it does not map either CVE to a specific V5 / V6 variant, so this project does not label the `override` or `wrap` variants with either CVE.

The Xiaomi `seccfg` / RPMB double-check claim remains `Community reported / Unverified` in this project and must not be generalized to all Xiaomi or MediaTek devices.

### 2.7 Biometric AuthToken references

- [DARKNAVY: The Biometric AuthToken Heist](https://www.darknavy.org/blog/the_biometric_authtoken_heist/#disclosure)
- [Samsung Mobile Security, June 2025](https://security.samsungmobile.com/securityUpdate.smsb?month=06&year=2025)

[DARKNAVY](https://www.darknavy.org/blog/the_biometric_authtoken_heist/) assumed kernel-level (EL1) read/write access and the ability to interact with the relevant biometric trusted application. User-space UID 0 alone does not establish those conditions.

The researchers examined more than 30 devices from nine vendors. They confirmed PIN recovery on eight devices from seven vendors, all using Gatekeeper. On six devices they reproduced the result before first unlock (BFU) and also confirmed loss of protection for credential-encrypted (CE) data. On the remaining two they reproduced PIN recovery only after first unlock (AFU). The findings do not establish the same outcome for other authentication architectures.

### 2.8 TEE / RKP references

- [TEE Attestation Extraction](https://github.com/gungnir-sanye/tee-attestation-extraction)
- [Duck ToolBox](https://github.com/eltavine/Duck-ToolBox)
- [AOSP IRemotelyProvisionedComponent](https://android.googlesource.com/platform/hardware/interfaces/+/f84593a4594c3b7e748e29d4cdd1c5434fea6e54/security/rkp/aidl/android/hardware/security/keymint/IRemotelyProvisionedComponent.aidl)
- [AOSP RKP DeviceInfo](https://android.googlesource.com/platform/hardware/interfaces/+/9b13077c4c0e2a45c49fe31cfe6029a117011b8e/security/rkp/aidl/android/hardware/security/keymint/DeviceInfo.aidl)

**Device RKP Issuer versions and research sources**

| Version | Implementation credits in Duck ToolBox | Sources for this report |
| --- | --- | --- |
| Legacy V1 AIDL | Adapted from [LazyBonesLZY/rkp-v1-oracle](https://github.com/LazyBonesLZY/rkp-v1-oracle) at `b28480c` ([MIT license](https://github.com/LazyBonesLZY/rkp-v1-oracle/blob/b28480c98c1256753aed140c6ff86d0336f55c45/LICENSE)). | [Duck ToolBox README](https://github.com/eltavine/Duck-ToolBox/blob/db43a2de23dc1c3d99f433c4200b15fedaa64812/README.md#L94-L98) and [changelog](https://github.com/eltavine/Duck-ToolBox/blob/db43a2de23dc1c3d99f433c4200b15fedaa64812/CHANGELOG.md#L253-L254) |
| Native V1 | Adapted from aviraxp’s contribution in PR #19. | [Native V1 credit in the Duck ToolBox README](https://github.com/eltavine/Duck-ToolBox/blob/db43a2de23dc1c3d99f433c4200b15fedaa64812/README.md#L110-L111) |
| V2 | The [Duck ToolBox README at `db43a2d`](https://github.com/eltavine/Duck-ToolBox/blob/db43a2de23dc1c3d99f433c4200b15fedaa64812/README.md#L90-L122) names no external source for its V2 implementation. | The [AOSP `CSR_V2` CDDL](https://android.googlesource.com/platform/hardware/interfaces/+/04d2ed4ff01dcfb62d8e6fce492d315b3749e3cc/security/rkp/aidl/android/hardware/security/keymint/generateCertificateRequestV2.cddl) defines the data format. The [QTI KeyMint CSR analysis on Kanxue](https://bbs.kanxue.com/thread-293244.htm) provides research context. It does not establish the origin of Duck ToolBox’s code. |

The `CSR_V2` discussion in §2.8.1 of the Chinese report and the corresponding branch of the diagram in §2.8.2 apply only to V2. The community reports in §2.8.5 do not establish which versions, if any, are affected by the reported change.

**Bootloader state and evidence**

The Nothing Phone (2a) and Redmi Note 11T Pro reports describe unlocked research devices. The separate Qualcomm CSR report states that the procedure left the bootloader state unchanged. It does not identify the initial state or the state at issuance. These observations cannot establish a general lock-state requirement.

The [AOSP `DeviceInfo` schema](https://android.googlesource.com/platform/hardware/interfaces/+/9b13077c4c0e2a45c49fe31cfe6029a117011b8e/security/rkp/aidl/android/hardware/security/keymint/DeviceInfo.aidl) makes `bootloader_state`, `vb_state`, and `vbmeta_digest` optional in version 1 and mandatory in versions 2 and 3. These schema versions are distinct from Duck ToolBox’s V1 and V2 labels. Field definitions alone do not establish local access requirements or issuance policy.

Record three outcomes separately.

1. What did the device report locally, and when was the bootloader state observed?
2. Did Google RKP issue a certificate chain?
3. Did the relying service accept the key attestation, and what did Play Integrity report if checked separately?

#### Community reports of a partial Google RKP mitigation as of 2026-12-16

These posts come from one channel (`Community reported`). Dates are publication dates in Taipei (UTC+8). They do not establish whether Google changed its policy or when any change took effect.

| Date | Report and scope |
| --- | --- |
| 2026-10-17 | The [album containing post 3462](https://t.me/MlgmXyysd_bibilailai/3462) ([individual image](https://t.me/MlgmXyysd_bibilailai/3462?single)) reported successful RKP issuance on a OnePlus Pad 2 Pro. The separate OnePlus PJX110 test in the Chinese report involved a different device, so the two results cannot establish the effect of a fix. |
| 2026-12-10 | [Post 3513](https://t.me/MlgmXyysd_bibilailai/3513) reported that certificates record `vb_state` at provisioning and linked `orange` to a missing `MEETS_STRONG_INTEGRITY` label. Citing a relocked device, the author also questioned whether a server could rule out temporary root at runtime solely from a `green` record at provisioning (`Community reported`). |
| 2026-12-11 | [Post 3514](https://t.me/MlgmXyysd_bibilailai/3514) linked the AOSP schema without reporting an independent device test. |

**Documented behavior (`Upstream documented`).** The [AOSP RKP device information schema](https://android.googlesource.com/platform/hardware/interfaces/+/9b13077c4c0e2a45c49fe31cfe6029a117011b8e/security/rkp/aidl/android/hardware/security/keymint/DeviceInfo.aidl) distinguishes bootloader lock state (`bootloader_state`) from Verified Boot state (`vb_state`). A locked device using a user-configured root of trust [can report `yellow`](https://source.android.com/docs/security/features/verifiedboot/boot-flow). Relocking alone does not imply `green`.

The [AOSP provisioning information extension](https://source.android.com/docs/security/features/keystore/attestation?hl=en#provisioninginfo_extension_schema) (OID `1.3.6.1.4.1.11129.2.1.30`) defines optional CBOR key `8` as `vb_state`. A value of `orange` means the device reported an unlocked bootloader **at provisioning time**. A cached certificate can retain that value even if a later key attestation reports a different boot state.

Under [Google Play Integrity verdict requirements](https://developer.android.com/google/play/integrity/verdicts), devices running Android 13 or later must meet `MEETS_DEVICE_INTEGRITY` and have security updates from the past year for all partitions, including the OS and vendor partitions, to qualify for `MEETS_STRONG_INTEGRITY`. On Android 13 and later, Google Play also omits this optional label if the requesting app is unlicensed.

**Enforcement and scope (`Unverified`).** The maintainer has not independently reproduced the reported verdict. A record from provisioning time cannot establish runtime integrity. The absence of a label does not prove that Google relied solely on `vb_state`. The evidence does not establish blanket rejection of unlocked devices, revocation of existing certificates, or a fix to the device's KeyMint trusted application.

## 3. Device applicability and verification matrices

The detailed matrices are maintained in the canonical Traditional Chinese report to avoid duplicated, drifting device data:

- [Xiaomi / Redmi / POCO maintainer test matrix](README.md#31-xiaomi--redmi--poco)
- [fenrir archived upstream support summary](README.md#32-fenrir-封存上游支援摘要)
- [kaeru fake-lock source support matrix](README.md#33-kaeru-fake-lock-原始碼支援清單)
- [oppo-mtk-fastboot-unlock upstream support summary](README.md#34-oppo-mtk-fastboot-unlock-上游支援摘要)
- [Snapdragon 8 Elite Gen 5 / Snapdragon 8 Gen 5 GBL candidates](README.md#35-snapdragon-8-elite-gen-5--snapdragon-8-gen-5-gbl-候選裝置)

### Matrix interpretation rules

- `Verified / Tested` applies only to the recorded device, firmware, and tool combination. Other models sharing the same codename require separate test records.
- `Tested - Not reproduced` is not evidence that the target is patched or unaffected.
- `Upstream documented` does not mean this project independently reproduced the result.
- `Potentially affected` is a triage label, not a confirmation.
- Missing Android version, security patch date, ROM build, or build fingerprint is incomplete metadata and limits reproducibility.
- A device omitted from a table must not be treated as unaffected.

## License

Original content in this repository for which the project author holds the rights is licensed under the [GNU General Public License Version 3](LICENSE).

SPDX-License-Identifier: `GPL-3.0-only`

Third-party trademarks, short quotations, external research materials, and linked PoCs, repositories, and documents remain subject to their respective owners and original licenses. They are not relicensed by this repository's `GPL-3.0-only` license.

## Contributions and corrections

Useful contributions include:

- primary-source or upstream-patch references;
- exact device and firmware test results;
- corrections to codename, SoC, kernel, or patch-level data;
- evidence that upgrades a claim from inferred or community-reported to independently reproducible;
- evidence that a previously listed path has been patched, archived, or deprecated.

Reports should include the device model, codename, firmware or build fingerprint, kernel release, security patch level, test method, and whether the result was reproduced independently.
