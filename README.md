# Moaplay - 행사 정보 커뮤니티 플랫폼

![로고](images/logo.png)

Moaplay는 대한민국의 다양한 행사 정보를 한 곳에서 확인하고 관리할 수 있는 커뮤니티 플랫폼입니다. FullCalendar 기반의 직관적인 달력 인터페이스와 강력한 검색 기능을 통해 원하는 행사를 쉽게 찾을 수 있습니다.

## 🌟 주요 기능

- **📅 달력 기반 일정 관리**: FullCalendar를 활용한 직관적인 행사 및 개인 일정 관리
- **🔍 통합 검색 시스템**: 행사명, 해시태그, 지역별 다중 검색 지원
- **⭐ 리뷰 및 평점 시스템**: 신뢰할 수 있는 행사 후기 및 평점 제공
- **❤️ 찜하기 및 개인화**: 관심 행사 저장 및 선호 태그 기반 맞춤 추천
- **👥 사용자 인증**: 세션/쿠키 기반 로그인 지원
- **🏢 주최자 인증**: 공식 행사 주최자 인증 시스템
- **🛡️ 관리자 기능**: 행사 승인, 사용자 관리, 통계 대시보드
- **🕷️ 행사 크롤러**: VISITKOREA 등 외부 소스에서 행사 정보 수집
- **🔔 실시간 알림**: SSE 기반 알림 스트림 및 Google Calendar 연동

## 🏗️ 기술 스택

### Dependencies Update
2026.06.12 기준 전체 의존성을 최신 안정 버전으로 업데이트했습니다.
- Frontend: React 19.2.7, Vite 8 (Rolldown 기반), TypeScript 6.0, ESLint 10 등
- Backend: Flask 3.1.3, SQLAlchemy 2.0.50, pytest 9 등

(이전 업데이트: 2025.12.09 React RSC 역직렬화 취약점(CVE-2025-55182) 대응을 위한 react / react-dom 19.2.1 상향)

### Frontend
- **React 19** + **TypeScript** + **Vite 8**
- **styled-components** (CSS-in-JS)
- **FullCalendar** (달력 라이브러리)
- **Axios** (HTTP 클라이언트)
- **react-hook-form** + **yup** (폼/유효성 검사)

### Backend
- **Flask 3** + **Python 3**
- **SQLAlchemy 2** (ORM, Flask-SQLAlchemy)
- **SQLite** (개발용 기본 DB — `backend/app/instance/`에 생성)
- **Flask-Login** (세션/쿠키 기반 인증)
- **Google Calendar API** (OAuth 연동)

### DevOps & Tools (도입 예정)
- **Docker** + **Docker Compose** (컨테이너)
- **Nginx** (리버스 프록시)
- **GitHub Actions** (CI/CD)
- **MySQL 8+** (운영 데이터베이스 전환)

## 🚀 빠른 시작

### 필수 요구사항
- Node.js 20.19 이상 (Vite 8 요구사항)
- Python 3.10 이상

### 1. 저장소 클론
```bash
git clone https://github.com/mui0227/moaplay.git
cd moaplay
```

### 2. 환경 변수 설정
```bash
# 예시 파일을 복사한 뒤 값을 채워주세요 (Google OAuth 키 등)
cp backend/.env.example backend/.env
cp frontend/moaplay-typescript/.env.example frontend/moaplay-typescript/.env
```

| 위치 | 변수 | 설명 |
|------|------|------|
| backend/.env | `SECRET_KEY` | Flask 세션 서명 키 (운영 환경에서는 필수 변경) |
| backend/.env | `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` / `GOOGLE_REDIRECT_URI` | Google OAuth · Calendar 연동 |
| backend/.env | `UPLOAD_FOLDER` / `SERVER_URL` | 이미지 업로드 경로/URL (선택) |
| frontend/.env | `VITE_API_BASE_URL` | 백엔드 API 베이스 URL (`/api` 포함) |

⚠️ `.env` 파일은 절대 커밋하지 마세요. (`.gitignore`에 등록되어 있습니다)

### 3. 백엔드 실행
```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt

# DB 초기화 + 샘플 데이터 생성
python create_db.py

# 서버 실행 (http://localhost:5000)
python run.py
```

### 4. 프론트엔드 실행 (별도 터미널)
```bash
cd frontend/moaplay-typescript
npm install
npm run dev
```

### 5. 접속
- **프론트엔드**: http://localhost:5173
- **백엔드 API**: http://localhost:5000/api

개발 서버는 `/api` 요청을 백엔드(5000번 포트)로 프록시합니다 (`vite.config.ts` 참고).

## 🧪 테스트 & 검사

### 백엔드 테스트
```bash
cd backend
pytest test/
```

### 프론트엔드 검사
```bash
cd frontend/moaplay-typescript
npm run lint   # ESLint 검사
npm run build  # 타입 체크(tsc) + 프로덕션 빌드
```

## 🏗️ 프로젝트 구조

```
moaplay/
├── frontend/
│   └── moaplay-typescript/   # React + TypeScript 프론트엔드
│       └── src/
│           ├── assets/       # 에셋 파일
│           ├── components/   # 재사용 가능 컴포넌트
│           ├── contexts/     # 인증/알림 컨텍스트
│           ├── hooks/        # 커스텀 훅
│           ├── pages/        # 페이지 컴포넌트
│           ├── services/     # API 서비스
│           ├── styles/       # styled-components
│           └── types/        # TypeScript 타입
├── backend/                  # Flask 백엔드
│   ├── app/
│   │   ├── routes/           # API 라우트 (블루프린트, /api prefix)
│   │   ├── models/           # SQLAlchemy 데이터 모델
│   │   ├── services/         # 비즈니스 서비스 (Google Calendar 등)
│   │   └── instance/         # 인스턴스 DB (자동 생성)
│   ├── test/                 # pytest 테스트
│   ├── uploads/              # 이미지 업로드 저장 디렉터리
│   ├── create_db.py          # DB 초기화 스크립트
│   └── run.py                # 서버 실행 엔트리포인트
└── images/                   # README 등 문서용 이미지
```

## 🔧 개발 워크플로우

1. **이슈 생성**: GitHub Issues에서 작업 내용 정의
2. **브랜치 생성**: `feature/기능명` 또는 `fix/버그명` 형식
3. **개발**: 로컬 환경에서 개발 및 테스트
4. **커밋**: Conventional Commits 규칙 준수
5. **Pull Request**: 코드 리뷰 통과 후 병합

## 🤝 기여하기
1. 이 저장소를 Fork합니다
2. 새로운 기능 브랜치를 생성합니다 (`git checkout -b feature/amazing-feature`)
3. 변경사항을 커밋합니다 (`git commit -m 'feat: Add amazing feature'`)
4. 브랜치에 Push합니다 (`git push origin feature/amazing-feature`)
5. Pull Request를 생성합니다

### 개발 가이드라인
- 코드 스타일: ESLint (Frontend), Black + Flake8 (Backend)
- 테스트: 새로운 기능에 대한 테스트 작성 필수
- 문서: 주요 변경사항에 대한 문서 업데이트
- 리뷰: 모든 PR은 최소 1명의 리뷰어 승인 필요

## 📄 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다.

## 🙏 감사의 말

이 프로젝트는 다음 오픈소스 프로젝트들의 도움을 받았습니다:

- [React](https://react.dev/)
- [Flask](https://flask.palletsprojects.com/)
- [FullCalendar](https://fullcalendar.io/)
- [styled-components](https://styled-components.com/)

---
