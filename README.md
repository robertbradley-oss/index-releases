# Index

Index puts eight apps on a wheel you can open from anywhere in Windows. Each app keeps its position, so the same direction takes you back to it.

**Windows 11 24H2 or newer · x64 · Installs for your Windows account without administrator rights**

**[Download Index 2.2.4.0 for Windows x64](https://github.com/robertbradley-oss/index-releases/releases/download/v2.2.4.0/Index-Setup-2.2.4.0-x64.exe)** · [Release notes and checksums](https://github.com/robertbradley-oss/index-releases/releases/tag/v2.2.4.0)

> [!WARNING]
> This installer is **unsigned**. Windows may show an unknown publisher or SmartScreen warning. Download only from this repository. A matching checksum confirms the file contents but cannot identify the publisher.

Exit Index from the notification area, run the installer, then open Index again. Your settings stay in `%LocalAppData%\Index\settings.json`. This version only updates when you install a newer release yourself.

## Changes in 2.2.4.0

The wheel and Settings preview now use each assigned app’s own logo across all four themes and in high contrast. Existing slots pick up the change automatically. Daylight uses artwork for light backgrounds when the app provides it.

If Windows can’t supply an icon, the wheel shows the app’s name. If a slot also stops opening after an app update, choose **Change application** and select the current installation.

## Open your first app

1. In **Set up Index**, choose **Key combination**. Click **Open shortcut**, press an unused combination such as **Ctrl+F8**, then press **Enter** to finish recording. Leave **Open style** on **Tap**.
2. Keep Notepad in slot **1** for this example. To replace it, select the slot, choose **Change application**, search for an app, and confirm with **Use selected app**.
3. Select **Save changes**. Tap your shortcut, then click the app or press **1** followed by **Enter**. Press **Escape** to cancel.

| 1. Check the top slot | 2. Open the wheel | 3. Launch Notepad |
| :---: | :---: | :---: |
| <img src="./assets/first-use/assign.png" width="126" alt="Settings preview and list with Notepad in slot 1"> | <img src="./assets/first-use/summon.png" width="250" alt="The default wheel with eight Windows app logos"> | <img src="./assets/first-use/launch.png" width="250" alt="The top slot lights up as Notepad opens"> |

**Get back to Settings.** Click the center of the wheel, or right-click the Index icon in the Windows notification area and choose **Settings**. Use the icon if you canceled setup before saving a shortcut.

**Prefer a gesture?** In Settings, choose **Hold** under **Open style** and select **Save changes**. Hold your shortcut, move the pointer toward an app on the wheel and release to open it.

## Themes

Choose **Signature**, **Pro**, **Daylight** or **Constellation** in Settings. Each example shows Calculator selected on the same wheel.

![The same wheel shown in the four Index themes](https://raw.githubusercontent.com/robertbradley-oss/index-releases/main/assets/themes/theme-gallery.png)

[Signature](https://github.com/robertbradley-oss/index-releases/blob/main/assets/themes/signature.png) · [Pro](https://github.com/robertbradley-oss/index-releases/blob/main/assets/themes/pro.png) · [Daylight](https://github.com/robertbradley-oss/index-releases/blob/main/assets/themes/daylight.png) · [Constellation](https://github.com/robertbradley-oss/index-releases/blob/main/assets/themes/constellation.png)

## Updates

Use the **2.2.4.0** download above. The 2.2.2.0 installer and its update manifest are still available for earlier installations. Existing copies will not install 2.2.4.0 automatically.

[Release notes and previous versions](https://github.com/robertbradley-oss/index-releases/releases)

This repository distributes installers and update files. The application source is private.
