# XblSHNIK Home & Drive

**Share files between Windows PCs on your home network.** Home runs on the PC that stores your files. Drive connects from a second PC and can copy missing files in either direction. Your files stay on your own machines.

[Download Home for Windows x64](https://github.com/XblSHNIK/XblSHNIK-Home/releases/latest/download/XblSHNIK-Home-Setup.exe) · [Download Drive for Windows x64](https://github.com/XblSHNIK/XblSHNIK-Home/releases/latest/download/XblSHNIK-Drive-Setup.exe) · [Release notes and checksums](https://github.com/XblSHNIK/XblSHNIK-Home/releases/latest)

Free to use worldwide. Closed source. Windows 10/11 x64 with .NET Framework 4.8. This repository distributes documentation and binary releases. GitHub’s automatically generated source archives contain the repository documents only.

## First connection

1. On the storage PC, close any previous Home server. Install **Home**. Choose whether to run before sign-in. This optional mode uses Windows Task Scheduler and requires administrator approval and the account password. Otherwise Home starts at sign-in.
2. In the local Home panel, choose a dedicated folder, username and unique password of at least 12 characters. Save and start. Only the **Cloud** subfolder is shared. If Windows asks, allow access on your private network only.
3. Copy the connection code from the Home panel to the second PC over a trusted channel. It contains the private network address, port and certificate fingerprint. Never post it in issues. If the server address changes, copy the new code.
4. Install **Drive** on the second PC, paste the code, enter your credentials and connect. Remembering the password is optional. Open folders with a double-click. Use Upload and Download to transfer individual files.
5. **Sync new files** is a manual operation. It downloads missing files and uploads missing files in matching folders. Create new folders on the server first. Existing names are skipped, even if the contents differ. Changes and deletions are not mirrored. Keep a separate backup.

Closing the Drive window minimizes it to the tray. Use its tray menu to exit. To stop Home use the server panel. Both applications add a Start menu shortcut and a sign-in shortcut. Disable any pre-sign-in task before uninstalling via Windows Installed apps. Settings and personal files remain on disk.

## International edition

The main interfaces support English, Русский, Deutsch, Español, Français, Português, Italiano, Polski, Українська, Türkçe, 简体中文, 日本語, 한국어, العربية, हिन्दी and Bahasa Indonesia. Choose a language in the app. English is the fallback. Some Windows dialogs, advanced boot prompts and diagnostic messages may use another language.

This edition focuses on local file sharing. Private deployments, custom VPS routing, TV automation, Jellyfin, Android and Windows drive-letter mapping are outside this release. It installs separately from the original private edition. Stop the old server or choose a separate HTTPS port.

## Updates and privacy

Both applications check the latest release on this repository shortly after startup and hourly. The updater verifies an RSA-signed manifest and the SHA-256 digest before running a newer installer. New versions take effect on the next launch. Home.txt and Drive.txt are update metadata. Windows Authenticode signing is not included. Verify the SHA256SUMS.txt file against the installer with PowerShell Get-FileHash. Download only from this repository.

GitHub receives ordinary HTTPS request metadata during update checks. No cloud account is required. File transfers use the local network. Drive checks the server certificate fingerprint from the connection code. Use a trusted private network. Do not expose the server through port forwarding. This is an early release. Test with non-critical files first.

[Free-use terms](TERMS.txt) · [Security and reporting](SECURITY.md)

## По-русски

**Home** установите на компьютер, где будут лежать файлы. Укажите отдельную папку, логин и пароль от 12 символов. Нажмите «Сохранить · Запустить». В сети доступна только вложенная папка Cloud.

**Drive** установите на другой ПК в той же сети. Вставьте код подключения из Home, логин и пароль. Если адрес сервера изменился, скопируйте код заново. Не публикуйте его и не передавайте пароль в GitHub.

«Сверить новые файлы» вручную копирует недостающие файлы в обе стороны. Одноимённые файлы не заменяются. Создавайте новые папки на сервере. Синхронизация не заменяет резервные копии.

Обе программы бесплатно проверяют обновления через GitHub Releases. Новая версия вступает в силу при следующем запуске. Для установки скачайте нужный EXE по ссылкам вверху. Исходники приложений закрыты.
