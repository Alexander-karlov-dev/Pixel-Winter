# Pixel Winter

**A little winter on your desktop.**

Turn your everyday desktop into a tiny, living winter scene. Snow drifts across the screen, settles on your windows and taskbar, and reacts to wind, gravity and your mouse. Decorate the scene with pixel-art fir trees, lights and snowmen. Make it your own, then carry on with your work.

[**Download for Windows**](https://github.com/Alexander-karlov-dev/Pixel-Winter/releases/download/v2.1.362/Pixel-Winter-win-x64.zip) · [**Download for Mac**](https://github.com/Alexander-karlov-dev/Pixel-Winter/releases/download/v2.1.282/Pixel-Winter-0.173.0-macOS-Apple-Silicon.zip) · [Русская версия](README.ru.md) · [Support the project](https://boosty.to/ncikojima/donate)

[**What’s new in Windows 2.1.362**](https://github.com/Alexander-karlov-dev/Pixel-Winter/releases/tag/v2.1.362) — Smoother weather and snow physics, an expanded background editor, and refined settings, including native Windows frame rounding.

![Pixel Winter demonstration: snow accumulates on windows and around festive decorations](media/pixel-winter-demo.gif)

*Illustrative desktop demo. Pixel Winter runs as a desktop overlay; it does not replace your wallpaper or Windows shell.*

## What you can do

- Watch snowfall settle, slide and tumble from real window edges and the taskbar.
- Enjoy changing wind, gusts, and trees that bend and shed accumulated snow.
- Move decorations, brush snow away, roll snowballs and build snowmen. Clear placement and cancellation hints guide new decorations.
- Add twinkling garlands, festive decorations and a tiny snow-clearing robot.
- Customize the scene, weather, themes, lighting and performance. Multiple displays are supported.

## Download and run

| Platform | Availability |
| --- | --- |
| **Windows 11 x64** | [Download the release ZIP](https://github.com/Alexander-karlov-dev/Pixel-Winter/releases) |
| **macOS 13+ (Apple Silicon arm64)** | [Download the Mac ZIP](https://github.com/Alexander-karlov-dev/Pixel-Winter/releases/download/v2.1.282/Pixel-Winter-0.173.0-macOS-Apple-Silicon.zip) |

1. Download the ZIP for your platform from **Releases**, not GitHub's automatic source archives.
2. Extract it. On Windows, run the Pixel Winter EXE; on Mac, open Pixel Winter.app (you can move it to Applications). Quit a previous version before upgrading.
3. Open its snowflake icon in the Windows notification area or Mac menu bar to change settings or exit.

The Windows effect uses Direct3D 11. The settings interface uses [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). If the settings do not open, check that the runtime is installed. Windows 10 and other configurations have not been independently verified for this release. To remove Pixel Winter, disable its optional startup setting, exit the application and delete the extracted folder.

The Mac build is native Apple Silicon (arm64), requires macOS 13 or later and was tested on an M2 MacBook. It uses Metal and the native WebKit interface. The app is ad-hoc signed, not Apple-notarized; macOS may display a security warning. Use normal system security checks and verify the SHA-256 from the release.

## Free to use, with a transparent distribution model

Pixel Winter is an independently developed **free, closed-source application**. There is no paywall or subscription required to use it. The source code is maintained privately while the project grows. This GitHub repository is the official download page, update history and place to report issues.

The effects and preferences run locally; the application does not require an account. The optional support button opens the project's Boosty page when you choose to use it. The Windows settings interface uses Microsoft's WebView2 runtime. Pixel Winter does not claim to have undergone an independent security audit.

The Windows executable is currently **unsigned**. Windows may therefore identify it as an unfamiliar application. Download only from the official release page, use your normal security checks, and compare the file's SHA-256 with the checksum published in each release. A matching checksum verifies integrity, not safety by itself.

## Feedback and support

If something looks wrong, please [open an issue](https://github.com/Alexander-karlov-dev/Pixel-Winter/issues) with your OS version, display count, and steps to reproduce it. Please remove private information from screenshots and logs before attaching them.

I am building Pixel Winter because I enjoy little details that make a computer feel more alive. If you like it, sharing the official page is already a huge help. If you would like to support future development, you can [buy me a coffee on Boosty](https://boosty.to/ncikojima/donate). Every contribution is voluntary.

**Designed and maintained by Alexander Karlov.** © 2026 Alexander Karlov. See [the freeware license](LICENSE.txt) and [third-party notices](THIRD-PARTY-NOTICES.txt).
