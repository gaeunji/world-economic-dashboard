# World Economic Dashboard

국가별 경제 지표를 시각화하는 인터랙티브 대시보드입니다.

## 🚀 시작하기

```bash
# 가상환경 활성화
venv\Scripts\activate  # Windows
source venv/bin/activate  # Linux/Mac

# 대시보드 실행
python app.py
```

브라우저에서 `http://localhost:8050`으로 접속하세요.

## 📊 주요 기능

- **홈 화면**: 대시보드 소개 및 네비게이션
- **대시보드**: 국가별 경제 데이터 시각화
- **국가 비교**: 2-5개 국가 동시 비교 분석

## 📁 프로젝트 구조

```
world-econ-dashboard/
├── app.py                     # 메인 애플리케이션
├── layouts/                   # 페이지 레이아웃
├── components/                # 재사용 컴포넌트
├── data/processed/           # 전처리된 데이터
└── scripts/                  # 데이터 처리 스크립트
```

## 🔧 기술 스택

- **Backend**: Python, Dash
- **Frontend**: HTML, CSS, Bootstrap
- **Data**: Pandas, Plotly
- **Font**: Noto Sans KR (한글 폰트)

## 📈 데이터

- **기간**: 1970년 ~ 2023년
- **국가**: 200+ 개국
- **지표**: GDP, GNI, 인구, 무역 등

## 📝 라이선스

MIT
