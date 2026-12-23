# AXORA Connect — Windows

**Experimental internal testing / Експериментальна версія для тестування.**

- [AXORA Connect 0.5.9 for Windows (ZIP)](AXORA-Connect-0.5.9-Windows.zip)
- [Previous 0.5.1 test build](AXORA-Connect-0.5.1-Windows.zip)
- [ZIP SHA-256](SHA256SUMS.txt)

# AXORA Connect 0.5.9 — Windows (working test build)

## Українською

1. Збережіть документи та закрийте AXORA Connect і CAD-програми.
2. Розпакуйте ZIP і перевірте SHA-256 інсталятора за SHA256SUMS.txt.
3. Запустіть AXORA Connect Setup.exe. У AXORA Local оберіть CAD-драйвер AXORA Connect (експериментальна прошивка AXORA 4.1.1 / AIR 3.0.9 або сумісна).
4. Якщо SOLIDWORKS встановлений, інсталятор запропонує реєстрацію вбудованої нативної надбудови з підтвердженням Windows UAC. Якщо SOLIDWORKS інсталюється пізніше, AXORA Connect запропонує підключити надбудову при першому виявленні програми. Після реєстрації вона завантажується під час старту SOLIDWORKS. Якщо відмовитися, залишається зовнішній адаптер.
5. Драйвер працює в системному треї, а налаштування кнопок зберігаються для кожної програми.

SOLIDWORKS 2025 на NazarPC: нативну навігацію підтверджено в 0.5.7; у 0.5.8 адаптер інвертує лише вертикальну вісь TZ відповідно до вимоги власника. 0.5.9 додає вбудований інсталятор надбудови. 33 модульні тести та самоперевірка EXE пройшли. Дрібні графічні ривки можливі. Сценарії чистої установки 0.5.9, пізнішої установки SOLIDWORKS і AutoCAD 2025/2026 на реальних машинах ще потребують перевірки. Fusion, Blender і КОМПАС-3D раніше перевірені на обладнанні.

EXE не підписано Authenticode; це тестова збірка, не комерційний реліз.

## English

Extract the ZIP, save documents and exit AXORA Connect and CAD applications. Verify the installer SHA-256, run AXORA Connect Setup.exe, and select the AXORA Connect CAD driver in AXORA Local (compatible experimental AXORA 4.1.1 / AIR 3.0.9 firmware or compatible). SOLIDWORKS native navigation is embedded in the installer; registration requests explicit Windows UAC approval if SOLIDWORKS is present or later detected. Declining keeps the external adapter. The app operates in the system tray with per-application button settings.

Native SOLIDWORKS 2025 navigation was live-tested on NazarPC in 0.5.7; 0.5.8 changes only physical vertical translation (TZ). 0.5.9 bundles the native component and conditional registration. All 33 unit tests and EXE self-test passed. Minor renderer stutters may remain. A clean 0.5.9 installation, late SOLIDWORKS installation, and AutoCAD 2025/2026 on installed applications still require live verification. Fusion, Blender and KOMPAS-3D were hardware-tested in earlier versions. The installer is not Authenticode-signed; experimental test build, not a commercial release.
