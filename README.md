# GM MINI BAR

**EmuCoach Premium 8.1** · 판다리아 5.4.8 · 빌드 18414 · 한국어

[최신 정식 릴리즈](https://github.com/hilch1981-prog/emucoach-gm-addon/releases/latest)　·　[전체 변경 기록](https://github.com/hilch1981-prog/emucoach-gm-addon/releases)

운영자가 미니바에서 퀘스트·아이템·직업·이동 도구를 열고 GM 명령을 사용할 수 있습니다. **서버의 GM 권한이 있어야** 관리 명령이 실행됩니다. 설치만으로 계정 권한이 바뀌지 않습니다.

| 채팅 명령 | 기능 |
| --- | --- |
| `/gmbar` | 메뉴 열기 |
| `/gmbar version` | 애드온 버전 및 대상 서버 확인 |
| `/gmbar bags` | 가방 도구 |
| `/gmbar quest` | 퀘스트 도구 |
| `/gmbar test` | 진단 결과 확인 |
| `/gmbar reset` | 미니바 위치와 크기 초기화 |

이전 설치와의 호환을 위해 애드온 폴더 이름은 `GMminibar-LoA`로 유지합니다. LoA나 SkyFire용 미니바가 설치된 클라이언트라면 먼저 기존 폴더를 따로 보관하세요. 설정은 `GMMPandaDB` 및 `GMMPandaDiagnostics`에 저장합니다.

### 수동 설치

1. 게임을 완전히 종료한 뒤 위 릴리즈의 **GMminibar-LoA-EmuCoach-8.1-v…zip** 파일을 받으세요.
2. 기존 애드온 폴더가 있다면 별도 위치에 백업합니다.
3. ZIP의 `GMminibar-LoA` 폴더를 게임 폴더의 `Interface/AddOns/` 안에 넣습니다.
4. `Interface/AddOns/GMminibar-LoA/GMminibar-LoA.toc` 파일이 있는지 확인하고 캐릭터 선택 화면에서 애드온을 켭니다.

판다리아 통합 런처 3.1 이상에서는 **통합 설치 → 클라이언트**에서 이 애드온을 선택할 수 있습니다.

### 업데이트와 확인값

릴리즈에 있는 `EmuCoach-8.1.update`는 런처가 확인하는 서명된 배포 정보입니다. 수동 다운로드 시 `SHA256SUMS.txt`로 ZIP의 SHA-256을 비교할 수 있습니다. GitHub 하단의 **Source code** 압축본에는 저장소 폴더가 한 단계 더 들어 있습니다.

[봇 대화 · Bot Chat KR](https://github.com/hilch1981-prog/emucoach-botchat-kr/releases/latest)　·　[판다리아 통합 한글 패치](https://github.com/hilch1981-prog/emucoach-korean-patch/releases/latest)
