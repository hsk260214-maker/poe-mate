# 제3자 자료 고지

PoE Mate 자체 코드의 [이용 조건](LICENSE.txt)과 별도로, 아래 구성요소에는 각각의 라이선스가 적용됩니다.

[Awakened PoE Trade](https://github.com/SnosMe/awakened-poe-trade)는 PoE 1 거래소 옵션 대응표 [`data/trade_stats.json`](../data/trade_stats.json), [미확인 고유 후보](../data/unidentified_unique_candidates.json), [한글→영문 사전](../data/ko_en.json)의 옵션 문구·베이스·고유 이름 보충분과 일부 검색·번역 상수의 출처입니다. 앱은 사전을 자동 갱신할 때도 APT 보충 자료를 내려받습니다. Alexander Drozdov의 저작권 표시와 MIT 라이선스 원문은 [`LICENSE-awakened-poe-trade.txt`](LICENSE-awakened-poe-trade.txt)에 있으며 배포본에도 포함됩니다.

PoE 1의 [거래소 품목](../data/trade_items.json), [사원 방](../data/temple_rooms.json), [변형 젬 베이스](../data/transfigured_gem_bases.json)는 공식 거래소 자료를 사용합니다.

[Exiled Exchange 2](https://github.com/Kvan7/Exiled-Exchange-2)는 PoE 2 거래소의 [품목 이름](../data/trade_poe2_items.json), [옵션 데이터](../data/trade_poe2_stats.json), [품목 분류 `CATEGORIES`](../app/trade/poe2/items.py)의 출처입니다. 자료 버전은 두 JSON의 `source`에 기록합니다. 저작권 표시와 MIT 라이선스 원문은 [`LICENSE-exiled-exchange-2.txt`](LICENSE-exiled-exchange-2.txt)에 있으며 배포본에도 포함됩니다.

[`data/exchange_items_poe2.json`](../data/exchange_items_poe2.json)의 품목 ID와 종류는 [RePoE PoE 2 export](https://repoe-fork.github.io/poe2/) 0.5.5.10, 한·영 이름 대응은 위 Exiled Exchange 2 자료에서 가져왔습니다. 포함 품목은 PoE 2 교환소 응답 사본으로 한정하며, 각 출처는 파일의 `source`에 기록합니다.

위 MIT 라이선스는 Grinding Gear Games의 게임 콘텐츠 전반에 대한 별도 배포 허락을 뜻하지 않습니다. Path of Exile과 관련 게임 자료의 권리는 Grinding Gear Games에 있습니다. PoE Mate는 Grinding Gear Games와 제휴하지 않으며 승인이나 보증을 받지 않았습니다.


사운드 기능은 Qt 6.12.0의 Qt Multimedia와 Qt for Python(PySide6·Shiboken6) 6.12.0을 사용합니다. 저작권은 The Qt Company 및 기여자에게 있으며, [LGPL-3.0](LGPL-3.0.txt) 및 그 문서가 참조하는 [GPL-3.0](GPL-3.0.txt) 원문을 동봉합니다.

Qt Multimedia의 Windows 백엔드는 FFmpeg 기여자의 FFmpeg 9.0.1을 사용합니다. 번들 DLL은 [LGPL-2.1](LGPL-2.1.txt) 이상에 따라 배포되는 공유 라이브러리 빌드이며 `--enable-gpl`과 `--enable-nonfree`를 사용하지 않았습니다.

동봉 원문은 설치 ZIP과 업데이트 ZIP 모두의 `licenses/`에 있습니다. Qt에 포함된 제3자 구성요소의 저작권과 조건은 `Qt-6.12.0-third-party.txt`, Qt PDF 및 PDFium·Chromium의 고지는 `QtPdf-6.140.0-third-party.txt`를 참고하세요. FFmpeg에 정적으로 포함된 zlib의 원문은 `zlib-1.3.1-LICENSE.txt`에 있습니다.

- Qt 소스: [Qt 6.12.0 원본 압축본](https://download.qt.io/archive/qt/6.12/6.12.0/single/qt-everywhere-src-6.12.0.tar.xz). PySide6·Shiboken6 소스: [PySide6 6.12.0 원본 압축본](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.12.0-src/pyside-setup-everywhere-src-6.12.0.tar.xz). Qt PDF 플러그인의 소스는 별도 [Qt WebEngine 6.140.0 원본 압축본](https://download.qt.io/official_releases/qtwebengine/6.140/6.140.0/src/qtwebengine-everywhere-src-6.140.0.tar.xz)에 있습니다.
- FFmpeg 소스: [FFmpeg 9.0.1 원본 압축본](https://ffmpeg.org/releases/ffmpeg-9.0.1.tar.xz). Qt 빌드 자료: [`install-ffmpeg.ps1`](https://code.qt.io/cgit/qt/qt5.git/tree/coin/provisioning/common/windows/install-ffmpeg.ps1?h=v6.12.0)과 [`ffmpeg_config_options.txt`](https://code.qt.io/cgit/qt/qt5.git/tree/coin/provisioning/common/shared/ffmpeg_config_options.txt?h=v6.12.0). DLL의 빌드 설정에는 `--toolchain=msvc --enable-shared --disable-static`, `--disable-programs --disable-doc --disable-debug --enable-network --disable-lzma --enable-pic --disable-vulkan --disable-v4l2-m2m --disable-decoder=truemotion1 --disable-avdevice --disable-avfilter --enable-zlib`이 포함됩니다.
- DLL이 단일 실행 파일에 들어 있으므로 실행 파일 옆에 DLL을 놓는 것만으로 교체되지 않습니다. 첫 설치 ZIP `PoeMate-<버전>.zip`을 빈 폴더에 풀고, 같은 버전의 `app-<버전>.zip`을 그 안의 `rebuild/`에 푸세요. `rebuild/docs/REBUILD.md`에 따라 다른 Qt·FFmpeg로 빌드할 수 있습니다. FFmpeg는 Qt가 사용하는 것과 메이저 버전과 ABI가 호환되어야 합니다.

## Windows 번들 버전

| 구성요소 | 버전 | 라이선스 |
|---|---|---|
| `Python` | `3.14.8` | PSF |
| `PySide6` | `6.12.0` | LGPL-3.0 |
| `PySide6_Addons` | `6.12.0` | LGPL-3.0 |
| `PySide6_Essentials` | `6.12.0` | LGPL-3.0 |
| `PySide6_Pdf` | `6.12.0.140` | Qt PDF 6.140.0, LGPL-3.0 |
| `shiboken6` | `6.12.0` | LGPL-3.0 |
| `requests` | `2.34.2` | Apache-2.0 및 `requests-2.34.2-NOTICE.txt` |
| `urllib3` | `2.8.0` | MIT |
| `certifi` | `2026.10.23` | MPL-2.0([소스](https://github.com/certifi/python-certifi/tree/2026.10.23)) |
| `charset-normalizer` | `3.5.2` | MIT |
| `idna` | `3.20` | BSD-3-Clause |
| `packaging` | `26.3` | Apache-2.0 또는 BSD-2-Clause |
| `setuptools` | `84.2.1` | MIT(동봉 패키지의 별도 고지 포함) |
| `typing_extensions` | `4.16.0` | PSF-2.0 |
| `PyInstaller` | `6.22.3` | GPL-2.0 이상 및 배포 예외 |
| `pyinstaller-hooks-contrib` | `2026.10` | 빌드 도구 |

`PySide6_WebEngine` 6.12.0.140은 PySide6 설치에 필요한 고정 의존성이지만, WebEngine 자체는 실행 파일에 포함되지 않습니다.

Python 런타임에는 OpenSSL 3.5.9, libffi 3.4.4, Expat 2.8.5, bzip2 1.0.8, XZ 5.2.5, Zstandard 1.5.7, mpdecimal 4.0.0, zlib-ng 2.2.4와 Unicode 16.0.0 데이터가 포함됩니다. Python이 동봉하는 구성요소의 조건은 `Python-3.14.8-LICENSE.txt`, `Python-3.14.8-license.rst` 및 각각의 원문 파일에 있습니다. 이 배포본에 SQLite와 Tcl/Tk는 포함되지 않습니다.

Qt의 Windows 소프트웨어 OpenGL DLL에는 Mesa 11.2.2와 LLVM 3.6.2가 포함됩니다. Microsoft 런타임 파일은 `Python-3.14.8-LICENSE.txt`의 Microsoft Distributable Code 절을 참고하세요. PyInstaller 부트로더의 원문과 배포 예외는 `PyInstaller-6.22.3-COPYING.txt`에 있습니다.

이 빌드는 Qt Virtual Keyboard를 포함하지 않습니다. Windows 기본 입력기는 Qt의 Windows 플랫폼 플러그인을 사용합니다.
