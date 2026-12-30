# Starsector 한국어 패치 v1.0a

Windows용 **Starsector 0.98.5a-RC10 정품**을 위한 비공식 팬 패치입니다. 설치기가 원본을 별도 폴더에 복사한 뒤 사본에만 패치를 적용합니다. 설치와 복구는 오프라인으로 진행됩니다.

## 다운로드 및 설치

**Releases → v1.0a → Assets**에서 **`Starsector-KR-Installer.exe` 하나만** 받으세요. 4K용 글꼴은 원하는 분만 추가로 받으시면 됩니다.

먼저 원본 게임과 세이브를 백업하고 게임 한 벌을 복사할 공간을 확보하세요.

1. 게임과 런처를 닫고 설치기를 실행하세요. **1번**에서 `starsector.exe`가 있는 순정 게임 폴더를 선택한 뒤 **원본 검증**을 누르세요.
2. **2번**에서 원본과 겹치지 않는 새 폴더나 빈 폴더를 선택하고 **한글 패치 설치**를 누르세요.
3. **상태 진단**으로 설치 완료를 확인한 뒤 새 폴더의 **`game\starsector.exe`**를 실행하세요. 기존 바로가기로는 영문판이 열릴 수 있습니다.

## 4K용 2× 글꼴 추가하기 (선택)

`Starsector-KR-4K-UI.zip`은 v1.0a 전용 글꼴 팩입니다. 이전 버전과 함께 쓰면 글자가 깨질 수 있습니다.

1. 게임을 닫고 한글판의 `game\mods`에 ZIP을 풀어 주세요.
2. `game\mods\Starsector-KR-4K-UI\mod_info.json`이 있는지 확인하세요. 같은 이름의 폴더가 두 겹으로 생기지 않도록 해 주세요.
3. 한글판 런처의 **Mods**에서 `Starsector-KR-4K-UI`를 켜세요.

본체를 제거할 때는 먼저 이 모드를 끄고 해당 모드 폴더를 삭제하세요.

## 자주 묻는 질문

**기존 세이브와 모드도 복사되나요?**

처음 설치할 때는 순정 게임 파일만 복사합니다. 기존 세이브와 모드는 원래 위치에 남습니다.

**같은 폴더에 다시 설치하려면 어떻게 하나요?**

게임을 닫고 **2번**에서 한글판의 `game` **상위 폴더**를 선택한 뒤 **한글 패치 설치**를 누르세요. 한글판의 세이브와 모드는 유지됩니다.

**설치가 중단됐거나 패치를 지우고 싶어요.**

설치기에서 해당 사본을 선택하고 **상태 진단**을 누르세요. 설치가 중단됐다면 **순정 복구**, 정상 설치된 패치를 지우려면 **패치 제거**를 선택하세요. 백업과 관리 파일은 직접 지우지 마세요.

**원본 검증에 실패했어요.**

선택한 폴더가 Windows용 순정 0.98.5a-RC10인지 확인하세요. 다른 버전이나 파일이 변경된 설치본에는 적용하지 마세요.

## 권리와 라이선스

이 패치는 **완전 비상업·무료**로 배포하며 판매·후원·광고는 일절 없습니다. 게임 원본 파일은 포함하지 않습니다. Starsector 및 관련 원저작물의 권리는 Fractal Softworks, LLC에 있으며, 권리자 요청 시 즉시 배포를 중단합니다.

- 자체 제작한 도구와 번역물의 권리 범위는 [권리 안내](LICENSE)를 참고하세요.
- IBM Plex Sans KR Medium을 바탕으로 만든 **Starsector-KR Sans**에는 SIL OFL 1.1이 적용됩니다. 글꼴 고지와 전문은 설치기의 **[라이선스 보기]** 또는 4K 글꼴 팩의 `NOTICE_LICENSE.txt`에서 확인하세요.
- 설치기에 포함된 런타임과 라이브러리의 고지는 [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt)와 설치기의 **[라이선스 보기]**에서 확인할 수 있습니다.

<details><summary>파일 크기 · SHA-256 해시 및 SmartScreen 안내 (선택)</summary>

| 파일 | 크기(바이트) | SHA-256 |
| --- | ---: | --- |
| `Starsector-KR-Installer.exe` | 20,812,251 | `3867112c8f27a203f6b811b1c9ee06a18fc09c337392ef0eed625a4475fd77f5` |
| `Starsector-KR-4K-UI.zip` | 11,265,895 | `601269a9cfa9974044d3ba8bd8d32f746b2909b0a42bc683c46e3982734cc08f` |

다운로드 폴더에서 PowerShell을 열고 받은 파일에 해당하는 명령을 실행하세요. 결과의 `Hash` 값을 대소문자 구분 없이 위 표와 비교하세요.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Starsector-KR-Installer.exe
Get-FileHash -Algorithm SHA256 -LiteralPath .\Starsector-KR-4K-UI.zip
```

설치기에 디지털 서명이 없어 Windows SmartScreen 경고가 뜰 수 있습니다. 공식 GitHub 릴리즈에서 받았고 해시가 일치한다면 **추가 정보 → 실행**으로 진행하세요. 출처가 불분명하거나 해시가 다르면 실행하지 마세요.

</details>
