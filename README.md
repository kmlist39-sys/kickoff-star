# 풋볼데이 : 3D 온라인 축구 · v0.23.0

[**경기 장면 6개 골라 보기 · 42초**](https://kickoff-star.kmlist.chatgpt.site/?v=0230#highlights) · [720p 영상](https://kickoff-star.kmlist.chatgpt.site/fd-match.mp4?v=0230) · [1080p 영상](https://kickoff-star.kmlist.chatgpt.site/download/v0.23.0/FootballDay-Match-023.mp4) · [한국어 자막](https://github.com/kmlist39-sys/kickoff-star/blob/main/guide/FootballDay-Match-023.ko.vtt)

[![풋볼데이 남자 선수의 정면, 측면과 뒷모습](match23.webp)](https://kickoff-star.kmlist.chatgpt.site/?v=0230#studio)

[**선수 체형과 박수 동작 · 12초**](https://kickoff-star.kmlist.chatgpt.site/fd-players.mp4?v=0230) · [1080p 원본](https://kickoff-star.kmlist.chatgpt.site/download/v0.23.0/FootballDay-Players-023.mp4) · [장면 선택](https://kickoff-star.kmlist.chatgpt.site/?v=0230#studio)

| [일반판 APK · 354 MB](https://kickoff-star.kmlist.chatgpt.site/download/v0.23.0/FootballDay-Test.apk) | [Lite 저사양판 APK · 323 MB](https://kickoff-star.kmlist.chatgpt.site/download/v0.23.0/FootballDay-Lite.apk) |
|:---:|:---:|
| [<img alt="일반판 QR" src="android.png" width="194" height="194"/>](https://kickoff-star.kmlist.chatgpt.site/download/v0.23.0/FootballDay-Test.apk) | [<img alt="Lite판 QR" src="lite.png" width="194" height="194"/>](https://kickoff-star.kmlist.chatgpt.site/download/v0.23.0/FootballDay-Lite.apk) |
| 근접 장면의 머리카락과 유니폼을 세밀하게 표현합니다. | 가벼운 선수 모델을 사용하고 저사양 설정으로 시작합니다. |

안드로이드 7 이상, ARM64 또는 x86-64용입니다. **둘 중 하나를 골라 기존 앱 위에 설치하세요.** 두 버전은 구단을 공유합니다. 앱을 삭제하면 구단 기록이 사라질 수 있습니다. 환경 설정에서 화질을 바꿀 수 있고 경기 규칙은 같습니다. 디버그 서명한 테스트 빌드이며 모든 구입은 모의 결제입니다.

Android 16 에뮬레이터에서 이전판과 일반판, Lite판을 순서대로 업데이트한 뒤 구단과 백업을 확인했습니다. 같은 에뮬레이터에서 30초씩 측정한 경기 평균은 일반판 57.9fps, Lite판 59.4fps입니다. 실제 휴대폰 성능은 기기에 따라 달라집니다.

[설치와 조작 안내](https://kickoff-star.kmlist.chatgpt.site/?v=0230#install) · [경기 물리와 검사 기록](https://github.com/kmlist39-sys/kickoff-star/blob/main/guide/FootballDay-Gameplay.md)

## 0.23.0 · 빌드 41

- **남자 선수의 체형과 동작**　어깨와 가슴에서 허리로 이어지는 선, 허벅지와 종아리, 유니폼의 핏을 조정했습니다. 선수의 키와 신체 능력, 포지션에 따라 체형이 달라집니다. 골 세리머니에서는 양손이 만날 때 어깨와 팔꿈치, 손목이 함께 움직입니다.
- **공과 골문**　속도에 따른 공기 저항과 회전, 착지 후 마찰을 계산합니다. 높은 공을 받을 때 어깨를 먼저 열고, 골키퍼가 몸을 던질 때 양손으로 공을 감쌉니다. 빠른 슛이 골대를 스치면 닿은 지점에 따라 다른 방향으로 튑니다.
- **경기장**　빛을 등진 선수의 윤곽과 유니폼 주름, 머리카락, 잔디와 관중석을 다듬었습니다. 기기 부하가 높아지면 3D 해상도를 먼저 조절합니다. 스코어와 조작 버튼의 해상도는 유지됩니다.

### 온라인 1대1

일반판과 Lite판 모두 **0.23.0**으로 설치하세요. 시작 화면 왼쪽 위의 **온라인 → 친구 방 만들기**를 누르고 상대에게 여섯 자리 코드를 알려 주세요. 초대한 친구는 **코드로 입장**을 선택합니다. 대여 구단으로도 뛸 수 있습니다.

경기 입력과 동기화 데이터는 두 기기 사이에서 WebRTC로 직접 보냅니다. **상대와 IP 주소를 공유합니다.** 연결이 끊어지면 직접 다시 연결합니다. 공유기나 통신망에서 직접 연결을 막으면 경기를 시작하거나 계속할 수 없습니다. 다른 네트워크에서 시도해 주세요.

매칭, 연결 정보 교환, 방 유지, 결과 확인과 순위표, 이적시장은 온라인 서비스를 이용합니다. 경기 통신을 전달하는 중계 경로는 없습니다.

## 슛과 칩슛

- 와이드뷰에서 왼쪽 스틱을 위아래로 기울이고 **슛**을 놓으세요. 중립이면 가운데를 향합니다. 스틱의 기울기로 골문 안쪽과 모서리를 나눠 노릴 수 있습니다.
- 골키퍼가 달려 나오면 **슛 버튼을 위로 밀었다 놓으세요.** 버튼에 ‘칩슛’이 표시됩니다. 연습장 ‘일대일 슛’의 두 번째와 네 번째 기회에 연습해 보세요.
- 프리킥과 페널티킥, 승부차기는 키커 뒤에서 스틱 좌우로 코스, 위아래로 높이를 정하세요. 슛을 놓은 뒤 발이 닿을 때 옆으로 한 번 더 움직이면 공에 회전이 걸립니다.
- 우리 진영에서는 **걷어내기**, 골키퍼가 차는 골킥은 **골킥**으로 표시됩니다. 공을 받기 전 슛을 예약할 때도 패스를 받는 쪽의 위치를 기준으로 안내합니다.
- 경기 진행 속도는 빌드 38보다 3% 낮췄습니다. 멀리 벗어나려는 슛의 오차를 줄였고 선수 능력과 거리, 타이밍에 따라 골대를 벗어날 수 있습니다.

## 프리킥 크로스

**연습장 → 프리킥**에서 먼저 시험할 수 있습니다. 패스 위에 있는 **크로스**를 누르거나 패스에서 위로 밀어 올리세요. 좌우로 받을 동료를 고르고 공이 도착하기 직전에 슛을 눌렀다 떼면 헤더를 시도합니다. 패스를 짧게 누르면 땅볼입니다. 왼쪽 스틱으로 방향을 잡고 슛을 눌렀다 놓아 직접 득점도 노릴 수 있습니다. 페널티킥은 슛만 가능합니다.

[슛과 세트피스 조작 보기](https://kickoff-star.kmlist.chatgpt.site/?v=0230#matchday)

## 경기 재개

- 후반에 골대와 진영이 바뀝니다. 경기 시계 옆의 **우리 공격** 화살표를 확인하세요. 전반에 선축하지 않은 팀이 후반 킥오프를 맡습니다.
- 상대가 스로인한 공이 경기장에 들어오기도 전에 우리 공으로 바뀌던 문제를 수정했습니다. 공이 들어온 뒤 다시 나가면 마지막 터치를 기준으로 판정합니다.
- 공을 받은 뒤 돌아설 때 디딤발이 순간적으로 튀는 동작과 수비수가 뒤로 뛰기 시작할 때 발이 미끄러지는 동작을 다듬었습니다.

## 파일 확인

이 브랜치의 `artifacts`에는 설치 파일과 경기 영상을 전송용으로 나눠 보관합니다. 위 링크와 QR로 받으면 각각 하나의 파일로 내려받습니다. [파일 목록](files.json)과 [SHA-256](SHA256SUMS.txt)으로 확인할 수 있습니다.
