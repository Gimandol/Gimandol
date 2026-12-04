# Hi, I'm Gimandol 👋

**Mechanical Systems Engineering Student @ Doshisha University (同志社大学 機械システム工学科)**
Interested in **Mechatronics, Embedded Control Systems, and Practical Hardware Integration**

---

### About Me / 소개 / 自己紹介
- 🎓 **Education:** B.Eng. in Mechanical Systems Engineering, Doshisha University (도시샤대학 기계시스템공학과 / 同志社大学 機械システム工学科)
- 🔧 **Focus Areas:** Arduino Control Logic, Basic Circuit Design & Hardware Safety, Mechatronics Prototyping
- 🌏 **Languages:** Korean (Native) · Japanese (University / Engineering) · English (Technical)

---

### Featured Project / 대표 프로젝트 / 代表プロジェクト

#### 🕹️ [Arduino Claw Machine – Control & Mechatronics Project](https://github.com/Gimandol/arduino-claw-machine)
> **Role:** Control, Circuit & Firmware Design (4-member university engineering team)

<p align="center">
  <img src="https://raw.githubusercontent.com/Gimandol/arduino-claw-machine/main/simulation/mujoco-crane-sim/demo.gif" alt="Crane Game 3D Concept Verification" width="66%">
</p>

- **Architecture Trade-off (PDCA):** Evolved from a 2-board UART prototype (`Demo-1`) → independent I/O board split → consolidated **single Arduino Uno R3** without axis limit switches to fit real fabrication constraints
- **Control & Firmware:** Implemented non-blocking `millis()` state machine, fixed release-phase scoring logic, added startup sensor arming (`TCRT5000`), and verified pin/logic behavior across 4 Wokwi circuit stages
- **Safety & Documentation:** Identified solenoid continuous-duty heating, flyback protection, and L298N power separation risks; prepared bilingual (KR/JP) hardware BOM and AI-assisted 3D physics visualization for pre-build verification

---

### Side Project / 사이드 프로젝트 / サイドプロジェクト

#### 🗺️ [Aura – Location-Based Space Discovery Web App](https://github.com/Gimandol/Aura-Map-app-for-nice-place-around-you)
> **Scope:** Personal Prototype & Iterative Improvement (Google AI Studio → Antigravity)

- **Concept:** Built a map-based web app (React, TypeScript, Leaflet, Firebase, Gemini API) for discovering cafés, architecture, galleries, and parks nearby
- **Debugging & Practical Fixes:** Worked around Free Tier API grounding limits (`429`) with an OpenStreetMap Overpass + Wikipedia fallback, fixed Overpass radial timeouts using bounding-box queries, and resolved a Firestore path crash caused by `/` in place names
- **Usability Iteration:** Improved map legibility and category distinction, added representative place thumbnails, and recorded troubleshooting steps in `DEVLOG.md`

---

### Data Science Workshop / 데이터 분석 워크샵 / データサイエンスワークショップ

#### 📊 [Kikagaku × Doda Campus – Data Science & Customer Conversion Analysis](https://github.com/Gimandol/kikagaku-dodacampus-ds-workshop)
> **Scope:** Data Science Workshop & Final DX Assignment (Apr–May 2026 · 64,000-row marketing dataset)

- **Curriculum & Practice:** Completed 14 notebooks covering Python linear regression, EDA, hypothesis testing (t-test, chi-squared), multiple regression (OLS), PCA, and K-Means clustering across hotel review and marketing datasets
- **Final Conversion Analysis:** Evaluated offer (`Discount 18.3% > BOGO 15.1% > No Offer 10.6%`), channel (`Multichannel 17.2% > Web 15.9% > Phone 12.7%`), and regional effects; checked effect size (`Cramér's V = 0.074`) to avoid over-interpreting large-N p-values
- **Segmentation & Modeling:** Improved OLS `R²` (`0.023 → 0.034`) via One-Hot Encoding, segmented customers into 3 K-Means clusters, and interpreted 4 principal components (97.0% cumulative variance) into actionable retention insights ([Portfolio Summary](https://github.com/Gimandol/kikagaku-dodacampus-ds-workshop/blob/main/docs/portfolio_summary.md))

---

### Tools & Stack / 사용 기술 / 使用ツール

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white)
![C/C++](https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Wokwi](https://img.shields.io/badge/Wokwi-Circuit%20Sim-4A154B?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
