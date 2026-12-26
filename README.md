# Blink File Kit

Mac, Windows, Linux에서 이미지와 영상을 변환하고 파일을 정리하는 앱입니다.

[**최신 설치 파일 받기**](https://github.com/159friends/blink-filekit-releases/releases/latest) · [**0.0.93 변경 사항**](https://github.com/159friends/blink-filekit-releases/releases/tag/v0.0.93) · [**4K 속도 비교표**](https://github.com/159friends/blink-filekit-releases/releases/tag/v0.0.92)

## 0.0.93부터 업데이트 내용을 먼저 확인하세요

0.0.93을 설치하면 다음 새 버전 알림부터 **자세히 보기 ↗**를 눌러 그 버전의 GitHub 설명을 열 수 있습니다. 다운로드를 마쳤거나 설치를 미뤘다면 **환경 설정 → 앱 업데이트**에서 다시 읽을 수 있습니다. 설명을 여는 것만으로 설치가 시작되지 않습니다.

**0.0.92 사용자**는 이번 알림에서 요약과 주소를 글자로 볼 수 있습니다. **업데이트 다운로드**를 누르거나 **환경 설정 → 업데이트 확인**을 선택하세요.

## 0.0.92에서 달라진 4K AI 업스케일

1080p 영상을 4K로 만들 때 **고속 · WebSR 2×**가 3840×2160까지 바로 확대합니다. Apple M4 Pro에서 약 5초짜리 합성 영상(59.94fps, 300프레임)을 고속 모드로 변환하고 MP4로 저장하는 데 **30.67초**가 걸렸습니다. 실제 시간은 영상과 기기에 따라 달라집니다.

**영상변환 → 4K → AI 모델 ON** 순서로 설정하세요. 자막이나 얼굴이 있는 장면에서 **비교**를 누르고, **정밀 · Real-ESRGAN 4×**로도 같은 장면을 확인해 보세요.

![영상변환에서 MP4, 4K, AI 모델 ON, 고속 · WebSR 2×를 선택한 화면](https://github.com/user-attachments/assets/4ee7ef2b-8282-4a16-968b-14e8fd75486f)

### 작업 중에도 달라진 점

- **영상 추가** · 미리보기에 다음 영상을 끌어 놓으면 기존 목록에 이어서 추가됩니다.
- **알림과 초기화** · 완료 알림을 하단으로 옮겨 초기화 버튼이 가려지지 않습니다. 기다리지 않고 Esc로 닫을 수 있습니다.
- **디스크 사용** · AI 영상 변환 중 프레임마다 임시 PNG를 저장하던 단계를 없앴습니다.
- **업데이트** · 환경 설정에서 자동 다운로드를 켜면 다음 버전을 미리 받고 작업을 마친 뒤 설치할 수 있습니다.

## 설치 방법

**0.0.90·0.0.91 사용자**는 이번 DEB 전용 Linux 배포 정보를 읽지 못해 다른 운영체제에서도 자동 알림을 받지 못합니다. [0.0.93 설치 파일](https://github.com/159friends/blink-filekit-releases/releases/tag/v0.0.93)에서 컴퓨터에 맞는 파일 하나만 받아 바로 설치하세요. [이전 0.0.92 설치 파일](https://github.com/159friends/blink-filekit-releases/releases/tag/v0.0.92)도 남겨 두었습니다.

| 컴퓨터 | 파일 이름 끝부분 |
| --- | --- |
| Mac Apple Silicon(M1 이상) | `mac-arm64.dmg` |
| Windows 64비트 일반 설치 | `win-x64-setup.exe` |
| Windows 64비트 무설치 | `win-x64-portable.exe` |
| Linux Mint 22.3 64비트 PC | `linux-amd64.deb` |

설치 후 관리자에게 개인적으로 받은 인증 코드를 입력하세요. 허용된 기기 수 안에서 사용할 수 있습니다. 관리자 키는 사용자 인증 코드와 별개입니다.

Mac 앱과 DMG는 Developer ID 서명과 Apple 공증을 마쳤습니다. DMG에서 앱을 응용 프로그램 폴더로 옮겨 설치하세요. Windows 실행 파일은 코드 서명하지 않아 Windows 확인 화면이 나올 수 있습니다. Linux Mint에서는 DEB를 설치하고 앱 메뉴에서 실행하세요. 기존 AppImage 바로가기는 이전 버전을 엽니다.

원본 파일은 보존하며 변환·정제 결과는 사본으로 만듭니다. 유튜브 다운로드 도구는 앱과 별도로 업데이트되지만 서비스 변경이나 접속 제한으로 일시적으로 동작하지 않을 수 있습니다.
