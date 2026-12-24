# Separate MSIX preview (0.7.6.6)

[Experimental MSIX download and details](store-preview/README.md). Unsigned and not Microsoft Store-certified. The normal EXE below remains the fallback and its update channel is unchanged.

# AXORA Connect 0.7.6 - Windows
**Experimental internal testing.**

- [Download AXORA Connect 0.7.6 (ZIP)](AXORA-Connect-0.7.6-Windows.zip)
- [Previous 0.7.5 build](AXORA-Connect-0.7.5-Windows.zip)
- [ZIP SHA-256](SHA256SUMS.txt)

SketchUp navigation confirmed by owner on 0.7.4; all 11 applications have owner-confirmed motion tests. SketchUp catalog expanded from 19 to 87 unique assignable actions (61 documented named actions, 26 guarded native Ruby actions), grouped with descriptions and search. Existing action IDs and navigation preserved. 35 automated tests, packaged self-test, and 5 browser UI suites passed; individual newly added commands not yet verified live. No firmware changes. Windows installer remains unsigned. Owner approved experimental publication; no manual installation. Save documents and close CAD before updating.

ZIP SHA-256: a9f1b94d4b33ec7b965ad83f26c8dddc863c1467005b4d5a1bf305fbbf297caf
Installer SHA-256: f9c50511f4ae6a718eecfdeecdae4bf5534cd11f06ea7d965a322c90428cfb08
Source commit: 7cdc0a3247d3840958302322105a103c2dd01f9d

# AXORA Connect 0.7.5 - Windows
**Experimental internal testing.**

- [Download AXORA Connect 0.7.5 (ZIP)](AXORA-Connect-0.7.5-Windows.zip)
- [Previous 0.7.4 build](AXORA-Connect-0.7.4-Windows.zip)
- [ZIP SHA-256](SHA256SUMS.txt)

AutoCAD 2025/2026/2027 DLLs and native SOLIDWORKS DLL, all other adapters included. AutoCAD 2027 navigation confirmed by owner; 726 documented assignable commands, grouped with descriptions and guarded by version. 34 Python tests, packaged self-test, four browser regression suites and embedded payload checks PASS. Individual commands and SketchUp live test pending. No firmware changes. Save documents and close CAD applications before updating. Windows installer remains unsigned.

ZIP SHA-256: f2aa4ae6fdf529c56e74dd7f9c76b14f57b2e3920ae1d4b981b8aa1ab8ef0b58
Installer SHA-256: 2dc68803914eb37fde2b22d425d66320b0edb6601d68c0a78302f7177e173a76
Source commit: 4f1c3f7fe338903a9d9873e6ab6b7a621554ed57

# AXORA Connect 0.7.4 - Windows
**Experimental; physical USB ID enumeration not yet tested.**

- [Download AXORA Connect 0.7.4 (ZIP)](AXORA-Connect-0.7.4-Windows.zip)
- [Previous 0.7.3 build](AXORA-Connect-0.7.3-Windows.zip)
- [ZIP SHA-256](SHA256SUMS.txt)

Official Espressif USB PID allocation: AXORA 303A:8468, Pro 303A:8469, Air 303A:846A. Earlier 303A:4008 test firmware still supported with exact manufacturer and product identity. Install Connect before updating firmware. 34 unit tests, packaged self-test and three UI regression suites PASS; PrusaSlicer 0.7.3 confirmed by owner. Save documents and close CAD before updating. Windows installer remains unsigned.

ZIP SHA-256: 52e469542428ac67d742183f431eaa6df76a7f7a1e78e4d649e9951436cc4d1e
Installer SHA-256: af0a6d0d4a67241b48d55aff3a69291156cae2691df9af45f4c3b0cd0c9ba932
Source commit: de563324344df9ba7e070f415340b028c2f55211

# AXORA Connect 0.7.3 - Windows
**Experimental internal testing; not for sale.**

- [Download AXORA Connect 0.7.3 (ZIP)](AXORA-Connect-0.7.3-Windows.zip)
- [Previous 0.7.2 build](AXORA-Connect-0.7.2-Windows.zip)
- [ZIP SHA-256](SHA256SUMS.txt)

PrusaSlicer 2.9.8: same TY/TZ/RX/RY sign corrections as Bambu/Orca, unchanged native pan speed. Fixed views center the active bed with B then 0..6 and independent 90-degree side-view cycle. 88 named keyboard actions (81 common, seven advanced tree-context extruder assignments). Installer confirmation and completion text simplified; protections retained. 33 Python tests, packaged self-test, catalog/centered-view and updater UI regressions PASS; live Prusa verification pending. No firmware changes. Save documents and close CAD applications before updating. Installer remains unsigned.

ZIP SHA-256: b09a008aea8db442e581a2111012aa99f7644d459ec76b9abaa45923ff6ab6c6
Installer SHA-256: 74e737f01d06869d9933f08777686d95d1082a67307054ba1eca196d987dcb20

## Previous release notes

# AXORA Connect 0.7.2 - Windows
**Experimental internal testing; not for sale.**

- [Download AXORA Connect 0.7.2 (ZIP)](AXORA-Connect-0.7.2-Windows.zip)
- [Previous 0.7.1 build](AXORA-Connect-0.7.1-Windows.zip)
- [ZIP SHA-256](SHA256SUMS.txt)

Bambu Studio 2.9.2: 80 distinct assignable shortcuts (+3 verified from source). OrcaSlicer 2.3.2: 79 distinct shortcuts plus an advanced legacy alias; correct app-specific bindings, context hints, view controls and Preview commands. No firmware or other CAD motion changes. 33 Python tests, packaged catalog/mapping tests, independent search and assignment UI, camera cycle and updater UI PASS. Real 0.7.0 to 0.7.1 update confirmed, live execution of new catalog entries pending. Save documents and close CAD applications before updating. Installer remains unsigned.

ZIP SHA-256: 38f15a8967155ea6a78c6437c94e19c2d9c1b893161383620ba3c4cdab133cbb
Installer SHA-256: 56543f89fbb3418d78c8d5ef675b1a8f6f0b477e90a463b99bfede8c54962e3e

## Previous release notes

# AXORA Connect 0.7.1 - Windows
**Experimental internal testing; not for sale.**

- [Download AXORA Connect 0.7.1 (ZIP)](AXORA-Connect-0.7.1-Windows.zip)
- [Previous 0.7.0 build](AXORA-Connect-0.7.0-Windows.zip)
- [ZIP SHA-256](SHA256SUMS.txt)

OrcaSlicer: same TY/TZ/RX/RY sign corrections and 4.5x X/Z pan compensation (HID revision 0204) as Bambu Studio; centered fixed views and independent 90-degree side-view cycle. Orca's ISO/Fit uses its native default plate perspective Ctrl+0. No firmware or other CAD changes. 33 Python tests, packaged HID/map self-test, Orca/Bambu/Prusa/Fusion and updater UI regressions PASS. Live Orca 0.7.1 and actual in-place update from 0.7.0 NOT_RUN. Save documents and close CAD apps before updating. Installer remains unsigned.

ZIP SHA-256: 1bd275bc18ee3eb360f440e7ca30096fb627c951684cefda2978a9a979d667c2
Installer SHA-256: cad2f13927ad03387abdf1a6d82ff94339665264beba68ac24803b395d95d184

## Previous release notes

# AXORA Connect 0.7.0 - Windows
**Experimental internal testing; not for sale.**

- [Download AXORA Connect 0.7.0 (ZIP)](AXORA-Connect-0.7.0-Windows.zip)
- [Previous 0.6.9 build](AXORA-Connect-0.6.9-Windows.zip)
- [ZIP SHA-256](SHA256SUMS.txt)

Updater: Windows shell launch on a dedicated STA worker, 15-second waiting indication, retry after confirmed failure, open verified installer folder, duplicate installer guard and closure of Connect only after successful start. Re-verifies staged file and preserves Mark-of-the-Web/Windows security checks. 33 Python tests, packaged state self-test and isolated updater/Bambu UI regressions PASS. Local host replacement verified with settings unchanged; real in-place update from 0.7.0 to future release NOT_RUN. Older 0.6.8 may require a one-time manual upgrade if Windows launch hangs. No firmware or CAD adapter changes. Installer remains unsigned.

ZIP SHA-256: 55b77b5b712d4aae71c6a9b28c6f8cc02d14eb349cc00dcab7d710331e9e1ff6
Installer SHA-256: 7d2ddd5e5450bd4d3af3d7314b984c9bbf678aa00f9cd8456e160442dfddeb61

## Previous release notes

# AXORA Connect 0.6.9 - Windows
**Experimental internal testing; not for sale.**

- [Download AXORA Connect 0.6.9 (ZIP)](AXORA-Connect-0.6.9-Windows.zip)
- [Previous 0.6.6 build](AXORA-Connect-0.6.6-Windows.zip)
- [ZIP SHA-256](SHA256SUMS.txt)

Bambu Studio: every fixed camera view and the 90-degree lateral view cycle center the currently selected build plate first (Ctrl+0, then requested view). Embedded icons for all 11 integrated applications work without installed CAD software; distribution rights confirmed by AXORA owner. 33 unit tests, packaged self-test, Bambu cycle and embedded-icon UI regressions PASS. 0.6.8 cycle and manual centering sequence confirmed by owner; live 0.6.9 and actual in-app update NOT_RUN. No firmware or other CAD motion changes. Save your documents and close CAD applications before confirming installation. Installer remains unsigned.

ZIP SHA-256: 30ab5d07d32e7e113ae2075db882412143be2d2334848b7e81baccd05774d699
Installer SHA-256: d719fd5303b7412d494eaf8857a7bc14626417f5b787e827b8152bd127381cca

## Previous release notes

# AXORA Connect 0.6.6 - Windows
**Experimental internal testing; not for sale.**

- [Download AXORA Connect 0.6.6 (ZIP)](AXORA-Connect-0.6.6-Windows.zip)
- [Previous 0.6.5 build](AXORA-Connect-0.6.5-Windows.zip)
- [ZIP SHA-256](SHA256SUMS.txt)

Fixes update staging: .NET Framework rejected the NTFS alternate stream path for the download security marker. Win32 writes and verifies the marker and the staged executable. Windows security warnings remain enabled. Versions 0.6.4/0.6.5 need a one-time manual update. Contains the 77 Bambu Studio commands from 0.6.5. No firmware or CAD-motion changes. 33 unit tests, packaged self-test, real public ZIP staging with ZoneId=3 and browser regressions PASS. Host installed and settings unchanged on ArKruBook; actual future in-place update via new UI NOT_RUN. Installer is not Authenticode-signed.

ZIP SHA-256: 2497c4fbeb772bf167b50f0b8f154288f8aad32f223d1edf82f98aa5d1114f58
Installer SHA-256: bbcd31f7f2275e5c4ddae640197136b64dda1944dd824da7fcd9c3ee05c5a368

## Previous release notes

# AXORA Connect 0.6.5 - Windows
**Experimental internal testing; not for sale.**

- [Download AXORA Connect 0.6.5 (ZIP)](AXORA-Connect-0.6.5-Windows.zip)
- [Previous 0.6.4 build](AXORA-Connect-0.6.4-Windows.zip)
- [ZIP SHA-256](SHA256SUMS.txt)

Bambu Studio: 77 categorized, searchable assignable actions (previously 9), checked against the native Windows shortcuts and source of v02.09.02.62. Corrected Fit to Z; Ctrl+0 fits the plate. Source-only commands without reliable keyboard access are not presented as executable. 33 unit tests, EXE self-test, catalog mapping, Bambu UI assignment and update UI regression PASS. FreeCAD live integration confirmed by owner on 0.6.4; live execution of new Bambu commands NOT_RUN. No firmware or motion changes. Update via the 0.6.4 Update section after closing CAD apps, then confirm installation. Installer remains unsigned with temporary PID.

ZIP SHA-256: b14064f6c53584c02d55aa56ca26fd5f5417104ac0c705bf917656fa3e43863e
Installer SHA-256: e961a90c50e3d84fec92ee609cde02d7e2e617c91f735a7c9c897248e0e1e126

## Previous release notes

# AXORA Connect 0.6.4 - Windows
**Experimental internal testing; not for sale.**

- [Download AXORA Connect 0.6.4 (ZIP)](AXORA-Connect-0.6.4-Windows.zip)
- [Previous 0.6.3 test build](AXORA-Connect-0.6.3-Windows.zip)
- [ZIP SHA-256](SHA256SUMS.txt)

New in 0.6.4: Update section (Ukrainian/English). Check the public release index, download the newer ZIP from this repository, verify both SHA-256 checksums, then explicitly launch the normal installer. Save documents and exit CAD apps before starting the installer. Settings are retained. No firmware or CAD adapter changes. HTTPS and checksums protect integrity; the installer is not Authenticode-signed. 33 unit tests, packaged self-test, new update UI and existing browser regression PASS. Installed host replacement verified on ArKruBook; real future in-place update through the new UI remains untested.

ZIP SHA-256: 1bab5a756442444d771af3ab47690630b5405415996597efc9f6109b7a98b14d
Installer SHA-256: f2438d22e58981fda2b5e504878934b4dcb2bf88ec1341a8d6b87644b97ce6f7

## Previous release notes

# AXORA Connect 0.6.3 – Windows
**Experimental internal testing; not for sale.**

- [Download AXORA Connect 0.6.3 (ZIP)](AXORA-Connect-0.6.3-Windows.zip)
- [Previous 0.5.9 test build](AXORA-Connect-0.5.9-Windows.zip)
- [ZIP SHA-256](SHA256SUMS.txt)

## Українська
Збережіть документи, закрийте AXORA Connect і CAD-програми. Розпакуйте ZIP, перевірте SHA-256 і запустіть AXORA Connect Setup.exe. Для нового двоканального HID рекомендовано AXORA 4.1.3 / AIR 3.1.2. У Axora Local виберіть AXORA Connect. Bambu Studio працює без патчів та автоматично отримує компенсацію панорамування 4,5×; його штатний Translate має залишатися 1,0. Чутливість, інверсії і кнопки налаштовуються в Connect. Для нового користувача ручне налаштування Bambu не потрібне. Fusion і Blender перезапустіть, щоб оновити адаптери.

Підтверджено користувачем: AIR у Bambu Studio, комфортна швидкість, шість напрямків, MENU на попередній версії двоканального HID; також рухи КОМПАС. 33 автоматичні тести і self-test PASS. Прямий USB TX, Inventor, SketchUp, FreeCAD, OrcaSlicer, PrusaSlicer та інші нові інтеграції потребують живої перевірки. SOLIDWORKS, Fusion, Blender та КОМПАС раніше перевірені в попередніх версіях. PID ще не призначено. EXE не має підпису Authenticode.

## English
Save documents and exit AXORA Connect and CAD apps, extract ZIP, verify SHA-256, run AXORA Connect Setup.exe. Select AXORA Connect in AXORA Local. Experimental TX 4.1.3 / AIR 3.1.2 recommended. Bambu Studio needs no patch; leave its native Translate at default 1.0. Connect applies its own pan compensation, axis directions and per-app settings. Restart Fusion/Blender to load updated add-ins. User confirmed AIR Bambu movement, speed and all six axes, and MENU/KOMPAS on the dual-HID baseline. 33 unit tests and packaged self-test passed. Direct USB TX, Inventor, SketchUp, FreeCAD, OrcaSlicer and PrusaSlicer live validation pending. Not Authenticode-signed; temporary PID, experimental test only.

ZIP SHA-256: 3b023ae69456ec9887c3b0ee145934c00898fc36b4786cbc3ba03ba20a8d13fe
Installer SHA-256: 1642647d8e6a31362655c01cc45193b2624e9209ce9dd8f3de29d3f3d7f2e979
