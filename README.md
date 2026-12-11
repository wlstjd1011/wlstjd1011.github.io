# 김진성 | 데이터 분석 포트폴리오

성균관대학교 수학과, 소프트웨어학과 복수전공 (2027년 2월 졸업 예정)

## 1. Olist 이커머스 데이터 분석
개인 프로젝트, 2026.09 - 2026.10

Kaggle Olist 브라질 이커머스 데이터(9개 테이블, 주문 약 10만 건)로 리뷰 점수를 가르는 요인 분석

- 만족도를 가르는 요인이 배송 소요 시간보다 예상 도착일 준수임을 검증 (5일 이상 지연 시 1.9~2.3점 하락)
- 예상 도착일 3일 패딩 시 1점 리뷰 773건 감소 추정, 고객 단위 A/B 테스트 설계
- 신뢰구간과 Wilson 구간으로 지속적으로 낮은 평가를 받는 판매자 94곳 판별, 다음 해에도 낮음을 검증
- 사용 기술: SQL(DuckDB), Python(Jupyter), Tableau

[GitHub 저장소](https://github.com/wlstjd1011/Olist-data-analyze) | [Tableau Public 대시보드](https://public.tableau.com/app/profile/.71856239/viz/2_17912008608490/06-A)

## 2. 웹캠 시선 추적 기반 커서 제어 시스템
캡스톤디자인, 4인 팀, 2026.03 - 2026.06

- 웹캠만으로 시선을 추적해 커서를 움직이고 1.2초 응시로 클릭하는 시스템 (최종 A+)
- 담당: 시선 추적부터 커서 제어까지, 거리에 따른 가변 스무딩으로 커서 흔들림 해결
- 사용 기술: Python, MediaPipe, PyQt5

[GitHub 저장소](https://github.com/BIGDannyK/GazeQuest)
