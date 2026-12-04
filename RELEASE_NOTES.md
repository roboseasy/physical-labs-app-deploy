# Physical Labs v0.6.0-0.2.5 (Linux) — 2026-12-04

### 새 기능
- **Dual SO-102 로봇 설정 화면 개편** — 위에서 아래로 따라가면 설정이 끝나도록 순서를 바꿨습니다.
  - **1. Leader Arms** — 줄마다 움직임 표시가 붙었습니다. 팔을 손으로 흔들면 그 줄의 막대가 켜져 어느 포트가 어느 팔인지 바로 알 수 있습니다.
  - **3. Follower Arms** — [🔧 Pi 장치 지정] 아래에 [움직임 감지] · [팔로워 좌우 바꾸기] 와 왼팔 · 오른팔 표시가 들어갔습니다. 좌우가 바뀌어 있으면 케이블을 옮기지 않고 버튼으로 바꿉니다.
  - **4. 로봇 호스트** → **5. 카메라** 순서로 내려 호스트를 켠 뒤 바로 아래에서 영상을 확인합니다.
  - 쓰지 않던 "모터" 구역을 뺐습니다.
- 이름 칸 아래에 쓸 수 있는 문자(영문 · 숫자 · `_` · `-` · `.`)와 공백을 쓸 수 없다는 안내를 넣었습니다. 이름 오류 문구에도 같은 설명이 붙습니다 (모든 기종).
- 카메라 아래에 **[로봇 저장] 을 눌러야 설정이 저장된다**는 안내를 넣었습니다.

### 수정
- **Dual SO-102 팔로워 보정이 사라지던 것** — 로봇을 저장하기 전에 보정하면 저장한 뒤 보정을 찾지 못했습니다. 이제 팔로워 보정을 robot id 와 무관한 고정 이름으로 저장합니다.
- Dual SO-102 로봇 설정 화면이 ROS 2 화면으로 뜨던 것.

> ⚠️ **Dual SO-102 를 이미 쓰고 있다면 이 버전을 설치한 뒤 팔로워를 다시 보정하세요.** 보정 파일 이름이 바뀌어 예전 팔로워 보정은 읽지 않습니다. [팔로워 좌우 바꾸기] 를 쓴 뒤에도 다시 보정해야 합니다.

### 설치
```bash
wget https://github.com/roboseasy/physical-labs-app-deploy/releases/download/v0.6.0-0.2.5/physical-labs_0.6.0-0.2.5_amd64.deb
sudo apt install ./physical-labs_0.6.0-0.2.5_amd64.deb
```
SHA256: `bb2fa0cb67e43a883dc51f4aa64268bf234f4633cddb8320e2ced77520f3f201`

> ⚠️ Dual SO-102 로봇을 등록한 PC 에서는 0.2.0 이하로 되돌리지 마세요 — 옛 버전은 그 로봇을 SO-101 로 잘못 봅니다.

Windows 최신은 [v0.6.0-0.1.7](https://github.com/roboseasy/physical-labs-app-deploy/releases/tag/v0.6.0-0.1.7) 입니다 (이번 릴리즈 내용 미포함).

사용 설명서: https://roboseasy.ai/docs/physical-labs

---

# Physical Labs v0.6.0-0.2.4 (Linux) — 2026-12-01

### 새 기능
- **물류지능화 기초 예제 9개** — 워크스페이스 › 물류지능화의 [예제 ▾] 메뉴 맨 위에 한 가지씩 익히는 순서로 들어갔습니다.
  - 1.1 · 1.2 HOME · RACK 아루커마커 정렬
  - 2.1 · 2.2 HOME → RACK · RACK → HOME 자율주행 이동
  - 3.1 · 3.2 이동한 뒤 도착 스테이션에 정렬
  - 4.1 HOME ↔ RACK N번 왕복 (`회차 = 0` 선언 → `회차 +1` → `회차 ≥ 3` 이면 끝)
  - 5.1 HOME → RACK + 모션 재생 (팔레트 잡기 → 1층에 두기)
  - 5.2 3층 렉 채우기 (5.1 을 3번, 회차에 따라 1 · 2 · 3층)

### 개선
- [■ 로봇 끄기] 를 눌렀는데 자율주행이 켜져 있으면 [OK] 대신 **[자율주행 끄기]** 를 보여 줍니다. 누르면 자율주행을 끈 뒤 이어서 로봇을 끕니다. 지도 작성은 저장하지 않은 지도를 잃을 수 있어 끄지 않습니다.

> ⚠️ 5.1 · 5.2 는 모션을 **이름으로** 찾습니다. 텔레오퍼레이션 › Motion Record 에서 `팔레트 잡기` · `1층에 두기` (5.2 는 `2층에 두기` · `3층에 두기` 도) 를 같은 이름으로 녹화해 두세요. 자율주행을 켠 채 팔을 움직이므로 로봇 게이트웨이가 2026-11-25 이후 판이어야 합니다.
> ⚠️ 알려진 문제: 팔레트를 잡은 채 자율주행으로 이동을 시작할 때 로봇 게이트웨이 연결이 끊기는 경우가 있습니다 (원인 조사 중).

### 설치
```bash
wget https://github.com/roboseasy/physical-labs-app-deploy/releases/download/v0.6.0-0.2.4/physical-labs_0.6.0-0.2.4_amd64.deb
sudo apt install ./physical-labs_0.6.0-0.2.4_amd64.deb
```
SHA256: `3ad16a919066fc73b9e1fbba6aff86709bf1246c512105b6e4fc169c1d159a02`

> ⚠️ Dual SO-102 로봇을 등록한 PC 에서는 0.2.0 이하로 되돌리지 마세요 — 옛 버전은 그 로봇을 SO-101 로 잘못 봅니다.

Windows 최신은 [v0.6.0-0.1.7](https://github.com/roboseasy/physical-labs-app-deploy/releases/tag/v0.6.0-0.1.7) 입니다 (이번 릴리즈 내용 미포함).

사용 설명서: https://roboseasy.ai/docs/physical-labs

---

# Physical Labs v0.6.0-0.2.3 (Linux) — 2026-11-30

### 새 기능
- **Dual SO-102 팔로워 보정 값 표** — 캘리브레이션 탭 › follower arms 에서 로봇(Pi) 안에 저장된 팔로워 보정 값(drive_mode · homing_offset · range)을 팔마다 읽고 고칩니다.
  - homing_offset · range 를 고치면 모터에도 씁니다. 호스트가 켜져 있으면 팔을 받쳤는지 묻고 잠시 멈춥니다.
  - 모터 쓰기가 실패하면 파일은 그대로 둡니다.

### 수정
- 캘리브레이션 탭의 "저장된 캘리브레이션" 표에서 1 · 5 · 6번 모터의 drive_mode 를 1 로 바꿔도 텔레오퍼레이션 방향이 바뀌지 않던 것 (SO-102 · SO-101 · Dual SO-102 리더). 이제 그 관절이 거울 방향으로 움직입니다.
- Dual SO-102 — 새 로봇을 저장한 직후 [로봇 설정] 의 [▶ 호스트 실행] 이 `EOFError` 로 실패하던 것 (텔레옵 탭에서는 됐습니다).

> ⚠️ 예전에 보정 표에서 drive_mode 를 1 로 바꿔 둔 관절이 있으면, 이번 판부터 그 관절이 반대로 움직입니다. 원하지 않으면 0 으로 되돌리세요.
> ⚠️ Dual SO-102 는 [로봇 설정] 의 거울 모드 칸과 리더 drive_mode 를 함께 켜면 두 번 뒤집혀 원래대로 돌아갑니다. 둘 중 하나만 쓰세요.

### 설치
```bash
wget https://github.com/roboseasy/physical-labs-app-deploy/releases/download/v0.6.0-0.2.3/physical-labs_0.6.0-0.2.3_amd64.deb
sudo apt install ./physical-labs_0.6.0-0.2.3_amd64.deb
```
SHA256: `8e97f5b910f85b7970e5acdbf5db29d815426b14e38d259d6368baac3a313d2f`

> ⚠️ Dual SO-102 로봇을 등록한 PC 에서는 0.2.0 이하로 되돌리지 마세요 — 옛 버전은 그 로봇을 SO-101 로 잘못 봅니다.

Windows 최신은 [v0.6.0-0.1.7](https://github.com/roboseasy/physical-labs-app-deploy/releases/tag/v0.6.0-0.1.7) 입니다 (이번 릴리즈 내용 미포함).

사용 설명서: https://roboseasy.ai/docs/physical-labs

---

# Physical Labs v0.6.0-0.2.2 (Linux) — 2026-11-29

### 새 기능
- **SO-102(7축 단팔) 엔드이펙터 탭** — Joint · XYZ · Teaching Control 이 7축(wrist_yaw 포함)으로 동작합니다. 텔레옵 화면의 엔드이펙터 좌표 표시도 SO-102 에서 켜집니다.
- **Dual SO-102**
  - 연결 확인은 "로봇에 닿음 + SSH 로그인" 이면 통과합니다 (호스트가 꺼져 있어도 정상).
  - [로봇 설정] 에서 SSH 키 등록 · [▶ 호스트 실행] · 카메라 3대 미리보기를 합니다.
  - [🔧 Pi 장치 지정] — 카메라 3대와 팔로워 2대의 고정 이름(udev)을 앱이 로봇에 써 줍니다. [⇄ 손목 좌우 바꾸기] 도 있습니다.
  - 3D 화면에 두 팔을 한 번에 보입니다. 데이터셋 업로드 오류를 고쳤습니다.
- **모션 녹화에 카메라 장면** — 텔레옵 Motion Record 가 카메라 장면도 함께 저장하고, Motion Replay 가 같은 시점 장면을 띄웁니다.
- **물류지능화**
  - ACT 블록이 기본으로 **바퀴도 정책이 몹니다** (학습 데이터의 바퀴 속도 범위 안). 블록 설정(오른쪽 클릭 › [설정…])에서 끌 수 있습니다.
  - YOLO 판정 미리보기를 따로 큰 창으로 보입니다.
  - 실행 시작 전 확인 창은 체크 상자 없이 확인할 것을 경고로 보이고 바로 [시작] 합니다.
  - 자율주행을 켠 채 팔 모션을 재생합니다 — **로봇 게이트웨이를 새 버전으로 업데이트해야** 됩니다 (옛 게이트웨이면 앱이 안내합니다). ACT 는 여전히 자율주행을 끈 자리에서 돕니다.
- **LeKiwi 로봇 설정** — 수업 로봇(ROS 2 이미지)에 맞춰 호스트 실행 줄을 뺐습니다. [연결 확인] 뒤 [▶ 로봇 켜기] 만 씁니다. [🔍 찾기] 로 찾으면 연결 확인까지 바로 합니다.

### 바뀜
- 엔드이펙터 XYZ Control 탭과 로봇 설정의 모터 셋업을 잠갔습니다 (사이드바 [모터 셋업] 은 그대로).
- Dual SO-102 카메라 이름이 `cam_top` · `cam_wrist_left` · `cam_wrist_right` 로 바뀌었습니다 — 예전 `cam_left` · `cam_right` 로 모은 데이터셋과는 키가 다릅니다.

### 수정
- 로봇을 삭제하면 다른 로봇이 같이 쓰는 리더 보정 파일까지 지우던 것.
- Dual SO-102 새 로봇을 저장한 뒤 텔레옵 탭이 이미 떠 있는 호스트를 "다른 로봇" 으로 보던 것.
- Yolo + Pick&Place — 그리퍼가 덜 내려간 채 집던 것 (손목 뷰의 크기가 목표에 닿은 뒤에만 높이 힌트를 믿습니다).

### 설치
```bash
wget https://github.com/roboseasy/physical-labs-app-deploy/releases/download/v0.6.0-0.2.2/physical-labs_0.6.0-0.2.2_amd64.deb
sudo apt install ./physical-labs_0.6.0-0.2.2_amd64.deb
```
SHA256: `139fb0268edc138906eddbedf9b2c2d08d80981fe0cfaa5dedad489ec040bc17`

> ⚠️ Dual SO-102 로봇을 등록한 PC 에서는 0.2.0 이하로 되돌리지 마세요 — 옛 버전은 그 로봇을 SO-101 로 잘못 봅니다.

Windows 최신은 [v0.6.0-0.1.7](https://github.com/roboseasy/physical-labs-app-deploy/releases/tag/v0.6.0-0.1.7) 입니다 (이번 릴리즈 내용 미포함).

사용 설명서: https://roboseasy.ai/docs/physical-labs

---

# Physical Labs v0.6.0-0.2.1 (Linux) — 2026-11-23

### 새 기능
- **워크스페이스 "물류지능화" (새 A-Go · ROS 2 LeKiwi)** — 블록을 이어 흐름을 만들고 실제 로봇으로 실행합니다.
  - 블록: 코드(명령 실행) · 자율주행 켜기/끄기 · YOLO 판정(팔레트 기다리기 · ACT 끝내기) · 모션 · 정책 · 조건.
  - 코드 블록의 출력을 변수에 담아 조건 갈래를 고를 수 있습니다.
  - 바퀴 토크가 꺼져 멈추면 한 실행에 두 번까지 스스로 복구합니다. 비상 정지 · 연결 끊김은 스스로 풀지 않습니다.
  - 흐름은 `~/.PhysicalLabs/flows/` 에 저장됩니다.
- **Dual SO-102 기종 추가** — 로봇 설정(리더 2대) · 캘리브레이션 · 텔레옵 · 모션 녹화/재생 · 데이터 수집 · 학습 · 추론. 엔드이펙터 탭은 아직 지원하지 않습니다.
- **YOLO-ACT (act_bbox)**
  - 데이터 수집: '입력 데이터 추가' 로 YOLO bbox 를 함께 기록합니다 (카메라 박스 표시 · 클래스별 conf 임계값 · 편집 탭 재생).
  - 훈련: ACT 입력 데이터를 RGB / bbox 중에서 고릅니다.
  - 추론: YOLO-ACT 실행, YOLO 가중치 직접 고르기, LeKiwi 는 [바퀴도 정책이 몰기].
- **클라우드 GPU 학습** — 클라우드에서 학습을 돌리고 작업 목록 · 진행 상태를 보고 결과 모델을 내려받습니다. 설정에서 계정별 GPU 사용량 · 차감 내역을 봅니다.
- **훈련 탭 조기 종료** — loss 가 정한 step 수 동안 낮아지지 않으면 그 체크포인트를 저장하고 멈춥니다.
- **데이터 수집** — 새 데이터셋을 수집하기 전에 기록 방식을 고릅니다 (텔레옵-레코딩 / 티칭-레코딩은 준비 중).
- **SO-101 엔드이펙터** — 중력 처짐 보정, Teaching Sync 에 속도 · 힘 반영.
- 단일 모터 화면 — 스캔 범위를 ID 0~30 으로 넓혔습니다.

### 수정
- **학습 재개** — 목표 step 전에 멈춘 학습을 원래 목표 step 까지 이어서 돌릴 수 있습니다.
- **데이터 수집 끝 알림** — 저장소 이름이 빈칸이고 에피소드 수가 늘 0개로 뜨던 것.
- 데이터 수집 일시정지 / 재녹화 오류.
- 로그인 세션이 유지되지 않던 것.
- 클라우드에서 학습한 모델을 GPU 없는 PC 에서 추론하지 못하던 것.

### 설치
```bash
wget https://github.com/roboseasy/physical-labs-app-deploy/releases/download/v0.6.0-0.2.1/physical-labs_0.6.0-0.2.1_amd64.deb
sudo apt install ./physical-labs_0.6.0-0.2.1_amd64.deb
```
SHA256: `81a8f96979c84f749abe55d28574471758a94c818db46cb134326f12244379cf`

> ⚠️ Dual SO-102 로봇을 등록한 PC 에서는 0.2.0 이하로 되돌리지 마세요 — 옛 버전은 그 로봇을 SO-101 로 잘못 봅니다.

Windows 최신은 [v0.6.0-0.1.7](https://github.com/roboseasy/physical-labs-app-deploy/releases/tag/v0.6.0-0.1.7) 입니다 (이번 릴리즈 내용 미포함).

사용 설명서: https://roboseasy.ai/docs/physical-labs

---

# Physical Labs v0.6.0-0.2.0 (Linux) — 2026-11-01 재배포

> 2026-11-01 저녁에 같은 0.2.0 으로 다시 올렸습니다 (오후 재배포 포함). **그 전에 0.2.0 을 설치했다면 `--reinstall` 을 붙여야 바뀝니다** (버전이 같아 그냥 설치하면 "이미 최신" 으로 건너뜁니다).

### 새 기능
- **새 A-Go(ROS 2 LeKiwi)에서 워크스페이스(Yolo + Pick&Place)가 열립니다** — Pick&Place 의 이동 구간은 아직 실물 재조정 중이라 처음에는 천천히 확인하며 쓰세요.
- **새 A-Go(ROS 2 LeKiwi)에서 엔드이펙터 탭을 씁니다** — 🔌 연결 · Sync 확인 · Joint · XYZ 조작 · 화살표 바퀴 · Teaching Control(자유 이동 포함) · Motion Record / Replay.
  - 속도 슬라이더가 팔이 움직이는 속도입니다 (Motion Replay 는 녹화된 속도 그대로).
  - 힘 슬라이더는 흉내입니다 — 목표가 실제 위치보다 앞설 수 있는 폭을 줄여 미는 힘 · 쥐는 힘을 약하게 합니다.
  - 자유 이동은 로봇이 명령 세션을 닫을 때까지 2초쯤 뒤에 힘이 빠집니다. 끝낼 때는 로봇이 토크를 켠 것을 확인한 뒤 '토크 켜짐' 을 알립니다.
- **Teaching Control 재생 재현율 개선 (SO-101 · A-Go)**
  - 저장한 자세가 중력 때문에 1~3° 낮게 재생되던 것 — 멈춰 있는 관절의 처짐을 메웁니다.
  - 전체 실행을 녹화하면 실제 팔 위치가 섞여 재생이 덜컥거리던 것을 고쳤습니다. Motion Record 기본 30 fps.
  - 속도 슬라이더가 3D 미리보기 · 실제 팔 · 녹화의 속도를 함께 바꿉니다.
- 모터 셋업 — 중앙(2048) 이동 통과 기준을 ±5 → ±10 으로 넓혔습니다.

### 수정
- **로봇 저장 — robot id 를 바꾸면 로봇이 로봇 창고에서 사라지고 '이미 같은 robot id' 오류가 반복되던 것** (예: lekiwi05). 같은 id 는 저장 전에 거절하고, 실패하면 원래 상태로 되돌립니다.
- 앱 아이콘을 바꿨습니다 (설치 파일이 31 MB → 19 MB 로 가벼워졌습니다).

### 설치
```bash
wget https://github.com/roboseasy/physical-labs-app-deploy/releases/download/v0.6.0-0.2.0/physical-labs_0.6.0-0.2.0_amd64.deb
sudo apt install ./physical-labs_0.6.0-0.2.0_amd64.deb
# 그 전에 0.2.0 을 설치한 PC:
sudo apt install --reinstall ./physical-labs_0.6.0-0.2.0_amd64.deb
```
SHA256: `9ead9879f478b763c46f082c793bf449dee05412f29fc5ee7ff94e02456ffbf4`

Windows 최신은 [v0.6.0-0.1.7](https://github.com/roboseasy/physical-labs-app-deploy/releases/tag/v0.6.0-0.1.7) 입니다 (새 A-Go · 엔드이펙터 · 워크스페이스 개선 미포함).

사용 설명서: https://roboseasy.ai/docs/physical-labs
