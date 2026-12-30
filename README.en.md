# Mong Game Translator for Windows

[한국어](README.md)

Mong Game Translator reads game dialogue and displays translations. On Windows, it can translate PC games through text hooking or screen OCR, and console games connected through a capture card.

[Download version 1.0.3](https://github.com/longsarangyoo-arch/mong-game-translator-pc/releases/download/v1.0.3/MongGameTranslator-1.0.3-win-x64.zip). Extract the entire ZIP file and run `MongGameTranslatorPC.exe` inside the extracted folder. The file is not code-signed, so Windows may show a SmartScreen warning. If you downloaded it from this repository, select **More info**, then **Run anyway**.

Requires Windows 10 version 2004 (build 19041) or later, or Windows 11, on x64. Microsoft Edge WebView2 Runtime and the Microsoft Visual C++ Redistributable (x64) are also required. The .NET runtime is included. Screen OCR is built in; optional text hooking requires a separate installation of LunaTranslator or Textractor. To update, download and extract the new ZIP file.

- **Interface languages:** Korean (default), English, Japanese, Simplified Chinese, Spanish, and Arabic. Select one under Settings (설정) in the App (앱) tab, using the app language option. Some PC-specific menus and messages remain in Korean.
- **Translation languages:** Korean, English, Japanese, Simplified Chinese, Traditional Chinese, Spanish, French, German, Arabic, Italian, Portuguese, Dutch, Polish, Russian, Turkish, Vietnamese, Thai, and Indonesian (18 languages). Available languages depend on the translation engine; PLaMo does not support Portuguese or Turkish.

The Windows version can place translations in an overlay above PC games.

- [iPhone and iPad version](https://apps.apple.com/app/id6832899232)
- The Microsoft Store version is planned and is currently under review.
- Feedback: [longlang3040@gmail.com](mailto:longlang3040@gmail.com)
- [Privacy policy](https://longsarangyoo-arch.github.io/mong-apps/game-translator/privacy-pc.html)

Built with PLaMo
