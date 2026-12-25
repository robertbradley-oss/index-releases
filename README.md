# Index

Index puts eight apps on a wheel you can open from anywhere in Windows. Each app keeps its position, so the same direction takes you back to it.

**Windows 11 24H2 or newer · x64 · Installs for your Windows account without administrator rights**

**[Download Index 2.2.3.0 for Windows x64](https://github.com/robertbradley-oss/index-releases/releases/download/v2.2.3.0/Index-Setup-2.2.3.0-x64.exe)** · [Release notes and checksums](https://github.com/robertbradley-oss/index-releases/releases/tag/v2.2.3.0)

> [!WARNING]
> This installer is **unsigned**. Windows may show an unknown publisher or SmartScreen warning. Download only from this repository. A matching checksum confirms the file contents but cannot identify the publisher.

Exit Index from the notification area, run the installer, then open Index again. Your settings stay in `%LocalAppData%\Index\settings.json`. This version only updates when you install a newer release yourself.

## Changes in 2.2.3.0

- Settings uses less space between sections on shorter screens, keeping the main controls in view at 1024 × 768.
- Closing the wheel with **Alt+F4** leaves the shortcut available for the next use.
- If you clear the last enabled app, **Save with shortcut off** explains what will happen. Reopen **Settings** from the tray to add an app.
- If setup still needs a shortcut, saving from the app picker now takes you to the shortcut field. Press **Enter** to finish recording before using **Ctrl+S** to save.

## Open your first app

1. In **Set up Index**, choose **Key combination**. Click **Open shortcut** and press an unused combination such as **Ctrl+F8**. Leave **Open style** on **Tap**, the default.
2. To use your own app, select slot **1** in the list and choose **Change application**. Search for the app, select it, choose **Use selected app** and confirm the replacement. You can also keep the supplied apps.
3. Select **Save changes**. Tap your shortcut once, then click an app or press its slot number (**1–8**) followed by **Enter**. Press **Escape** to close the wheel without opening anything.

Here’s an example from Index 2.2.2. We assigned a test app called Studio to the top slot.

| 1. Assign Studio to slot 1 | 2. Tap Ctrl+F8 | 3. Press 1, then Enter |
| :---: | :---: | :---: |
| <img src="./assets/first-use/assign.png" width="250" alt="Settings shows Studio in slot 1 at 12 o’clock"> | <img src="./assets/first-use/summon.png" width="250" alt="The wheel opens with Studio at the top"> | <img src="./assets/first-use/launch.png" width="250" alt="The top slot lights up and the wheel says Studio is opening"> |

**Get back to Settings.** Click the center of the wheel, or right-click the Index icon in the Windows notification area and choose **Settings**. Use the icon if you canceled setup before saving a shortcut.

**Prefer a gesture?** In Settings, choose **Hold** under **Open style** and select **Save changes**. Hold your shortcut, move the pointer toward an app on the wheel and release to open it.

## Themes

Choose **Signature**, **Pro**, **Daylight** or **Constellation** in Settings. These captures are from Index 2.2.1.

![The same wheel shown in the four Index themes](https://raw.githubusercontent.com/robertbradley-oss/index-releases/main/assets/themes/theme-gallery.png)

[Signature](https://github.com/robertbradley-oss/index-releases/blob/main/assets/themes/signature.png) · [Pro](https://github.com/robertbradley-oss/index-releases/blob/main/assets/themes/pro.png) · [Daylight](https://github.com/robertbradley-oss/index-releases/blob/main/assets/themes/daylight.png) · [Constellation](https://github.com/robertbradley-oss/index-releases/blob/main/assets/themes/constellation.png)

## Updates

Use the **2.2.3.0** download above. The 2.2.2.0 installer and its update manifest are still available for earlier installations. Existing copies will not install 2.2.3.0 automatically.

[Release notes and previous versions](https://github.com/robertbradley-oss/index-releases/releases)

This repository distributes installers and update files. The application source is private.
