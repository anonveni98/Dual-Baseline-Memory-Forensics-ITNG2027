# 47-Image Physical Memory Corpus Manifest

Complete stratification of the **47 physical memory dump corpus** (**72.31 GiB** / 77,637,066,600 bytes / 77.64 GB decimal; **13 benign**, **34 malicious**, with **46 active modern Windows images** totaling **71.81 GiB** after pre-flight exclusion of `D02: stuxnet.vmem` on Windows XP SP3).

- **Publication PDF:** [`../Corpus_47_Images_Table.pdf`](../Corpus_47_Images_Table.pdf)
- **LaTeX Source:** [`Corpus_47_Images_Table.tex`](Corpus_47_Images_Table.tex)
- **Machine-Readable CSV:** [`corpus_47_images.csv`](corpus_47_images.csv)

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

## Acquisition & Pre-Flight Notes

1. **Laboratory Acquisition (`G01–G12`, `M01–M10`, `Z01–Z12`):** Detonated inside isolated VMware virtual machines (Windows 10 x64 and Windows 11 vTPM x64) and captured via VMware hypervisor snapshots converted with `vmss2core` (decrypted where Win11 vTPM was enabled) or in-guest live acquisition using `DumpIt`.
2. **Legacy OS Exclusion (`D02`):** `stuxnet.vmem` (Windows XP SP3 x86, `0.50 GiB`) is automatically flagged and skipped by the framework's pre-flight compatibility check because Volatility 3 requires modern ISF symbol tables (Vista through Windows 11 / Server 2025).
3. **Size Accounting:** Binary gibibytes (`1 GiB = 2^30 bytes`) matching exact byte counts (`72.31 GiB` = `77,637,066,600 bytes`).
