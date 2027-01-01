# 풋볼데이 : 3D 온라인 축구 · v0.20.1

[안드로이드 테스트판 받기](https://kickoff-star.kmlist.chatgpt.site/download/v0.20.1/FootballDay-Test.apk) · [조작 안내](https://kickoff-star.kmlist.chatgpt.site/) · [경기 변경 내역](https://github.com/kmlist39-sys/kickoff-star/blob/main/guide/FootballDay-Gameplay.md)

<img alt="풋볼데이 안드로이드 설치 QR" src="android.png" width="220" height="220" />

**빌드 37** · Android 7 이상 · ARM64 또는 x86-64 · 350.8 MB

이전에 같은 테스트판을 설치했다면 기존 앱을 그대로 두고 업데이트하세요. 저장된 구단을 이어서 플레이할 수 있습니다. 이 파일은 디버그 서명한 테스트용 APK입니다. 실제 결제는 일어나지 않습니다.

온라인 경기 종료 시 양쪽이 마지막 경기 상태와 점수를 확인합니다. 한쪽이 결과 화면에서 곧바로 나갈 때 상대방의 결과가 누락되던 문제를 수정했습니다.

## 먼저 해 볼 조작

1. **바로 경기**에서 공을 잡고 오른쪽으로 달리다 왼쪽을 입력하세요. 질주 중에는 공이 발에서 더 떨어집니다. 방향을 바꾸기 직전에 **뛰기**에서 손을 떼면 더 좁게 돌 수 있습니다.
2. 패스를 받기 전에 다음 방향을 잡아 첫 터치로 수비수를 피하세요. 스루패스를 위로 밀면 로빙 스루, 패스를 위로 밀면 크로스입니다. 크로스할 때 오른쪽을 누르면 공이 먼저 오른쪽으로 나갔다가 왼쪽으로 휘어 들어옵니다.
3. 프리킥과 페널티킥에서는 골대를 터치해 조준합니다. **슛**을 길게 눌렀다가 민트색 구간에서 놓고, 차는 순간 좌우로 회전을 주세요.
4. 상단의 **자동 교체**를 켜면 60분부터 경기가 중단될 때 지친 선수를 교체합니다. 적합한 후보가 있어야 하며 수동 교체와 합쳐 최대 다섯 명입니다.

온라인 대전은 경기 규칙 26을 사용합니다. 양쪽 모두 같은 버전으로 업데이트하세요. [무과금 구단과 온라인 대전 광고](https://kickoff-star.kmlist.chatgpt.site/fd-online.mp4) · [세로 15초](https://kickoff-star.kmlist.chatgpt.site/fd-15.mp4) · [인트로](https://kickoff-star.kmlist.chatgpt.site/fd-intro.mp4)

## 파일 확인

이 브랜치의 `artifacts`에는 설치 파일을 전송용으로 나눈 조각이 들어 있습니다. 위의 안드로이드 링크나 QR을 사용하면 하나의 APK가 내려받아집니다. [파일 목록](files.json)과 [SHA-256](SHA256SUMS.txt)으로 확인할 수 있습니다.

`5e0cc37efad482692d9dfe389ca4891918ba9a4cef4dc064cbb600986bafa6fa`
