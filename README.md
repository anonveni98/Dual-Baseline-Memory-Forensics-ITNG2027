<div align="center">

# Dual-Baseline Memory Forensics — ITNG 2027 Companion Artifacts

**Dual-Baseline Memory Forensics: Rapid Triage of DLL Hijacking and Executable Anomalies via In-Memory Pre-Filtering and Threat Intelligence**  
*Supplementary Repository for **ITNG 2027** (Submission 5285)*

[![Conference](https://img.shields.io/badge/Venue-ITNG%202027-1D4ED8?style=for-the-badge)](https://www.itng.info/)
[![Corpus](https://img.shields.io/badge/Memory%20Corpus-47%20Images%20%E2%80%A2%2072.31%20GiB-10B981?style=for-the-badge)](Corpus_47_Images_Table.pdf)
[![CLI Evidence](https://img.shields.io/badge/Verification-62%20CLI%20Screenshots-F59E0B?style=for-the-badge)](#cli-verification--evidence-gallery)
[![Scoring](https://img.shields.io/badge/Heuristic%20Scale-0--9%20Unified%20Matrix-8B5CF6?style=for-the-badge)](#unified-heuristic-scoring-specification)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)](LICENSE)

> **Authors:** Nouman Ilyas¹, QuratUlAin², Noshina Tariq², Farrukh Aslam Khan³, and Sajjad Hussain Chauhdary⁴  
> **Affiliations:** ¹ SEECS, NUST (Islamabad) · ² Dept. of AI&DS, FAST NUCES (Islamabad) · ³ Alfaisal University (Riyadh) · ⁴ Huzhou University (Huzhou)  
> **Repository:** [https://github.com/anonveni98/Dual-Baseline-Memory-Forensics-ITNG2027](https://github.com/anonveni98/Dual-Baseline-Memory-Forensics-ITNG2027)

[Artifact Index](#artifact-index) • [47-Image Corpus](#47-image-physical-memory-corpus) • [Baseline Benchmarks](#baseline-catalogs--in-memory-cache-benchmarks) • [Scoring Matrix](#unified-heuristic-scoring-specification) • [Evidence Gallery](#cli-verification--evidence-gallery) • [Citation](#citation)

</div>

---

## Overview & Code Availability

This repository archives the official supplementary evaluation artifacts for the ITNG 2027 paper *"Dual-Baseline Memory Forensics: Rapid Triage of DLL Hijacking and Executable Anomalies via In-Memory Pre-Filtering and Threat Intelligence"* (**Submission 5285**).

It provides reviewers and readers with verifiable access to:
1. **Complete 47-Image Physical Memory Corpus Manifest** ([`Corpus_47_Images_Table.pdf`](Corpus_47_Images_Table.pdf), [below](#complete-47-image-stratification-table), [LaTeX](corpus/Corpus_47_Images_Table.tex), and [CSV](corpus/corpus_47_images.csv)) — exact byte-verified stratification across **72.31 GiB** (`77,637,066,600` bytes / `77.64 GB` decimal) with acquisition provenance (`vmss2core`, `DumpIt`, and public captures).
2. **62 Pure CLI Baseline-Triage Verification Screenshots** ([`screenshots/`](screenshots/)) — curated command-line execution captures, generated forensic HTML reports, VirusTotal v3 hash-lookup corroboration outputs, and pre-flight legacy OS compatibility alerts strictly corresponding to the baseline-triage pipeline described in the paper.

> **Note on Source Code Availability:** The full framework implementation is currently maintained privately pending publication release. This companion repository contains the non-code corpus documentation and verification artifacts referenced in the ITNG 2027 paper.

---

## Artifact Index

| Artifact | Description | Location |
| :--- | :--- | :--- |
| **47-Image Corpus PDF** | Publication-formatted stratification table (`D01–D13`, `G01–G12`, `M01–M10`, `Z01–Z12`) | [`Corpus_47_Images_Table.pdf`](Corpus_47_Images_Table.pdf) |
| **Corpus Manifest (Markdown / CSV / TeX)** | Searchable 47-row table, machine-readable CSV, and LaTeX source | [`corpus/README.md`](corpus/README.md) · [`.csv`](corpus/corpus_47_images.csv) · [`.tex`](corpus/Corpus_47_Images_Table.tex) |
| **DLL Baseline Triage Logs** | 28 captures across 6 cases (Atomic Red Team, WannaCry, Impacket PsExec, Cobalt Strike, NotchItUp, Win10 Unknown) | [`screenshots/1_DLL_Baseline_Triage/`](screenshots/1_DLL_Baseline_Triage) |
| **EXE Baseline Triage Logs** | 30 captures across 8 cases (WannaCry, AsyncRAT, Cobalt Strike, HousePlant CTF, NotchItUp, NimPlant v2, Win10 Unknown, MasonRAT) | [`screenshots/2_EXE_Baseline_Triage/`](screenshots/2_EXE_Baseline_Triage) |
| **Legacy OS Pre-Flight Alerts** | 4 captures showing automatic Windows XP / 2003 compatibility detection prior to Volatility 3 execution | [`screenshots/3_Legacy_OS_Compatibility_Alerts/`](screenshots/3_Legacy_OS_Compatibility_Alerts) |

---

## 47-Image Physical Memory Corpus

### Cohort Summary

| Cohort | IDs | Count | Volume (GiB) | Provenance & Acquisition Protocol |
| :--- | :---: | :---: | --: | :--- |
| **Downloaded Public / Threat** | `D01–D13` | 13 | 35.31 | Public DFIR/CTF benchmarks & incident dumps (`D02: stuxnet.vmem` WinXP SP3 excluded pre-flight; 12 active) |
| **Generated Clean Baselines** | `G01–G12` | 12 | 13.00 | Clean VMware Win10 x64 & Win11 vTPM x64 guests via `vmss2core` / `DumpIt` |
| **MalwareBazaar Detonations** | `M01–M10` | 10 | 10.00 | Isolated VMware Win10 x64 detonations captured via `vmss2core` & `DumpIt` |
| **TheZoo Detonations** | `Z01–Z12` | 12 | 14.00 | Isolated VMware Win10 x64 & Win11 vTPM x64 detonations via `vmss2core` |
| **Total Corpus** | **`D01–Z12`** | **47** | **72.31** | **13 Benign / 34 Malicious (46 Active Modern Windows Images = 71.81 GiB)** |

### Complete 47-Image Stratification Table

> **Formats:** [`Corpus_47_Images_Table.pdf`](Corpus_47_Images_Table.pdf) | [`corpus/corpus_47_images.csv`](corpus/corpus_47_images.csv) | [`corpus/Corpus_47_Images_Table.tex`](corpus/Corpus_47_Images_Table.tex)

| ID | Memory Image Filename | Provenance / Category | Target Operating System | Acquisition Method | Size (GiB) | Ground Truth & Triage Scope |
| :-: | :--- | :--- | :--- | :--- | --: | :--- |
| **D01** | `dfrws2016ram.raw` | Downloaded / Benchmark | Windows 8.1 x64 | Raw Capture | 0.90 | Benign Reference (DFRWS 2016) |
| **D02** | `stuxnet.vmem` | Downloaded / Benchmark | Windows XP SP3 x86 | VMware Snapshot | 0.50 | Malicious (Pre-Flight Excluded: XP) |
| **D03** | `AsyncRAT_Win10.mem` | Downloaded / Threat | Windows 10 x64 | Live Dump | 2.00 | Malicious Threat (EXE / Injection) |
| **D04** | `Attack2_process_Injection_NimPlantv2malware.mem` | Downloaded / Injection | Windows 10 x64 | Live Dump | 5.00 | Malicious Threat (Process Injection) |
| **D05** | `Challenge-NotchItUp.raw` | Downloaded / CTF | Windows 7 SP1 x86 | Raw Capture | 1.50 | Malicious Threat (DLL / EXE Triage) |
| **D06** | `CobaltStrike_Injection_2.mem` | Downloaded / Beacon | Windows 10 x64 | Live Dump | 6.28 | Malicious Threat (Beacon Injection) |
| **D07** | `ColbaltStrike_memdump.mem` | Downloaded / Implant | Windows 10 x64 | Live Dump | 2.00 | Malicious Threat (DLL / EXE Triage) |
| **D08** | `Houseplant CTF 2020imagery.raw` | Downloaded / CTF | Windows 7 x64 | Raw Capture | 2.00 | Malicious Threat (Memory Challenge) |
| **D09** | `MasonRATmemdump.mem` | Downloaded / RAT | Windows 10 x64 | Live Dump | 5.00 | Malicious Threat (Case Study / RWX) |
| **D10** | `PSExec.py Activity_Win2012_clean.mem` | Downloaded / Red Team | Windows Server 2012 | Live Dump | 0.50 | Malicious Threat (Impacket Activity) |
| **D11** | `w10E-ART-memory.raw` | Atomic Red Team | Windows 10 Ent. x64 | Raw Capture | 2.13 | Malicious Threat (Case Study 1: T1055.001) |
| **D12** | `wannacry.raw` | Downloaded / Ransomware | Windows 7 SP1 x86 | Raw Capture | 0.50 | Malicious Threat (Case Study 2: Cross-OS) |
| **D13** | `Win10_Unknown.mem` | Downloaded / Incident | Windows 10 x64 | Live Dump | 7.00 | Malicious Threat (Incident Triage) |
| **G01** | `Clean_njRAT.dmp` | Generated / Clean VM | Windows 10 x64 | VMware (vmss2core) | 1.00 | Benign Control (Clean VM Snapshot) |
| **G02** | `DESKTOP-BHAU49S-20261005-092145.dmp` | Generated / Clean VM | Windows 10 x64 | DumpIt Live Capture | 1.00 | Benign Control (Clean VM Snapshot) |
| **G03** | `DESKTOP-FP0CBD7-20260923-090410.dmp` | Generated / Clean VM | Windows 10 x64 | DumpIt Live Capture | 1.00 | Benign Control (Clean VM Snapshot) |
| **G04** | `ShadowHammer_CLEAN.dmp` | Generated / Clean VM | Windows 10 x64 | VMware (vmss2core) | 1.00 | Benign Control (Clean VM Snapshot) |
| **G05** | `Shylock_Clean.dmp` | Generated / Clean VM | Windows 10 x64 | VMware (vmss2core) | 1.00 | Benign Control (Clean VM Snapshot) |
| **G06** | `TrojanCovter_CLEAN_11.dmp` | Generated / Clean VM | Windows 11 vTPM x64 | VMware (vmss2core*) | 1.00 | Benign Control (Clean Win11 vTPM) |
| **G07** | `Poweliks_11.dmp` | Generated / Clean VM | Windows 11 vTPM x64 | VMware (vmss2core*) | 1.00 | Benign Control (Clean Win11 vTPM) |
| **G08** | `URLSnif_WikiLoader_DESKTOP-BHAU49S-20261005-102354.dmp` | Generated / Clean VM | Windows 10 x64 | DumpIt Live Capture | 1.00 | Benign Control (Clean VM Snapshot) |
| **G09** | `PlugXzoo.dmp (Clean Baseline)` | Generated / Clean VM | Windows 10 x64 | VMware (vmss2core) | 1.00 | Benign Control (Clean VM Snapshot) |
| **G10** | `AgentTesla.dmp (Clean Baseline)` | Generated / Clean VM | Windows 10 x64 | VMware (vmss2core) | 2.00 | Benign Control (Clean VM Snapshot) |
| **G11** | `Emotet-NimarOS.vmem` | Generated / Clean VM | Windows 10 x64 | VMware .vmem | 1.00 | Benign Control (Clean VM Snapshot) |
| **G12** | `PlugX.vmem` | Generated / Clean VM | Windows 10 x64 | VMware .vmem | 1.00 | Benign Control (Clean VM Snapshot) |
| **M01** | `ACRStealer_LummaStelaer_ValleyRAT_DESKTOP-TEQHNA3-20261006-093241.dmp` | Generated / MalwareBazaar | Windows 10 x64 | DumpIt Live Capture | 1.00 | Malicious Threat (Infostealer / RAT) |
| **M02** | `BumbleBee.dmp` | Generated / MalwareBazaar | Windows 10 x64 | VMware (vmss2core) | 1.00 | Malicious Threat (Loader Detonation) |
| **M03** | `DarkME_hydra.dmp` | Generated / MalwareBazaar | Windows 10 x64 | VMware (vmss2core) | 1.00 | Malicious Threat (Malware Detonation) |
| **M04** | `Emotet-6217dc5a.dmp` | Generated / MalwareBazaar | Windows 10 x64 | VMware (vmss2core) | 1.00 | Malicious Threat (Loader Detonation) |
| **M05** | `LokiBot.dmp` | Generated / MalwareBazaar | Windows 10 x64 | VMware (vmss2core) | 1.00 | Malicious Threat (Infostealer) |
| **M06** | `PikaBot_DESKTOP-5NGUJT2-20260924-053038.dmp` | Generated / MalwareBazaar | Windows 10 x64 | DumpIt Live Capture | 1.00 | Malicious Threat (Loader Detonation) |
| **M07** | `VIDAR_DESKTOP-FP0CBD7-20260923-101607.dmp` | Generated / MalwareBazaar | Windows 10 x64 | DumpIt Live Capture | 1.00 | Malicious Threat (Infostealer) |
| **M08** | `LokiBot_DumpIT_DESKTOP-BS7LM2J-20261005-080504.dmp` | Generated / MalwareBazaar | Windows 10 x64 | DumpIt Live Capture | 1.00 | Malicious Threat (Infostealer) |
| **M09** | `PlugX-8e06cb49.vmem` | Generated / MalwareBazaar | Windows 10 x64 | VMware .vmem | 1.00 | Malicious Threat (PlugX Detonation) |
| **M10** | `URSnif_WikiLoader_DESKTOP-BHAU49S-20261006-052012.dmp` | Generated / MalwareBazaar | Windows 10 x64 | DumpIt Live Capture | 1.00 | Malicious Threat (Banking / Loader) |
| **Z01** | `DarkHydrus.dmp` | Generated / TheZoo APT | Windows 10 x64 | VMware (vmss2core) | 1.00 | Malicious Threat (APT / EXE Triage) |
| **Z02** | `njRAT.dmp` | Generated / TheZoo Crimeware | Windows 10 x64 | VMware (vmss2core) | 1.00 | Malicious Threat (Case Study 3: RAT) |
| **Z03** | `AgentTesla.dmp (Infected)` | Generated / TheZoo Keylogger | Windows 10 x64 | VMware (vmss2core) | 2.00 | Malicious Threat (Keylogger) |
| **Z04** | `Dyre.dmp` | Generated / TheZoo Trojan | Windows 10 x64 | VMware (vmss2core) | 1.00 | Malicious Threat (Banking Trojan) |
| **Z05** | `MustangPanda.dmp` | Generated / TheZoo APT | Windows 10 x64 | VMware (vmss2core) | 1.00 | Malicious Threat (APT Detonation) |
| **Z06** | `PlugXzoo.dmp (Infected)` | Generated / TheZoo APT | Windows 10 x64 | VMware (vmss2core) | 1.00 | Malicious Threat (PlugX Detonation) |
| **Z07** | `Poweliks.dmp` | Generated / TheZoo Fileless | Windows 10 x64 | VMware (vmss2core) | 1.00 | Malicious Threat (Fileless Malware) |
| **Z08** | `shadowblue_hammer_acr.dmp` | Generated / TheZoo APT | Windows 10 x64 | VMware (vmss2core) | 1.00 | Malicious Threat (APT Detonation) |
| **Z09** | `ShyLock_SofacyCarberp.dmp` | Generated / TheZoo Trojan | Windows 10 x64 | VMware (vmss2core) | 1.00 | Malicious Threat (Banking Trojan) |
| **Z10** | `TrojanCovter.dmp` | Generated / TheZoo ClickFraud | Windows 11 vTPM x64 | VMware (vmss2core*) | 1.00 | Malicious Threat (Win11 vTPM) |
| **Z11** | `Turla.dmp` | Generated / TheZoo APT | Windows 10 x64 | VMware (vmss2core) | 2.00 | Malicious Threat (APT Detonation) |
| **Z12** | `Zeus_GameOver.dmp` | Generated / TheZoo Botnet | Windows 10 x64 | VMware (vmss2core) | 1.00 | Malicious Threat (P2P Botnet) |
| **Total** | **47 Physical Memory Images** | **13 DL / 12 Clean / 22 Detonated** | **Win XP / 7 / 8.1 / 10 / 11 / 2012** | **vmss2core / DumpIt / Raw** | **72.31** | **13 Benign / 34 Malicious (46 Active)** |

- **VM Acquisition Protocol (`G01–G12`, `M01–M10`, `Z01–Z12`):** Detonated inside isolated VMware guests (Windows 10 x64 and Windows 11 vTPM x64) and captured via VMware snapshots converted with `vmss2core` (`*`decrypted for Win11 vTPM guests) or in-guest live acquisition using `DumpIt`.
- **Legacy OS Pre-Flight Exclusion (`D02`):** `stuxnet.vmem` (Windows XP SP3 x86, `0.50 GiB`) is automatically flagged and skipped prior to Volatility 3 execution because Volatility 3 requires modern ISF symbol tables, leaving **46 active modern Windows images (`71.81 GiB`)**.

---

## Baseline Catalogs & In-Memory Cache Benchmarks

Compiled SQLite catalogs are deduplicated by `(file_name_lower, file_path_lower)` and loaded into Python $O(1)$ hash structures (`S_names`, `S_pairs`, `M_paths`) at triage startup:

| Database File | Ingested Source (Win10 22H2 / Win11 24H2) | Unique Pairs | Disk Size | In-Memory `set` Lookup | Warm SQLite Lookup | Speedup |
| :--- | :--- | --: | --: | --: | --: | --: |
| `vanilla_windows_dll.db` | Win10 Gold Master DLLs (`5,520` unique names) | 26,888 | 28.68 MB | **0.341 µs/query** | 22.94 µs/query | **67.3×** |
| `vanilla_windows_exe.db` | Win10 Gold Master EXEs / SYS | 5,993 | 6.11 MB | — | — | — |
| `vanilla_windows_mega.db` | Combined Win10 + Win11 (`.dll`/`.exe`/`.sys`/`.ocx`/`.com`) | **50,520** | **63.57 MB** | **0.561 µs/query** | 21.84 µs/query | **38.9×** |

- **Exact `tracemalloc` Memory Footprint:** `9.53 MB` (`S_names + S_pairs`) / `11.58 MB` (with reverse map) for `vanilla_windows_dll.db`; `15.78 MB` / `19.94 MB` for `vanilla_windows_mega.db`.
- **Auxiliary Reference:** Strontic xCyclopedia CSVs (`19,321` raw rows across two reference CSVs) are maintained separately alongside the compiled SQLite catalogs.

---

## Unified Heuristic Scoring Specification

Artifacts not resolved by exact `(name, path)` pre-filtering are scored deterministically by `score_dll_local()` on a unified **0–9 additive scale** (with `S >= 3` flagged as `suspicious` and eligible for selective `windows.dumpfiles` carving):

| Score (`S`) | Tier (`MapTier(S)`) | Exact Trigger Conditions (Additive) |
| :-: | :--- | :--- |
| **0** | `Clean` | Non-DLL entry, exact `(name, path)` baseline match, or known `name` in canonical/system/trusted path |
| **1** | `Review` | Unknown `name` residing inside a canonical system (`System32`, `SysWOW64`, `WinSxS`, etc.) or trusted app directory |
| **3** | `LOW-RISK` | Known `name` loaded from an unexpected path (`+3`; DLL search-order hijacking / side-loading indicator) |
| **4–5** | `MODERATE-RISK` | Unknown `name` outside system/trusted paths (`+4`), plus `+1` for user-profile/Downloads or missing path |
| **≥ 6** | `HIGH-RISK` | Suspicious base (`+3` or `+4`) combined with Temp (`+2`), UNC/MUP share (`+2`), or multiple context modifiers |

---

## CLI Verification & Evidence Gallery

All **62 screenshots** under [`screenshots/`](screenshots/) are pure CLI baseline-triage terminal captures, generated forensic HTML reports, VirusTotal v3 hash-lookup reports, and pre-flight compatibility alerts. Images below are paired strictly by matching aspect ratio and visual length.

### 1. DLL Baseline Triage (`screenshots/1_DLL_Baseline_Triage/` — 28 Captures)

| Case Folder | Captures | Verified Highlights |
| :--- | :-: | :--- |
| [`1_AtomicRedTeam_W10/`](screenshots/1_DLL_Baseline_Triage/1_AtomicRedTeam_W10) | 8 | `w10E-memory.raw`: `4,203` DLLs pre-filtered, `264` scored in `0.02 s`; isolates `T1055.001.dll` (`PID 5076`, score `4`; VT `.img` `8/72`, `.dat` `4/72`) alongside 2 OneDrive FPs (`PID 4424`, unresolved path `"-"`). |
| [`2_WannaCry/`](screenshots/1_DLL_Baseline_Triage/2_WannaCry) | 6 | `wannacry.raw` (Win7 cross-OS): `1,720` pre-filtered, `228` scored in `0.01 s`, `10` candidates (`6` Tor DLLs in `PID 2092` at score `5`, `4` `.NET`/unresolved DLLs at score `3`). |
| [`3_Impacket_PSEXEC_2012/`](screenshots/1_DLL_Baseline_Triage/3_Impacket_PSEXEC_2012) | 9 | Windows Server 2012 dump: `140` non-baseline DLLs scored in `0.01 s`, surfacing `AppPatch64` and `.NET NativeImages` paths (`scores 3–4`). |
| [`4_CobaltStrike/`](screenshots/1_DLL_Baseline_Triage/4_CobaltStrike) | 1 | `ColbaltStrike_memdump.mem`: `455` pre-filtered, `390` scored in `0.02 s`; isolates `wbemprox.dll` (`PID 992`, missing path, score `4`) and extracts in `16 s`. |
| [`5_NotchItUp/`](screenshots/1_DLL_Baseline_Triage/5_NotchItUp) | 3 | `Challenge-NotchItUp.raw`: `2,261` pre-filtered, `286` scored in `0.01 s`; isolates `ehSSO.dll`, `nssckbi.dll` (`score 4`) and 3 `.NET` libraries (`score 3`). |
| [`7_Windows10unknown/`](screenshots/1_DLL_Baseline_Triage/7_Windows10unknown) | 1 | `Win10_Unknown.mem` DLL baseline triage capture. |

#### Landscape CLI DLL Scans (Short Terminal Captures)
| **Case Study 1: Atomic Red Team (`w10E-memory.raw`, `0.02 s`)** | **CTF Benchmark: NotchItUp (`Challenge-NotchItUp.raw`, `0.01 s`)** |
| :---: | :---: |
| ![Atomic Red Team CLI](screenshots/1_DLL_Baseline_Triage/1_AtomicRedTeam_W10/Screenshot_2026-09-09_14-00-34.png) | ![NotchItUp DLL CLI](screenshots/1_DLL_Baseline_Triage/5_NotchItUp/Screenshot_2026-09-09_19-46-13.png) |

#### Compact CLI DLL Scans (Matched-Height Square Captures)
| **Windows Server 2012: Impacket PsExec (`0.01 s`)** | **Cobalt Strike Implant (`ColbaltStrike_memdump.mem`, `0.02 s`)** |
| :---: | :---: |
| ![Impacket PsExec 2012](screenshots/1_DLL_Baseline_Triage/3_Impacket_PSEXEC_2012/Screenshot_2026-09-09_18-00-12.png) | ![Cobalt Strike DLL CLI](screenshots/1_DLL_Baseline_Triage/4_CobaltStrike/Screenshot_2026-09-09_18-09-45.png) |

#### Wide CLI Cross-OS DLL Scan (`wannacry.raw` — Win7 SP1)
<p align="center">
  <img src="screenshots/1_DLL_Baseline_Triage/2_WannaCry/Screenshot_2026-09-09_14-07-40.png" alt="WannaCry Cross-OS DLL CLI Scan" width="94%">
</p>

---

### 2. EXE Baseline & `windows.malfind` Triage (`screenshots/2_EXE_Baseline_Triage/` — 30 Captures)

| Case Folder | Captures | Verified Highlights |
| :--- | :-: | :--- |
| [`1_WannaCry/`](screenshots/2_EXE_Baseline_Triage/1_WannaCry) | 5 | `WannaCry.EXE` (`PID 2464`), `@WanaDecryptor` (`PIDs 2340, 2752`), `5` `PAGE_EXECUTE_READWRITE` VAD injections, `10` dumped PE artifacts with SHA-256 digests. |
| [`2_ASYNC_RAT/`](screenshots/2_EXE_Baseline_Triage/2_ASYNC_RAT) | 6 | `AsyncRAT_Win10.mem`: `11` baseline EXE anomalies and `2` `PAGE_EXECUTE_READWRITE` VAD injections (`GoogleUpdate.e`, `chrome.exe`). |
| [`3_CobaltStrike/`](screenshots/2_EXE_Baseline_Triage/3_CobaltStrike) | 6 | `ColbaltStrike_memdump.mem`: `148` `windows.malfind` `RWX` memory injections across `MsMpEng.exe`, `OneDrive.exe`, `powershell.exe`, and `PhoneExperienc`. |
| [`4_HousePlant_CTF_Imagery2020/`](screenshots/2_EXE_Baseline_Triage/4_HousePlant_CTF_Imagery2020) | 5 | `Houseplant CTF 2020imagery.raw` EXE + `malfind` triage captures. |
| [`5_NotchItUp/`](screenshots/2_EXE_Baseline_Triage/5_NotchItUp) | 3 | `Challenge-NotchItUp.raw` EXE + `malfind` triage captures. |
| [`6_Nimplantv2/`](screenshots/2_EXE_Baseline_Triage/6_Nimplantv2) | 1 | `Attack2_process_Injection_NimPlantv2malware.mem`: `4` baseline EXE anomalies and `16` `malfind` `RWX` injections (`smartscreen.ex`, `OneDrive.exe`, `MsMpEng.exe`). |
| [`7_Windows10_Unknown/`](screenshots/2_EXE_Baseline_Triage/7_Windows10_Unknown) | 1 | `Win10_Unknown.mem`: `3` baseline EXE anomalies and `16` `malfind` `RWX` injections across `6` processes. |
| [`8_MasonRAT/`](screenshots/2_EXE_Baseline_Triage/8_MasonRAT) | 3 | `MasonRATmemdump.mem`: `15` baseline EXE anomalies & `9` `malfind` injections (`MsMpEng.exe`, `RuntimeBroker.`, `7zFM.exe`). |

#### Landscape CLI EXE & Malfind Scans (Matched Height)
| **WannaCry EXE & Malfind Scan (`wannacry.raw`)** | **AsyncRAT EXE & Malfind Scan (`AsyncRAT_Win10.mem`)** |
| :---: | :---: |
| ![WannaCry EXE CLI](screenshots/2_EXE_Baseline_Triage/1_WannaCry/Screenshot_2026-09-09_14-27-44.png) | ![AsyncRAT EXE CLI](screenshots/2_EXE_Baseline_Triage/2_ASYNC_RAT/Screenshot_2026-09-09_14-19-56.png) |

| **Cobalt Strike (`148` RWX Memory Injections)** | **NimPlant v2 (`4` Anomalies, `16` RWX Injections)** |
| :---: | :---: |
| ![Cobalt Strike EXE CLI](screenshots/2_EXE_Baseline_Triage/3_CobaltStrike/Screenshot_2026-09-09_18-22-27.png) | ![NimPlant v2 EXE CLI](screenshots/2_EXE_Baseline_Triage/6_Nimplantv2/Screenshot%20from%202026-09-17%2016-21-56.png) |

| **MasonRAT (`15` Anomalies, `9` Injections)** | **Win10 Unknown (`3` Anomalies, `16` RWX Injections)** |
| :---: | :---: |
| ![MasonRAT CLI](screenshots/2_EXE_Baseline_Triage/8_MasonRAT/Screenshot%20from%202026-09-18%2009-52-45.png) | ![Win10 Unknown CLI](screenshots/2_EXE_Baseline_Triage/7_Windows10_Unknown/Screenshot%20from%202026-09-18%2008-54-22.png) |

---

### 3. Generated Forensic HTML & Threat-Intel Reports (Matched Tall Captures)

| **WannaCry DLL Forensic Report (`1,948` DLLs → `10` Candidates)** | **WannaCry EXE & Malfind Forensic Report (`10` Carved Artifacts)** |
| :---: | :---: |
| ![WannaCry DLL Report](screenshots/1_DLL_Baseline_Triage/2_WannaCry/Screenshot_2026-09-09_14-08-34.png) | ![WannaCry EXE Report](screenshots/2_EXE_Baseline_Triage/1_WannaCry/Screenshot_2026-09-09_14-27-45.png) |

| **Atomic Red Team: VirusTotal v3 Triage Report** | **Atomic Red Team: VirusTotal Web Corroboration (`8/71`)** |
| :---: | :---: |
| ![Atomic Red Team VT Report](screenshots/1_DLL_Baseline_Triage/1_AtomicRedTeam_W10/Screenshot_2026-09-09_14-03-34.png) | ![Atomic Red Team VT Web](screenshots/1_DLL_Baseline_Triage/1_AtomicRedTeam_W10/Screenshot_2026-09-09_14-04-34.png) |

---

### 4. Legacy OS Pre-Flight Compatibility Gate (`screenshots/3_Legacy_OS_Compatibility_Alerts/` — 4 Captures)

The pre-flight gate inspects image headers before invoking Volatility 3 and halts unsupported legacy Windows XP / 2003 dumps (`0zapftis.vmem`, `stuxnet.vmem`, `BlackEnergyMalware-...raw`) with actionable Volatility 2 fallback guidance.

| **Windows XP SP2 (`0zapftis.vmem`) Pre-Flight Alert** | **Windows XP Release (`BlackEnergyMalware`) Pre-Flight Alert** |
| :---: | :---: |
| ![Legacy XP Alert 1](screenshots/3_Legacy_OS_Compatibility_Alerts/Screenshot_2026-09-09_17-52-45.png) | ![Legacy XP Alert 2](screenshots/3_Legacy_OS_Compatibility_Alerts/Screenshot_2026-09-09_19-30-23.png) |

All 4 pre-flight compatibility captures are available in [`screenshots/3_Legacy_OS_Compatibility_Alerts/`](screenshots/3_Legacy_OS_Compatibility_Alerts).

---

## Citation

If you reference this corpus manifest or verification artifacts in your research, please cite:

```bibtex
@inproceedings{ilyas2027dualbaseline,
  author    = {Ilyas, Nouman and QuratUlAin and Tariq, Noshina and Khan, Farrukh Aslam and Chauhdary, Sajjad Hussain},
  title     = {Dual-Baseline Memory Forensics: Rapid Triage of {DLL} Hijacking and Executable Anomalies via In-Memory Pre-Filtering and Threat Intelligence},
  booktitle = {Proceedings of the International Conference on Information Technology-New Generations (ITNG 2027)},
  year      = {2027},
  note      = {Submission 5285; Companion Artifacts: \url{https://github.com/anonveni98/Dual-Baseline-Memory-Forensics-ITNG2027}}
}
```
