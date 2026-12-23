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
