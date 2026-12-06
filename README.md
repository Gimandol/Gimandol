# Hi, I'm Hansol Kim 👋

> 同志社大学 機械システム工学科 | メカトロニクス・組込み制御・ハードウェア実装  
> Mechanical Systems Engineering @ Doshisha University | Mechatronics, Embedded Control & Hardware Prototyping

---

<details open>
<summary><strong>🇯🇵 日本語 (Default)</strong></summary>

### 自己紹介
同志社大学 機械システム工学科で学んでいます。Arduino を使った制御や回路設計から、シミュレーション・データ分析・Web の試作まで、実際に動かして確かめながら作ることが好きです。

- 🎓 **所属:** 同志社大学 理工学部 機械システム工学科
- 🔧 **関心分野:** Arduino 制御、基礎回路・安全設計、メカトロニクス試作、データ分析、AI を活用したプロトタイピング
- 🌏 **言語:** 韓国語（母語） · 日本語（大学での学習・開発で使用） · 英語（技術ドキュメントの読み書き）

---

### 代表プロジェクト

#### 🕹️ [Arduino Claw Machine – 制御・メカトロニクス製作](https://github.com/Gimandol/arduino-claw-machine)
> 4名チームでの大学製作課題。制御・回路・ファームウェア・事前シミュレーションを担当しました。

<p align="center">
  <img src="https://raw.githubusercontent.com/Gimandol/arduino-claw-machine/main/simulation/mujoco-crane-sim/demo.gif" alt="Crane Game 3D Concept Verification" width="66%">
</p>

- **構成の見直し:** 最初は 2ボード UART 連携（`Demo-1`）や I/O 分離構成を試しましたが、ピン数や実機での配線・信頼性を踏まえ、各軸リミットスイッチや個別機械ストッパを省いた **Arduino Uno R3 単体構成** にまとめました。
- **制御とファームウェア:** `millis()` を使った非同期ステートマシンを書き、リリース時の得点判定抜けや電源投入直後のセンサ誤検知（`TCRT5000`）を解消しました。実機を組む前に Wokwi で 4段階に分けて配線と動作を確認しています。
- **安全面と事前検証:** ソレノイド連続通電による発熱、フライバック保護、L298N の電源分離といった注意点を洗い出し、日韓バイリンガル BOM や大学支給のアルミ材・締結部品の仕様シート、MuJoCo / Blender による 3D 物理シミュレーションをまとめました。

---

### サイドプロジェクト

#### 🗺️ [Aura – 周辺の空間を探す地図ベース Web アプリ](https://github.com/Gimandol/Aura-Map-app-for-nice-place-around-you)
> Google AI Studio と Antigravity で素早く試作し、実環境で出た不具合や API 制限を自分でデバッグ・ブラウザ E2E 検証しながら仕上げました。

<p align="center">
  <img src="https://raw.githubusercontent.com/Gimandol/Aura-Map-app-for-nice-place-around-you/main/docs/screenshots/map-view.png" alt="Aura Main Map and Category Filter View" width="38%" />
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/Gimandol/Aura-Map-app-for-nice-place-around-you/main/docs/screenshots/place-detail.png" alt="Aura Place Detail Sheet and Aura Radar Chart" width="38%" />
</p>

- **主な機能:** React 19・TypeScript・Leaflet・Firebase・Gemini Interactions API で作った空間キュレーションアプリです。10カテゴリーの色分けマーカー、OSM / Wikidata / Wikipedia / Wikimedia Commons からの実写写真マッチング、5軸 Aura レーダーチャート、AR ビューファインダー（PC では 360° ドラッグ対応）、日/英/韓 UI を備えています。
- **不具合修正と改善:** 無料ティア API のグラウンディング制限（`429`）は OpenStreetMap Overpass + Wikipedia への自動フォールバックで回避し、Overpass 半径検索のタイムアウトはバウンディングボックス検索とミラー切替で改善しました。実在しないスポットの混入防止や、Firestore の `/` を含む ID 起因のクラッシュ（`sanitizeFirestoreId` + `ErrorBoundary`）も修正しています。
- **軽量化と記録:** 1.94 MB あったバンドルを 6チャンク（各 500 kB 未満）に分割し、3言語 README と修正履歴（[`DEVLOG.md`](https://github.com/Gimandol/Aura-Map-app-for-nice-place-around-you/blob/main/DEVLOG.md)）を残しています。

---

### データサイエンスワークショップ

#### 📊 [Kikagaku × Doda Campus – データサイエンス・多変量解析ワークショップ](https://github.com/Gimandol/kikagaku-dodacampus-ds-workshop)
> 2026年4月〜5月に参加したワークショップの記録です。EDA・仮説検定・OLS・PCA・K-Means を扱った 14本のノートブックと、2つのケーススタディをまとめています。

- **Case Study 1 – ホテル Web レビュー分析（10,000件）:** OLS 重回帰・K-Means（3クラスタ）・3軸 PCA（総合・環境・ホスピタリティ）を組み合わせて評価し、**Wi-Fi 設備** と **滞在時の快適さ** を最優先とした 4段階の改善案をまとめました。
- **Case Study 2 – マーケティング転換率分析（64,000件）:** オファー別（`Discount 18.3% > BOGO 15.1% > No Offer 10.6%`）とチャネル別（`Multichannel 17.2% > Web 15.9% > Phone 12.7%`）の差を比較しつつ、紹介経由（`is_referral`）では統計的に有意でも `Cramér's V = 0.074` と効果量が小さい点を確認しました。One-Hot Encoding で OLS の `R²` を `0.023 → 0.034` に改善し、K-Means（3クラスタ）と PCA（上位 4成分で累積寄与率 97.0%）で特徴を整理しています。
- **扱った手法:** 単回帰分析のスクラッチ実装、t検定・Mann-Whitney U 検定・カイ二乗検定、`StandardScaler`、`statsmodels.OLS`、3D `PCA`、`KMeans`（詳細: [Portfolio Summary](https://github.com/Gimandol/kikagaku-dodacampus-ds-workshop/blob/main/docs/portfolio_summary.md)）。

---

### よく使うツール・技術

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white)
![C/C++](https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Wokwi](https://img.shields.io/badge/Wokwi-Circuit%20Sim-4A154B?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![MuJoCo](https://img.shields.io/badge/MuJoCo-3D%20Physics-FF6F00?style=flat-square)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

</details>

---

<details>
<summary><strong>🇺🇸 English</strong></summary>

### About Me
I'm a Mechanical Systems Engineering student at Doshisha University. I enjoy building things I can test hands-on, from Arduino control and circuits to simulations, data analysis, and small web apps.

- 🎓 **Education:** B.Eng. in Mechanical Systems Engineering, Doshisha University
- 🔧 **Interests:** Arduino control, basic circuit & safety design, mechatronics prototyping, data analysis, AI-assisted prototyping
- 🌏 **Languages:** Korean (Native) · Japanese (University / Engineering) · English (Technical reading & writing)

---

### Featured Project

#### 🕹️ [Arduino Claw Machine – Control & Mechatronics](https://github.com/Gimandol/arduino-claw-machine)
> A 4-person university engineering project where I handled control logic, circuit design, firmware, and pre-build simulation.

<p align="center">
  <img src="https://raw.githubusercontent.com/Gimandol/arduino-claw-machine/main/simulation/mujoco-crane-sim/demo.gif" alt="Crane Game 3D Concept Verification" width="66%">
</p>

- **Design Iteration:** Started with a 2-board UART setup (`Demo-1`) and later tried splitting I/O across boards, before simplifying down to a **single Arduino Uno R3** without axis limit switches or separate X/Y mechanical stoppers to fit real pin limits and build constraints.
- **Control & Firmware:** Wrote a non-blocking `millis()` state machine, fixed missed score detection during the release phase, and added startup arming for the `TCRT5000` sensors to prevent false triggers. Verified wiring and logic across 4 stages in Wokwi before physical assembly.
- **Safety & Pre-Build Prep:** Documented risks around continuous solenoid heating, flyback protection, and L298N power isolation. Put together a bilingual (KR/JP) BOM, university aluminum/fastener spec sheets, and a MuJoCo / Blender 3D simulation to check motion early.

---

### Side Project

#### 🗺️ [Aura – Map-Based Space Discovery Web App](https://github.com/Gimandol/Aura-Map-app-for-nice-place-around-you)
> Built a quick prototype using Google AI Studio and Antigravity, then debugged real-world issues and verified the app through browser E2E testing.

<p align="center">
  <img src="https://raw.githubusercontent.com/Gimandol/Aura-Map-app-for-nice-place-around-you/main/docs/screenshots/map-view.png" alt="Aura Main Map and Category Filter View" width="38%" />
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/Gimandol/Aura-Map-app-for-nice-place-around-you/main/docs/screenshots/place-detail.png" alt="Aura Place Detail Sheet and Aura Radar Chart" width="38%" />
</p>

- **What It Does:** A map-based curation app (React 19, TypeScript, Leaflet, Firebase, Gemini Interactions API) with 10 color-coded categories, real photo matching (OSM / Wikidata / Wikipedia / Wikimedia Commons), 5-axis Aura radar charts, an AR viewfinder (with 360° drag fallback on desktop), and JP/EN/KR UI.
- **Debugging & Fixes:** Worked around Free Tier grounding limits (`429`) with an automatic OpenStreetMap Overpass + Wikipedia fallback, fixed Overpass radius timeouts using bounding-box queries and mirror fallback, filtered out nonexistent AI-generated places, and patched a Firestore crash triggered by `/` in IDs (`sanitizeFirestoreId` + `ErrorBoundary`).
- **Bundle & Docs:** Split a 1.94 MB bundle into 6 chunks (under 500 kB each), organized a trilingual README, and kept a running troubleshooting log in [`DEVLOG.md`](https://github.com/Gimandol/Aura-Map-app-for-nice-place-around-you/blob/main/DEVLOG.md).

---

### Data Science Workshop

#### 📊 [Kikagaku × Doda Campus – Data Science & Multivariate Analysis](https://github.com/Gimandol/kikagaku-dodacampus-ds-workshop)
> Coursework and two case studies from Apr–May 2026 (14 notebooks covering EDA, hypothesis testing, OLS, PCA, and K-Means).

- **Case Study 1 – Hotel Web Reviews (10,000 rows):** Combined OLS, K-Means (3 clusters), and 3-axis PCA (Overall / Environment / Hospitality) into a 4-tier improvement plan, putting **Wi-Fi** and **stay comfort** at the top.
- **Case Study 2 – Marketing Conversion (64,000 rows):** Compared conversion by offer (`Discount 18.3% > BOGO 15.1% > No Offer 10.6%`) and channel (`Multichannel 17.2% > Web 15.9% > Phone 12.7%`), and verified that referral traffic (`is_referral`) had a small effect size (`Cramér's V = 0.074`) despite statistical significance. Improved OLS `R²` (`0.023 → 0.034`) with One-Hot Encoding, grouped users into 3 K-Means clusters, and summarized 4 PCA components (97.0% variance).
- **Methods Used:** Simple linear regression from scratch, t-tests, Mann-Whitney U, chi-squared tests, `StandardScaler`, `statsmodels.OLS`, 3D `PCA`, and `KMeans` ([Portfolio Summary](https://github.com/Gimandol/kikagaku-dodacampus-ds-workshop/blob/main/docs/portfolio_summary.md)).

---

### Tools & Stack

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white)
![C/C++](https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Wokwi](https://img.shields.io/badge/Wokwi-Circuit%20Sim-4A154B?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![MuJoCo](https://img.shields.io/badge/MuJoCo-3D%20Physics-FF6F00?style=flat-square)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

</details>

---

<details>
<summary><strong>🇰🇷 한국어</strong></summary>

### 소개
도시샤대학 기계시스템공학과에 재학 중입니다. Arduino 제어와 회로 설계처럼 직접 만들고 검증할 수 있는 작업을 좋아하며, 시뮬레이션·데이터 분석·웹 프로토타이핑도 함께 다루고 있습니다.

- 🎓 **학력:** 도시샤대학 이공학부 기계시스템공학과
- 🔧 **관심 분야:** Arduino 제어, 기초 회로·안전 설계, 메카트로닉스 제작, 데이터 분석, AI 활용 프로토타이핑
- 🌏 **언어:** 한국어 (원어민) · 일본어 (대학 수업·개발 협업 가능) · 영어 (기술 문서 읽기·쓰기)

---

### 대표 프로젝트

#### 🕹️ [Arduino Claw Machine – 제어 및 메카트로닉스 제작](https://github.com/Gimandol/arduino-claw-machine)
> 4인 팀으로 진행한 대학 제작 과제에서 제어 로직, 회로, 펌웨어, 사전 시뮬레이션을 맡았습니다.

<p align="center">
  <img src="https://raw.githubusercontent.com/Gimandol/arduino-claw-machine/main/simulation/mujoco-crane-sim/demo.gif" alt="Crane Game 3D Concept Verification" width="66%">
</p>

- **설계 변경 과정:** 처음에는 2보드 UART 연동(`Demo-1`)과 I/O 분리 구성을 시도했지만, 실제 제작 환경의 핀 제약과 배선 안정성을 고려해 각 축 리미트 스위치와 별도 기계적 스토퍼를 뺀 **단일 Arduino Uno R3** 구조로 단순화했습니다.
- **제어와 펌웨어:** `millis()` 기반 논블로킹 상태 머신을 작성해 릴리스 구간 득점 누락을 고치고, 시작 직후 센서 오감지(`TCRT5000`)를 막는 초기화 로직을 넣었습니다. 조립 전에 Wokwi 4단계 회로 시뮬레이션으로 핀 배치와 동작을 먼저 확인했습니다.
- **안전 검토와 문서화:** 솔레노이드 연속 통전 발열, 플라이백 보호, L298N 전원 분리 문제를 정리했고, 한/일 BOM, 대학 지급 알루미늄·체결 부품 규격 시트, MuJoCo / Blender 3D 물리 시뮬레이션을 함께 준비했습니다.

---

### 사이드 프로젝트

#### 🗺️ [Aura – 주변 공간을 찾는 지도 기반 웹 앱](https://github.com/Gimandol/Aura-Map-app-for-nice-place-around-you)
> Google AI Studio와 Antigravity로 빠르게 시제품을 만든 뒤, 실제 사용 중 생긴 버그와 API 제한 문제를 직접 디버깅하고 브라우저 E2E 테스트로 검증했습니다.

<p align="center">
  <img src="https://raw.githubusercontent.com/Gimandol/Aura-Map-app-for-nice-place-around-you/main/docs/screenshots/map-view.png" alt="Aura Main Map and Category Filter View" width="38%" />
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/Gimandol/Aura-Map-app-for-nice-place-around-you/main/docs/screenshots/place-detail.png" alt="Aura Place Detail Sheet and Aura Radar Chart" width="38%" />
</p>

- **주요 기능:** React 19, TypeScript, Leaflet, Firebase, Gemini Interactions API로 만든 공간 큐레이션 웹 앱입니다. 10개 카테고리별 컬러 마커, 실사 사진 자동 매칭(OSM / Wikidata / Wikipedia / Wikimedia Commons), 5축 Aura 레이더 차트, AR 뷰파인더(PC에서는 360° 드래그 지원), 한/일/영 UI를 넣었습니다.
- **문제 해결과 개선:** 무료 티어 API 그라운딩 제한(`429`)은 OpenStreetMap Overpass + Wikipedia 자동 폴백으로 우회했고, Overpass 반경 검색 타임아웃은 바운딩 박스 조회와 미러 전환으로 해결했습니다. 존재하지 않는 장소 추천을 걸러내고, Firestore ID에 `/`가 들어가면 크래시가 나는 문제(`sanitizeFirestoreId` + `ErrorBoundary`)도 수정했습니다.
- **최적화와 기록:** 1.94 MB 번들을 6개 청크(각 500 kB 미만)로 나누고, 3개 언어 README와 전체 트러블슈팅 기록([`DEVLOG.md`](https://github.com/Gimandol/Aura-Map-app-for-nice-place-around-you/blob/main/DEVLOG.md))을 정리했습니다.

---

### 데이터 사이언스 워크샵

#### 📊 [Kikagaku × Doda Campus – 데이터 사이언스 및 다변량 분석 워크샵](https://github.com/Gimandol/kikagaku-dodacampus-ds-workshop)
> 2026년 4~5월 참여한 워크샵 기록입니다. EDA, 가설검정, OLS, PCA, K-Means를 다룬 14개 노트북과 두 건의 케이스 스터디를 담았습니다.

- **Case Study 1 – 호텔 웹 리뷰 분석 (10,000건):** OLS 다중회귀, K-Means(3개 클러스터), 3축 PCA(종합·환경·호스피탈리티)를 함께 살펴보고, **Wi-Fi 설비**와 **숙박 쾌적도**를 최우선으로 둔 4단계 개선안을 제안했습니다.
- **Case Study 2 – 마케팅 전환율 분석 (64,000건):** 오퍼(`Discount 18.3% > BOGO 15.1% > No Offer 10.6%`)와 채널(`Multichannel 17.2% > Web 15.9% > Phone 12.7%`)별 전환율 차이를 비교하고, 추천 유입(`is_referral`)은 통계적으로 유의하지만 효과 크기(`Cramér's V = 0.074`)는 작다는 점을 확인했습니다. One-Hot Encoding으로 OLS `R²`를 `0.023 → 0.034`로 높였고, K-Means 3개 클러스터와 PCA 4개 주성분(누적 설명력 97.0%)을 정리했습니다.
- **사용한 분석 기법:** 단순선형회귀 직접 구현, t-검정, Mann-Whitney U 검정, 카이제곱 검정, `StandardScaler`, `statsmodels.OLS`, 3D `PCA`, `KMeans` ([Portfolio Summary](https://github.com/Gimandol/kikagaku-dodacampus-ds-workshop/blob/main/docs/portfolio_summary.md)).

---

### 사용 기술 및 도구

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white)
![C/C++](https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Wokwi](https://img.shields.io/badge/Wokwi-Circuit%20Sim-4A154B?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![MuJoCo](https://img.shields.io/badge/MuJoCo-3D%20Physics-FF6F00?style=flat-square)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

</details>
