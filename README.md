# 몽 게임번역 PC판

몽 게임번역은 게임 대사를 읽어서 번역해 보여 주는 윈도우 앱이에요. PC 게임은 후킹이나 화면 OCR로, 스위치 같은 콘솔 게임은 캡처보드를 연결해서 번역할 수 있어요. PC 게임 위에 번역창을 띄울 수도 있어요.

- 아이폰·아이패드판: [App Store의 몽 게임번역](https://apps.apple.com/app/id6832899232)
- 마이크로소프트 스토어판도 올릴 예정이에요. 현재 스토어판은 심사 중이에요.

![후킹으로 번역하고 게임 대사창 색에 맞춘 화면](images/8-pc-hook-color.jpg)

![화면 OCR로 읽어 원문 자리에 번역을 표시한 화면](images/7-pc-ocr-replace.jpg)

![캡처보드로 연결한 스위치 게임 번역 화면](images/1-switch.jpg)

## 받는 법

1. [MongGameTranslator-1.0.3-win-x64.zip](https://github.com/longsarangyoo-arch/mong-game-translator-pc/releases/download/v1.0.3/MongGameTranslator-1.0.3-win-x64.zip)을 받아요.
2. 압축 파일을 마우스 오른쪽 버튼으로 누르고 「압축 모두 풀기」를 선택해요.
3. 풀린 `MongGameTranslator-1.0.3-win-x64` 폴더에서 `MongGameTranslatorPC.exe`를 실행해요. 폴더 안의 파일은 그대로 두세요.
4. 처음 켜면 설정 › 번역에서 번역 엔진을 골라요. PLaMo는 앱에서 모델을 받으면 PC 안에서 번역할 수 있고, 온라인 엔진은 본인의 API 키가 필요해요.

압축 파일 SHA-256:
`387dc135976e5a5945459a5f26d96d4d388531a6eff93435e238cf8f84d68407`

## 업데이트 현황

날짜는 한국 시간 기준이에요.

- **2026-12-30 [v1.0.3](https://github.com/longsarangyoo-arch/mong-game-translator-pc/releases/tag/v1.0.3)**
  - 번역창 메뉴를 자동/수동으로 정리했어요. 수동에서는 글꼴, 배경 농도, 글자색, 바탕색을 직접 골라요.
  - 후킹할 때 번역창이 대사창 색을 따라가고, 한 글자짜리 대사도 번역해요.
  - 「게임에서」 원문 교체의 번역이 이름 칸에 뜨던 문제와 「번역기에서」 오른쪽 클릭이 게임에 안 넘어가던 문제를 고쳤어요.
- **2026-12-30 [v1.0.2](https://github.com/longsarangyoo-arch/mong-game-translator-pc/releases/tag/v1.0.2)**
  - 후킹할 때 이름이 잘려 나오던 문제를 고쳤어요. 말하는 사람의 이름을 대사 앞에 붙여서 보여 줘요.
  - 「후킹 선택 → 수동」에서 이름, 대사, 선택지를 따로 고를 수 있어요. 선택지는 여러 줄을 고를 수 있어요.
- **2026-12-30 [v1.0.1](https://github.com/longsarangyoo-arch/mong-game-translator-pc/releases/tag/v1.0.1)**
  - 게임을 후킹으로 번역할 때 번역창 색이 게임 대사창 색을 바로 따라가요.
  - 번역창 자리를 다시 정할 때 나던 오류를 고쳤어요.
  - 앱을 켜면 항상 전체 화면 모드로 시작해요.

## 「Windows의 PC 보호」 경고가 뜨면

현재 압축 파일 안의 실행 파일에는 코드 서명이 없어서 이 경고가 뜰 수 있어요. 이 페이지에서 받은 파일이 맞는지 확인한 뒤 「추가 정보」를 누르고 「실행」을 누르면 열려요.

## 필요한 것

- Windows 10 버전 2004(빌드 19041) 이상 또는 Windows 11, 64비트(x64)
- [Microsoft Edge WebView2 런타임](https://developer.microsoft.com/microsoft-edge/webview2/)
- [Microsoft Visual C++ 재배포 가능 패키지(x64)](https://aka.ms/vc14/vc_redist.x64.exe). 글자 읽기와 PLaMo에 필요해요.
- .NET 런타임은 앱에 들어 있어서 따로 설치하지 않아도 돼요.
- 후킹(선택): 32비트와 64비트 게임 모두 따로 설치한 [루나 번역기](https://github.com/HIllya51/LunaTranslator/releases)나 [Textractor](https://github.com/Artikash/Textractor/releases)의 후킹 부품을 써요. 두 프로그램은 이 파일에 들어 있지 않아요. 설치하지 않아도 앱에 들어 있는 화면 OCR로 번역할 수 있어요.
- 콘솔 게임에는 캡처보드가 필요해요.

## 업데이트

압축판은 자동으로 업데이트되지 않아요. 새 버전이 나오면 앱을 끄고 [배포 페이지](https://github.com/longsarangyoo-arch/mong-game-translator-pc/releases)에서 압축 파일을 다시 받아 새 폴더에 풀어 실행해 주세요. 설정은 앱 폴더와 다른 곳(`%APPDATA%\MongGameTranslatorPC`)에 저장돼서 그대로 남아요.

## 문의와 개인정보

버그, 불편한 점, 있으면 좋겠는 기능은 [longlang3040@gmail.com](mailto:longlang3040@gmail.com)으로 편하게 알려 주세요. 버그를 알릴 때는 게임 이름, 후킹과 OCR 중 어떤 방식이었는지, 화면 사진을 함께 보내 주세요.

[개인정보 처리방침](https://longsarangyoo-arch.github.io/mong-apps/game-translator/privacy-pc.html)

## 라이선스

오픈소스와 모델의 라이선스는 압축 파일 안의 `licenses` 폴더에 있어요.

Built with PLaMo

## English

[English readme](README.en.md)
