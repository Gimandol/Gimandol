# Hi, I'm Hansol Kim 👋

> 同志社大学 機械システム工学科 | メカトロニクス・組込み制御・実践的ハードウェア統合  
> Mechanical Systems Engineering Student @ Doshisha University | Mechatronics, Embedded Control & Practical Hardware Integration

---

<details open>
<summary><strong>🇯🇵 日本語 (Default)</strong></summary>

### 自己紹介
- 🎓 **学歴:** 同志社大学 理工学部 機械システム工学科（Doshisha University, B.Eng. in Mechanical Systems Engineering）
- 🔧 **関心分野:** Arduino 制御ロジック、基礎回路設計・ハードウェア安全性、メカトロニクス試作、データ分析・AI 活用プロトタイピング
- 🌏 **言語:** 韓国語（ネイティブ） · 日本語（大学・工学専門） · 英語（技術読解・記述）

---

### 代表プロジェクト

#### 🕹️ [Arduino Claw Machine – 制御・メカトロニクス製作プロジェクト](https://github.com/Gimandol/arduino-claw-machine)
> **担当:** 制御・回路・ファームウェア・シミュレーション設計（4名チーム）

<p align="center">
  <img src="https://raw.githubusercontent.com/Gimandol/arduino-claw-machine/main/simulation/mujoco-crane-sim/demo.gif" alt="Crane Game 3D Concept Verification" width="66%">
</p>

- **アーキテクチャのトレードオフ (PDCA):** 2ボード UART 連携試作（`Demo-1`）→ I/O 分離構成を経て、実機製作のピン制約と信頼性要件に合わせるため **単一 Arduino Uno R3** 構成へ統合（各軸リミットスイッチおよび個別機械ストッパ非実装）
- **制御・ファームウェア:** 非同期 `millis()` 状態機械を実装し、リリース時の得点判定抜けを修正、起動時センサ誤検出防止（`TCRT5000` アーミング）を追加。4段階の Wokwi 回路シミュレーションでピン配置・動作ロジックを事前検証
- **安全性・ドキュメント:** ソレノイド連続通電時の発熱、フライバック保護、L298N 電源分離のリスクを整理。日韓バイリンガル（KR/JP）BOM、大学支給アルミ材・締結部品仕様シート、MuJoCo / Blender 3D 物理シミュレーションを整備

---

### サイドプロジェクト

#### 🗺️ [Aura – 周辺空間キュレーション Web アプリ](https://github.com/Gimandol/Aura-Map-app-for-nice-place-around-you)
> **開発アプローチ:** AI 支援プロトタイピング（Google AI Studio → Antigravity）＋ 主導的なデバッグ・ブラウザ E2E 検証

<p align="center">
  <img src="https://raw.githubusercontent.com/Gimandol/Aura-Map-app-for-nice-place-around-you/main/docs/screenshots/map-view.png" alt="Aura Main Map and Category Filter View" width="38%" />
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/Gimandol/Aura-Map-app-for-nice-place-around-you/main/docs/screenshots/place-detail.png" alt="Aura Place Detail Sheet and Aura Radar Chart" width="38%" />
</p>

- **コンセプトと主な機能:** React 19、TypeScript、Leaflet、Firebase、Gemini Interactions API を用いた地図ベースの空間キュレーション Web アプリ。10カテゴリー別カラーマーカー、実写画像自動マッチング（OSM / Wikidata / Wikipedia / Wikimedia Commons）、5軸 Aura レーダーチャート、AR ビューファインダー（360° ドラッグフォールバック対応）、日/英/韓 UI を実装
- **デバッグと実践的改善:** 無料ティア API のグラウンディング制限（`429`）を OpenStreetMap Overpass + Wikipedia フォールバックで自動回避し、Overpass 半径検索のタイムアウトをバウンディングボックス検索＋ミラーフォールバックで解決。AI の架空スポット生成を遮断し、Firestore の `/` パス起因クラッシュ（`sanitizeFirestoreId` + `ErrorBoundary`）を修正
- **最適化・ドキュメント:** 1.94 MB のバンドルを 6 チャンク（各 500 kB 未満）に分割し、3言語（JP/EN/KR）README と全開発・修正履歴（[`DEVLOG.md`](https://github.com/Gimandol/Aura-Map-app-for-nice-place-around-you/blob/main/DEVLOG.md)）を整備

---

### データサイエンスワークショップ

#### 📊 [Kikagaku × Doda Campus – データサイエンス＆多変量解析ワークショップ](https://github.com/Gimandol/kikagaku-dodacampus-ds-workshop)
> **概要:** データサイエンスワークショップおよび 2つのケーススタディ（2026年4月〜5月 · EDA、仮説検定、OLS、PCA、K-Means を網羅した 14本のノートブック）

- **Case Study 1 – ホテル Web レビュー分析（10,000件）:** OLS 重回帰、K-Means（3クラスタ）、3軸 PCA（総合・環境・ホスピタリティ）を組み合わせ、**Wi-Fi 設備** と **滞在時の快適さ** を最優先とする 4段階の満足度改善ロードマップを提案
- **Case Study 2 – マーケティング転換率分析（64,000件）:** オファー別（`Discount 18.3% > BOGO 15.1% > No Offer 10.6%`）およびチャネル別（`Multichannel 17.2% > Web 15.9% > Phone 12.7%`）効果を `Cramér's V = 0.074` で検証。One-Hot Encoding による OLS `R²` 改善（`0.023 → 0.034`）、3クラスタ分割（K-Means）、4主成分（累積寄与率 97.0%）の解釈を実施
- **統計・分析ツールキット:** 単回帰分析のスクラッチ実装、t検定、Mann-Whitney U 検定、カイ二乗検定、`StandardScaler`、`statsmodels.OLS`、`PCA`（3D）、`KMeans` を実践（[Portfolio Summary](https://github.com/Gimandol/kikagaku-dodacampus-ds-workshop/blob/main/docs/portfolio_summary.md)）

---

### 使用ツール・技術スタック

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
- 🎓 **Education:** B.Eng. in Mechanical Systems Engineering, Doshisha University (同志社大学 機械システム工学科)
- 🔧 **Focus Areas:** Arduino Control Logic, Basic Circuit Design & Hardware Safety, Mechatronics Prototyping, Data Analysis & AI-Assisted Prototyping
- 🌏 **Languages:** Korean (Native) · Japanese (University / Engineering) · English (Technical)

---

### Featured Project

#### 🕹️ [Arduino Claw Machine – Control & Mechatronics Project](https://github.com/Gimandol/arduino-claw-machine)
> **Role:** Control, Circuit, Firmware & Simulation Design (4-member university engineering team)

<p align="center">
  <img src="https://raw.githubusercontent.com/Gimandol/arduino-claw-machine/main/simulation/mujoco-crane-sim/demo.gif" alt="Crane Game 3D Concept Verification" width="66%">
</p>

- **Architecture Trade-off (PDCA):** Evolved from a 2-board UART prototype (`Demo-1`) → independent I/O board split → consolidated **single Arduino Uno R3** without axis limit switches or separate X/Y mechanical stoppers to fit real fabrication constraints
- **Control & Firmware:** Implemented non-blocking `millis()` state machine, fixed release-phase scoring logic, added startup sensor arming (`TCRT5000`), and verified pin/logic behavior across 4 Wokwi circuit stages
- **Safety & Documentation:** Identified solenoid continuous-duty heating, flyback protection, and L298N power separation risks; prepared bilingual (KR/JP) hardware BOM, university aluminum/fastener specification sheets, and MuJoCo / Blender 3D physics visualization for pre-build verification

---

### Side Project

#### 🗺️ [Aura – Location-Based Space Discovery Web App](https://github.com/Gimandol/Aura-Map-app-for-nice-place-around-you)
> **Approach:** AI-Assisted Prototyping (Google AI Studio → Antigravity) with Human-Led Debugging & Browser E2E Verification

<p align="center">
  <img src="https://raw.githubusercontent.com/Gimandol/Aura-Map-app-for-nice-place-around-you/main/docs/screenshots/map-view.png" alt="Aura Main Map and Category Filter View" width="38%" />
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/Gimandol/Aura-Map-app-for-nice-place-around-you/main/docs/screenshots/place-detail.png" alt="Aura Place Detail Sheet and Aura Radar Chart" width="38%" />
</p>

- **Concept & Features:** Built a map-based curation web app (React 19, TypeScript, Leaflet, Firebase, Gemini Interactions API) with 10 color-coded categories, real-photo matching (OSM / Wikidata / Wikipedia / Wikimedia Commons), 5-axis Aura radar charts, AR viewfinder (360° drag fallback), and JP/EN/KR UI
- **Debugging & Practical Fixes:** Handled Free Tier API grounding limits (`429`) via an automatic OpenStreetMap Overpass + Wikipedia fallback, resolved Overpass radial timeouts with bounding-box queries (+ mirror fallback), blocked AI place hallucinations, and fixed a Firestore `/` path crash (`sanitizeFirestoreId` + `ErrorBoundary`)
- **Performance & Documentation:** Split a 1.94 MB bundle into 6 chunks (<500 kB each), structured trilingual (JP/EN/KR) README documentation, and logged full troubleshooting iterations in [`DEVLOG.md`](https://github.com/Gimandol/Aura-Map-app-for-nice-place-around-you/blob/main/DEVLOG.md)

---

### Data Science Workshop

#### 📊 [Kikagaku × Doda Campus – Data Science & Multivariate Analysis Workshop](https://github.com/Gimandol/kikagaku-dodacampus-ds-workshop)
> **Scope:** Data Science Workshop & Two Case Studies (Apr–May 2026 · 14 notebooks covering EDA, Hypothesis Testing, OLS, PCA & K-Means)

- **Case Study 1 – Hotel Web Reviews (10,000 rows):** Combined OLS, K-Means (3 clusters), and 3-axis PCA (Overall / Environment / Hospitality) to propose a 4-tier satisfaction improvement roadmap prioritizing **Wi-Fi** and **Stay Comfort**
- **Case Study 2 – Marketing Conversion (64,000 rows):** Evaluated offer (`Discount 18.3% > BOGO 15.1% > No Offer 10.6%`) and channel (`Multichannel 17.2% > Web 15.9% > Phone 12.7%`) effects with `Cramér's V = 0.074` effect-size checks; improved OLS `R²` (`0.023 → 0.034`) via One-Hot Encoding, segmented 3 K-Means clusters, and interpreted 4 PCA components (97.0% variance)
- **Statistical Toolkit:** Implemented linear regression from scratch, t-tests, Mann-Whitney U, chi-squared tests, `StandardScaler`, `statsmodels.OLS`, `PCA` (3D), and `KMeans` ([Portfolio Summary](https://github.com/Gimandol/kikagaku-dodacampus-ds-workshop/blob/main/docs/portfolio_summary.md))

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
- 🎓 **학력:** 도시샤대학 이공학부 기계시스템공학과 (Doshisha University, B.Eng. in Mechanical Systems Engineering)
- 🔧 **관심 분야:** Arduino 제어 로직, 기초 회로 설계 및 하드웨어 안전성, 메카트로닉스 프로토타이핑, 데이터 분석 및 AI 협업 프로토타이핑
- 🌏 **언어:** 한국어 (원어민) · 일본어 (대학·공학 전공) · 영어 (기술 문서 독해·작성)

---

### 대표 프로젝트

#### 🕹️ [Arduino Claw Machine – 제어 및 메카트로닉스 프로젝트](https://github.com/Gimandol/arduino-claw-machine)
> **담당:** 제어·회로·펌웨어·시뮬레이션 설계 (4인 대학 공학 팀 프로젝트)

<p align="center">
  <img src="https://raw.githubusercontent.com/Gimandol/arduino-claw-machine/main/simulation/mujoco-crane-sim/demo.gif" alt="Crane Game 3D Concept Verification" width="66%">
</p>

- **아키텍처 트레이드오프 (PDCA):** 2보드 UART 연동 프로토타입(`Demo-1`) → 독립 I/O 보드 분리 구성을 거쳐, 실제 제작 환경의 핀 제약과 신뢰성 요구에 맞춰 각 축 리미트 스위치 및 별도 기계적 스토퍼를 제거한 **단일 Arduino Uno R3** 구조로 통합
- **제어 및 펌웨어:** 논블로킹 `millis()` 상태 머신 구현, 릴리스 구간 득점 누락 수정, 기동 시 센서 오감지 방지(`TCRT5000` 아밍) 추가, 4단계 Wokwi 회로 시뮬레이션으로 핀 배치 및 로직 사전 검증
- **안전성 및 문서화:** 솔레노이드 연속 통전 발열, 플라이백 보호, L298N 전원 분리 리스크 식별 및 해결 방향 정리; 한/일(KR/JP) BOM, 대학 지급 알루미늄·체결 부품 규격 시트, MuJoCo / Blender 3D 물리 시뮬레이션 구축

---

### 사이드 프로젝트

#### 🗺️ [Aura – 위치 기반 감성 공간 큐레이션 웹 앱](https://github.com/Gimandol/Aura-Map-app-for-nice-place-around-you)
> **개발 방식:** AI 협업 프로토타이핑 (Google AI Studio → Antigravity) + 주도적 디버깅 및 브라우저 E2E 검증

<p align="center">
  <img src="https://raw.githubusercontent.com/Gimandol/Aura-Map-app-for-nice-place-around-you/main/docs/screenshots/map-view.png" alt="Aura Main Map and Category Filter View" width="38%" />
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/Gimandol/Aura-Map-app-for-nice-place-around-you/main/docs/screenshots/place-detail.png" alt="Aura Place Detail Sheet and Aura Radar Chart" width="38%" />
</p>

- **콘셉트 및 주요 기능:** React 19, TypeScript, Leaflet, Firebase, Gemini Interactions API 기반의 지도 큐레이션 웹 앱. 10개 카테고리별 컬러 마커, 실사 이미지 자동 매칭(OSM / Wikidata / Wikipedia / Wikimedia Commons), 5축 Aura 레이더 차트, AR 뷰파인더(360° 드래그 폴백 지원), 일/영/한 UI 구현
- **디버깅 및 실전 개선:** 무료 티어 API 그라운딩 제한(`429`)을 OpenStreetMap Overpass + Wikipedia 폴백으로 자동 전환해 해결하고, Overpass 반경 검색 타임아웃을 바운딩 박스 조회(+ 미러 폴백)로 개선. AI 허구 장소 생성 차단 및 Firestore `/` 경로 크래시(`sanitizeFirestoreId` + `ErrorBoundary`) 수정
- **최적화 및 문서화:** 1.94 MB 번들을 6개 청크(각 500 kB 미만)로 분할하고, 3개 언어(JP/EN/KR) README 구조화 및 전체 트러블슈팅 이력([`DEVLOG.md`](https://github.com/Gimandol/Aura-Map-app-for-nice-place-around-you/blob/main/DEVLOG.md)) 기록

---

### 데이터 사이언스 워크샵

#### 📊 [Kikagaku × Doda Campus – 데이터 사이언스 및 다변량 해석 워크샵](https://github.com/Gimandol/kikagaku-dodacampus-ds-workshop)
> **범위:** 데이터 사이언스 워크샵 및 2건의 케이스 스터디 (2026년 4–5월 · EDA, 가설검정, OLS, PCA, K-Means를 다룬 14개 노트북)

- **Case Study 1 – 호텔 웹 리뷰 분석 (10,000건):** OLS 다중회귀, K-Means(3개 클러스터), 3축 PCA(종합·환경·호스피탈리티)를 결합해 **Wi-Fi 설비**와 **체류 쾌적성**을 최우선으로 하는 4단계 고객 만족도 개선 로드맵 제안
- **Case Study 2 – 마케팅 전환율 분석 (64,000건):** 오퍼(`Discount 18.3% > BOGO 15.1% > No Offer 10.6%`) 및 채널(`Multichannel 17.2% > Web 15.9% > Phone 12.7%`) 효과를 `Cramér's V = 0.074`로 검증. One-Hot Encoding을 통한 OLS `R²` 개선(`0.023 → 0.034`), 3개 K-Means 클러스터 세분화, 4개 주성분(누적 설명력 97.0%) 해석 수행
- **통계·분석 툴킷:** 선형회귀 스크래치 구현, t-검정, Mann-Whitney U 검정, 카이제곱 검정, `StandardScaler`, `statsmodels.OLS`, `PCA`(3D), `KMeans` 활용 ([Portfolio Summary](https://github.com/Gimandol/kikagaku-dodacampus-ds-workshop/blob/main/docs/portfolio_summary.md))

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
