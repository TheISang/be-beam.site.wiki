# Tech Stack

Be Beam 프로젝트의 기술 스택과 아키텍처 문서입니다.

## 🚀 Core Framework & Runtime

### Frontend Framework

- **React 19.1.0** - 최신 React with 함수형 컴포넌트 & Hooks
- **React Router 7.5.3** - 파일 기반 라우팅 & SSR 지원
  - Server-Side Rendering (SSR) 활성화
  - Vercel 최적화 preset (`@vercel/react-router`)
  - Middleware 지원 (`unstable_middleware: true`)

### Build Tools & Development

- **Vite 6.3.3** - 빠른 빌드 도구 & 개발 서버
- **TypeScript 5.8.3** - 정적 타입 검사
  - Strict 모드 활성화
  - 미사용 변수/파라미터 체크
  - 절대 경로 import (`@/*` → `./app/*`)

## 🎨 UI/UX & Styling

### CSS Framework

- **TailwindCSS 4.1.8** - 유틸리티 퍼스트 CSS
  - 다크 모드 지원 (`class` 전략)
  - PostCSS 플러그인 통합
  - Prettier 플러그인으로 클래스 정렬

### UI Component Library

- **Radix UI** - 접근성 보장 컴포넌트
  - Accordion, Alert Dialog, Checkbox
  - Dialog, Dropdown Menu, Label
  - Popover, Radio Group, Scroll Area
  - Select, Tabs 등

### Additional UI Libraries

- **Lucide React 0.522.0** - 아이콘 라이브러리
- **Swiper 11.2.8** - 터치/슬라이드 컴포넌트
- **React Day Picker 9.7.0** - 날짜 선택기
- **React Hot Toast 2.5.2** - 토스트 알림

## 📊 State Management

### Client State

- **Zustand 5.0.5** - 가벼운 상태 관리
  - 인증 상태 (`useAuthStore`)
  - 모달 상태 (`useModalStore`)
  - 폼 상태 (`useCreateMeetingFormStore`)

### Server State

- **TanStack Query 5.80.6** - 서버 상태 관리 & 캐싱
  - React Query DevTools 포함
  - API 호출 최적화 & 캐싱
  - 백그라운드 리페칭

## 🌐 Networking & API

### HTTP Client

- **Axios 1.9.0** - HTTP 클라이언트
  - 자동 토큰 갱신 인터셉터
  - 401 에러 처리
  - 쿠키 기반 인증

### Mock/Testing API

- **MSW 2.10.2** - Mock Service Worker
  - 개발 환경 API 모킹
  - 브라우저 서비스 워커 기반

## 📝 Forms & Validation

### Form Management

- **React Hook Form 7.56.4** - 고성능 폼 라이브러리
- **@hookform/resolvers 5.0.1** - 스키마 검증 통합

### Schema Validation

- **Zod 3.25.46** - TypeScript 우선 스키마 검증

## 🧪 Testing

### Testing Framework

- **Vitest 3.1.4** - Vite 네이티브 테스트 러너
- **@vitest/coverage-v8** - 코드 커버리지
- **jsdom 26.1.0** - DOM 환경 시뮬레이션

### Testing Libraries

- **@testing-library/react 16.3.0** - React 컴포넌트 테스팅
- **@testing-library/jest-dom 6.6.3** - Jest DOM 매처
- **@testing-library/user-event 14.6.1** - 사용자 이벤트 시뮬레이션

## 🔧 Development Tools & Code Quality

### Linting & Formatting

- **ESLint 9.28.0** - JavaScript/TypeScript 린터
  - React 전용 룰 (`eslint-plugin-react`)
  - React Hooks 룰 (`eslint-plugin-react-hooks`)
  - TanStack Query 룰 (`@tanstack/eslint-plugin-query`)
- **Prettier 3.5.3** - 코드 포매터
  - TailwindCSS 클래스 정렬 플러그인

### Git Hooks & Automation

- **Husky 9.1.7** - Git hooks 관리
- **lint-staged 16.1.0** - 스테이징된 파일만 린트/포맷

## 📦 Package Management & Deployment

### Package Manager

- **pnpm 10.12.1** - 빠르고 효율적인 패키지 매니저
  - 의존성 오버라이드 설정
  - 빌드 의존성 무시 설정

### Build & Deployment

- **@vercel/react-router** - Vercel 플랫폼 최적화
- **Docker Compose** - 컨테이너화 지원 (`compose.yml`)

## 🗂️ Architecture Patterns

### Component Structure

- **Atomic Design** 패턴 적용
  - `atoms/`: 기본 UI 컴포넌트
  - `molecules/`: 조합된 컴포넌트
  - `organisms/`: 복잡한 컴포넌트
  - `sections/`: 페이지 섹션
  - `templates/`: 페이지 레이아웃

### Folder Structure

```
app/
├── api/           # API 엔드포인트 (도메인별 분리)
├── components/    # 컴포넌트 (Atomic Design)
├── hooks/         # 커스텀 훅
│   ├── api/       # TanStack Query 훅
│   ├── business/  # 비즈니스 로직 훅
│   ├── forms/     # 폼 처리 훅
│   └── ui/        # UI 상호작용 훅
├── stores/        # Zustand 스토어
├── routes/        # 페이지 라우트
├── schemas/       # Zod 스키마
└── types/         # TypeScript 타입 정의
```

## 🔐 Authentication & Security

### Authentication

- **쿠키 기반 인증** - 서버 세션 관리
- **자동 토큰 갱신** - Axios 인터셉터를 통한 무감각 갱신
- **미들웨어 인증** - React Router 미들웨어로 인증 상태 확인

## 🚀 Performance Optimization

### Code Splitting & Optimization

- **Vite** - 빠른 HMR과 번들링
- **TypeScript Path Mapping** - 절대 경로 import로 번들 크기 최적화
- **TanStack Query** - 서버 상태 캐싱으로 네트워크 요청 최소화

### Development Environment

- **Port 3000** - 개발 서버 기본 포트
- **Hot Reload** - 빠른 개발 피드백
- **TypeScript Check** - 빌드 시 타입 안전성 보장

## 🌍 Internationalization & Accessibility

### Accessibility

- **Radix UI** - WAI-ARIA 호환 컴포넌트
- **Semantic HTML** - 스크린 리더 지원

### Date & Time

- **date-fns 4.1.0** - 날짜 조작 라이브러리

## 🔍 Utility Libraries

### General Utilities

- **Lodash 4.17.21** - 유틸리티 함수 모음
- **clsx 2.1.1** - 조건부 클래스명 유틸리티
- **class-variance-authority 0.7.1** - 컴포넌트 variant 관리
- **tailwind-merge 3.3.1** - TailwindCSS 클래스 병합

### Browser APIs

- **js-cookie 3.0.5** - 쿠키 관리
- **react-daum-postcode 3.2.0** - 다음 우편번호 서비스
- **react-intersection-observer 9.16.0** - Intersection Observer API
