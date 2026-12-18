# 近期被利用之「免解鎖 Bootloader 取得 Root」漏洞列表

**語言：** 繁體中文 | [English](README.en.md)

本專案持續整理 Android platform security 研究，涵蓋 Linux kernel / GPU 本地提權、temporary root、Qualcomm ABL / GBL、MediaTek boot chain、AVB / Verified Boot，以及裝置與韌體適用性。內容以風險追蹤、修補比對與可重現性紀錄為主，不提供解鎖服務或販售 exploit。

> 用途：資安研究、風險追蹤與防護評估。
>
> 注意：請勿用於未經授權的測試或攻擊行為。
>
> AI 協作整理模型：GPT-5.6 sol with daybreak；技術結論仍以原始來源與維護者核對結果為準。
>
> 最後整理時間：2026-12-19（Asia/Taipei）

## Project scope / 專案範圍

- 追蹤公開 CVE、上游修補、PoC 與後續攻擊鏈研究。
- 記錄可能受影響的 Android 裝置、SoC、kernel / firmware 條件與修補狀態。
- 區分維護者實測、上游文件、社群回報、原始碼／韌體分析與尚未驗證的推論。
- 保留裝置與韌體版本邊界；支援清單、相同 SoC 或相同 kernel 大版本均不等同於實機可利用性。

## Evidence status / 證據狀態

| 狀態 | 使用方式 |
| --- | --- |
| `Verified / Tested` | 維護者已在表列裝置、韌體與工具組合上重現所述結果。 |
| `Tested - Not reproduced` | 維護者已測試但未重現；不代表裝置或該版本已確認不受影響。 |
| `Upstream documented` | 原始專案、官方公告、修補提交或研究者文件已明確記載；本專案未必獨立重現。 |
| `Community reported` | 第三方社群回報；若只有單一來源，不視為已確認結果。 |
| `Reverse-engineered` | 維護者依公開 source、合法取得的 firmware / application 或自有裝置獨立分析所得。此標籤描述技術事實或觀察，不代表納入第三方 implementation。 |
| `Potentially affected` | 依 SoC、kernel branch、元件或程式路徑推定可能受影響，仍需精確版本與實機驗證。 |
| `Unverified` | 尚無足夠證據或尚未由維護者測試。 |

## Research methodology / 研究方法

本專案以公開 CVE、官方 security bulletin、upstream source / patches、公開研究與 PoC 文件為主要來源。部分 interoperability、API / protocol、boot-chain 或裝置行為資訊，來自維護者在自有設備或合法取得的 firmware / applications 上所做的獨立分析。整理時盡可能保留原始連結、commit 或版本資訊，並明確區分 tested、reported、reverse-engineered、inferred 與 unverified 結果。

## Ongoing maintenance / 持續維護

維護範圍包括新 CVE / exploit technique 追蹤、affected-device / firmware matrix 更新、upstream patch status、實機驗證結果、reference correction，以及對社群回報的後續交叉驗證。既有結論會隨上游修補、專案封存或新的實機證據修正。

## Content provenance / 內容來源

- 除非段落另有標示，本文敘述、比較、表格結構與 Mermaid 圖為本專案的整理與編排。
- 外部 PoC、source、文章與產品頁僅以連結及短引用作為參考；其程式碼、文件、商標與素材仍受各自原始授權或權利約束，不因本專案採用 `GPL-3.0-only` 而被重新授權。
- 本 repository 目前未納入第三方圖片、logo、裝置照片、截圖、APK、boot image 或其他二進位資產。
- 依上游清單或原始碼自行撰寫的事實摘要，會在該節保留來源、證據狀態與授權邊界。

## Related projects / 相關整理專案

### awesome-temporary-root

- 專案：<https://github.com/fynks/awesome-temporary-root>（MIT License）
- 網頁版索引：<https://awesome-temporary-root.pages.dev>

> 證據狀態：`Upstream documented` / `Community reported`。本節為 2026-12-16 的整理快照，僅摘要其定位與用途，不轉載其裝置表。

`awesome-temporary-root` 是社群維護的 temporary root 資源清單，聚焦「在 locked Bootloader 上取得當次開機 root」。內容依品牌整理 DirtyFrag、GhostLock、`CVE-2026-98260`、`CVE-2026-64560`、`CVE-2026-99491`、`CVE-2025-21479` 等 loader 與裝置特定移植，並收錄 KernelSU-family manager、相容模組、韌體與復原資源、FAQ，以及另列的 Bootloader 解鎖 / boot-chain 工具（如 `gbl_root_canoe`、NO_AVB、`oppo-mtk-fastboot-unlock`、`kaeru` / `fenrir`）。

與本報告的分工：

- `awesome-temporary-root` 偏向「哪個 loader 支援哪個 exact model / build / `uname -r`」的使用者索引，並明示不負責替特定裝置移植。
- 本報告偏向漏洞原理、攻擊鏈位置、上游修補邊界與證據分級。
- 該清單的裝置表與工具描述多為上游專案聲明或使用者回報；本報告引用時只作為發現新移植的入口，不直接升級為 `Verified / Tested`。
- 該清單也提醒：多裝置重新打包（repack）的版本可能在合法 payload 之外夾帶額外程式碼，使用前應確認來源是原始上游專案。

## 1. 已知漏洞與攻擊鏈總覽

### 1.1 漏洞 1：CVE-2025-21479（Qualcomm Adreno GPU micronode 記憶體破壞）

此漏洞出現在 Qualcomm Adreno GPU 的 micronode 指令處理流程中；公開描述指出，攻擊者可藉由特定指令序列觸發未授權命令執行與記憶體破壞。Qualcomm 於 2025 年 6 月安全公告揭露，給出的 CVSS v3.1 分數為 8.6（High）；CISA 已於 2025-06-03 將其列入 Known Exploited Vulnerabilities（KEV）目錄，屬於已知遭野外利用的漏洞。

公開的 GitHub PoC 為：

- <https://github.com/zhuowei/cheese>：原始目標為 **Meta Quest 3 / 3S**（Snapdragon XR2 Gen 2），支援約 v71 至 2025 年 8 月 6 / 7 日的 v79 韌體；Meta 已於 2025-08-10 的韌體修補。手機需另行移植，不能直接套用。
- <https://github.com/sarabpal-dev/cheese-cake>：以 `cheese` 為基礎的手機移植，專案自述仍為 Work In Progress。

其他裝置特定移植（例如 OPPO Find X5 Pro、iQOO Neo8）可由 <https://github.com/fynks/awesome-temporary-root> 索引查找；這些屬上游專案聲明，未由本專案獨立重現。

若漏洞可被成功鏈接到系統提權路徑，可能進一步取得臨時 Root 權限，但實際影響仍會受到 SoC、GPU 世代、韌體版本與修補狀態影響。安全性修補日期只代表廠商宣告的修補層級，不保證 GPU 韌體 / KGSL 已實際包含本 CVE 的修正；3.1 中仍有安全補丁 `2026-05-01` 可重現的紀錄。

CVE-2025-21479 的直接漏洞原語是 Qualcomm Adreno GPU 路徑中的未授權命令執行與記憶體破壞；若利用鏈成功取得 kernel / root 控制，攻擊者才可能在後續階段嘗試修改 SELinux 狀態。換言之，**SELinux permissive 是成功利用後可能達成的效果，不是此 CVE 本身直接提供的功能**。
這點與後述 ABL Cmdline Injection 不同：ABL 類問題是透過啟動參數注入，直接使系統以 `androidboot.selinux=permissive` 啟動。無論走哪一條路徑，取得 permissive 都不等於自動取得 root；後續仍可能需要 Xiaomi `IMQSNative` / `MQSAS`、Magica 所代表的 isolated service / isolated process 路徑，或其他高權限媒介。

社群實測回報（其他機型待驗證）：

> 證據狀態：`Community reported`。下列為單一社群來源，尚未提升為本專案的 `Verified / Tested` 結果。

- 來源：Coolapk 使用者「@羊了个羊了个羊了个羊」
- 連結：<https://www.coolapk.com/feed/70655251?s=NTFjZmEwYzkyN2NkOGUyZzY5YzYxOTM4ega1601>
- 重點：貼文內容描述在 Redmi Note 12 Turbo（標籤含 `#红米Note12Turbo`）結合 <https://github.com/zhuowei/cheese> 進行測試，回報可達到臨時 Root 相關效果。
- 註記：此為社群單點回報，建議以「可行跡象」歸檔，後續仍需多機型與多版本交叉驗證。

---

### 1.2 漏洞 2：ABL Cmdline Injection（fastboot OEM / ABL 命令列注入漏洞鏈）

此類漏洞鏈的核心在於 Qualcomm ABL（Android Bootloader）對 `fastboot oem` 某些參數的驗證不完整，導致不受信任的輸入被帶入 kernel cmdline。公開討論中，研究者展示了可藉由 OEM 指令額外注入如 `androidboot.selinux=permissive` 之類的啟動參數，進而削弱開機後的強制安全限制。

Qualcomm 對應修補提交也直接將問題描述為：

`Fix propagation of untrusted input into kernel cmdline`

因此，這條鏈本身通常不是最終目的，而是作為後續提權、臨時 Root、甚至免解鎖 Bootloader 操作的前置條件之一。

#### 1.2.1 補充：其他已知利用方式與組合鏈

除了常見的：

```bash
fastboot oem set-gpu-preemption 0 androidboot.selinux=permissive
```

另有相似利用方式：

```bash
fastboot oem set-hw-fence-value 0 androidboot.selinux=permissive
```

這類問題的核心相同，都是原本只應接受數值參數的 `fastboot oem` 指令，卻可能將額外輸入內容帶入 kernel cmdline，進而注入 `androidboot.selinux=permissive`，使系統於開機後進入 **SELinux permissive** 狀態，而非 enforcing。

已知情況如下：

- `set-gpu-preemption` 這一路徑可用於關閉 SELinux 強制執行，屬於 **Qualcomm 限定**，目前已存在修補提交。
- `set-hw-fence-value` 為另一個相似變體，亦已修補；公開討論中指出此類問題屬於較早期引入的老漏洞，理論上可能適用於更多 Qualcomm SoC。
- 版本分佈觀察（社群回報）：目前較多可利用回報集中在 **HyperOS 2 / HyperOS 3**；其他版本仍需更多樣本與獨立驗證。

此外，在 **Xiaomi 裝置** 上，公開討論中亦提到可配合使用下列系統服務呼叫：

```bash
service call miui.mqsas.IMQSNative 21 i32 1 s16 "命令" i32 1 s16 "参数列表" s16 "输出路径" i32 600
```

其重點在於：若可成功呼叫對應服務介面，可能以 **root 權限執行任意命令**。

不過，這裡的順序很重要：必須先透過 CVE-2025-21479、Qualcomm ABL cmdline injection，或其他方式使 SELinux enforcing 失效 / 進入 `SELinux permissive`，之後才有機會配合後續本機提權技巧形成完整鏈。

目前公開討論中較常被提到的後續路徑包含兩類：

1. **Xiaomi `IMQSNative` / `MQSAS` 服務路徑**：在 SELinux permissive 後，若可呼叫對應系統服務介面，可能以 root 權限執行命令。
2. **Magica / isolated service 路徑**：Magica README 將其描述為 Android 10 ～ Android 16 在 seccomp disabled 情境下的 privilege escalation PoC：Android 17 之前，SELinux permissive 時 zygote 不會安裝 setuid seccomp filter，使 app zygote 可設定任意 UID；Android 17 起改以 SafeSetID 強制 UID transition policy，此路徑不再適用。公開討論亦提到，SELinux permissive 後可利用 isolated service / isolated process 類技巧進一步提權。Magica repository 已於 2026-07-10 封存。

以 Xiaomi `IMQSNative` / `MQSAS` 為例，利用鏈大致可整理為：

1. 先透過 ABL 類漏洞注入 `androidboot.selinux=permissive`
2. 使系統以 **SELinux permissive** 狀態啟動
3. 再呼叫 Xiaomi 系統服務 `miui.mqsas.IMQSNative`
4. 進一步取得 **root 身份任意命令執行**

在此情況下，可形成 **完整 root 權限取得**。

若採用 Magica / isolated service 類路徑，則重點不在於特定 Xiaomi 服務，而是在 **SELinux permissive** 或其他安全限制被削弱後，利用 isolated service / isolated process 執行環境與系統服務邊界形成後續提權。  
因此，1.1 與 1.2 可視為「讓 SELinux 限制失效」的前置入口；`IMQSNative` 與 Magica 則是 permissive 之後可能銜接的不同提權分支。

參考資料：

- `set-gpu-preemption` 修補提交：
  <https://git.codelinaro.org/clo/la/abl/tianocore/edk2/-/commit/fb8e864254cdc370670233e3cb73a2b18ff33c9f>

- `set-hw-fence-value` 修補提交：
  <https://git.codelinaro.org/clo/la/abl/tianocore/edk2/-/commit/78297e8cfe091fc59c42fc33d3490e2008910fe2>

- Magica（已封存）：
  <https://github.com/vvb2060/Magica>

- 討論來源：
  <https://t.me/vvb2060_Channel/17>
  <https://t.me/vvb2060_Channel/19>

> 註：
> - `ABL Cmdline Injection` 為整理用途的技術性名稱，用來統稱 fastboot OEM / ABL 參數驗證不完整、可導致 kernel cmdline 注入的漏洞鏈。
> - 修補狀態觀察：多數 Xiaomi 機型在 2026 年 2 月安全補丁中已修補相關路徑，但部分機型在安全補丁 `2026-02-01` 仍可利用（例如 3.1 的 `kunzite`）。Linuxoid-cn 的 `Mi8E-Unlocker` / `Mi8G2-Unlocker` 也將支援範圍標為「`2026-02-01` 及以前」；Qualcomm 對 GBL 相關研究的聲明則指出修補於 2026 年 3 月初提供給廠商。因此應以實際機型、韌體與 ABL 版本判定，不能只依安全補丁月份推論已修補。

### 1.3 漏洞 3：GBL / UEFI Secure Boot Chain 類漏洞鏈（gbl_root_canoe）

參考專案：

- <https://github.com/SuperTurtleDev/gbl_root_canoe>（原 `superturtlee/gbl_root_canoe`，現已轉址）

`gbl_root_canoe` 是近期針對新一代 Qualcomm 平台公開的 GBL / UEFI / ABL 相關研究專案。  
依照其公開說明，該專案並非單純修改 Android userspace，而是利用 GBL 載入缺陷，讓 ABL 從 raw `efisp` 分區載入內嵌的 superfastboot BDS，介入 **GBL / UEFI / ABL / efisp** 這一層的啟動鏈流程。

> 部署前提：上游 README 要求裝置 **Bootloader 已解鎖且已取得 root**、kernel 不含 Baseband Guard，且 `abl` 分區上的 ABL 仍保留 GBL 漏洞（否則需先降級 ABL）。因此 `gbl_root_canoe` 本身不是「免解鎖取得 Root」的入口；它被列在本節，是因為同一 GBL 載入缺陷在 locked 裝置上可被其他漏洞鏈利用（見 2.4）。

其核心風險可概括為：

- 影響範圍集中於較新的 Qualcomm 平台，尤其是 **Snapdragon 8 Elite Gen 5 / Snapdragon 8 Gen 5** 相關裝置。
- 利用點位於 Android 系統啟動前的 boot chain 階段。
- 可能透過替換、修補或重新封裝啟動鏈元件，改變裝置的啟動狀態、驗證流程或 fastboot 行為。
- 上游主要用途是 **Fake Locked Bootloader**：以修補後 ABL 呈現上鎖狀態以繞過 Bootloader 解鎖偵測，並透過 superfastboot 提供 `fastboot boot`、`flashing lock / unlock` 等自訂指令。
- 此類漏洞鏈與傳統 Android userspace 提權不同，風險層級更接近 **bootloader / secure boot chain bypass**。

目前公開資料中提到的可能受影響平台，整理於 3.5「Snapdragon 8 Elite Gen 5 / Snapdragon 8 Gen 5 GBL 候選裝置」。

> 註：  
> 此處的「可能受影響」應理解為公開專案或社群研究中提到的觀察範圍，不代表每一台裝置、每一個韌體版本都已確認可利用。

---

### 1.4 漏洞 4：MTK Preloader 類漏洞鏈（OPPO / Realme / OnePlus）

參考專案：

- <https://github.com/Shocked-Cat/oppo-mtk-fastboot-unlock>

此類研究主要針對 **MediaTek 平台**，尤其是 OPPO / Realme / OnePlus 等 OPlus 系列裝置。  
公開專案描述指出，其核心方向是修改 factory preloader，並透過 mtkclient 寫入 preloader，以開啟 fastboot 存取或進一步解鎖 Bootloader。

其核心風險可概括為：

- 攻擊面位於 **MediaTek boot chain / preloader** 階段。
- 不是 Android userspace 層級漏洞。
- 可能透過修改 preloader 行為，改變裝置是否能進入 fastboot、是否能進一步執行解鎖流程。
- 在部分裝置上，解鎖或修改 boot chain 後可能造成 secure boot 狀態改變。
- 是否能達成免解鎖 Bootloader Root，需視裝置是否仍驗證後續映像、AVB / vbmeta 狀態、preloader 加密與廠商客製檢查而定。

> 註：  
> - MTK 裝置的可利用性高度依賴廠商實作。即使同為 MTK SoC，不同品牌、不同 preloader、不同 DA / auth 策略，結果也可能完全不同。
> - 已知 OPPO / Realme / OnePlus 的部分 MTK 裝置已在安全補丁 2025 年 Android 13 以上設備加密 DA，加密後僅可使用售後授權工具或是降級系統版本方式利用此類漏洞鏈。

上游支援範圍摘要與完整清單連結整理於 3.4「oppo-mtk-fastboot-unlock 上游支援摘要」。

---

### 1.5 漏洞 5：MediaTek 啟動鏈控制與 Fake Lock（fenrir / kaeru）

`fenrir` 與 `kaeru` 都在 Android userspace 啟動前介入 MediaTek boot chain，並可在受支援裝置上提供 lock-state spoofing / fake lock 功能，使實際已解鎖或載入修改內容的裝置對後續元件呈現 `locked` 狀態。不過兩者的角色並不相同：`fenrir` 直接利用 secure boot chain 的邏輯缺陷；`kaeru` 則是注入修改後 LK 的 bootloader payload，其部署通常仍需要可寫入修改 LK 的前置條件。

#### 1.5.1 fenrir：Secure Boot Chain Bypass 與 Lock-State Spoofing

參考專案：

- <https://github.com/R0rt1z2/fenrir>

> 上游狀態（2026-10-25）：repository 已於 2026-09-20 封存，README 並標示為 deprecated；本報告保留下列內容作為歷史研究與支援快照，不將其描述為持續維護中的上游專案。

`fenrir` 是針對 MediaTek secure boot chain 邏輯缺陷的公開 PoC。當 `seccfg` 為 unlocked 狀態時，部分受影響 Preloader 未正確驗證 `bl2_ext`；而 `bl2_ext` 仍以 EL3 執行並負責驗證後續映像，因此修改後的 `bl2_ext` 可破壞後續 chain of trust。

公開說明中的重點包含：

- 漏洞位於 **MediaTek secure boot chain**，可在 Preloader 執行後取得 **EL3 code execution**。
- PoC 會修改驗證策略，使未簽章或已修改的後續啟動映像可被載入。
- PoC 亦包含 lock-state spoofing，使實際 unlocked 的裝置向後續元件呈現 `locked` 狀態。
- 專案最初以 **Nothing Phone (2a)** / **CMF Phone 1** 為主要目標，之後擴展至多款 Nothing、CMF、Lenovo、Tecno、Zinwa、Redmi、POCO 與 Xiaomi 裝置。
- `fenrir` 上游已於 2026 年 9 月封存並標示為 deprecated；現有原始碼與裝置適配仍可供研究，但不應預期上游持續維護。
- Vivo X80 Pro 被作者列為已知受影響，但未列入封存前的正式支援清單。作者並指出，該機型即使在 **Bootloader 上鎖狀態** 也未驗證 `bl2_ext`，比一般「`seccfg` 為 unlocked 時才略過驗證」的條件更嚴重；此觀察僅來自作者先前測試，本專案未獨立重現。

封存前的支援範圍摘要與完整清單連結整理於 3.2「fenrir 封存上游支援摘要」。

#### 1.5.2 kaeru：LK Payload 與 Lock-State Spoofing

參考專案：

- <https://github.com/R0rt1z2/kaeru>

`kaeru` 是針對 ARMv7 MediaTek Little Kernel（LK）的 bootloader payload / patch framework。它會將自訂 payload 注入指定版本的 LK 映像，使其在 Android kernel 啟動前執行，並可依裝置適配加入自訂 fastboot 指令、修改開機模式、移除解鎖警告及執行其他 bootloader 階段操作。

在具有對應實作的裝置上，`kaeru` 可透過 lock-state spoofing 將實際 unlocked 的裝置呈現為 `locked`；公開 Release 將此能力稱為 `Lock state spoofing`，並提供 `fastboot oem bldr_spoof` 作為控制介面。

需要注意：

- `kaeru` 本身不是單一、可直接寫入所有裝置的 boot-chain exploit；修改後的 LK 仍須透過已解鎖寫入路徑、cert bypass、Preloader / BootROM 漏洞或其他裝置特定方式刷入。
- LK 中的函式位址、資料結構與 patch offset 會隨裝置及 bootloader 版本改變，因此支援狀態必須逐裝置、逐韌體確認。
- 並非所有 `kaeru` 支援裝置都具備 lock-state spoofing；應同時核對對應 `defconfig` 與 board 實作，不能只依照 Release 映像或單一設定旗標判定。

`kaeru` 目前原始碼中具備 fake-lock 實作的目標，整理於 3.3「`kaeru` Fake Lock 原始碼支援清單」。

> 註：fake lock 只代表裝置對部分本機或遠端驗證路徑呈現 `locked` 狀態，不代表原始 secure boot chain 已恢復，也不保證所有 AVB、Key Attestation 或 Play Integrity 驗證都會接受該狀態。

---

### 1.6 漏洞 6：Dirty Pipe（CVE-2022-0847）

Dirty Pipe（CVE-2022-0847）是 Linux kernel 中曾被公開利用的本地提權漏洞。  
此漏洞與 pipe buffer / page cache 寫入行為有關，攻擊者在特定條件下可能修改原本只讀的檔案快取內容，進而造成權限提升。

參考資料：

- CVE-2022-0847：<https://nvd.nist.gov/vuln/detail/CVE-2022-0847>
- Dirty Pipe 說明：<https://dirtypipe.cm4all.com/>
- Android 相關研究案例：<https://github.com/polygraphene/DirtyPipe-Android>
- Android 相關研究案例：<https://github.com/tiann/DirtyPipeRoot>

### 1.7 漏洞 7：GhostLock（CVE-2026-43499）

GhostLock 是 Linux kernel `rtmutex` / `futex_requeue()` 路徑中的 Use-After-Free 本地提權漏洞。
問題出現在 proxy-lock rollback 流程：`remove_waiter()` 在特定情況下錯誤操作 `current`，而不是實際的 `waiter::task`，可能留下未清除的 `pi_blocked_on` dangling pointer，進而形成可被利用的 UAF。

此漏洞已從 Linux 完整 exploit 進展到 Android 實機適配階段。公開專案中，NebuSec / CyberMeowfia 同時提供觸發 PoC 與 exploit 實作；後續亦出現針對 Android 16、Xiaomi 17 系列，以及 Samsung Galaxy 特定韌體的移植與工具鏈。

#### 1.7.1 Android 影響評估

- 問題程式路徑自 Linux v2.6.39（commit `8161239a8bcc`）即存在，因此 Android 常見的 Linux 5.10、5.15、6.1、6.6 與 6.12 分支都可能因實際程式碼與 backport 狀態而受到影響。
- CVE 記錄列出的已修補穩定分支邊界為 `5.10.261`、`5.15.212`、`6.1.175`、`6.6.140`、`6.12.86`、`6.18.27`、`7.0.4` 與 mainline `7.1`；OEM kernel 可能提前回補等效修正，因此不能只依版本字串判定。
- 已有 Xiaomi 17 Pro Max（`popsicle`，Android 16 / kernel `6.12.23`）公開實機適配，該專案並表示使用同一 kernel 的 Xiaomi 17 / 17 Pro / 17 Ultra 亦已驗證；其他專案則提供依 `boot.img`、kernel layout 與裝置 profile 產生特定 payload 的框架。
- `Root-My-Galaxy` 的 payload 清單包含 kernel `5.10.236` / `5.10.237`（Galaxy Z Fold4、A53）與 `5.15.189`（Galaxy S23 系列）等實機測試或測試中目標，顯示 5.10 / 5.15 分支並非只是理論上受影響。
- 此漏洞可作為 temporary root、kernel control 或後續 LKM root 的第一階段，但本身不等於解鎖 Bootloader、繞過 AVB 或取得持久化 root。

#### 1.7.2 公開狀態

| 項目 | 狀態 |
| --- | --- |
| 漏洞類型 | Linux Kernel UAF / Local Privilege Escalation |
| Android 安全性修補層級 | [2026-11-05](https://source.android.com/docs/security/bulletin/2026/2026-11-01)（Locking，High / EoP）。個別裝置是否已安裝更新，仍須核對實際韌體。 |
| Linux exploit | 已公開 |
| Android 實機適配 | 已公開，包含 Xiaomi 與 Samsung 特定韌體案例 |
| 是否通用 | 否，需精準匹配 kernel、韌體、layout 與 profile |
| 是否可直接解鎖 Bootloader | 否 |
| 報告定位 | Kernel LPE / Temporary Root / Android 高優先追蹤 |

參考資料：

- NVD：<https://nvd.nist.gov/vuln/detail/CVE-2026-43499>
- 原始公開 exploit：<https://github.com/NebuSec/CyberMeowfia/tree/main/IonStack/CVE-2026-43499/exploit>
- Xiaomi 17 系列 Android 適配：<https://github.com/x-spy/CVE-2026-43499-popsicle>
- Android arm64 適配框架：<https://github.com/Linuxoid-cn/CVE-2026-43499-Poc-Analysis>
- Samsung Galaxy 適配工具鏈：<https://github.com/BuSung-dev/Root-My-Galaxy>
- Root-My-Galaxy payload 與支援清單：<https://github.com/BuSung-dev/Root-My-Galaxy-Payloads>
- 其他 Android 移植索引（不代表獨立驗證）：<https://github.com/fynks/awesome-temporary-root>

### 1.8 漏洞 8：Bad Epoll（CVE-2026-46242）

Bad Epoll 是 Linux kernel `epoll` / `eventpoll` 子系統中的 race-condition Use-After-Free。
公開研究顯示，低權限本機程序可在受影響的 Linux kernel 上將此 UAF 發展為 kernel local privilege escalation；漏洞由 commit `58c9b016e128` 引入，並於 commit `a6dc643c6931` 修補。

#### 1.8.1 Android 影響評估

- 漏洞自 Linux v6.4 引入，因此使用 6.6、6.12 等較新 kernel 基線且尚未回補修正的 Android 裝置屬於候選範圍。
- 引入 commit 也曾被回補到上游 stable 分支：CVE 記錄將 `5.15.209` ～ `5.15.221` 與 `6.1.175` ～ `6.1.177` 列為受影響。因此合併了這些 LTS 版本的 5.15 / 6.1 GKI 也屬於候選範圍。
- 已知上游修補邊界為 `5.15.222`、`6.1.178`、`6.6.144`、`6.12.95`、`6.18.33`、`7.0.10` 與 mainline `7.1`。
- 作者已在 Pixel 10 的 v6.6+ kernel 上觸發 UAF，但截至公開說明所載，完整 Android root exploit 仍在開發中。
- 研究 README 表示「Pixel 8 與其他 v6.1 裝置不受影響」，此說法只適用於未合併上述 `6.1.175` ～ `6.1.177` stable 版本、也未由 OEM 另行回補引入 commit 的 kernel。
- OEM 可能選擇性 backport 引入或修補，因此最終仍須比對實際 kernel source、commit 與韌體版本，不能僅依 Android 版本或 `uname -r` 判定。

#### 1.8.2 公開狀態

| 項目 | 狀態 |
| --- | --- |
| 漏洞類型 | Linux Kernel epoll UAF / Local Privilege Escalation |
| Android 安全性修補層級 | [2026-11-05](https://source.android.com/docs/security/bulletin/2026/2026-11-01)（Fs，High / EoP）。個別裝置是否已安裝更新，仍須核對實際韌體。 |
| Linux exploit | 已公開，kernelCTF 目標已有完整利用鏈 |
| 受影響分支 | v6.4+，以及回補引入 commit 的 `5.15.209` ～ `5.15.221`、`6.1.175` ～ `6.1.177` |
| Android trigger | 已公開確認可在 Pixel 10 v6.6+ 觸發 UAF |
| Android 完整 root exploit | 尚未公開完成 |
| 是否直接解鎖 Bootloader | 否 |
| 報告定位 | Kernel LPE / Android 高優先待驗證 |

參考資料：

- Bad Epoll 研究與 PoC：<https://github.com/J-jaeyoung/bad-epoll>
- NVD：<https://nvd.nist.gov/vuln/detail/CVE-2026-46242>
- oss-security 公告：<https://www.openwall.com/lists/oss-security/2026/07/08/13>

### 1.9 漏洞 9：CVE-2026-21385（Qualcomm Display / Graphics 記憶體破壞）

CVE-2026-21385 是 Qualcomm Display / Graphics 元件在處理記憶體配置 alignment 時可能發生的 integer overflow / memory corruption。
Qualcomm 給出的 CVSS v3.1 分數為 7.8（High），攻擊向量為本機、低權限、無需使用者互動；Android 2026 年 3 月安全公告將其列為 Qualcomm Display 高風險漏洞。

此漏洞的重要性在於 Android 官方公告指出已有 **limited, targeted exploitation** 跡象，且 CISA 已將其納入 Known Exploited Vulnerabilities（KEV）目錄。這表示它不只是理論上的記憶體破壞問題，而是需要優先追蹤裝置修補狀態的已知利用風險。

#### 1.9.1 Android 影響評估

- 影響範圍應以 Qualcomm 公告中的受影響 chipset、OEM 韌體與實際安全修補內容為準，不能直接推論所有 Qualcomm / Adreno 裝置皆可利用。
- 公開 trigger、crash 或「已造成 overflow」只代表漏洞路徑可能可達，不等於已取得可控記憶體破壞，也不等於存在公開的 Android root exploit。
- 截至本次整理，尚未確認有可跨裝置重現的完整公開 Android root PoC。
- 若能在特定裝置上形成穩定 exploit primitive，可能作為 app-to-kernel、temporary root 或其他漏洞鏈的前置階段；但它本身不直接解鎖 Bootloader。

#### 1.9.2 公開狀態

| 項目 | 狀態 |
| --- | --- |
| 漏洞類型 | Qualcomm Display / Graphics Memory Corruption |
| 官方嚴重度 | High（CVSS 7.8） |
| 已知利用狀態 | Android 公告指出有限、目標式利用；已列入 CISA KEV |
| 公開完整 Android root PoC | 未確認 |
| 是否直接解鎖 Bootloader | 否 |
| 報告定位 | Qualcomm Graphics 攻擊面 / 已知遭利用 / 極高優先追蹤 |

參考資料：

- Android Security Bulletin（2026-03）：<https://source.android.com/docs/security/bulletin/2026/2026-03-01>
- Qualcomm March 2026 Security Bulletin：<https://docs.qualcomm.com/product/publicresources/securitybulletin/march-2026-bulletin.html>
- NVD：<https://nvd.nist.gov/vuln/detail/CVE-2026-21385>

### 1.10 漏洞 10：DirtyFrag（CVE-2026-43284，Linux XFRM / ESP Page-Cache Write）

DirtyFrag 是 Linux kernel XFRM / IPsec ESP 路徑中的 page-cache write 漏洞。當檔案頁面經由 `splice()` 進入 UDP / ESP 處理路徑時，受影響 kernel 可能在未先建立私有副本的情況下，直接於共享的 file-backed page 上進行解密或更新，讓本機低權限程序修改唯讀檔案在記憶體中的 page cache 內容。

此漏洞特別值得納入 Android 追蹤，因為公開專案已不只提供 Linux 觸發器，而是將 `CVE-2026-43284` 發展為 Android temporary root 與 KernelSU late-load 工具鏈：

- `DFRoot` 使用 page-cache write primitive 修改程序後續會執行的共享程式庫頁面，再載入相容的自訂 kernel module；專案定位是不需先解鎖 Bootloader 的 temporary root 工具。
- `GhostSam` 同時整合 GhostLock 與 DirtyFrag 路徑。其 DirtyFrag 路徑依 Android KMI 選擇對應模組，公開 README 列出 `android12-5.10`、`android13-5.15`、`android15-6.6` 與 `android16-6.12` 已測試，其他 KMI 則標示未測試或僅部分支援。
- `GhostSam` 公開列出的裝置目標包含 Galaxy S22、Galaxy S26 與 Galaxy Z Fold8；這是專案支援聲明，不代表同系列所有區域、SoC 與韌體都已獨立驗證。

> 註：DirtyFrag 研究亦包含另一條 RxRPC page-cache write 路徑 `CVE-2026-43500`。本節與上述 Android 工具所指的是 XFRM / ESP 路徑的 `CVE-2026-43284`，兩者不應混為同一 CVE。
>
> 相關變體：Microsoft 另揭露名為 **Fragnesia** 的 DirtyFrag 變體 `CVE-2026-46300`（`net: skbuff: preserve shared-frag marker during coalescing`），同樣操控 page cache，但只走 esp / xfrm 路徑。CVE 記錄列出的修補邊界為 `5.10.257`、`5.15.208`、`6.1.174`、`6.6.141`、`6.12.91`、`6.18.33`、`7.0.10` 與 mainline `7.1`。`CVE-2026-43284` 與 `CVE-2026-46300` 的修補狀態須分別確認。
>
> **Fragnesia 的野外利用紀錄**　Microsoft 在 2026-05-14 更新中表示，當時已存在公開 exploit，但尚未觀察到野外利用。CISA 於 2026-10-28 將 `CVE-2026-46300` 列入 [已知遭利用漏洞目錄（KEV）](https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json)。這是收錄日期，無法據此推定首次利用時間，也無法將相關活動歸因於 `CVE-2026-43284` 或特定 Android 裝置。

#### 1.10.1 Android 影響評估

- 公開工具已提供特定 Android kernel / KMI 組合的 temporary root 實作與支援聲明，公開程度已超出單純 crash PoC；各裝置結果仍須獨立重現。
- 實際可利用性仍取決於 XFRM / ESP 功能是否可達、kernel 是否包含上游修補或 OEM 等效 backport、KMI 與模組是否匹配，以及 SELinux、seccomp 與 OEM 防護差異。
- 成功取得 temporary root 或 late-load KernelSU 不等於 Bootloader 已解鎖，也不表示 AVB、Secure Boot 或持久化狀態已被改變。
- Microsoft 公開報告描述有限的野外活動，其行為可能與 DirtyFrag 或 Copy Fail 技術相關；由於遙測無法將觀察結果唯一歸因至 `CVE-2026-43284`，本文將其標記為「存在有限疑似野外利用訊號」，而非已確認的單一 CVE 歸因。

#### 1.10.2 公開狀態

| 項目 | 狀態 |
| --- | --- |
| 漏洞類型 | Linux Kernel XFRM / ESP Page-Cache Write / Local Privilege Escalation |
| Android 安全性修補層級 | [2026-11-05](https://source.android.com/docs/security/bulletin/2026/2026-11-01)（Networking，High / EoP）。此項涵蓋 `CVE-2026-43284`，同月公告未列 `CVE-2026-46300`。個別裝置的更新狀態須另行核對。 |
| Linux exploit | 已公開 |
| Android 工具鏈 | 已公開，包含 DFRoot 與 GhostSam |
| Android 適配方式 | 需匹配實際 kernel、KMI、修補狀態與可載入模組 |
| 野外利用證據 | Microsoft 回報的疑似活動無法唯一歸因於 `CVE-2026-43284`。CISA 的 KEV 紀錄適用於另一個漏洞 `CVE-2026-46300`。 |
| 是否直接解鎖 Bootloader | 否 |
| 報告定位 | Kernel LPE / Temporary Root / 已公開武器化 Android 鏈 |

參考資料：

- DFRoot：<https://github.com/diabl0w/DFRoot>
- GhostSam：<https://github.com/snothin/GhostSam>
- Linux mainline 修補：<https://git.kernel.org/linus/f4c50a4034e62ab75f1d5cdd191dd5f9c77fdff4>
- Fragnesia（CVE-2026-46300）CVE 記錄：<https://www.cve.org/CVERecord?id=CVE-2026-46300>
- Microsoft DirtyFrag active-attack 研究：<https://www.microsoft.com/en-us/security/blog/2026/05/08/active-attack-dirty-frag-linux-vulnerability-expands-post-compromise-risk/>
- NVD：<https://nvd.nist.gov/vuln/detail/CVE-2026-43284>

### 1.11 漏洞 11：CVE-2026-64560（POSIX CPU Timers Non-leader Exec UAF）

`CVE-2026-64560` 是 Linux kernel POSIX CPU timer 路徑中的 race-condition Use-After-Free。當非 leader thread 執行 `exec()` 並替換 thread-group leader 時，另一個執行緒可能在刪除或更新 CPU timer 的過程中觀察到舊 leader，使仍掛在 timer queue 內的 `struct k_itimer` 被釋放；後續 timer 操作即可存取已釋放物件。

此漏洞的 CVSS v3.1 分數為 7.8（High），攻擊向量為本機、低權限、無需使用者互動。公開 exploit 已在 Pixel 10 Pro 的指定 Android 17 build 上取得 root shell 並修改 SELinux 狀態，後續亦出現 Xiaomi 15 與 Redmi K90 的裝置特定移植。

#### 1.11.1 Android 公開適配狀態

| 裝置 / 專案 | 公開狀態 | 證據邊界 |
| --- | --- | --- |
| Pixel 10 Pro | NebuSec / CyberMeowfia 公開完整 exploit，指定 July 2026 Android 17 build（`CP2A.260705.006`） | 原始公開驗證目標；結果仍綁定該 kernel 與 build |
| Xiaomi 15 (`dada`) | 公開 exact-build adaptation，綁定 `OS4.0.0.8.XOCCNXM`、指定 fingerprint、kernel 與映像 hash | 專案宣稱提供當次開機 temporary root；本報告未獨立重現 |
| Redmi K90 (`annibale`) | 公開 fork 宣稱已完成實機 full chain | README 仍保留上游 `dada` fingerprint、kernel 與部分 metadata，應先視為專案聲明並等待獨立交叉驗證 |
| 其他 exact-build 移植 | `awesome-temporary-root` 另索引 OnePlus Pad 3（`OPD2415`）與 realme `RMX6699` 等 `6.6.118` 移植 | 僅為索引所列專案聲明，本報告未逐一核對 |

#### 1.11.2 影響與限制

- 問題由 Linux v5.7 的 commit `55e8c8eb2c7b` 引入。CVE 記錄列出的上游修補邊界為 `5.10.262`、`5.15.213`、`6.1.180`、`6.6.147`、`6.12.100`、`6.18.41`、`7.1.5` 與 mainline `7.2`。
- `CVE-2026-64560` 與 1.12 的 `CVE-2026-98260` 都源自同一個引入 commit，但屬於不同的 race 與不同的修補（前者是 `timer_delete()` 與非 leader `exec()` 的競態，後者是 `exec()` 在 `de_thread()` 後失敗的清理順序）。已修補其中一個不代表另一個也已修補，兩者的 stable 修補版本亦不同。
- 這不是只依 Android 版本或 kernel 大版本即可判定的通用 exploit。OEM backport、allocator 行為、頁面配置、offset、race 參數與 exact build 都會影響利用結果。
- 公開移植專案已使其進入「積極適配 / 武器化」階段，但截至本次整理，尚未找到可將 `CVE-2026-64560` 明確標為已遭野外利用的官方證據。
- 目前公開成果屬於 runtime kernel LPE / temporary root；它本身不直接解鎖 Bootloader，也不保證能跨重開機持久化。
- 同一 SoC 或相近 kernel 字串不代表既有 payload 可直接共用。應要求完整 fingerprint、`/proc/version`、boot / Image hash 與實機 `uid=0` 證據一致。

#### 1.11.3 公開狀態

| 項目 | 狀態 |
| --- | --- |
| 漏洞類型 | Linux Kernel POSIX CPU Timers UAF / Local Privilege Escalation |
| Android 安全性修補層級 | [2026-11-05](https://source.android.com/docs/security/bulletin/2026/2026-11-01)（Kernel，High / EoP）。個別裝置是否已安裝更新，仍須核對實際韌體。 |
| 官方嚴重度 | High（CVSS 7.8） |
| Android 完整 exploit | 已公開 |
| Android 實機適配 | 已有 Pixel 與 Xiaomi 特定 build 案例 |
| 是否通用 | 否，需逐裝置、逐韌體、逐 kernel 適配 |
| 已確認野外利用 | 未確認 |
| 是否直接解鎖 Bootloader | 否 |
| 報告定位 | Kernel LPE / Temporary Root / 積極移植中的 N-day |

參考資料：

- GitHub Advisory：<https://github.com/advisories/GHSA-78ph-mc3q-52vv>
- NebuSec 漏洞與 exploit 說明：<https://nebusec.ai/buglist/CVE-2026-64560/>
- Xiaomi 15 (`dada`) 適配：<https://github.com/quyicheng03-boop/xiaomi15-dada-cve-2026-64560>
- Redmi K90 (`annibale`) 適配：<https://github.com/morannlx/RedmiK90-dada-cve-2026-64560>
- NVD：<https://nvd.nist.gov/vuln/detail/CVE-2026-64560>
- CVE 記錄：<https://www.cve.org/CVERecord?id=CVE-2026-64560>
- 其他移植索引（不代表獨立驗證）：<https://github.com/fynks/awesome-temporary-root>

### 1.12 漏洞 12：CVE-2026-98260（POSIX CPU Timer / exec UAF）

`CVE-2026-98260` 是 Linux kernel 在非 leader thread 執行 `exec()` 時，POSIX CPU timer 清理順序不完整所造成的 Use-After-Free。問題由 Linux v5.7 的 commit `55e8c8eb2c7b` 引入：執行緒識別資訊在 `de_thread()` 後發生轉移，而後續 `begin_new_exec()` 流程若在 timer cleanup 前失敗，可能讓已釋放的 timer node 仍留在存活 task 的 timer queue，並在稍後清理時造成 kernel memory corruption。

上游修補 commit `acb03d388181` 將 POSIX timer cleanup 提前至 `de_thread()` 之後、其他可能失敗的步驟之前。從 v5.7 引入到 2026 年主線修補，這條有問題的程式路徑約存在六年半。此漏洞已由單純觸發研究快速發展為 Linux 完整 LPE、Android 實機 root 與 KernelSU late-load 專案，因此適合列為 Android temporary root 的高優先追蹤項目。

#### 1.12.1 影響版本與修補邊界

依 [Linux CNA 的 CVE-2026-98260 記錄](https://www.cve.org/CVERecord?id=CVE-2026-98260)，下表分列主線與各 stable 分支首次納入修正的版本。每個 stable 版本只適用於該列所示分支。未列出的分支仍須核對 OEM 是否已回補等效修正，並以實際核心原始碼、開機映像檔、修補提交或廠商公告為準。

| Linux 分支 | 該分支修正前的版本範圍 | 首個納入修正的上游版本 |
| --- | --- | --- |
| stable `5.10.y` | 至 `5.10.274` | `5.10.275` |
| stable `5.15.y` | 至 `5.15.225` | `5.15.226` |
| stable `6.1.y` | 至 `6.1.190` | `6.1.191` |
| stable `6.6.y` | 至 `6.6.157` | `6.6.158` |
| stable `6.12.y` | 至 `6.12.111` | `6.12.112` |
| stable `6.18.y` | 至 `6.18.53` | `6.18.54` |
| stable `7.2.y` | 至 `7.2.7` | `7.2.8` |
| 主線（mainline） | 自 `5.7` 引入，至 `7.3` 前 | `7.3` |

> 注意：版本落在上述區間，只能證明可能包含受影響程式路徑，不等於該裝置已有穩定 root exploit。Android 實際可利用性仍受 OEM backport、allocator / slab 行為、KASLR、CFI、SELinux、kernel config 與 exact-build offset 影響。

#### 1.12.2 Android 公開利用狀態

| 裝置 / 專案 | 公開狀態 | 證據邊界 |
| --- | --- | --- |
| Galaxy S26 Ultra（`S948NKSS4BZIG`） | `InfinityCore` 作者表示已從 `untrusted_app` 取得完整 root | Android exploit 尚未公開；目前屬研究者原始報告，不是可下載的公開實作 |
| OnePlus Ace5 / 13R / 13 / 12、POCO X7 Pro (`rodin`) | `Shark` 公開 Shizuku 一鍵 temporary root 與 KernelSU-family late-load；README 標示 Ace5、13R、POCO X7 Pro 等指定 kernel 已實機驗證（3/3 cold boots） | `Upstream documented`；本報告未獨立重現。同 kernel 字串的 POCO F7、POCO X8 Pro Max 等裝置仍被上游標示為 experimental |
| Xiaomi 17 Pro Max (`popsicle`) | `CVE-2026-98260-Xiaomi-17-Pro-Max` 公開 root + KernelSU 腳本，README 標示 `OS4.0.4.0` ～ `OS4.0.6.0.XPBCNXM`（kernel `6.12.69`）已實機驗證 | `Upstream documented`；綁定 exact kernel，本報告未獨立重現 |
| Galaxy S24 (`SM-S921N`) | `SamTimer` 公開 Shizuku app 與 KernelSU-Next late-load，README 標示已在 `6.1.162-android14-11` / One UI 9 測試 | `Upstream documented`；單一機型、單一 kernel 的專案聲明 |
| Xiaomi Pad 9 Pro Max (`yingtian`) / Xiaomi 18 Fold (`lhasa`) | `o3root` 曾公開 Shizuku → `uid=0` → KernelSU LKM 的完整專案（`yingtian` 標示 `OS4.0.16.0.XBMCNXM` 實機測試；`lhasa` 僅因 boot kernel 相同而推定適用、未實機測試） | **原 repository 與作者帳號已於 2026-11-30 確認為 404**，僅剩 2026-10-25 的 Wayback 快照；不再作為可取得的公開實作，`lhasa` 維持 `Potentially affected` |
| 其他 Xiaomi、OnePlus、vivo、Honor、XRING 與 Android 17 移植 | GitHub 已出現多個裝置特定 port、分析與半成品工具，可由 `awesome-temporary-root` 索引查找 | 數量增加代表漏洞正被積極移植，不代表每個 repository 都有獨立實機 root 證據 |

`villager1314/CVE-2026-98260-Analysis` 提供 Linux / Android NDK 競態觸發器、修補整理與分支分析，但專案明確說明其 PoC 不包含 heap spray、物件占位或權限提升原語，且尚未在真實 KASAN kernel 完成回歸驗證。因此它應歸類為「公開 trigger / patch-state validation」，不能單獨當成 Android root exploit 證據。

相較之下，`Shark`、`CVE-2026-98260-Xiaomi-17-Pro-Max` 與 `SamTimer` 等專案已公開從 shell / Shizuku 執行環境進入 `uid=0`、載入 KernelSU-family LKM 並提供 current-boot root 的完整實作，且各自標示指定 build 的實機結果。這使 `CVE-2026-98260` 的公開狀態可由「Android 可能受影響」上修為「已有公開 Android 完整利用鏈與 exact-build 實機適配」。原先作為主要證據的 `o3root` 已下架，因此本節改以上述仍可取得的專案為依據。其結果仍是 temporary root；重新開機後失效，也不等於 Bootloader 已解鎖、AVB 已繞過或已取得持久化 root。

#### 1.12.3 公開狀態

| 項目 | 狀態 |
| --- | --- |
| 漏洞類型 | Linux Kernel POSIX CPU Timer UAF / Local Privilege Escalation |
| Android 安全性修補層級 | 截至 2026-12-16，Android [2026 年 11 月](https://source.android.com/docs/security/bulletin/2026/2026-11-01)與[12 月](https://source.android.com/docs/security/bulletin/2026/2026-12-01)安全公告均未明列 `CVE-2026-98260`。個別裝置是否已回補，仍須核對廠商公告與對應韌體。 |
| Linux 完整 LPE | 已公開 |
| Android trigger / reproducer | 已公開 |
| Android 完整利用鏈 | 已公開，已有 OnePlus、POCO、Xiaomi 與 Samsung exact-build 工具鏈；另有研究者回報 Galaxy S26 Ultra 成功案例（`o3root` 已下架） |
| 是否通用 | 否，仍需逐裝置、逐韌體、逐 kernel 適配 |
| 是否直接解鎖 Bootloader | 否 |
| 報告定位 | Kernel LPE / Temporary Root / 積極武器化中的 Android N-day |

參考資料：

- 原始研究與 Android 實機聲明：<https://github.com/V4bel/InfinityCore>
- Linux / Android 觸發器與版本分析：<https://github.com/villager1314/CVE-2026-98260-Analysis>
- OnePlus / POCO Android 完整利用鏈（Shark）：<https://github.com/kpgc10kai/Shark-en>
- Xiaomi 17 Pro Max Android 完整利用鏈：<https://github.com/starriv/CVE-2026-98260-Xiaomi-17-Pro-Max>
- Samsung Galaxy S24 Android 完整利用鏈（SamTimer）：<https://github.com/Leo141212/SamTimer>
- `o3root`（已下架，僅存 Wayback 快照）：<http://web.archive.org/web/20261025135217/https://github.com/zsw125/o3root>
- CVE 記錄：<https://www.cve.org/CVERecord?id=CVE-2026-98260>
- Linux mainline 修補：<https://git.kernel.org/stable/c/acb03d3881818581052924a9bbbe92b8741ed448>
- Linux 5.10 stable 修補：<https://git.kernel.org/stable/c/b2a912ac5287ec6228f5c49f476b4e73123a90f0>
- Linux 5.15 stable 修補：<https://git.kernel.org/stable/c/e6a5144198a59a42ec8f10b01c53dd50a031db53>
- Linux 6.1 stable 修補：<https://git.kernel.org/stable/c/f6c93e8ecaaf12959b7ef6eb611351001db2ff5d>
- Linux 6.6 stable 修補：<https://git.kernel.org/stable/c/6f1977cea3e85cd8ab55fb337d3e1725fe61d1ce>
- Linux 6.12 stable 修補：<https://git.kernel.org/stable/c/d9ae467e617ca29b825493a362bf0d75ad5f4ac3>
- Linux 6.18 stable 修補：<https://git.kernel.org/stable/c/75aa08b93c65766040f9ca99f41ac85ad22596b6>
- Linux 7.2 stable 修補：<https://git.kernel.org/stable/c/d602877baf36c43c788a5f472c977e0be414029f>
- awesome-temporary-root 裝置與 loader 索引（僅作為後續 port 發現入口，不代表獨立驗證）：<https://github.com/fynks/awesome-temporary-root>
- GitHub repository 搜尋（僅作為後續 port 發現入口，不代表獨立驗證）：<https://github.com/search?q=CVE-2026-98260&type=repositories>

### 1.13 漏洞 13：CVE-2026-99491（Wacom HID sibling `touch_input` UAF）

依 [Linux CNA 的 CVE-2026-99491 紀錄](https://www.cve.org/CVERecord?id=CVE-2026-99491)，Wacom HID 驅動程式在檢查與使用物件之間存在競態（TOCTOU），可能導致釋放後使用（Use-After-Free）。`wacom_intuos_pad()` 會在 interrupt context 中無鎖讀取共享的 `touch_input`；若同組的 Touch sibling device 同時被移除，`wacom_remove_shared_data()` 可能在讀取端尚未結束時清除共享指標，導致讀取端在對應的 `input_dev` 釋放後仍存取該物件。

上游修補以 RCU 保護 `touch_input`：reader 改用 `rcu_dereference()`，writer 使用 `rcu_assign_pointer()`，移除路徑則以 `synchronize_rcu()` 等待既有 reader 結束，並補強 sibling probe / assignment 的序列化。

<a name="1131-android-可達性與利用鏈邊界"></a>

#### 1.13.1 Android 安全限制與實測證據範圍

Android 的 [App 沙箱](https://source.android.com/docs/security/app-sandbox)依使用者與群組身分隔離應用程式。[SELinux](https://source.android.com/docs/security/features/selinux/concepts) 另行限制各網域可存取的資源。判讀 Wacom HID 案例時，應分開核對程序權限、核心功能與韌體修補紀錄。

| 證據 | 能確認的範圍 |
| --- | --- |
| 系統權限 | AOSP [`shell.te`（main）](https://android.googlesource.com/platform/system/sepolicy/+/refs/heads/main/private/shell.te) 描述的是 `shell` 網域的 SELinux 規則。該網域的測試結果不能直接套用到一般 App。 |
| 核心組態 | [Android 15／6.6 的 arm64 GKI 組態](https://android.googlesource.com/kernel/common/+/refs/heads/android15-6.6/arch/arm64/configs/gki_defconfig)可用來核對該分支的 UHID 與 Wacom HID 設定。組態只描述核心功能，無法單獨證明程序有權存取裝置介面。 |
| 出廠韌體 | [GKI 發行紀錄](https://source.android.com/docs/core/architecture/kernel/gki-release-builds)可供核對核心版本。廠商的安全政策與修補紀錄仍須對應到實際測試的韌體。 |
| 實測結果 | §1.13.3 分列專案作者與社群的回報。本專案尚未獨立重現，亦不依機型推定未記載的核心版本。 |

`CVE-2026-98499` 是另一項 Wacom HID 越界讀取問題，涉及資訊洩漏。部分專案同時引用這兩個 CVE，但兩者的影響及修補紀錄應分開追蹤。單憑 `CVE-2026-98499` 的紀錄無法確認已取得 root。

#### 1.13.2 影響版本與上游修補邊界

依 [Linux CNA 的 CVE-2026-99491 記錄](https://www.cve.org/CVERecord?id=CVE-2026-99491)，相關變更自 Linux 主線 `3.14` 引入，另回補至 `3.13.8`。下表分列主線與各 stable 分支首次納入修正的版本。採用 Linux 4.x 或 5.4 等較舊核心的 Android 裝置仍須核對廠商原始碼與回補紀錄，不能因未列於表內就判定不受影響。

| Linux 分支 | 該分支修正前的版本範圍 | 首個納入修正的上游版本 |
| --- | --- | --- |
| stable `5.10.y` | 至 `5.10.274` | `5.10.275` |
| stable `5.15.y` | 至 `5.15.225` | `5.15.226` |
| stable `6.1.y` | 至 `6.1.192` | `6.1.193` |
| stable `6.6.y` | 至 `6.6.162` | `6.6.163` |
| stable `6.12.y` | 至 `6.12.116` | `6.12.117` |
| stable `6.18.y` | 至 `6.18.60` | `6.18.61` |
| stable `7.3.y` | 至 `7.3.1` | `7.3.2` |
| 主線（mainline） | 自 `3.14` 引入，至 `7.4-rc1` 前 | `7.4-rc1`（候選版） |

> 注意：Android OEM 可能提前回補修正，也可能保留舊版 Wacom driver；實際判斷應以 exact kernel source、boot image、修補 commit 或廠商公告為準，而不是只比較 `uname -r`。

#### 1.13.3 Android 公開利用狀態

| 裝置 / 專案 | 公開狀態 | 證據邊界 |
| --- | --- | --- |
| Redmi K70 (`vermeer`) | `woshigenm/CVE-2026-99491` 公開 5.15.178 full exploit，README 記錄 temporary KernelSU root | `Upstream documented`；單一 kernel / build，本報告未獨立重現 |
| OnePlus 16 (`PYB110`) | `Yunnijian/CVE-2026-99491` 公開 6.18.21 兩個 build 的 end-to-end 實測與 KernelSU late-load | `Upstream documented`；需使用對應 profile，本報告未獨立重現 |
| iQOO 15 (`PD2505`) | 同一專案另提供 6.12.58 port | `Upstream documented`；裝置與 kernel 特定移植 |
| `YLP-W00` / MagicOS 11 | `CVE-2026-99491-FANXIAOCHAO` 公開 6.12.58 的 `shell` → `uid 0` / optional KernelSU 實作 | `Upstream documented`；本報告未獨立重現 |
| `uhidroot` | 提供 `CVE-2026-99491` + `CVE-2026-98499`、boot image profile 產生與多 build 設定的整合工具 | 屬公開工具作者聲明；profile 數量與成功率不等於本專案獨立驗證 |
| 其他 exact-build port | 社群索引另列 Redmi K50 Ultra (`diting`) 與 PICO Space Pro (`swan`) 等移植 | `Community reported` / `Upstream documented`；應回到各原始專案核對 |

公開成果定位為當次開機的 kernel LPE / temporary root。它不會自動解鎖 Bootloader、不代表 AVB 已被繞過，也不保證重新開機後仍保有 root。

#### 1.13.4 公開狀態

| 項目 | 狀態 |
| --- | --- |
| 漏洞類型 | Linux Kernel Wacom HID TOCTOU UAF / Local Privilege Escalation |
| Android 安全性修補層級 | 截至 2026-12-16，Android [2026 年 11 月](https://source.android.com/docs/security/bulletin/2026/2026-11-01)與[12 月](https://source.android.com/docs/security/bulletin/2026/2026-12-01)安全公告均未明列 `CVE-2026-99491` 或 `CVE-2026-98499`。個別裝置是否已回補，仍須核對廠商公告與對應韌體。 |
| 公開 PoC / exploit | 已公開，包含 Android full exploit 與整合工具 |
| 已公開 Android 起點 | 主要為 ADB / Shizuku `shell` domain，不是已證明的通用 `untrusted_app` 入口 |
| Android 案例範圍 | §1.13.3 按來源列舉特定韌體的回報，並非完整的實測清單。未註明核心版本的案例不依機型推定分支。 |
| 是否通用 | 尚無跨裝置通用的證據。§1.13.2 的版本表記錄 Linux 上游修正，不能據此認定各分支都有 Android 實測結果。 |
| 已確認野外利用 | 未確認 |
| 是否直接解鎖 Bootloader | 否 |
| 報告定位 | Kernel LPE / Temporary Root / Android 特定版本的公開移植紀錄 |

參考資料：

- CVE 記錄：<https://www.cve.org/CVERecord?id=CVE-2026-99491>
- Debian kernel stable 修補矩陣：<https://kernel-team.pages.debian.net/kernel-sec/CVE-2026-99491.html>
- Linux 5.15.226 官方變更紀錄（Debian 矩陣未列 5.15 分支）：<https://cdn.kernel.org/pub/linux/kernel/v5.x/ChangeLog-5.15.226>
- Red Hat 漏洞描述與風險評估：<https://access.redhat.com/security/cve/cve-2026-99491>
- Linux mainline 修補：<https://git.kernel.org/stable/c/ef32877368a7013c060ef6bd03a30b6da2fe0c41>
- 5.15 Android exploit（Redmi K70）：<https://github.com/woshigenm/CVE-2026-99491>
- 6.18 / 6.12 Android ports（OnePlus 16 / iQOO 15）：<https://github.com/Yunnijian/CVE-2026-99491>
- 6.12 Android port（`YLP-W00`）：<https://github.com/Aoki-Shinshi/CVE-2026-99491-FANXIAOCHAO>
- 多 build 整合工具：<https://github.com/aapplle/uhidroot>
- `CVE-2026-98499` 資訊洩漏說明：<https://access.redhat.com/security/cve/cve-2026-98499>
- 其他移植索引（不代表獨立驗證）：<https://github.com/fynks/awesome-temporary-root>

### 1.14 漏洞 14：Qualcomm SM8975 / Hawi 啟動鏈驗證缺陷與偽回鎖（gbl_root_hawi / qc-hawi-customloader）

> **證據狀態（2026-12-16）**　兩個專案已公開說明相關功能（`Upstream documented`），另有社群實機回報（`Community reported`）。本報告尚未獨立重現各項鎖態變化，硬體根因也有待確認（`Unverified`）。

Qualcomm **SM8975** 對應 [Snapdragon 8 Elite Extreme Gen 6](https://www.qualcomm.com/smartphones/products/8-series/snapdragon-8-elite-extreme-gen-6-mobile-platform)。[Qualcomm AI Hub 的參考裝置紀錄](https://aihub.qualcomm.com/jobs/jgzql0xxg)同時列出 SM8975 與以 `Hawi.LA` 開頭的 Build ID。

**平台範圍**　`gbl_root_hawi` 的[中文說明](https://github.com/cvhhji/gbl_root_hawi/blob/d9a0f4b4d864d2e7e8ecf9ffff4d281ec06c56ff/README_zh.md#L18)列出可識別的晶片平台 **SM8950** 與 **SM8975**。本節以 SM8975 的公開案例為主。平台識別清單無法證明所有機型均已實測，也無法確認兩個平台的根因、受影響韌體或修補狀態相同。

本節關注的是 **Bootloader 回報的鎖態是否與實際執行的啟動驗證政策一致**。若應用程式或管理系統只依賴本機的 `locked` 標記，就可能把已修改的啟動環境誤判為原廠可信狀態。

#### 1.14.1 上游說明與社群回報

| 來源（固定版本） | 作者記載 | 證據限制 |
| --- | --- | --- |
| [cvhhji/gbl_root_hawi](https://github.com/cvhhji/gbl_root_hawi/blob/d9a0f4b4d864d2e7e8ecf9ffff4d281ec06c56ff/README_zh.md) | 中文 README 將偽回鎖列為功能。作者說明研究環境已有 root 權限，並建議使用已解鎖的裝置。 | 這項建議僅適用於該專案。文件未證明原廠上鎖裝置可直接取得 root。 |
| [XingChenRS/qc-hawi-customloader](https://github.com/XingChenRS/qc-hawi-customloader/blob/689a5ed201ceead5c95f2417c9d6e44ba0be98df/README.md) | 作者的測試環境已有臨時 Root 權限，分別記載啟動驗證未按預期生效，以及重新開機後仍保留解鎖狀態的結果。 | 初始權限無法證明測試前的 Bootloader 鎖態。作者回報的持久性指解鎖狀態，未證明 Root 權限也會保留。 |

[2026-12-05 的社群貼文](https://t.me/MlgmXyysd_bibilailai/3503)所引影片在 02:05–02:35 說明裝置如何保存鎖態，以及重新開機後 Bootloader 是否採用該狀態。本節引用這段影片說明解鎖的持久性。

#### 1.14.2 解鎖與偽回鎖

判讀時應分別記錄初始權限、Bootloader 起始鎖態、實際啟動驗證結果及重新開機後的狀態。即使已確認某次開機具有臨時 root，仍須另有證據才能判定解鎖狀態或 root 權限是否持續。

| 結果 | 判讀依據 | 本節目前的證據 |
| --- | --- | --- |
| 啟動驗證異常 | 實際開機行為與該裝置預期的驗證政策不符。 | `qc-hawi-customloader` 作者回報驗證異常。尚缺同一裝置與韌體的獨立比對。 |
| 持久化解鎖（persistent unlock） | Bootloader 由上鎖轉為解鎖，重新開機後仍維持解鎖狀態。 | `qc-hawi-customloader` 作者描述此結果。社群影片說明鎖態的保存方式，無法單憑影片確認 root 權限也會持續。 |
| 偽回鎖（fake relock） | 裝置曾經解鎖，之後對外呈現已上鎖，但實際驗證行為仍不符合預期的上鎖政策。 | `gbl_root_hawi` 明列此功能。本報告尚未取得同一裝置與韌體在變更前後的獨立比對紀錄。 |

#### 1.14.3 硬體歸因與修補狀態

`qc-hawi-customloader` 作者將問題歸因於 TrustZone 對特定受信任應用程式的完整性驗證。TrustZone 提供硬體隔離，驗證邏輯也可能由安全韌體實作。現有證據尚無法區分根因位於晶片電路、不可更新的 ROM 或可更新的韌體，也無法判定是否必須更換硬體才能修復。

`gbl_root_hawi` 說明其程式源自 Canoe。程式碼沿用只能說明專案關係，兩者的驗證問題是否同源仍待確認。截至 2026-12-16，本報告尚未確認直接對應 Hawi 的 Qualcomm 公告、CVE 或首個修補版本，因此將本節與 §1.3、§2.4 的 GBL 案例分開追蹤，也不沿用 §3.5 的候選裝置清單。

#### 1.14.4 硬體證明與遠端驗證

依 [AOSP 裝置狀態](https://source.android.com/docs/security/features/verifiedboot/device-state)與 [Key Attestation 規格](https://source.android.com/docs/security/features/keystore/attestation)，判讀時應分開記錄本機顯示的鎖態、實際採用的啟動驗證政策，以及遠端服務收到的硬體證明。

- 裝置若支援使用者自訂信任根，合法上鎖後仍可能呈現 `SelfSigned / YELLOW`。單憑信任根與原廠不同，不能判定為偽回鎖。
- 遠端服務應先[驗證證明憑證鏈及撤銷狀態](https://developer.android.com/privacy-and-security/security-key-attestation)，再將 `deviceLocked`、`verifiedBootState` 與 `verifiedBootKey` 對照該型號預期的信任政策。若證明來源本身的可信度仍有疑問，須保留此限制。
- 本機顯示已回鎖，仍不足以證明原廠信任鏈已恢復。遠端服務如何判讀 Key Attestation，以及 Play Integrity 的實際結果，均需另行驗證。

### 1.15 漏洞 15：CVE-2026-143204（Use-After-Rebirth，Linux TCP 本機提權）

> **證據狀態（2026-12-18）**　兩份 Android 紀錄皆由各自的作者發表（`Upstream documented`）。本專案尚未獨立重現。兩者的初始權限不同，不能合併解讀。

Linux 核心 CVE 團隊於 2026-12-03 公開 [CVE-2026-143204](https://www.cve.org/CVERecord?id=CVE-2026-143204)。當 TCP socket 在監聽與連線兩種角色間轉換時，核心可能沿用前一角色的狀態，導致存取已釋放的記憶體（use-after-free），影響包括本機權限提升。

#### 1.15.1 Android 實機紀錄與證據範圍

| 來源與測試環境 | 起始權限 | 作者記載與限制 |
| --- | --- | --- |
| [Hyunwoo Kim 的原始研究](https://www.openwall.com/lists/oss-security/2026/12/09/12)，Samsung Galaxy S26 Ultra／One UI 9.5 Beta | 一般 App 沙箱（`untrusted_app`） | 作者回報取得 Root。公告未說明 Bootloader 起始鎖態、重開機後的權限或遠端驗證結果。 |
| [xplicit-dev/RebirthRoot](https://github.com/xplicit-dev/RebirthRoot)，Nothing Phone (2)／Android 16 | 已獲授權的 `shell` 環境 | 作者回報無須解鎖 Bootloader 即可取得臨時 Root，重開機後權限消失。README 只列一組測試環境，無法推論一般 App 具備相同權限。 |

Kim 將 Android 結果歸於 `CVE-2026-143204`。RebirthRoot 作者也明確排除同篇研究的 `CVE-2026-143466`。兩份紀錄均不足以推論同型號其他韌體或同一核心分支的所有裝置都受影響。

#### 1.15.2 Linux 與 Android 修補狀態

| Linux 分支 | [Linux CNA 紀錄](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/143xxx/CVE-2026-143204.json)中的首個修正版本 |
| --- | --- |
| 主線 | `7.4-rc1`（`8cc3aef0cb19`） |
| stable | `6.1.194`、`6.6.164`、`6.12.120`、`6.18.66`、`7.3.7` |
| `5.10.y`、`5.15.y` | CNA 未列這兩條分支的修正版本。Linux 於 2026-12-01 發布末版 [5.10.276](https://lkml.iu.edu/hypermail/linux/kernel/2612.0/00234.html) 和 [5.15.227](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2612.0/00246.html)，同日結束兩條分支的上游維護。 |

**Android Common Kernel（ACK）仍有回補。** 依 [AOSP 支援週期](https://source.android.com/docs/core/architecture/kernel/android-common)，兩條 5.10 基底分支的支援期限為 2027-07-01，兩條 5.15 分支為 2028-07-01。下表的 8 條基底分支均已合入兩筆修正。

[後續修正 `404381b4f105`](https://github.com/torvalds/linux/commit/404381b4f1053a271a85679cc76a543b10ae043e) 的 `Fixes` 欄位指向主修正 `8cc3aef0cb19`。下表分列 Android Bug `595327686` 的兩組回補。同一分支的兩筆變更在同一天合併。

| ACK 基底分支 | 主修正 | 後續修正 | 合併日期（UTC） |
| --- | --- | --- | --- |
| `android12-5.10` | [`16ed54c15039`](https://android.googlesource.com/kernel/common/+/16ed54c15039f6afa3e689e138b56cc0de6ae3cd) | [`66c49c558df9`](https://android.googlesource.com/kernel/common/+/66c49c558df972e2fef9c21a0e37863f36d52b11) | 2026-12-10 |
| `android13-5.10` | [`d071475a5e92`](https://android.googlesource.com/kernel/common/+/d071475a5e924c587540d6a6131ff3c5211e3026) | [`0e656aab2eb1`](https://android.googlesource.com/kernel/common/+/0e656aab2eb117e3c0bbe22dfe201314f7c14c8e) | 2026-12-10 |
| `android13-5.15` | [`cba3f5874b98`](https://android.googlesource.com/kernel/common/+/cba3f5874b98a489bea442c2bb59db0115a22b82) | [`4c53d88168e7`](https://android.googlesource.com/kernel/common/+/4c53d88168e727a5a5f0f547bea6ded30539058e) | 2026-12-10 |
| `android14-5.15` | [`009a9e714a8b`](https://android.googlesource.com/kernel/common/+/009a9e714a8b9eac8cdbcd53ac9fa16c6470692c) | [`d93c9fe55230`](https://android.googlesource.com/kernel/common/+/d93c9fe55230e6e1fe16e7b7d4836b9a1fd3f68f) | 2026-12-10 |
| `android14-6.1` | [`f7c985ac7fb5`](https://android.googlesource.com/kernel/common/+/f7c985ac7fb508c9118306008dc9e89b726664ff) | [`bb97189217d6`](https://android.googlesource.com/kernel/common/+/bb97189217d6c9d37199edd0eae0c3960f645e3d) | 2026-12-10 |
| `android15-6.6` | [`1d25b662eb2d`](https://android.googlesource.com/kernel/common/+/1d25b662eb2dc22e9112b061ea0d6289641af00f) | [`17e911df9416`](https://android.googlesource.com/kernel/common/+/17e911df94167eb60af4be8b5523b1eac8eb157b) | 2026-12-14 |
| `android16-6.12` | [`37d6cc3e775e`](https://android.googlesource.com/kernel/common/+/37d6cc3e775e6eca207864b79546b2d4eaf28be7) | [`4ac959efdf56`](https://android.googlesource.com/kernel/common/+/4ac959efdf56eabb2d4bc83fd5f3a5256c734cff) | 2026-12-10 |
| `android17-6.18` | [`49ab5dd7eed5`](https://android.googlesource.com/kernel/common/+/49ab5dd7eed5fb484672a0d4ab9f4b6f98eb3d59) | [`d571e75fd5ca`](https://android.googlesource.com/kernel/common/+/d571e75fd5cad296143a0132689060aa6f70d2bc) | 2026-12-10 |

合併日期不代表 [GKI 映像發行日](https://source.android.com/docs/core/architecture/kernel/gki-releases)或廠商 OTA 推送日。特定裝置是否已修補，仍須查核對應韌體的更新紀錄。

#### 1.15.3 公開狀態

| 項目 | 截至 2026-12-18 的紀錄 |
| --- | --- |
| 原作者公開範圍 | Kim 已公開 Ubuntu 的研究驗證程式。Android 版本僅公布雜湊值，作者表示將待 Galaxy 裝置修補後再公開。RebirthRoot 是另一個專案的實作。 |
| 修正涵蓋範圍 | Kim 指出，原研究兩項 CVE 的修正涵蓋了大部分同類問題，仍有其他問題待處理。這項說明針對整類缺陷，無法據此認定本 CVE 的修正失效。 |
| Android 安全性修補層級（SPL） | 2026 年 12 月的 [Android 安全公告](https://source.android.com/docs/security/bulletin/2026/2026-12-01)與 [Samsung 安全更新公告](https://security.samsungmobile.com/securityUpdate.smsb)均未明列此 CVE。僅憑這兩份公告，無法指定首個修補層級或判斷個別韌體的修補狀態。 |

#### 1.15.4 參考資料

- [Hyunwoo Kim 在 oss-security 的研究公告](https://www.openwall.com/lists/oss-security/2026/12/09/12)與 `V4bel/UAR` 的研究說明記載原始測試與公開範圍。
- `xplicit-dev/RebirthRoot` 的 README 記載該作者的測試結果。`xplicit-dev/CVE-2026-143204-UAR-Android` 是同一專案作者的移植說明，不能當作另一份獨立實測。
- AOSP Gerrit 可按分支核對[主修正](https://android-review.googlesource.com/q/project:kernel/common+change:If2933615192c53d7501b38f79b370090a4506207)與[後續修正](https://android-review.googlesource.com/q/project:kernel/common+change:Ie4d7d1be409497344603b3bd838613bfd098b54c)的合併紀錄。

### 1.16 漏洞 16：CVE-2026-145930（Dirty Wrap，Linux kTLS 本機提權）

> **證據狀態（2026-12-19）**　`Upstream documented`。[HoneyWhiteCloud/DirtyWrap-Android](https://github.com/HoneyWhiteCloud/DirtyWrap-Android) 作者已公開一組 Android 實機紀錄。本專案尚未獨立重現，測試時的 Bootloader 鎖態仍待確認。

[CVE-2026-145930](https://www.cve.org/CVERecord?id=CVE-2026-145930) 於 2026-12-16 公開。Linux 核心的 TLS 子系統（kTLS）在複製資料時未正確追蹤寫入位置，可能讓本機低權限程序改動[唯讀檔案在記憶體中的頁面快取](https://access.redhat.com/security/cve/cve-2026-145930)，造成資料完整性受損或本機提權。

#### 1.16.1 Android 實機紀錄與證據範圍

作者回報在一部搭載 Android 16 的 OnePlus 手機上取得臨時 Root，並記錄 SELinux 從 `Enforcing` 變為 `Permissive`。依作者說明，重新開機後臨時權限消失，SELinux 恢復 `Enforcing`。作者另列的其他核心模組介面（KMI）版本僅完成編譯，未經實機驗證。

本節將此結果列為 Android 執行期提權的研究紀錄。作者未交代測試時的 Bootloader 鎖態或遠端完整性判定，這份示範也不足以證明已有在野利用。

#### 1.16.2 Linux 與 Android 修補狀態

依 [Linux CNA 紀錄](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/145xxx/CVE-2026-145930.json)與[原始研究公告](https://www.openwall.com/lists/oss-security/2026/12/16/3)，相關變更自 Linux 主線 `4.20` 引入，[主線修正 `80a141905909`](https://github.com/torvalds/linux/commit/80a141905909ae1f46938180e7fb8c7291363c9a) 首見於 `7.4-rc6`。下表列出四條 stable 分支的首個修正版本，以及 2026-12-15 建立、包含該修正的 Android Common Kernel（ACK）標籤。另有 Linux stable `7.3.9` 納入修正。

| ACK 分支 | Linux stable 首修版本 | ACK 原始碼標籤 |
| --- | --- | --- |
| `android14-6.1-lts` | `6.1.195` | [`android14-6.1.195_r00`](https://android.googlesource.com/kernel/common/+/refs/tags/android14-6.1.195_r00) |
| `android15-6.6-lts` | `6.6.165` | [`android15-6.6.165_r00`](https://android.googlesource.com/kernel/common/+/refs/tags/android15-6.6.165_r00) |
| `android16-6.12-lts` | `6.12.122` | [`android16-6.12.122_r00`](https://android.googlesource.com/kernel/common/+/refs/tags/android16-6.12.122_r00) |
| `android17-6.18-lts` | `6.18.68` | [`android17-6.18.68_r00`](https://android.googlesource.com/kernel/common/+/refs/tags/android17-6.18.68_r00) |

**GKI 組態與程式碼修補須分開判讀。** AOSP 於 2026 年 [1 月](https://android.googlesource.com/kernel/common/+/1f6e8eeef37edcf35c217e05cad07dfd3a827240)及 [3 月](https://android.googlesource.com/kernel/common/+/a5d39a82956df4776a1811f2dfca3dbd96e1ea27)撤回將 kTLS 納為 GKI 模組的設定。這些變更早於本次修補，無法據此推定所有廠商韌體均採用相同組態。

#### 1.16.3 公開狀態

| 項目 | 截至 2026-12-19 的紀錄 |
| --- | --- |
| Android 安全性修補層級（SPL） | [2026 年 12 月 Android 安全公告](https://source.android.com/docs/security/bulletin/2026/2026-12-01)於 12 月 7 日發布，早於本 CVE 公開日期，未明列此編號。 |
| 廠商韌體 | ACK 標籤可證明原始碼已納入修正。個別裝置是否已收到修補，仍須核對廠商公告與對應韌體的更新紀錄。 |

## 2. 可能被利用的後續攻擊手法

本節整理的是公開研究中常被搭配討論的攻擊手法。  
這些手法可以出現在不同階段：裝置端狀態被改變時、本機 App 或系統服務進行檢查時、網路驗證流程傳輸時，或遠端服務判斷裝置可信狀態時。

整理重點放在：

- 攻擊手法作用在哪一層
- 主要想繞過或干擾什麼判斷
- 常見需要搭配哪些條件
- 對裝置、App 或遠端服務可能造成什麼影響

> 流程圖閱讀方式：各小節代表不同攻擊面，並非必然依照 `2.1` 到 `2.8` 串成同一條漏洞鏈；菱形節點用來表示必要條件、修補狀態或信任邊界，任一條件不成立都可能使該路徑停止。

其中 `2.5` 與 `2.6` 特別描述 **post-root boot-chain manipulation**：先由其他漏洞取得 root / kernel control，再將該權限轉化為 GPT、LK 或其他 boot-chain 分區的寫入能力，以進一步影響 Bootloader 狀態。兩節不是用來說明第一階段如何取得 root。

`2.7` 與 `2.8` 則描述 **post-root / post-bootchain trust-boundary expansion**：前者嘗試將 root 延伸為 PIN recovery / CE bypass，後者關注 TEE、KeyMint、RKP 與 Keybox 身分材料是否可能被擷取、重新簽發或移植。

### 2.1 本機繞過：裝置端信任狀態偽裝

本機繞過指的是攻擊者已經在裝置端取得足夠控制能力後，嘗試改變或隱藏本機可觀察到的狀態，使 App、系統服務或完整性檢查元件無法正確判斷裝置是否已被修改。

常見被關注的判斷面包含：

- Bootloader 是否為 locked
- Verified Boot / AVB 狀態是否正常
- 裝置是否使用可信 boot key
- SELinux 是否仍為 enforcing
- 是否存在 root、注入框架、可疑掛載點或被修改的系統屬性
- Key Attestation / Play Integrity 回傳結果是否與真實裝置狀態一致

本機繞過的重點在於讓裝置端檢查結果與真實狀態產生落差。例如：裝置實際已被修改，但 App 或系統服務仍看到接近正常、上鎖或可信的狀態。

#### 2.1.1 流程示意

```mermaid
flowchart TD
    A["已取得 root、system 或 boot chain 控制能力"] --> B["盤點 App 與系統服務使用的本機檢查面"]
    B --> C{"能否影響資料來源或檢查結果"}
    C -->|"否"| D["異常狀態仍可能被本機檢查識別"]
    C -->|"是"| E["隱藏或修飾 root、掛載點、程序、屬性與 boot 訊號"]
    E --> F["App 或系統服務取得與真實狀態不一致的結果"]
    F --> G{"是否另有伺服器端硬體驗證"}
    G -->|"否"| H["本機完整性或風險判斷可能被誤導"]
    G -->|"是"| I["仍須另外通過 Key Attestation 或 Play Integrity 驗證"]
```

#### 2.1.2 風險定位

| 分類 | 內容 |
| --- | --- |
| 類型 | Post-root / Post-bootchain-compromise Local Bypass |
| 攻擊位置 | 裝置本機、App 檢查流程、系統服務回傳結果 |
| 主要用途 | 偽裝本機裝置狀態、降低 App 或系統服務偵測機率 |
| 相關機制 | Boot state、AVB、SELinux、系統屬性、root 偵測、Key Attestation / Play Integrity 本機呼叫結果 |
| 常見前提 | 已能影響本機檢查流程、系統屬性、回傳結果或執行環境 |
| 風險重點 | 本機檢查可能被誤導，錯判裝置仍處於可信或未修改狀態 |

<a name="22-中間人--轉送攻擊key-attestation-驗證流程干擾"></a>

### 2.2 中間人與轉送攻擊（Remote Key Attestation，RKA）

**證明有效，能否確定接受檢查的就是發起請求的那台裝置？** 本節以 [vocolboy/RemoteKeyAttestation](https://github.com/vocolboy/RemoteKeyAttestation/blob/master/README.zh.md) 為例，討論裝置端的中間人轉送風險。本文沿用該專案對 RKA 的稱呼。

#### 2.2.1 公開研究與示範結果

[作者的示範紀錄](https://github.com/vocolboy/RemoteKeyAttestation/blob/master/README.zh.md#L17-L40)標示測試日期為 2026-02-07。作者稱測試裝置的 Bootloader 已解鎖，示範使用自訂的 TrickyStore 與遠端簽署服務。以下是作者報告的兩組觀察（`Upstream documented`），本專案尚未獨立重現。

| 觀察來源 | 作者記載 | 判讀限制 |
| --- | --- | --- |
| Google Play Integrity API Checker | 起初只顯示 `BASIC`，後來顯示 `STRONG_INTEGRITY`。 | 這是作者對示範畫面的描述。[Google API](https://developer.android.com/google/play/integrity/verdicts) 對應的正式標籤為 `MEETS_BASIC_INTEGRITY` 和 `MEETS_STRONG_INTEGRITY`。 |
| Key Attestation 檢視工具 | 顯示 `RemoteKeyProvisioner (RKP)`。 | 這個標示提供了憑證佈建方式的線索。畫面本身無法確認簽署裝置，也無法解釋 Play Integrity 判定改變的原因。 |

<a name="221-流程示意"></a>

#### 2.2.2 轉送攻擊與信任邊界

[原專案簡化圖](https://github.com/vocolboy/RemoteKeyAttestation/blob/master/README.zh.md#L44-L75)將 RKA 畫在裝置之外，並與 Play Integrity 後端分列。中間人可能在證明產生前就介入請求。因此，驗證方可能收到簽章有效、卻描述另一台裝置的證明。

下圖整理驗證方需要釐清的問題。原作者未公開遠端簽署環境的內部架構。

```mermaid
flowchart TD
    A["發起操作的裝置"] --> B["本次請求與工作階段"]
    C["產生金鑰證明的安全環境"] --> D["受簽章保護的金鑰與裝置屬性"]
    B --> E{"證據能否將兩者綁定到同一台裝置？"}
    D --> E
    E -->|"證據充分"| F["依服務的信任政策評估"]
    E -->|"仍有疑點"| G["比對其他訊號或要求額外驗證"]
```

直接使用 [Android Key Attestation](https://developer.android.com/privacy-and-security/security-key-attestation) 時，驗證方檢查金鑰的 X.509 憑證鏈。使用 [Play Integrity 標準請求](https://developer.android.com/google/play/integrity/standard) 時，App 交給自家後端的是完整性權杖（integrity token）。不能把前者的憑證鏈當作後者直接回傳給 App 的內容。

<a name="222-風險定位"></a>

#### 2.2.3 轉送、重放與回應替換

| 風險 | 驗證時的關鍵問題 |
| --- | --- |
| 轉送（relay） | 即使回應是為本次請求即時產生的，證明所描述的裝置與發起操作的裝置是否一致？ |
| 重放（replay） | 這份回應是否來自較早的請求，或已被接受過？ |
| 回應替換（response substitution） | 收到的回應是否確實對應本次操作、App 與工作階段？ |

一次性 challenge 有助於辨識舊回應。即時轉送的回應仍可能包含本次 challenge，因此時效與簽章檢查無法單獨排除轉送。

#### 2.2.4 RKP 對轉送風險的影響

採用[遠端金鑰佈建（RKP）](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/security/rkp/README.md#certificate-provisioning-flow)時，裝置端安全元件產生證明金鑰對，後端審核憑證簽署請求並為公鑰簽發憑證。[為個別 App 佈建的短效憑證](https://source.android.com/docs/security/features/keystore/attestation?hl=en#attestation_keys)可縮短對應的證明私鑰失陷後可能遭濫用的時間。僅憑憑證來源仍無法確定哪台裝置發起了操作。

[Guardsquare 的分析](https://www.guardsquare.com/blog/bypassing-key-attestation-api)指出，發表時 RKP 仍在逐步部署，不能推論所有舊式憑證都已失效。該文以啟動鏈問題說明簽署環境的可信度如何影響轉送風險。原專案未說明示範是否涉及這些問題。佈建時的開機狀態與後續執行期狀態另見 [§2.8.5](#285-社群回報的-google-rkp-部分緩解)。

#### 2.2.5 後端監控與防禦建議

1. 直接驗證金鑰證明時，核對可信根、憑證鏈簽章、撤銷狀態與 challenge。使用 Play Integrity 時，依[判定規格](https://developer.android.com/google/play/integrity/verdicts)核對套件名稱、時間戳記與請求內容。標準請求使用 `requestHash`，傳統請求使用 `nonce`。
2. 依 Guardsquare 建議，後端可在取得相關訊號時，比對同一證明金鑰的使用量是否突然增加、關聯的廠牌或裝置特徵是否互相矛盾，以及工作階段內的環境是否出現異常變化。
3. [部分舊式裝置會共用證明簽章金鑰](https://source.android.com/docs/compatibility/12/android-12-cdd)，RKP 憑證也會輪替。勿把金鑰當成永久裝置識別碼。[綜合多項訊號](https://developer.android.com/google/play/integrity/overview)後再決定是否追加驗證、限制敏感操作或撤銷該裝置在服務端的受信任狀態。

#### 2.2.6 公開狀態與研究限制

- **作者已公開（`Upstream documented`）**　示範結果、測試日期和簡化流程圖。兩種語言的 README 屬於同一份研究。
- **尚待確認（`Unverified`）**　遠端簽署端的實際配置、個別 TEE 的角色，以及 Play Integrity 後端作出該次判定的具體原因。單次示範無法證明其他裝置、版本或服務會有相同結果。

**參考資料**

- vocolboy，RemoteKeyAttestation [繁體中文說明](https://github.com/vocolboy/RemoteKeyAttestation/blob/master/README.zh.md)、[英文說明](https://github.com/vocolboy/RemoteKeyAttestation/blob/master/README.md)及[原作者列出的 TrickyStore 參考來源](https://github.com/vocolboy/RemoteKeyAttestation/blob/master/README.zh.md#L78-L93)。
- Sergio Castell，Guardsquare，[Bypassing Key Attestation: How Remote Devices Exploit the API](https://www.guardsquare.com/blog/bypassing-key-attestation-api)。
- Android Developers，[硬體金鑰證明驗證](https://developer.android.com/privacy-and-security/security-key-attestation)、[Play Integrity 標準請求](https://developer.android.com/google/play/integrity/standard)與[完整性判定](https://developer.android.com/google/play/integrity/verdicts)。

### 2.3 ADB / Agent 輔助取證：應用程式資料取得

行動裝置鑑識常見目標之一，是在合法授權或實驗環境下取得應用程式資料、系統紀錄、媒體檔案、帳號痕跡、通訊紀錄與其他可供分析的 artifacts。  
Android 官方文件將 ADB 定位為可與裝置通訊、安裝與除錯應用程式、取得 Unix shell 的命令列工具；因此在鑑識流程中，ADB 常被作為裝置連線、邏輯擷取、代理程式部署或資料匯出的基礎通道。

此類手法的核心限制在於 Android 的應用程式沙箱與儲存隔離。  
Android 官方文件指出，App 的 internal storage 預設不允許其他 App 存取，且 Android 10 以上這些位置會加密；這使得一般 ADB、MTP 或未提權代理程式通常只能取得部分使用者資料、外部儲存資料、媒體檔、可匯出的 App 資料或畫面/互動層資料。

因此，部分鑑識工具會依裝置狀態與授權範圍，採用不同層級的取得方式，例如：

- 標準 ADB 或 agent-based backup
- 安裝輔助 App 進行 logical extraction
- 對已 root 裝置進行 logical / physical backup
- 針對特定 SoC 或廠商實作的 dump / acquisition method
- 在無法取得檔案系統資料時，改用畫面擷取、手動擷取或 App 支援的匯出能力

在風險分類上，ADB / Agent 輔助取證不一定代表漏洞利用；但如果搭配 ADB 提權漏洞、系統服務漏洞、SELinux 繞過或 boot chain 狀態改變，就可能從「一般邏輯擷取」提升為「可存取私有 App 資料或更完整檔案系統資料」的取證路徑。

#### 2.3.1 流程示意

```mermaid
flowchart TD
    A["授權鑑識或實驗環境"] --> B["記錄 BFU / AFU、鎖定狀態與 USB debugging 條件"]
    B --> C{"ADB 或 Agent 通道是否可用"}
    C -->|"否"| D["採用廠商擷取方法、手動擷取或保留有限可見資料"]
    C -->|"是"| E["執行 logical / agent-based acquisition"]
    E --> F{"是否能存取目標 App 私有資料"}
    F -->|"是"| G["擷取 artifacts、系統紀錄與使用者資料"]
    F -->|"否"| H{"是否有獲授權的高權限取得路徑"}
    H -->|"否"| I["僅保留目前權限可見的資料範圍"]
    H -->|"是"| J["透過 temporary root、系統服務或廠商方法提升存取範圍"]
    J --> K["擷取原本受沙箱保護的 App 或檔案系統資料"]
    G --> L["保存來源資訊並驗證擷取資料完整性"]
    K --> L
```

#### 2.3.2 風險定位

| 分類 | 內容 |
| --- | --- |
| 類型 | ADB / Agent-assisted Forensic Acquisition |
| 攻擊位置 | ADB 通道、裝置端 agent、應用程式資料與檔案系統存取邊界 |
| 主要用途 | 取得應用程式 artifacts、使用者資料、系統紀錄、媒體檔案或可供鑑識分析的資料 |
| 相關機制 | ADB、adbd、Android app sandbox、internal storage、logical extraction、agent-based extraction |
| 常見前提 | 裝置已解鎖、USB debugging 可用、使用者授權、可安裝 agent，或已具備更高權限 |
| 風險重點 | 若搭配提權或系統層漏洞，可能突破一般邏輯擷取限制，取得原本受沙箱保護的 App 私有資料 |

參考資料：

- NIST SP 800-101 Rev. 1：<https://csrc.nist.gov/pubs/sp/800/101/r1/final>
- Android Debug Bridge：<https://developer.android.com/tools/adb>
- Android app-specific storage：<https://developer.android.com/training/data-storage/app-specific>
- Magnet Acquire：<https://www.magnetforensics.com/resources/magnet-acquire/>
- Belkasoft X Forensic：<https://belkasoft.com/x>
- Oxygen Forensics Android Agent：<https://www.oxygenforensics.com/technical-resources/android-agent/>

### 2.4 Qualcomm GBL / UEFI Boot Chain 操控與解鎖狀態風險

近期熱門的 Qualcomm GBL 解鎖 Bootloader 研究，重點在於新一代 Android boot chain 中 **Qualcomm ABL / GBL / UEFI / efisp** 之間的載入與驗證邊界。  
公開報導指出，部分 Android 16 / Qualcomm 平台上，Qualcomm ABL 會嘗試從 `efisp` 分區載入 GBL 相關 UEFI app；問題在於載入流程可能只確認該內容是否為 UEFI app，而沒有充分驗證其是否為可信、原廠預期的 GBL 元件。這使攻擊者在具備寫入 `efisp` 的前提下，可能讓自訂 UEFI app 於 bootloader 階段被執行。

需要區分公開工具已證明的部署路徑與本報告延伸討論的攻擊假設：`gbl_root_canoe` 公開文件所描述的安裝流程，前提是裝置 **Bootloader 已解鎖且已取得 root**，再寫入對應元件以提供自訂 fastboot / boot-chain 行為與 fake lock。它本身不能直接作為「locked 裝置可由零開始解鎖」的證據。
本報告另行討論的 locked-device 路徑屬於 post-root 風險推演：若攻擊者已透過其他漏洞取得 kernel control 或 `efisp` block-device 寫入 primitive，且能跨過 OEM 寫入保護、Anti-rollback 與持久化檢查，才可能利用同一載入邊界進一步影響 unlock state。此路徑必須逐裝置與韌體獨立驗證。

這條鏈之所以重要，是因為利用點發生在 **Android 系統啟動前的 boot chain 階段**。  
一旦可在該階段執行非預期程式碼，就可能影響 bootloader lock state、critical unlock state、fastboot 行為、Verified Boot 判斷或後續系統啟動狀態。

公開資料中提到的常見組合鏈大致包含：

- **GBL / efisp 載入驗證缺口**：ABL 從 `efisp` 載入 UEFI app 時，未完整驗證其真實性或預期身分。
- **寫入 `efisp` 的能力**：通常需要先透過其他漏洞、系統服務、root、SELinux permissive 或廠商特定通道取得寫入能力。
- **fastboot OEM / ABL cmdline injection**：部分鏈會搭配 Qualcomm ABL fastboot OEM 參數驗證問題，使 SELinux 進入 permissive 或降低後續寫入限制。
- **廠商服務漏洞或系統層能力**：例如公開報導中提到 Xiaomi HyperOS / MQSAS 相關能力，可作為特定機型上的寫入或提權環節。
- **Bootloader 狀態修改**：自訂 UEFI app 被載入後，可能修改 `is_unlocked`、`is_unlocked_critical` 或等效狀態，使裝置呈現可解鎖或已解鎖狀態。

需要特別區分：`SELinux permissive` 只代表 SELinux policy 不再強制阻擋，並不會自動提供 root、block device capability 或 `efisp` 寫入權限。實際鏈中仍須串接 root、廠商高權限服務或其他可寫入分區的 primitive。

因此，這類漏洞鏈的核心風險在於繞過 OEM 對 Bootloader 解鎖流程的限制，讓原本無法或難以官方解鎖的機型進入可刷寫、可修改或非標準可信狀態。對鑑識與研究而言，這代表可能出現新的底層存取路徑；對防護而言，則代表 boot chain 驗證、`efisp` 寫入控制、fastboot OEM 指令驗證與廠商系統服務權限邊界都需要一併檢查。

#### 2.4.1 流程示意

```mermaid
flowchart TD
    A{"ABL / GBL 是否存在可利用的 EFI 載入邊界"}
    A -->|"否"| Z["不適用此漏洞鏈"]
    A -->|"是"| B{"部署起始狀態"}
    B -->|"上游文件所述路徑"| C["Bootloader 已解鎖且已取得 root"]
    B -->|"locked-device 研究路徑"| D["先利用 kernel、GPU、系統服務或其他漏洞"]
    D --> E{"是否取得 efisp 寫入 primitive 並跨過 OEM 寫入保護"}
    E -->|"否"| F["只有 runtime root 或 SELinux permissive，無法安裝 EFI payload"]
    E -->|"是"| G["屬於待逐機驗證的 post-root 延伸路徑"]
    C --> H["寫入與目標韌體匹配的 EFI / BDS / ABL 元件"]
    G --> H
    H --> I["重新啟動後由 ABL 載入 EFI payload"]
    I --> J["在 GBL / bootloader 階段執行自訂程式碼"]
    J --> K{"後續目標"}
    K --> L["在已解鎖環境提供自訂 fastboot 或 fake lock"]
    K --> M["研究性修改 unlock / critical unlock 狀態"]
    M --> N{"OEM、AVB、Anti-rollback 與持久化檢查是否通過"}
    N -->|"否"| O["狀態不一致、無法啟動或修改無法持久化"]
    N -->|"是"| P["允許載入修改映像或形成非標準 Bootloader 狀態"]
```

#### 2.4.2 風險定位

| 分類 | 內容 |
| --- | --- |
| 類型 | Qualcomm GBL / ABL Boot Chain Manipulation |
| 攻擊位置 | Qualcomm ABL、GBL、UEFI app、`efisp` 分區、bootloader lock state |
| 主要用途 | 已解鎖環境中的 fake lock / 自訂 fastboot，以及具備額外寫入 primitive 時可能發生的 unlock-state 操控 |
| 相關機制 | GBL、UEFI、efisp、ABL、fastboot OEM、SELinux permissive、Verified Boot / AVB |
| 常見前提 | 上游部署路徑要求已解鎖與 root；locked-device 推演另需可寫入 `efisp` 的前置能力及裝置特定驗證 |
| 風險重點 | 可在 Android userspace 之前影響 boot chain；但 fake lock、初始解鎖與 post-root 狀態修改必須分開判定 |

#### 2.4.3 目前觀察

- 主要公開焦點集中在 **Snapdragon 8 Elite Gen 5** 與 Android 16 / GBL 架構裝置。
- 公開報導提到 Xiaomi 17 series、Redmi K90 Pro Max、POCO F8 Ultra 等裝置已有相關解鎖案例。
- Qualcomm 在 Android Authority 更新的聲明中，將 GBL 相關研究歸功於 Xiaomi ShadowBlade Security Lab 的協調揭露，並表示修補已於 2026 年 3 月初提供給廠商；實際到達終端仍取決於各 OEM 的更新時程。
- Samsung 等採用自家 bootloader 實作（S-Boot）的裝置，是否受影響需另行判斷，不能直接套用 Qualcomm ABL / GBL 鏈的結論。

參考資料：

- gbl_root_canoe：<https://github.com/SuperTurtleDev/gbl_root_canoe>
- Android Authority：<https://www.androidauthority.com/qualcomm-snapdragon-8-elite-gbl-exploit-bootloader-unlock-3648651/>
- Android GBL overview：<https://source.android.com/docs/core/architecture/bootloader/generic-bootloader>
- GBL fastboot：<https://android.googlesource.com/platform/bootable/libbootloader/+/refs/heads/main/gbl/docs/gbl_fastboot.md>
- Android bootloader lock / unlock：<https://source.android.com/docs/core/architecture/bootloader/locking_unlocking>

### 2.5 Qualcomm AVB / NO_AVB Bootloader 狀態漏洞

參考專案：

- <https://github.com/atlas4381/qualcomm_avb_exploit_poc>
- <https://github.com/kasnria001/qualcomm_noavb_exploit_common>
- Mi8G3-Unlocker：<https://github.com/Linuxoid-cn/Mi8G3-Unlocker>
- Mi8G2-Unlocker：<https://github.com/Linuxoid-cn/Mi8G2-Unlocker>
- Mi8sG4-Unlocker：<https://github.com/Linuxoid-cn/Mi8sG4-Unlocker>
- Mi8sG3orMi7pG3-Unlocker：<https://github.com/Linuxoid-cn/Mi8sG3orMi7pG3-Unlocker>
- Mi8E-Unlocker：<https://github.com/Linuxoid-cn/Mi8E-Unlocker>

本節列在「可能被利用的後續攻擊手法」，是因為攻擊者若已透過 kernel、GPU、系統服務或其他漏洞取得 root / kernel control，並進一步取得 raw block device、GPT 或相關 boot-chain 分區的寫入能力，就可能把第一階段的 temporary root 延伸為 Bootloader device state 修改。此類能力也可能來自 EDL、維修通道或其他低層寫入漏洞，但 **Qualcomm AVB / NO_AVB 問題本身不是第一階段 root 漏洞**。

與 `2.6` 由 patched LK 本身改變解鎖政策的路徑不同，`2.5` 最終依賴的是 `NO_AVB`、Keymaster milestone 與 RPMB device-state 缺口。不過，部分實際工具會先**暫時刷入 factory / engineering ABL**，利用其額外的工程啟動、fastboot 或刷寫能力修改 GPT 並啟動第二階段 payload；因此，ABL 替換可以是這條鏈的前置媒介，但不是最後改寫 lock state 的漏洞 primitive。

需要注意的是，root 身分不必然等於可直接改寫 GPT、`vbmeta`、ABL 或其他受保護分區。SELinux、Linux capability、唯讀 block mapping、UFS write protection、Anti-rollback 與 OEM 儲存服務都可能阻擋寫入；只有在 root / kernel control 能進一步轉化為有效的底層寫入 primitive 時，後續 AVB / RPMB 狀態鏈才可能成立。

此類研究聚焦於 Qualcomm ABL 對 **Android Verified Boot 2.0（AVB2）** 狀態的判斷方式，以及該判斷結果如何影響後續 Keymaster TA、RPMB device state 與 bootloader unlock state。  
公開 PoC 說明指出，部分 vulnerable ABL build 會在執行期間檢查 GPT 中是否存在 `vbmeta_a` 或 `vbmeta` 分區，以決定是否走 AVB2 路徑；若未找到對應分區，ABL 可能落入 `NO_AVB` 路徑。

問題在於，`NO_AVB` 路徑可能不會設定正常 AVB2 流程中的 Keymaster milestone。  
在 milestone 未被設定的情況下，Keymaster TA 對 device state 的讀寫限制可能不足，進而讓攻擊者在具備底層分區表或分區寫入能力時，影響 RPMB 中與 bootloader 狀態相關的資料，例如 unlock / critical unlock 狀態。

這條鏈的核心位於 **AVB 判斷、Keymaster milestone、RPMB device state** 之間的狀態銜接缺口。  
若成立，可能造成裝置繞過標準 `fastboot oem unlock` 或官方解鎖流程，進入 bootloader unlocked 或 critical unlocked 狀態。

公開資料中提到的關鍵點包含：

- **AVB2 狀態判斷依賴分區表觀察結果**：ABL 以執行期間找到 `vbmeta` / `vbmeta_a` 與否，決定是否走 AVB2。
- **NO_AVB 路徑缺少 milestone 約束**：進入 `NO_AVB` 後，Keymaster milestone 可能未被設定。
- **Keymaster TA device state 操作邊界不足**：在 milestone 未設定時，與 device state 相關的讀寫操作可能未被阻擋。
- **RPMB 中 bootloader 狀態受影響**：bootloader unlock / critical unlock 狀態可能被寫回到受保護儲存中的 device state。
- **修補方向**：公開修補提交將 AVB2 狀態改為依 `VERIFIED_BOOT_ENABLED` 等編譯期設定決定，避免執行期間被 GPT 分區表變動影響。

#### 2.5.1 Factory / Engineering ABL、Unlock GPT 與 Ennea 路徑

Linuxoid-cn 公開的多個 Xiaomi 平台解鎖輔助專案，將 temporary root、factory / engineering ABL、機型專用 GPT 與 `Ennea.img` 解鎖映像整合成自動化流程。各平台細節並不完全相同，但公開 README、Release 結構與腳本呈現的共通設計可概括為：

1. 先透過既有漏洞取得 temporary root / kernel control，或由 EDL、維修通道等方式取得 ABL / GPT 寫入能力。
2. 視機型暫時寫入匹配的 factory / engineering ABL，使 locked 裝置可進入額外的工程啟動環境，或取得原本不可用的 fastboot flash / boot 能力。
3. 透過 factory userspace、既有 root 服務或 engineering fastboot 寫入機型專用 `unlockGPT`。其效果通常是修改 GPT partition entry，將 `vbmeta` / `vbmeta_a` 重新命名、隱藏或改成 ABL 無法辨識的名稱，而不是在 Android 檔案系統中重新命名一般檔案。
4. 透過 ABL 啟動與 SoC 匹配的 `Ennea.img`。此類映像扮演第二階段解鎖 payload，在 `NO_AVB` / milestone 未設定的條件下，進一步與 Keymaster TA / RPMB device state 流程互動。
5. device state 更新完成後，部分工具會恢復原始 GPT 與 production ABL，再檢查實際 unlock state；若中途版本、slot、GPT 或 Anti-rollback 狀態不匹配，可能造成無法啟動或永久損壞。

公開專案可整理如下：

| 專案 | Qualcomm 平台 | 公開包中的主要資源 | README 所述範圍 |
| --- | --- | --- | --- |
| `Mi8G3-Unlocker` | Snapdragon 8 Gen 3 | `8650-Ennea.img`、factory images、機型專用 unlock GPT，部分機型另含 exploit / `su` | Xiaomi 14 / Redmi K70 Pro、K80 / MIX Fold 4、MIX Flip 等 |
| `Mi8G2-Unlocker` | Snapdragon 8 Gen 2 | `8550-Ennea.img`、factory ABL / GPT、unlock GPT | Xiaomi 13 系列、Redmi K60 Pro / K70、Pad 6S Pro 等；README 標示特定修補日期限制 |
| `Mi8sG4-Unlocker` | Snapdragon 8s Gen 4 | `8735-Ennea.img`、factory GPT、unlock GPT；腳本預期使用機型匹配的 engineering ABL | Redmi Turbo 4 Pro、Xiaomi Civi 5 Pro、Xiaomi Pad 8 |
| `Mi8sG3orMi7pG3-Unlocker` | Snapdragon 8s Gen 3 / 7+ Gen 3 | `8635-Ennea.img`、factory images、unlock GPT，部分機型另含 exploit / `su` | Redmi Turbo 3、Xiaomi Civi 4 Pro、Pad 7 / Pad 7 Pro |
| `Mi8E-Unlocker` | Snapdragon 8 Elite | `8750-Ennea.img`、factory ABL / GPT、unlock GPT | Xiaomi 15 系列、Redmi K80 Pro / K90、Pad 8 Pro；README 標示特定修補日期限制 |


#### 2.5.2 流程示意

```mermaid
flowchart TD
    A["先透過 kernel、GPU、系統服務或其他漏洞取得 root / kernel control"] --> B{"是否能轉化為 raw block / GPT 寫入能力"}
    X["或由 EDL、維修通道及其他低層漏洞取得寫入 primitive"] --> B
    B -->|"否"| C["僅取得 runtime root，無法進入 AVB / RPMB 狀態修改鏈"]
    B -->|"是"| D{"採用哪一種前置寫入路徑"}
    D --> E["直接由 root / EDL 修改 GPT 或分區配置"]
    D --> F["暫時寫入匹配的 factory / engineering ABL"]
    F --> G["取得 factory userspace 或 engineering fastboot 的額外寫入 / boot 能力"]
    G --> H["寫入機型專用 unlock GPT"]
    E --> H
    H --> I["使 ABL 執行期間無法找到 vbmeta / vbmeta_a"]
    I --> J{"ABL 是否仍以 GPT 動態判斷 AVB2 狀態"}
    J -->|"否，已修補"| K["維持編譯期 AVB2 設定，NO_AVB 鏈被阻斷"]
    J -->|"是，易受影響"| L["Is_VERIFIED_BOOT_2 回傳 false 並進入 NO_AVB"]
    L --> M["KEYMASTER_MILESTONE_CALL 未執行"]
    M --> N{"選擇相容的第二階段執行環境"}
    N --> O["Recovery / userspace PoC"]
    N --> P["由 ABL boot 與 SoC 匹配的 Ennea UEFI 解鎖映像"]
    O --> Q["與 Keymaster TA 的 device-state 介面互動"]
    P --> Q
    Q --> R["修改 RPMB DeviceInfo 的 unlock / critical unlock 狀態"]
    R --> S["恢復原始 GPT / production ABL 並重新啟動驗證"]
```

#### 2.5.3 風險定位

| 分類 | 內容 |
| --- | --- |
| 類型 | Qualcomm AVB / NO_AVB Device State Bypass |
| 在攻擊鏈中的位置 | Post-root / Post-kernel-control Bootloader State Manipulation |
| 攻擊位置 | Qualcomm production / factory ABL、GPT、`vbmeta`、Ennea / Recovery payload、Keymaster TA、RPMB device state |
| 主要用途 | 影響 bootloader unlock / critical unlock 狀態，繞過標準解鎖流程 |
| 相關機制 | AVB2、`vbmeta`、GPT、factory / engineering ABL、fastboot boot、NO_AVB、KEYMASTER_MILESTONE_CALL、RPMB、Keymaster TA |
| 是否直接取得 root | 否；通常假設已取得 temporary root / kernel control，或已有 EDL 等低層寫入能力 |
| 常見前提 | 可寫入匹配的 ABL / GPT 或直接改變 `vbmeta` 可見性，並具備相容的第二階段執行環境與 Keymaster device-state 介面 |
| 風險重點 | AVB 狀態判斷若可被分區表變動誤導，可能導致 bootloader 狀態被非預期改寫 |

#### 2.5.4 目前觀察

- `qualcomm_avb_exploit_poc` README 提到已在 Redmi 14R（flame，Snapdragon 4 Gen 2）測試，並預期可能影響其他使用 vulnerable ABL build 的 Qualcomm 裝置。該 repository 已於 2026-09-21 封存。
- 上游狀態（2026-11-30 核對）：五個 Linuxoid-cn `Mi*-Unlocker` repository 均已於 2026-07-17 封存，本節內容作為歷史研究與支援快照保留，不應預期上游持續維護。
- `Mi8E-Unlocker` / `Mi8G2-Unlocker` README 將支援範圍標為安全補丁 `2026-02-01` 及以前，並說明之後的補丁已修復其使用的 SELinux 提權路徑；`Mi8sG3orMi7pG3-Unlocker` 則表示不受補丁限制。
- 目前在酷安論壇上已發現使用此類漏洞已成功解鎖 Snapdragon 8 Gen 2, Snapdragon 8 Gen 3 與 Snapdragon 8 Elite 裝置的討論。
- Linuxoid-cn 系列專案顯示此鏈已被封裝成多個 SoC 與機型專用工具；其差異主要落在 temporary-root 來源、factory / engineering ABL、GPT layout、`Ennea.img` 與 Keymaster / RPMB 結構適配。
- 公開 `Mi8sG4-Unlocker` 腳本可確認其中一種實作是：先取得 permissive 與 Xiaomi 高權限服務寫入能力、暫時寫入 engineering ABL，再由 engineering fastboot 套用 unlock GPT、boot `Ennea.img`，最後恢復原始 GPT。其他 Release 可能採用 factory ADB、不同 root primitive 或 EDL 路徑，不應假設五個專案逐條命令完全一致。

參考資料：

- qualcomm_avb_exploit_poc（已封存）：<https://github.com/atlas4381/qualcomm_avb_exploit_poc>
- qualcomm_noavb_exploit_common：<https://github.com/kasnria001/qualcomm_noavb_exploit_common>
- 修補提交：<https://git.codelinaro.org/clo/la/abl/tianocore/edk2/-/commit/1b2e5f9c4e95db4c74570b828d047e45f9f426d1>
- Mi8G3-Unlocker：<https://github.com/Linuxoid-cn/Mi8G3-Unlocker>
- Mi8G2-Unlocker：<https://github.com/Linuxoid-cn/Mi8G2-Unlocker>
- Mi8sG4-Unlocker：<https://github.com/Linuxoid-cn/Mi8sG4-Unlocker>
- Mi8sG3orMi7pG3-Unlocker：<https://github.com/Linuxoid-cn/Mi8sG3orMi7pG3-Unlocker>
- Mi8E-Unlocker：<https://github.com/Linuxoid-cn/Mi8E-Unlocker>
- 第三方流程拆解與風險紀錄：<https://mitanyan98.hatenablog.com/entry/2026/06/13/095658>

### 2.6 MediaTek LK Cert Bypass 與 Bootloader 解鎖狀態修改

參考專案：

- lkpatcher：<https://github.com/R0rt1z2/lkpatcher>
- pwnage24mtk：<https://github.com/kasnria001/pwnage24mtk>
- fenrir：<https://github.com/R0rt1z2/fenrir>

本節同樣屬於 root 後的 Bootloader 攻擊面。攻擊者若已透過其他漏洞取得 root / kernel control，且該權限可直接存取 LK 或其他 boot-chain block device，就可能把修改後的 LK 覆寫回對應分區，將 temporary root 延伸為解鎖狀態修改、標準 fastboot 解鎖路徑恢復，或其他持久化 boot-chain 行為。

不過，root 只解決「能否寫入分區」的一部分問題，並不會讓未簽章或已被修改的 LK 自動通過 MediaTek secure boot。這也是 cert bypass 在此鏈中的角色：**root / kernel control 提供或協助取得 LK 分區寫入 primitive；LK patch 改變解鎖行為；cert bypass 則讓修改後 LK 有機會被受影響的 Preloader 接受。** 三者缺少任何一項，都不等於已完成 Bootloader 解鎖鏈。

此類研究聚焦於 MediaTek Preloader 對 `bl2_ext`、LK、ATF 等 boot chain 元件的 ASN.1 / `cert2` 憑證驗證流程。公開研究指出，部分 V5 / V6 實作的憑證解析邏輯可能錯誤處理巢狀物件或額外的 hash 欄位，使修改後映像可保留原始簽章資料，同時讓驗證流程採用攻擊者指定的 partition header hash 與 image hash。

`lkpatcher` 已整合兩種 cert bypass 產生策略：新版 `override` 路徑會在未修改的原始憑證前加入 hash override 結構；`wrap` 路徑則對應較舊的 V5 / 部分 V6 解析行為。兩者的目的都是讓修改後的 bootloader partition 在受影響的憑證解析器中仍可能通過驗證。

通過憑證驗證只代表修改後映像可能被 boot chain 接受，真正的 Bootloader 解鎖效果仍來自 **LK 行為本身的 patch**。依裝置實作不同，可能包含兩種方向：

- **直接修改 lock state 邏輯**：使 LK 以 unlocked 狀態運作，或改變其對 `seccfg` / device lock state 的判斷。
- **恢復標準解鎖路徑**：修改被 OEM 停用或限制的 fastboot unlock handler，使裝置可再透過標準解鎖指令完成狀態轉換。

需要特別區分三個彼此獨立的能力：

1. **LK patch** 負責改變 unlock policy、fastboot 行為或後續映像驗證邏輯。
2. **cert bypass** 負責讓修改後的 LK / boot chain partition 有機會通過受影響的 MediaTek 憑證驗證。
3. **底層寫入 primitive** 負責將修改後映像寫回裝置；cert bypass 本身不提供 BROM、Preloader、DA 或 fastboot 的分區寫入能力。

因此，實際鏈仍需先具備可用的低層寫入路徑。這項能力可能來自已取得的 root / kernel control，也可能來自既有的 BROM / Preloader / DA 弱點、已開放的 fastboot、廠商維修通道或其他 boot chain 漏洞。若 root context 仍被 SELinux、block-device 權限或硬體寫入保護阻擋，即使已產生可通過驗證的修改映像，也無法把它安裝到目標裝置。

#### 2.6.1 與 fenrir 的可能組合

`fenrir` 利用 MediaTek boot chain 在特定 `seccfg` 狀態下未正確驗證 `bl2_ext` 的邏輯缺陷，取得 EL3 code execution，並可進一步影響後續映像驗證與 lock-state 呈現。cert bypass 則從另一個方向處理已修改 boot chain 元件的憑證接受問題。

若目標裝置的 certificate parser、partition 封裝、`bl2_ext` / LK 版本與寫入路徑均相容，兩者可能組成：

- 以 `lkpatcher` 修改 LK 的 unlock / fastboot 行為。
- 以 cert bypass 讓修改後元件通過 Preloader 的憑證驗證。
- 視裝置需求加入 `fenrir`，在 `bl2_ext` / EL3 階段控制後續驗證流程，或形成 lock-state spoof / fake locked 狀態。

這種組合屬於**可能的裝置特定漏洞鏈**，不代表 `lkpatcher` 與 `fenrir` 在所有 MediaTek 裝置上都能直接串接。部分裝置可能只需要其中一條路徑；其他裝置則可能因 SBC、不同 cert parser、OEM 客製 LK、Anti-rollback 或分區寫入限制而無法利用。

#### 2.6.2 OEM 客製解鎖狀態與 RPMB

AOSP 定義了 `LOCKED` / `UNLOCKED` 的基本語意，但裝置如何保存、驗證與同步這些狀態，仍可由 OEM 客製。除了 LK 讀取的 `seccfg`，廠商還可能加入 TEE / RPMB 中的持久化授權資料、裝置綁定資訊、Anti-rollback 狀態，以及帳號或伺服器端的解鎖紀錄。

Xiaomi 的官方解鎖流程包含小米帳號與裝置綁定、等待期及伺服器端授權。針對部分 Xiaomi MediaTek 裝置，社群逆向與實機觀察進一步指出，stock LK 可能同時檢查 `seccfg` 與 RPMB 中的裝置特定解鎖驗證資料；只修改 `seccfg`，或換用略過該檢查的 patched LK，未必會建立與官方流程相同的完整解鎖狀態。

> 證據狀態：`Community reported` / `Unverified`。上述 RPMB 雙重檢查目前主要來自特定 Xiaomi MediaTek 機型的社群逆向與實測，本專案尚未獨立重現，不應直接外推至全部 Xiaomi、Qualcomm 或 MediaTek 裝置。

#### 2.6.3 流程示意

```mermaid
flowchart TD
    A["先透過 kernel、GPU、系統服務或其他漏洞取得 root / kernel control"] --> B{"是否能寫入 LK / boot-chain block device"}
    X["或由 BROM、Preloader、DA、fastboot 或維修通道取得寫入 primitive"] --> B
    B -->|"否"| C["僅取得 runtime root，無法安裝修改後 LK"]
    B -->|"是"| D["取得與目標裝置及韌體完全匹配的 LK / boot-chain 映像"]
    D --> E{"選擇裝置相容路徑，可單獨使用或在各自條件成立時組合"}
    E -->|"LK / lkpatcher 路徑"| F["建立裝置特定 LK patch：unlocked state 或標準 fastboot unlock handler"]
    F --> G["對修改後 LK 套用相容的 cert2 bypass"]
    G --> H{"目標 Preloader 的憑證解析路徑是否受影響"}
    H -->|"否或已修補"| I["修改後 LK 不會被接受"]
    H -->|"是"| J["取得可被目標 boot chain 接受的修改後 LK"]
    E -->|"fenrir 路徑"| K["準備匹配裝置的 bl2_ext / EL3 payload"]
    K --> L{"裝置是否存在 fenrir 邏輯缺陷且 payload 相容"}
    L -->|"否"| M["fenrir 路徑不適用"]
    L -->|"是"| N["取得 bl2_ext / EL3 控制或 lock-state spoof 能力"]
    J --> O["透過既有寫入 primitive 覆寫對應 LK 分區"]
    N --> P["透過既有寫入 primitive 安裝對應 fenrir 元件"]
    O --> Q{"啟動、Anti-rollback 與 OEM 客製檢查是否通過"}
    P --> Q
    Q -->|"否"| R["無法正常啟動，可能進入修復流程"]
    Q -->|"是"| S{"實際形成的裝置特定結果"}
    S --> T["LK 採用 unlocked policy 或恢復標準 fastboot 解鎖路徑"]
    S --> U["形成 fake lock / lock-state spoof 呈現"]
    S --> V["取得 EL3 或後續 boot-chain 控制"]
    T --> W{"seccfg、RPMB / secure storage 與 LK 判斷是否一致"}
    W -->|"是"| Y["形成與 OEM 持久化檢查一致的 Bootloader 狀態"]
    W -->|"否"| Z["解鎖可能僅在 patched LK 下有效；刷回 stock LK 後可能重新鎖定或狀態不一致"]
    U --> AA["是否能通過 Key Attestation / Play Integrity 仍須另外驗證"]
```

#### 2.6.4 風險定位

| 分類 | 內容 |
| --- | --- |
| 類型 | MediaTek LK Certificate Verification Bypass / Bootloader State Manipulation |
| 在攻擊鏈中的位置 | Post-root / Post-kernel-control LK Replacement and Bootloader State Manipulation |
| 攻擊位置 | Preloader cert parser、`bl2_ext`、LK、`seccfg`、RPMB / secure storage 檢查、fastboot unlock handler |
| 主要用途 | 讓修改後 bootloader 元件通過驗證，進而影響 unlock state 或恢復標準解鎖流程 |
| 是否直接取得 root | 否；成功解鎖或控制 boot chain 後，仍需載入修改映像才能形成持久化 root |
| 必要條件 | 易受影響的 cert parser、裝置特定 LK patch、匹配韌體、由 root / kernel control 或其他路徑取得的底層寫入 primitive，以及與 OEM 持久化狀態相容的處理方式 |
| 與 fenrir 的關係 | 可能在相容裝置上串接 EL3 / `bl2_ext` 控制與 lock-state spoof，但不是必要或通用組合 |
| 主要限制 | V5 / V6 憑證格式差異、SBC、Anti-rollback、OEM 客製 LK、RPMB / TEE 狀態、服務端授權、修補狀態與分區寫入限制 |

#### 2.6.5 公開狀態與 CVE 對應

- `lkpatcher` 已公開 cert bypass 的 `override` / `wrap` 實作，以及 fastboot、dm-verity、orange / red state 等 LK patch 類別。
- `pwnage24mtk` 將該 ASN.1 憑證解析問題描述為與 `CVE-2023-20696` 類似並標示「Patched」，README 同時列出 `CVE-2023-20696` 與 `CVE-2025-20730`，並分別說明舊 V5 / V6 與新 V6 parser 的利用差異。
- `CVE-2025-20730` 為 MediaTek 2025 年 11 月公告的 Preloader insecure default value 權限提升（需已取得 System 權限），影響 MT6739 ～ MT6991 等多款晶片；`CVE-2023-20696` 官方描述則是 Preloader 缺少邊界檢查的 out-of-bounds write。兩者的官方描述都未直接提到 ASN.1 / `cert2` 解析，`pwnage24mtk` 也未說明哪個 CVE 對應 V5 / V6 哪一種變體，因此本報告將其視為「上游列出的相關 CVE」，不直接把 `override` 或 `wrap` 變體標記為任一 CVE。
- `lkpatcher` README 仍指出部分流程需要先處理 `seccfg`，且使用 SBC 的裝置可能不受支援，顯示實際可利用性仍須逐裝置與逐韌體驗證。

參考資料：

- lkpatcher README：<https://github.com/R0rt1z2/lkpatcher>
- lkpatcher cert bypass 實作：<https://github.com/R0rt1z2/lkpatcher/blob/master/lkpatcher/cert_bypass.py>
- lkpatcher 預設 patch 類別：<https://github.com/R0rt1z2/lkpatcher/blob/master/patches.json>
- pwnage24mtk：<https://github.com/kasnria001/pwnage24mtk>
- fenrir：<https://github.com/R0rt1z2/fenrir>
- CVE-2023-20696：<https://nvd.nist.gov/vuln/detail/CVE-2023-20696>
- CVE-2025-20730：<https://www.cve.org/CVERecord?id=CVE-2025-20730>
- MediaTek Product Security Bulletin（2025-11）：<https://corp.mediatek.com/product-security-bulletin/November-2025>
- AOSP Device state：<https://source.android.com/docs/security/features/verifiedboot/device-state>
- AOSP Locking and unlocking the bootloader：<https://source.android.com/docs/core/architecture/bootloader/locking_unlocking>
- Xiaomi 官方 Bootloader 解鎖說明：<https://www.mi.com/tw/support/faq/details/KA-21069/>
- Xiaomi MIUI Security White Paper - Secure Storage：<https://trust.mi.com/docs/miui-security-white-paper-global/3/1>
- Xiaomi MTK `seccfg` / RPMB 雙重檢查社群觀察：<https://4pda.to/forum/index.php?showtopic=721838&st=59800>

### 2.7 Post-root Biometric AuthToken 攻擊：PIN Recovery / CE Bypass

參考研究：

- DARKNAVY - The Biometric AuthToken Heist：<https://www.darknavy.org/blog/the_biometric_authtoken_heist/#disclosure>

> 證據狀態：`Upstream documented`。研究文章提供多裝置結果與技術細節；本專案未取得完整跨機型 PoC，也未獨立重現各廠商案例。

DARKNAVY 在[研究原文](https://www.darknavy.org/blog/the_biometric_authtoken_heist/)中將 root 定義為具備核心層（EL1）讀寫能力，並假設研究環境可與相關的生物辨識信任應用程式（TA）互動。僅有 Android 使用者空間的 UID 0，尚不足以確認符合這項假設。研究評估的是這種條件下 AuthToken、Gatekeeper 與 KeyMint 之間的信任關係。

正常情況下，即使攻擊者已取得 root，PIN 驗證與 Credential Encryption（CE）相關金鑰仍受 TEE / TrustZone 保護，不能直接從 Android normal world 讀取。DARKNAVY 的研究指出，部分廠商的 fingerprint / face TA 可能因權限檢查不足、敏感資訊記錄或記憶體安全問題，暴露原本只應存在於 secure world 的 AuthToken 簽發能力或 HMAC key。

若攻擊者可取得或偽造能被 KeyMint 接受的有效 AuthToken，就可能繞過原本由 Gatekeeper 執行的線上重試限制，將既有 root 權限延伸為 PIN recovery；在部分裝置與韌體組合上，還可能進一步造成 CE 資料解密風險。

#### 2.7.1 主要攻擊面

研究中歸納的風險路徑可概括為：

- biometric TA 未正確綁定真實且新鮮的生物辨識事件，卻可簽發或回傳有效 AuthToken。
- production trustlet 或 secure-world log 洩漏 AuthToken HMAC key。
- biometric TA 記憶體破壞使攻擊者取得 HMAC key 或其他 token 產生能力。
- KeyMint 未嚴格區分 gatekeeper 與 biometric AuthToken 類型，使特定 token 在不應被接受的情境下仍可使用。

#### 2.7.2 在攻擊鏈中的位置

```mermaid
flowchart TD
    A["研究假設具備核心層（EL1）讀寫能力"] --> B["研究環境可與裝置的生物辨識 TA 互動"]
    B --> C{"是否存在可利用的 AuthToken 路徑"}
    C -->|"否"| D["Root 本身仍無法直接讀取或恢復 PIN"]
    C -->|"是"| E{"可取得的 primitive"}
    E --> F["未授權 AuthToken 簽發或回傳"]
    E --> G["HMAC key 洩漏或 TA 記憶體破壞"]
    F --> H["取得 HMAC-valid AuthToken"]
    G --> H
    H --> I{"KeyMint 是否接受 token 類型、SID、時效與裝置狀態"}
    I -->|"否"| J["驗證失敗，攻擊鏈在 KeyMint 邊界停止"]
    I -->|"是"| K["解開受 AuthToken 保護的 Synthetic Password 中間資料"]
    K --> L["繞過 Gatekeeper 線上節流並進行 PIN recovery"]
    L --> M{"BFU / AFU 與 CE 解密條件是否成立"}
    M -->|"是"| N["恢復 PIN 並造成 CE 資料解密風險"]
    M -->|"否"| O["僅在受限狀態下完成 PIN recovery 或無法解開 CE"]
```

#### 2.7.3 公開驗證與適配限制

DARKNAVY 檢查了 9 家廠商的 30 多台 Android 裝置，並在其中 7 家廠商的 **8 台 Gatekeeper 架構裝置**上確認可復原 PIN。其中 6 台在首次解鎖前（BFU）即能重現，且此時憑證加密（CE）資料的保護也失效。另 2 台僅在首次解鎖後（AFU）重現。這組實測結果不能直接外推到其他驗證架構。

這些結果不代表存在跨機型通用的 PIN recovery 工具。實際利用高度依賴：

- 裝置實際載入的 fingerprint / face TA
- 指紋感測器供應商與 sensor SDK
- Qualcomm、MediaTek 或其他 TEE 平台實作
- Keymaster / KeyMint 對 AuthToken 類型與欄位的檢查
- BFU / AFU 狀態
- vendor、TEE 與 trustlet 韌體是否已修補

同一手機型號也可能因地區、批次或感測器供應商不同而載入不同 biometric TA，因此必須逐裝置、逐韌體確認，不能只依型號或 Android 安全性修補日期推論。

#### 2.7.4 風險定位

| 分類 | 內容 |
| --- | --- |
| 類型 | Post-root TEE / AuthToken Attack Surface |
| 是否直接取得 root | 否。研究假設已具備核心層（EL1）讀寫能力 |
| 主要影響 | PIN recovery、CE 資料解密風險、受驗證保護操作風險提升 |
| 相關元件 | Biometric TA、Gatekeeper、Keymaster / KeyMint、AuthToken、TEE / TrustZone |
| 是否通用 | 否，需依 TA、sensor、TEE、KeyMint 與韌體版本適配 |
| 公開狀態 | 技術細節與多裝置實測結果已公開；未提供跨機型通用 exploit 工具 |
| 報告定位 | 評估核心層已受控制時，特定 Gatekeeper 架構裝置的憑證與 CE 資料保護風險 |

#### 2.7.5 已公開修補資訊

研究揭露的案例包含 Samsung `CVE-2025-20987`、`CVE-2025-20988`、`CVE-2025-20989`，以及 Meizu `CNVD-2025-08623`；Motorola、TECNO 與其他未具名廠商亦已確認或修補相關問題。

> 註：DARKNAVY disclosure 與 Samsung 官方公告對 `CVE-2025-20988` / `CVE-2025-20989` 的漏洞類型對照不同。本文採 Samsung 官方公告：`CVE-2025-20988` 為 fingerprint trustlet out-of-bounds read，`CVE-2025-20989` 為 improper logging / HMAC key 洩漏。

參考資料：

- DARKNAVY 研究全文：<https://www.darknavy.org/blog/the_biometric_authtoken_heist/>
- Samsung Mobile Security（SMR Jun-2025 Release 1）：<https://security.samsungmobile.com/securityUpdate.smsb?month=06&year=2025>

### 2.8 Post-root TEE / RKP 攻擊：Keybox / 身分材料擷取與憑證簽發濫用

> **社群回報的 Google RKP 部分緩解（截至 2026-12-16）**　據社群回報，憑證佈建時的 Bootloader 狀態可能影響後續 Play Integrity 判定。AOSP 已記載相關欄位，Google 是否調整判定政策及適用範圍仍待確認。詳見 [§2.8.5](#285-社群回報的-google-rkp-部分緩解)。

參考專案與規格：

- TEE Attestation Extraction：<https://github.com/gungnir-sanye/tee-attestation-extraction>
- Duck ToolBox：<https://github.com/eltavine/Duck-ToolBox>
- AOSP `IRemotelyProvisionedComponent`：<https://android.googlesource.com/platform/hardware/interfaces/+/f84593a4594c3b7e748e29d4cdd1c5434fea6e54/security/rkp/aidl/android/hardware/security/keymint/IRemotelyProvisionedComponent.aidl>
- AOSP RKP `DeviceInfo`：<https://android.googlesource.com/platform/hardware/interfaces/+/9b13077c4c0e2a45c49fe31cfe6029a117011b8e/security/rkp/aidl/android/hardware/security/keymint/DeviceInfo.aidl>

**Device RKP Issuer 的版本與研究來源**

| 版本 | Duck ToolBox 的實作署名 | 本報告的引用依據 |
| --- | --- | --- |
| Legacy V1 AIDL | 改編自 [LazyBonesLZY/rkp-v1-oracle](https://github.com/LazyBonesLZY/rkp-v1-oracle) 的 `b28480c` 版本（[MIT 授權](https://github.com/LazyBonesLZY/rkp-v1-oracle/blob/b28480c98c1256753aed140c6ff86d0336f55c45/LICENSE)）。 | [Duck ToolBox README](https://github.com/eltavine/Duck-ToolBox/blob/db43a2de23dc1c3d99f433c4200b15fedaa64812/README.md#L94-L98) 與[更新紀錄](https://github.com/eltavine/Duck-ToolBox/blob/db43a2de23dc1c3d99f433c4200b15fedaa64812/CHANGELOG.md#L253-L254) |
| Native V1 | 改編自 aviraxp 在 PR #19 提交的版本。 | [Duck ToolBox README 的 Native V1 署名](https://github.com/eltavine/Duck-ToolBox/blob/db43a2de23dc1c3d99f433c4200b15fedaa64812/README.md#L110-L111) |
| V2 | [Duck ToolBox README（`db43a2d`）](https://github.com/eltavine/Duck-ToolBox/blob/db43a2de23dc1c3d99f433c4200b15fedaa64812/README.md#L90-L122) 未指明 V2 的外部改編來源。 | [AOSP `CSR_V2` CDDL](https://android.googlesource.com/platform/hardware/interfaces/+/04d2ed4ff01dcfb62d8e6fce492d315b3749e3cc/security/rkp/aidl/android/hardware/security/keymint/generateCertificateRequestV2.cddl) 定義資料格式。[看雪的 QTI KeyMint CSR 分析](https://bbs.kanxue.com/thread-293244.htm)提供研究背景，無法據此確認 Duck ToolBox 的程式碼來源。 |

§2.8.1 的 `CSR_V2` 說明與 §2.8.2 流程圖中的對應分支僅適用於 V2。§2.8.5 的社群回報尚不足以判定哪些版本受到影響。

> 證據狀態：AOSP 介面與欄位為 `Upstream documented`；第三方擷取／簽發路徑為 `Upstream documented` 或 `Community reported`，本專案未逐裝置獨立重現。

這一類風險適合納入本報告，但應歸類為 **已取得 root、kernel 或 boot-chain 控制後的 attestation trust compromise**，而不是第一階段 root 漏洞。它與 `2.2` 的差異在於：`2.2` 討論驗證結果在傳輸或伺服器綁定上的轉送、替換與重放；本節則討論裝置端 attestation 身分材料本身被擷取，或 KeyMint / RKP 簽發流程被當成 certification oracle。

#### 2.8.1 兩種不同的公開路徑

| 路徑 | 公開案例記載的 Bootloader 鎖態 | 前置條件與作用面 | 可能產物 | 證據範圍 |
| --- | --- | --- | --- | --- |
| 裝置特定 TEE / KeyMint 擷取 | Nothing Phone (2a) 與 Redmi Note 11T Pro 的研究環境採用已解鎖的裝置。 | 已建立可控制的 boot-chain / TEE 研究環境，並使用與裝置、TA、槽位及韌體完全匹配的診斷 patch | 既有 Keybox、RKP seed / CDI 衍生身分材料、憑證鏈 | `tee-attestation-extraction` 另收錄 Redmi K70E。這兩個案例的鎖態紀錄僅代表各自的測試環境，無法據此推定其他機型或韌體的必要條件。 |
| Qualcomm KeyMint CSR 簽發濫用 | 公開分析記載建立 CSR 時未變更鎖態，未交代成功案例的初始鎖態或簽發當下的鎖態。 | 已有 root，且可呼叫特定 QTI KeyMint TA 私有介面；目標 TA 必須確實存在 `MacedPublicKey` MAC / 來源驗證缺口 | 由 normal world 軟體私鑰配對的 RKP certificate chain / `keybox.xml` | [Duck ToolBox 的 OnePlus PJX110 紀錄](https://github.com/eltavine/Duck-ToolBox/blob/db43a2de23dc1c3d99f433c4200b15fedaa64812/README.md#L134-L137)顯示測試未取得憑證。§2.8.5 的 OnePlus Pad 2 Pro 回報來自不同裝置，兩者無法用來比較上鎖與解鎖的影響。 |

[AOSP `DeviceInfo` 規格](https://android.googlesource.com/platform/hardware/interfaces/+/9b13077c4c0e2a45c49fe31cfe6029a117011b8e/security/rkp/aidl/android/hardware/security/keymint/DeviceInfo.aidl)中的 `bootloader_state`、`vb_state` 和 `vbmeta_digest` 在第 1 版為選填，第 2、3 版為必填。這些版號指 `DeviceInfo` 資料格式，不能直接對應 Duck ToolBox 的 V1、V2 實作名稱。欄位規格只說明裝置回報的資訊，無法據此判斷本機權限要求或 Google 的簽發政策。

第二條路徑不是把既有 `CDI_Leaf` 或硬體私鑰直接「導出」。其風險在於 normal world 先產生可攜出的 P-256 私鑰，再要求受影響 KeyMint TA 為對應公鑰建立 `CSR_V2`；若裝置端驗證與 Google RKP 後端都接受，最後可能得到一組「憑證鏈有效、私鑰卻位於 normal world」的可移植 attestation 身分。

#### 2.8.2 可能被攻擊的流程

```mermaid
flowchart TD
    A["已取得 root、kernel 或 boot-chain 控制"] --> B{"目標裝置存在何種可達路徑"}

    B -->|"裝置特定 TEE 擷取"| C{"是否有該機型和韌體的研究環境紀錄"}
    C -->|"否"| C0["前置條件與鎖態未確認"]
    C -->|"是"| D["僅按該案記載的環境評估"]
    D --> E{"是否取得可驗證的既有 attestation 材料"}
    E -->|"否"| E0["停止：不可把日誌、模擬資料或單次成功啟動視為 Keybox / RKP seed"]
    E -->|"是"| F["驗證格式、私鑰與憑證公鑰、CSR 身分及證書鏈關係"]
    F --> G{"取得的是哪一類材料"}
    G -->|"既有 Factory Keybox"| P1["既有私鑰與憑證鏈外流"]
    G -->|"RKP / CDI 衍生身分"| M["以同輪 DICE 與 DeviceInfo 建立 CSR"]

    B -->|"Qualcomm KeyMint CSR 路徑"| H["公開案例未交代簽發時的 Bootloader 鎖態"]
    H --> I["在 normal world 產生可匯出的 P-256 keypair"]
    I --> J["將公鑰交由 QTI KeyMint TA 建立 CSR_V2"]
    J --> K{"TA 是否正確驗證 MAC 與金鑰來源"}
    K -->|"是"| K0["拒絕非安全硬體來源金鑰，路徑停止"]
    K -->|"否"| L["TA 對攻擊者控制的公鑰建立有效 CSR"]

    M --> N["CSR 中的 DeviceInfo 依格式版本記載裝置狀態"]
    L --> N
    N --> O{"Google RKP 後端是否接受並簽發"}
    O -->|"否"| O0["只有本機產物，沒有可用的 RKP 憑證鏈"]
    O -->|"是"| P2["取得 RKP 憑證鏈，憑證可能記錄佈建時的 Verified Boot 狀態"]

    P1 --> Q["進入後續 attestation 身分使用階段"]
    P2 --> Q
    Q --> R{"憑證仍有效、未撤銷，且目標後端接受嗎"}
    R -->|"否"| S["實際濫用價值受限"]
    R -->|"是"| T["遠端服務可能錯判裝置仍具可信硬體身分"]
```

判讀案例時，應分別記錄裝置端觀察、Google RKP 是否簽發憑證，以及遠端服務的驗證結果。即使本機顯示已上鎖，仍須另行確認後兩項。

#### 2.8.3 證據與影響邊界

- 對於已記載的 Bootloader 狀態，應區分建立研究環境、憑證佈建與後續驗證三個時間點。缺少紀錄的時間點一律標為未知。
- `tee-attestation-extraction` 的公開副本是去敏後的研究檔案，明示內容由 AI 根據既有工程資料整理，未逐項人工執行、獨立重現或簽字確認；真實 Keybox、seed、私鑰與裝置唯一材料不在公開內容中。
- 建立 CSR 時未改變鎖態，僅能說明該步驟沒有切換狀態。未提供相同裝置與韌體在兩種鎖態下的對照結果，無法判定鎖態是否影響簽發。
- Duck ToolBox 的 TEE Attestation Extractor 目前負責離線解析、配對與驗證既有 capture，不包含取得裝置 capture 或製作韌體 patch 的能力。
- Duck Device RKP Issuer 實作的是「以裝置 KeyMint 為軟體產生公鑰建立 CSR」的路徑，不等於導出 HUK、UDS、`CDI_Leaf`、RPMB key、AVB / Secure Boot 私鑰或 StrongBox / eSE 祕密。
- 取得 `keybox.xml`、私鑰與憑證鏈不保證能取得 Play Integrity 的 `MEETS_STRONG_INTEGRITY` 判定。憑證效期、撤銷狀態與遠端服務的判定結果應分別記錄。
- 此攻擊面高度依賴 SoC、TEE OS、KeyMint TA 版本、OEM 韌體與後端行為，不應推論所有 Qualcomm、MediaTek 或 Android 裝置皆受影響。

#### 2.8.4 風險定位

| 分類 | 內容 |
| --- | --- |
| 類型 | Post-root / Post-bootchain TEE and Attestation Trust Compromise |
| 是否直接取得 root | 否，root、kernel 或 boot-chain 控制是前置條件 |
| 主要影響 | Keybox / RKP 身分材料外流、CSR 簽發濫用、可移植 attestation 身分 |
| 相關元件 | TEE / TrustZone、KeyMint、RKP、DICE / CDI、Keybox、Google RKP backend |
| 是否通用 | 否，需逐 SoC、TA、韌體、裝置與後端驗證 |
| 與 2.2 的差異 | 2.2 是傳輸與伺服器驗證繞過；2.8 是裝置端信任材料或簽發邊界受損 |
| 報告定位 | 取得高權限後，將裝置控制擴大為遠端硬體身分與 attestation 信任風險 |

#### 2.8.5 社群回報的 Google RKP 部分緩解

以下為同一頻道的連續回報（`Community reported`）。日期採臺北時間（UTC+8），代表發文日期。這些貼文無法確認 Google 是否變更政策或何時生效。

| 發文日期 | 內容與證據範圍 |
| --- | --- |
| 2026-10-17 | [第 3462 則所屬相簿](https://t.me/MlgmXyysd_bibilailai/3462)（[單張附圖](https://t.me/MlgmXyysd_bibilailai/3462?single)）回報 OnePlus Pad 2 Pro 成功取得 RKP 憑證。這與 §2.8.1 的 OnePlus PJX110 測試分屬不同裝置，不能用來比較修補前後的效果。 |
| 2026-12-10 | [第 3513 則](https://t.me/MlgmXyysd_bibilailai/3513)稱憑證會記錄佈建時的 `vb_state`，並將 `orange` 與未取得 `MEETS_STRONG_INTEGRITY` 的結果連結起來。作者另以重新上鎖的裝置為例，質疑伺服器能否單憑佈建時的 `green` 紀錄排除執行期間曾取得臨時 Root 的可能性（`Community reported`）。 |
| 2026-12-11 | [第 3514 則](https://t.me/MlgmXyysd_bibilailai/3514)補充 AOSP 的欄位定義，未提供另一組實機測試結果。 |

**官方規格（`Upstream documented`）**　[AOSP 的 RKP 裝置資訊](https://android.googlesource.com/platform/hardware/interfaces/+/9b13077c4c0e2a45c49fe31cfe6029a117011b8e/security/rkp/aidl/android/hardware/security/keymint/DeviceInfo.aidl)分別記錄 Bootloader 鎖態（`bootloader_state`）與 Verified Boot 狀態（`vb_state`）。裝置上鎖後若採用使用者設定的信任根，[開機狀態可為 `yellow`](https://source.android.com/docs/security/features/verifiedboot/boot-flow)。僅憑回鎖無法推定 `green`。

[AOSP 憑證佈建資訊擴充欄位](https://source.android.com/docs/security/features/keystore/attestation?hl=en#provisioninginfo_extension_schema)（OID `1.3.6.1.4.1.11129.2.1.30`）將 CBOR 鍵 `8` 定義為選填的 `vb_state`。`orange` 表示裝置在**憑證佈建時**回報 Bootloader 已解鎖。裝置可能快取憑證，因此這個值可能與日後 Key Attestation 回報的開機狀態不同。

依 [Google Play Integrity 判定條件](https://developer.android.com/google/play/integrity/verdicts)，Android 13 以上裝置要取得 `MEETS_STRONG_INTEGRITY`，須符合 `MEETS_DEVICE_INTEGRITY`，且所有分割區（含 Android 系統與 vendor 分割區）都須在過去一年內取得安全性更新。即使裝置符合條件，若發出請求的 App 未取得 Google Play 授權，系統仍會省略這個選填標籤。

**尚待確認（`Unverified`）**　本專案尚未獨立重現貼文所述的判定結果。佈建時的開機狀態無法單獨證明執行期完整性，缺少標籤也無法證明 Google 僅依 `vb_state` 作出判定。公開資料不足以推論所有解鎖裝置都會遭拒簽、既有憑證已撤銷，或裝置端 KeyMint TA 已修補。

## 3. 裝置受影響清單

### 3.1 Xiaomi / Redmi / POCO

> 註：  
> - 本表所有標示為 `Verified / Tested` 或 `Tested - Not reproduced` 的結果，均使用 Coolapk 使用者「@羊了个羊了个羊了个羊」所提供的工具進行測試。
> - `Verified / Tested` 表示在表列裝置、韌體與工具組合下成功將 SELinux 狀態修改為 permissive；`Tested - Not reproduced` 只表示該次測試未能成功，不代表裝置或該韌體已確認不受影響。
> - `Unverified` 表示尚未使用相同方式完成驗證；未列出的機型與版本同樣不能據此判定為不受影響。
> - 外部公開專案所宣稱的裝置適配另列於各漏洞章節；在未獨立重現前，不會直接併入本表的 `Verified / Tested` 狀態。
> - 歷史測試未全部保留完整 build fingerprint / ROM build；欄位為 `N/A` 的 `Verified / Tested` 紀錄屬於 metadata incomplete，不能外推至其他韌體版本。

| codename | 手機型號名稱 | 平台 | 最後測試 Android 版本 | 最後測試安全性修補日期 | 漏洞名稱 / CVE | 證據狀態 | 備註 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| cupid     | Xiaomi 12         | Snapdragon 8 Gen 1    | Android 15 | 2025-11-01 | CVE-2025-21479 | Tested - Not reproduced | |
| zeus      | Xiaomi 12 Pro     | Snapdragon 8 Gen 1    | N/A | N/A | CVE-2025-21479 | Unverified | |
| mayfly    | Xiaomi 12S        | Snapdragon 8+ Gen 1   | N/A | N/A | CVE-2025-21479 | Unverified | |
| unicorn   | Xiaomi 12S Pro    | Snapdragon 8+ Gen 1   | N/A | N/A | CVE-2025-21479 | Unverified | |
| thor      | Xiaomi 12S Ultra  | Snapdragon 8+ Gen 1   | N/A | N/A | CVE-2025-21479 | Unverified | |
| fuxi      | Xiaomi 13         | Snapdragon 8 Gen 2    | N/A | N/A | ABL Cmdline Injection | Unverified | |
| nuwa      | Xiaomi 13 Pro     | Snapdragon 8 Gen 2    | N/A | N/A | ABL Cmdline Injection | Unverified | |
| ishtar    | Xiaomi 13 Ultra   | Snapdragon 8 Gen 2    | N/A | N/A | ABL Cmdline Injection | Unverified | |
| houji     | Xiaomi 14         | Snapdragon 8 Gen 3    | N/A | N/A | ABL Cmdline Injection | Verified / Tested | |
| shennong  | Xiaomi 14 Pro     | Snapdragon 8 Gen 3    | N/A | N/A | ABL Cmdline Injection | Unverified | |
| aurora    | Xiaomi 14 Ultra   | Snapdragon 8 Gen 3    | N/A | N/A | ABL Cmdline Injection | Unverified | |
| dada      | Xiaomi 15         | Snapdragon 8 Elite    | N/A | N/A | ABL Cmdline Injection | Unverified | |
| haotian   | Xiaomi 15 Pro     | Snapdragon 8 Elite    | N/A | N/A | ABL Cmdline Injection | Unverified | |
| xuanyuan  | Xiaomi 15 Ultra   | Snapdragon 8 Elite    | N/A | N/A | ABL Cmdline Injection | Unverified | |
| pudding   | Xiaomi 17         | Snapdragon 8 Elite Gen 5  | N/A | N/A | ABL Cmdline Injection | Unverified | |
| pandora   | Xiaomi 17 Pro     | Snapdragon 8 Elite Gen 5  | N/A | N/A | ABL Cmdline Injection | Unverified | |
| popsicle  | Xiaomi 17 Pro Max | Snapdragon 8 Elite Gen 5  | N/A | N/A | ABL Cmdline Injection | Unverified | |
| nezha     | Xiaomi 17 Ultra   | Snapdragon 8 Elite Gen 5  | N/A | N/A | ABL Cmdline Injection | Unverified | |
| liuqin    | Xiaomi Pad 6 Pro              | Snapdragon 8+ Gen 1   | N/A | N/A | CVE-2025-21479 | Unverified | |
| yudi      | Xiaomi Pad 6 Max 14           | Snapdragon 8+ Gen 1   | N/A | N/A | CVE-2025-21479 | Unverified | |
| sheng     | Xiaomi Pad 6S Pro 12.4        | Snapdragon 8 Gen 2    | N/A | N/A | ABL Cmdline Injection | Unverified | |
| uke       | Xiaomi Pad 7 / POCO Pad X1    | Snapdragon 7+ Gen 3   | N/A | N/A | CVE-2025-21479 | Unverified | |
| muyu      | Xiaomi Pad 7 Pro              | Snapdragon 8s Gen 3   | N/A | N/A | ABL Cmdline Injection | Unverified | |
| yupei     | Xiaomi Pad 8                  | Snapdragon 8s Gen 4   | N/A | N/A | ABL Cmdline Injection | Unverified | |
| piano     | Xiaomi Pad 8 Pro              | Snapdragon 8 Elite    | N/A | N/A | ABL Cmdline Injection | Unverified | |
| ruyi      | Xiaomi MIX Flip               | Snapdragon 8 Gen 3    | N/A | N/A | ABL Cmdline Injection | Unverified | |
| bixi      | Xiaomi MIX Flip 2             | Snapdragon 8 Elite    | N/A | N/A | ABL Cmdline Injection | Unverified | |
| babylon   | Xiaomi MIX Fold 3             | Snapdragon 8 Gen 2    | N/A | N/A | ABL Cmdline Injection | Unverified | |
| goku      | Xiaomi MIX Fold 4             | Snapdragon 8 Gen 3    | N/A | N/A | ABL Cmdline Injection | Unverified | |
| marble    | Redmi Note 12 Turbo / POCO F5     | Snapdragon 7+ Gen 2   | Android 15 | 2026-05-01 | CVE-2025-21479 | Verified / Tested | 安全補丁晚於 Qualcomm 2025-06 修補仍可重現 |
| sapphiren | Redmi Note 13 NFC                 | Snapdragon 685        | Android 15 | 2026-01-01 | ABL Cmdline Injection | Verified / Tested | |
| creek     | Redmi 15 / POCO M7                | Snapdragon 685        | Android 15 | 2026-01-01 | ABL Cmdline Injection | Verified / Tested | |
| spring    | REDMI Note 15R / Redmi 15 5G / POCO M7 Plus 5G / POCO M8s 5G | Snapdragon 6s Gen 3 | Android 15 | 2025-09-01 | ABL Cmdline Injection | Verified / Tested | 黑屏無畫面 |
| kunzite   | Redmi Note 15 5G                  | Snapdragon 6 Gen 3    | Android 15 | 2026-02-01 | ABL Cmdline Injection | Verified / Tested | 黑屏無畫面；2026-02-01 安全補丁仍可利用 |
| ingres    | Redmi K50 Gaming / POCO F4 GT     | Snapdragon 8 Gen 1    | Android 14 | 2025-04-01 | CVE-2025-21479 | Tested - Not reproduced | |
| diting    | Redmi K50 Ultra / Xiaomi 12T Pro  | Snapdragon 8+ Gen 1   | Android 15 | 2025-05-01 | CVE-2025-21479 | Verified / Tested | |
| mondrian  | Redmi K60 / POCO F5 Pro           | Snapdragon 8+ Gen 1   | Android 15 | 2026-02-01 | CVE-2025-21479 | Verified / Tested | |
| socrates  | Redmi K60 Pro                     | Snapdragon 8 Gen 2    | N/A | N/A | ABL Cmdline Injection | Unverified | |
| vermeer   | Redmi K70 / POCO F6 Pro           | Snapdragon 8 Gen 2    | N/A | N/A | ABL Cmdline Injection | Unverified | |
| manet     | Redmi K70 Pro                     | Snapdragon 8 Gen 3    | N/A | N/A | ABL Cmdline Injection | Unverified | |
| onyx      | Redmi Turbo 4 Pro / POCO F7       | Snapdragon 8s Gen 4   | N/A | N/A | ABL Cmdline Injection | Verified / Tested | 黑屏無畫面 |
| zorn      | Redmi K80 / POCO F7 Pro           | Snapdragon 8 Gen 3    | N/A | N/A | ABL Cmdline Injection | Unverified | |
| miro      | Redmi K80 Pro / POCO F7 Ultra     | Snapdragon 8 Elite    | N/A | N/A | ABL Cmdline Injection | Unverified | |
| annibale  | Redmi K90 / POCO F8 Pro           | Snapdragon 8 Elite    | N/A | N/A | ABL Cmdline Injection | Unverified | |
| myron     | Redmi K90 Pro Max / POCO F8 Ultra | Snapdragon 8 Elite Gen 5 | N/A | N/A | ABL Cmdline Injection | Unverified | |

### 3.2 fenrir 封存上游支援摘要

參考來源：

- 專案與完整支援清單：<https://github.com/R0rt1z2/fenrir#status>
- 官方 Releases：<https://github.com/R0rt1z2/fenrir/releases>

> 證據狀態：`Upstream documented`。本節為截至 2026-10-25 的整理快照，僅摘要上游封存前公開資訊，未由本專案逐機獨立實測。

`fenrir` 已於 2026-09-20 由上游作者封存並標示 deprecated。封存前的支援範圍跨及 Nothing / CMF、Lenovo、Tecno、Zinwa，以及部分 Xiaomi / Redmi / POCO MediaTek 裝置；公開 Releases 則主要可見 Nothing Phone (2a) 與 Nothing Phone (2a) Plus 的特定 NothingOS 建置。

上游另曾將 Vivo X80 Pro 描述為已知受影響裝置，但未提供正式 port / Release。所有可用性仍須依 codename、Preloader、`bl2_ext`、OTA 與區域韌體精確比對；完整且最新的裝置清單應直接查閱上游 README 與 Releases。

### 3.3 kaeru Fake Lock 原始碼支援清單

參考來源：

- 專案：<https://github.com/R0rt1z2/kaeru>
- Board 原始碼：<https://github.com/R0rt1z2/kaeru/tree/main/board>
- 本次核對快照：<https://github.com/R0rt1z2/kaeru/commit/88234209a2cb2ec2b1475bbc77fbef3bfc754cbd>

> 證據狀態：`Reverse-engineered`（公開原始碼核對）。此表固定於上列 commit，不代表本專案已逐機實測；`kaeru` 上游原始碼與文件採 AGPL-3.0，本節未納入其 implementation。

以下只收錄在該快照中同時具備可建置目標、lock-state hook，且實際註冊 `fastboot oem bldr_spoof` 或提供等效 board-local 實作的機型。僅出現在舊 Release、僅有設定旗標，或只是移除解鎖警告的目標不列入。

| Build target / codename | 裝置 | Fake-lock 實作 |
| --- | --- | --- |
| `next_ultra` | Digit Next Ultra | Board-local `bldr_spoof` 與 lock-state hook |
| `X670` | Infinix NOTE 12 | `CONFIG_SPOOF_SUPPORT` + board lock-state hook |
| `amar_row_lte` | Lenovo Tab M10HD (2nd Gen) LTE | `CONFIG_SPOOF_SUPPORT` + board lock-state hook |
| `penangf` | Motorola G13 / G23 | `CONFIG_SPOOF_SUPPORT` + board lock-state hook |
| `fogorow` | Motorola G24 | `CONFIG_SPOOF_SUPPORT` + board lock-state hook |
| `lamu` | Motorola G15 / G05 | `CONFIG_SPOOF_SUPPORT` + shared `board-lamu` hook |
| `lamulg` | Motorola E15 | `CONFIG_SPOOF_SUPPORT` + shared `board-lamu` hook |
| `lagos` | Motorola G06 | `CONFIG_SPOOF_SUPPORT` + board lock-state hook |
| `lamuc` | Motorola G17 / G17 Power | `CONFIG_SPOOF_SUPPORT` + shared `board-lamu` hook |
| `leade` | OPPO A5s | `CONFIG_SPOOF_SUPPORT` + board lock-state hook |
| `begonia` | Redmi Note 8 Pro | `CONFIG_SPOOF_SUPPORT` + board lock-state hook |
| `earth` | Redmi 12C / POCO C55 | `CONFIG_SPOOF_SUPPORT` + board lock-state hook |
| `fire` | Redmi 12 4G | `CONFIG_SPOOF_SUPPORT` + board lock-state hook |
| `fleur` | Redmi Note 11S 4G | `CONFIG_SPOOF_SUPPORT` + board lock-state hook |
| `lancelot` | Redmi 9 / Redmi 9 Prime | `CONFIG_SPOOF_SUPPORT` + board lock-state hook |
| `light` | POCO M4 5G / Redmi 10 5G / Redmi 11 Prime 5G / Redmi Note 11E / 11R | `CONFIG_SPOOF_SUPPORT` + board lock-state hook |
| `merlin` | Redmi 10X 4G / Redmi Note 9 | `CONFIG_SPOOF_SUPPORT` + board lock-state hook |
| `pissarro` | Redmi Note 11 Pro+ 5G | `CONFIG_SPOOF_SUPPORT` + board lock-state hook |
| `rosemary` | Redmi Note 10S / POCO M5s | `CONFIG_SPOOF_SUPPORT` + board lock-state hook |
| `ruby` | Redmi Note 12 Pro / Pro+ / Discovery 5G / Pro+ 5G | `CONFIG_SPOOF_SUPPORT` + board lock-state hook |

> 核對備註：
> - `wp56_defconfig` 雖啟用 `CONFIG_SPOOF_SUPPORT`，但相同快照中的 `board-wp56.c` 未安裝 lock-state hook，也未註冊 `bldr_spoof`，因此未列入。
> - `RMX2156` 的 fake-lock patch 被包在未定義、也未由其 `defconfig` 啟用的 `CONFIG_FORCE_LOCK_SPOOF` 條件區塊內，因此未列入目前可建置支援。
> - Meizu MX6 的 board patch 強制回報 **unlocked** 以開放操作，不是 fake lock，因此未列入。
> - 上述是原始碼層級的支援判定，不代表每個 target 都有官方預建映像或已經本報告獨立實機驗證。修改後 LK 仍須透過已解鎖寫入路徑、cert bypass、Preloader / BootROM 漏洞或其他裝置特定方式部署。

### 3.4 oppo-mtk-fastboot-unlock 上游支援摘要

參考來源：

- 專案：<https://github.com/Shocked-Cat/oppo-mtk-fastboot-unlock>
- 完整上游支援清單：<https://github.com/Shocked-Cat/oppo-mtk-fastboot-unlock/blob/main/support_list.md>

> 證據狀態：`Upstream documented`。本節為截至 2026-10-25 的整理快照，由本 repository 作者依上游資料撰寫簡短事實摘要；沒有轉載完整 device / chipset table，也沒有將上游結果標示為本專案的 `Verified / Tested`。

此專案研究 OPlus MediaTek 裝置的 factory Preloader / LK patch 流程，用於恢復或開啟 fastboot 與標準 Bootloader 解鎖路徑。上游清單主要涵蓋 OPPO 與 Realme，最後核對時未列出已驗證的 OnePlus 機型。

上游說明顯示，適用性高度依賴裝置、Android / LK 版本及可用的 DA / AUTH / 維修工具；主要討論範圍集中在 Android 11 至 Android 14，部分 Android 10 或 Android 15 以上建置無法套用 patch，另有機型需要降級、test point 或特定售後授權工具。能透過 MTKClient、GeekFlashTool 或 OPlus 工具讀寫裝置，也不等於 Preloader patch 已成功開啟 fastboot。

逐機型、device code、SoC 與測試狀態請直接查閱上游 `support_list.md`，本 repository 不複製或維護該完整清單。

### 3.5 Snapdragon 8 Elite Gen 5 / Snapdragon 8 Gen 5 GBL 候選裝置

以下裝置使用 `gbl_root_canoe` 指定的 Snapdragon 8 Elite Gen 5 / Snapdragon 8 Gen 5 平台，並曾被公開專案或相關資料提及，但尚未由本報告逐一獨立驗證（來源見 1.3 與 2.4）。SoC 符合只代表通過第一層篩選，仍須確認 ABL 是否保留 GBL 漏洞、是否啟用 Baseband Guard，以及具體韌體與修補狀態；`gbl_root_canoe` 上游部署本身另要求 Bootloader 已解鎖並已取得 root：

> 證據狀態：`Potentially affected` / `Unverified`。

- Xiaomi 17 series
- Redmi K90 Pro Max
- OnePlus 15 / Ace 6T
- RedMagic 11 series
- Nubia Z80 Ultra

## License / 授權

本 repository 中由專案作者持有權利的原創內容，依 [GNU General Public License Version 3](LICENSE) 授權。

SPDX-License-Identifier: `GPL-3.0-only`

第三方商標、短引用、外部研究資料，以及被連結的 PoC、repositories 與 documents，仍受各自權利人及原始授權約束，不因本 repository 採用 `GPL-3.0-only` 而被重新授權。
