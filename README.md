# 김한세 | 데이터 분석 · 반도체 SW

**통계로 판단하고, 코드로 구현하고, 공정 지식으로 해석합니다.**

응용통계학과 컴퓨터공학을 전공하고, 지금은 반도체 공정·장비 제어 SW 과정(800시간)을 듣고 있습니다.
반도체 SW와 품질·수율 데이터 분석 직무를 준비하고 있습니다.

[포트폴리오(Notion)](https://app.notion.com/p/2a3796ab4c2d804c8528ce720860ec7d) · [블로그](https://velog.io/@hans33) · [0307hanse@gmail.com](mailto:0307hanse@gmail.com)

## 대표 프로젝트

### [PVD 보조 모니터링 에이전트](https://github.com/Kimhanse0307/pvd-monitoring-agent)
웨이퍼 한 장의 17개 측정점이 고르지 않으면 담당자 검토로 넘기는 AI 에이전트 · 개인 · 2026.12

- 실제 공정 데이터 **5,208장 중 33장(0.63%)** 을 사람 검토 대상으로 선별
- 판정은 통계 규칙(코드), 조사는 에이전트, 결정은 사람이 맡도록 분리하고 테스트 450개로 확인
- `Python` `Streamlit` `pytest` `Claude Code` · [데모 보기](https://pvd-monitoring-agent-gwgd8tvsauqvms4mdhgqi7.streamlit.app)

### [가맹점 경영 위기 조기경보 시스템](https://github.com/Kimhanse0307/work)
요식업 가맹점의 폐업 위험을 예측하고 맞춤 리포트를 만드는 시스템 · 3인 팀, AI 모델링 총괄 · 2025.10 ~ 2025.11

- 가맹점 **4,185곳** 중 폐업이 약 3%인 불균형 데이터에 가중치와 임계값 조정으로 대응
- SHAP으로 뽑은 위험 요인을 Gemini로 가맹점별 리포트로 변환, **교내 학술제 장려상**
- `Python` `CatBoost` `SHAP` `Gemini API`

### [뇌졸중 보행 패턴 분류 (1D-CNN)](https://github.com/Kimhanse0307/Research)
웨어러블 센서 신호로 뇌졸중 환자의 보행 패턴을 분류하는 연구 · 학부연구생 · 2026.03 ~ 2026.06

- 18채널 IMU 시계열 데이터로 **Balanced Accuracy 89.4%**
- 2026 대한의료정보학회 춘계학술대회 포스터 발표
- `Python` `TensorFlow/Keras` `scikit-learn`

### [자산배분 & 효율적 프론티어 챗봇](https://github.com/Kimhanse0307/Frontier-project)
초보 투자자에게 자산 비중을 계산해 설명하는 웹 서비스 · 4인 팀, 백엔드·모델링 · 2025.11 ~ 2025.12

- 자산배분 모델 4종과 효율적 프론티어 계산 구현
- `Python` `Flask` `PyPortfolioOpt` `Next.js`

## 그 외

- [수업 과제 모음](https://github.com/Kimhanse0307/task): 통계·머신러닝·딥러닝 실습 노트북

## 기술

| 분야 | 기술 |
|---|---|
| 언어 | Python, C#, R, SQL |
| 데이터 · 모델링 | Pandas, NumPy, SciPy, scikit-learn, TensorFlow/Keras, CatBoost, SHAP |
| 서비스 · 품질 | Streamlit, Flask, Git, pytest |
| 배우는 중 | C#·.NET 장비 제어, PLC, OpenCV 웨이퍼 결함 검출 |
