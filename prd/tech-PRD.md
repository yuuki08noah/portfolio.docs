# Tech PRD — 기술 스택 및 아키텍처

## 1. 개요
본 문서는 포트폴리오 프로젝트의 기술 스택, 아키텍처, 개발 환경, 배포 전략을 정의합니다.

## 2. 기술 스택

### 2.1 프론트엔드
- **프레임워크**: Nuxt 3 (Vue 3)
- **언어**: TypeScript
- **빌드 도구**: Vite
- **스타일링**:
  - Tailwind CSS (유틸리티 클래스)
  - CSS Modules (컴포넌트 스타일)
  - SCSS (복잡한 스타일)
- **상태 관리**:
  - Pinia (전역 상태)
  - Composables (로컬 상태)
- **라우팅**: Nuxt Router (파일 기반)
- **UI 라이브러리**:
  - Headless UI (접근성)
  - Heroicons (아이콘)
- **폼 관리**: VeeValidate
- **데이터 페칭**: useFetch, useAsyncData (Nuxt)
- **차트**: Chart.js, Recharts
- **지도**: Leaflet, Mapbox GL
- **마크다운**:
  - Marked (파싱)
  - Shiki / Prism (코드 하이라이팅)
- **날짜**: date-fns, Day.js
- **애니메이션**: GSAP, Framer Motion (선택적)

### 2.2 백엔드
- **프레임워크**: Ruby on Rails 7+
- **언어**: Ruby 3.2+
- **API**: RESTful API
- **인증**:
  - Devise (사용자 인증)
  - JWT (토큰 기반 인증)
  - devise-jwt gem
- **이메일**: ActionMailer, SendGrid
- **파일 업로드**:
  - Active Storage
  - Cloudinary (클라우드 저장소)
- **데이터베이스**:
  - PostgreSQL (프로덕션)
  - SQLite (개발/테스트)
- **ORM**: Active Record
- **캐싱**: Redis, Rails.cache
- **백그라운드 작업**:
  - Sidekiq (비동기 작업)
  - Redis (작업 큐)
- **검색**: Elasticsearch (선택적)
- **API 문서**: RSwag (OpenAPI/Swagger)

### 2.3 외부 서비스
- **파일 스토리지**: AWS S3, Cloudinary
- **CDN**: Cloudflare, AWS CloudFront
- **이메일**: SendGrid, AWS SES, Proton Mail
- **인증**: OAuth (Google, GitHub)
- **주식 API**: Alpha Vantage, Yahoo Finance, IEX Cloud
- **환율 API**: Open Exchange Rates, ExchangeRate-API
- **지도 API**: Mapbox, OpenStreetMap
- **분석**: Google Analytics, Plausible

### 2.4 개발 도구
- **패키지 매니저**:
  - **프론트엔드**: yarn (권장)
  - **백엔드**: Bundler (Ruby gems)
- **린터**:
  - **프론트엔드**: ESLint
  - **백엔드**: RuboCop
- **포맷터**:
  - **프론트엔드**: Prettier
  - **백엔드**: RuboCop (자동 포맷)
- **타입 체크**: TypeScript Compiler (프론트엔드)
- **테스트**:
  - **프론트엔드**:
    - Vitest (유닛 테스트)
    - Playwright (E2E 테스트)
  - **백엔드**:
    - RSpec (유닛/통합 테스트)
    - FactoryBot (테스트 데이터)
    - Faker (가짜 데이터)
    - Capybara (시스템 테스트)
- **Git 훅**: Husky (프론트엔드), Overcommit (백엔드)
- **CI/CD**: GitHub Actions, GitLab CI
- **컨테이너**: Docker, Docker Compose

## 3. 아키텍처

### 3.1 프로젝트 구조

#### 프론트엔드 (Nuxt 3)
```
frontend/
├── .nuxt/                 # Nuxt 빌드 출력 (자동 생성)
├── app/
│   └── router.options.ts  # 라우터 옵션
├── assets/                # 정적 에셋 (처리됨)
│   ├── css/
│   ├── images/
│   └── themes/
├── components/            # Vue 컴포넌트
│   ├── blog/
│   ├── cash/
│   ├── portfolio/
│   ├── travel/
│   ├── reading/
│   ├── user/
│   ├── theme/
│   ├── common/
│   └── layout/
├── composables/           # Composables (재사용 로직)
│   ├── useAuth.ts
│   ├── useBlog.ts
│   ├── useCash.ts
│   ├── useTheme.ts
│   └── ...
├── config/                # 설정 파일
│   └── themes/
├── layouts/               # 레이아웃
│   ├── default.vue
│   ├── auth.vue
│   └── admin.vue
├── middleware/            # 미들웨어 (라우트 가드)
│   ├── auth.ts
│   └── guest.ts
├── pages/                 # 페이지 (자동 라우팅)
│   ├── index.vue
│   ├── auth/
│   ├── blog/
│   ├── cash/
│   ├── portfolio/
│   ├── travel/
│   ├── reading/
│   └── user/
├── plugins/               # 플러그인
│   ├── api.ts
│   └── chart.ts
├── public/                # 정적 파일 (처리 안 됨)
│   ├── favicon.ico
│   └── robots.txt
├── stores/                # Pinia 스토어 (선택적)
│   └── user.ts
├── types/                 # TypeScript 타입
│   ├── auth.ts
│   ├── blog.ts
│   └── ...
├── utils/                 # 유틸리티 함수
│   ├── format.ts
│   └── validate.ts
├── .env.example           # 환경 변수 예시
├── .gitignore
├── nuxt.config.ts         # Nuxt 설정
├── package.json
├── yarn.lock
├── tsconfig.json
└── README.md
```

#### 백엔드 (Ruby on Rails)
```
backend/
├── app/
│   ├── controllers/       # 컨트롤러
│   │   ├── api/
│   │   │   ├── v1/
│   │   │   │   ├── auth_controller.rb
│   │   │   │   ├── blog_posts_controller.rb
│   │   │   │   ├── expenses_controller.rb
│   │   │   │   ├── stocks_controller.rb
│   │   │   │   ├── travel_diaries_controller.rb
│   │   │   │   └── ...
│   │   │   └── base_controller.rb
│   │   └── application_controller.rb
│   ├── models/            # 모델 (Active Record)
│   │   ├── user.rb
│   │   ├── user_profile.rb
│   │   ├── blog_post.rb
│   │   ├── expense.rb
│   │   ├── expense_category.rb
│   │   ├── stock_holding.rb
│   │   ├── travel_diary.rb
│   │   └── ...
│   ├── serializers/       # JSON 직렬화
│   │   ├── user_serializer.rb
│   │   ├── blog_post_serializer.rb
│   │   └── ...
│   ├── services/          # 비즈니스 로직
│   │   ├── auth_service.rb
│   │   ├── velog_integration_service.rb
│   │   ├── stock_price_service.rb
│   │   └── ...
│   ├── jobs/              # 백그라운드 작업 (Sidekiq)
│   │   ├── velog_sync_job.rb
│   │   ├── stock_price_update_job.rb
│   │   └── ...
│   ├── mailers/           # 메일러
│   │   ├── user_mailer.rb
│   │   └── hire_mailer.rb
│   ├── validators/        # 커스텀 검증
│   │   └── ...
│   └── channels/          # Action Cable (WebSocket)
│       └── ...
├── config/                # 설정
│   ├── routes.rb          # 라우트 정의
│   ├── database.yml       # 데이터베이스 설정
│   ├── application.rb
│   ├── environments/
│   │   ├── development.rb
│   │   ├── test.rb
│   │   └── production.rb
│   ├── initializers/
│   │   ├── cors.rb
│   │   ├── devise.rb
│   │   ├── sidekiq.rb
│   │   └── ...
│   └── locales/
├── db/                    # 데이터베이스
│   ├── migrate/           # 마이그레이션
│   ├── seeds.rb           # 시드 데이터
│   └── schema.rb          # 스키마
├── lib/                   # 라이브러리
│   └── tasks/             # Rake 태스크
├── spec/                  # RSpec 테스트
│   ├── models/
│   ├── controllers/
│   ├── services/
│   ├── requests/
│   └── factories/
├── storage/               # Active Storage
├── tmp/
├── vendor/
├── .env.example
├── .gitignore
├── .rubocop.yml           # RuboCop 설정
├── Gemfile
├── Gemfile.lock
├── Rakefile
├── config.ru
└── README.md
```

### 3.2 데이터 흐름
```
User → Vue Component (Frontend)
         ↓
    Composable (API 호출)
         ↓
    Rails API (Backend)
         ↓
    Controller → Service → Model
         ↓
    PostgreSQL Database
         ↓
    External Services (Velog, Stock API, etc.)
```

### 3.3 컴포넌트 아키텍처
- **Atomic Design 패턴**:
  - Atoms: 버튼, 인풋, 아이콘
  - Molecules: 폼 필드, 카드
  - Organisms: 네비게이션, 폼
  - Templates: 페이지 레이아웃
  - Pages: 실제 페이지

### 3.4 상태 관리 전략
- **로컬 상태**: `ref`, `reactive` (컴포넌트 내부)
- **공유 상태**: Composables (`useState`)
- **전역 상태**: Pinia (복잡한 상태)
- **서버 상태**: `useFetch`, `useAsyncData` (캐싱)

## 4. 렌더링 전략

### 4.1 SSR (Server-Side Rendering)
- 초기 로드 성능 향상
- SEO 최적화
- 메타 태그 동적 생성

### 4.2 SSG (Static Site Generation)
- 블로그 글, 포트폴리오 페이지 (정적)
- 빌드 타임 생성
- CDN 배포

### 4.3 CSR (Client-Side Rendering)
- 대시보드, 사용자 설정 (동적)
- 인증 필요 페이지

### 4.4 하이브리드 전략
- 페이지별 렌더링 방식 선택
- `nuxt.config.ts`에서 설정

## 5. API 설계

### 5.1 RESTful 원칙
- **리소스 기반 URL**: `/api/blog/posts`, `/api/cash/stocks`
- **HTTP 메서드**: GET, POST, PUT, DELETE
- **상태 코드**: 200, 201, 400, 401, 404, 500
- **JSON 응답**

### 5.2 API 응답 형식
```typescript
// 성공
{
  success: true,
  data: { ... },
  message?: string
}

// 에러
{
  success: false,
  error: {
    code: 'AUTH001',
    message: '인증 실패',
    details?: { ... }
  }
}

// 페이지네이션
{
  success: true,
  data: [...],
  pagination: {
    page: 1,
    limit: 20,
    total: 100,
    totalPages: 5
  }
}
```

### 5.3 인증
- **JWT**: Access Token (헤더)
- **리프레시 토큰**: HttpOnly 쿠키
- **헤더**: `Authorization: Bearer <token>`

### 5.4 Rate Limiting
- API 엔드포인트별 제한
- IP 기반 또는 사용자 기반
- 429 Too Many Requests

## 6. 데이터베이스 설계

### 6.1 스키마 설계
- **Users**: 사용자 정보
- **UserProfiles**: 프로필 정보
- **BlogPosts**: 블로그 글
- **Categories**: 카테고리
- **Tags**: 태그
- **TravelDiaries**: 여행 일기
- **TravelPlans**: 여행 계획
- **Books**: 독서 목록
- **Transactions**: 재무 거래
- **StockHoldings**: 주식 보유
- **Portfolios**: 포트폴리오 프로젝트
- **Awards**: 수상 경력

### 6.2 인덱싱
- 자주 조회되는 필드 (userId, email, slug)
- 외래 키
- 복합 인덱스 (검색 최적화)

### 6.3 마이그레이션
- Rails Migrations (Active Record)
- 버전 관리 (`db/migrate/`)
- 롤백 가능 (`rails db:rollback`)
- 시드 데이터 (`db/seeds.rb`)
- 스키마 덤프 (`db/schema.rb`)

## 7. 보안

### 7.1 인증 보안
- bcrypt 해싱 (Devise 기본)
- JWT 서명 검증 (devise-jwt)
- HTTPS 전송
- Secure, HttpOnly 쿠키
- CSRF 보호 (Rails 기본)
- Strong Parameters (매스 어사인먼트 방지)

### 7.2 데이터 보안
- 입력 유효성 검증 (Active Record Validations)
- SQL Injection 방지 (Active Record ORM)
- XSS 방지 (Rails 자동 이스케이프)
- CSRF 토큰 (Rails 기본)
- Strong Parameters

### 7.3 API 보안
- Rate limiting
- CORS 설정
- 헤더 보안 (Helmet)

### 7.4 파일 업로드 보안
- 파일 타입 검증
- 파일 크기 제한
- 바이러스 스캔 (선택적)

## 8. 성능 최적화

### 8.1 프론트엔드 최적화
- 코드 스플리팅
- 지연 로딩 (컴포넌트, 이미지)
- 이미지 최적화 (WebP, AVIF)
- CSS 최적화 (Purge, Minify)
- 캐싱 전략

### 8.2 백엔드 최적화
- 데이터베이스 쿼리 최적화
- 인덱싱
- 캐싱 (Redis)
- 압축 (Gzip, Brotli)

### 8.3 성능 지표
- Lighthouse 점수 > 90
- FCP < 1.5s
- LCP < 2.5s
- TTI < 3.5s
- CLS < 0.1

## 9. 테스트 전략

### 9.1 유닛 테스트
- Composables 테스트
- 유틸리티 함수 테스트
- Vitest

### 9.2 컴포넌트 테스트
- Vue Test Utils
- 스냅샷 테스트

### 9.3 E2E 테스트
- Playwright
- 주요 사용자 플로우

### 9.4 API 테스트
- RSpec Request Specs
- 엔드포인트 테스트
- FactoryBot (테스트 데이터)

### 9.5 테스트 커버리지
- 목표: 80% 이상

## 10. 배포

### 10.1 호스팅
- **프론트엔드**: Vercel, Netlify, Cloudflare Pages
- **백엔드**: Heroku, Railway, Render, AWS (EC2), Fly.io
- **데이터베이스**: Heroku Postgres, Railway, Supabase, AWS RDS
- **Redis**: Heroku Redis, Railway, Redis Cloud

### 10.2 CI/CD
- **GitHub Actions**:
  - 린트 및 테스트 (PR)
  - 빌드 및 배포 (main 브랜치)
- **GitLab CI**: 유사한 워크플로우

### 10.3 환경
- **Development**: 로컬 개발
- **Staging**: 테스트 환경
- **Production**: 프로덕션 환경

### 10.4 배포 전략
- **Blue-Green Deployment**
- **Canary Deployment** (선택적)
- **롤백 가능**

## 11. 모니터링 및 로깅

### 11.1 에러 추적
- Sentry
- 에러 로그 수집
- 알림 설정

### 11.2 성능 모니터링
- Google Analytics
- Plausible
- Web Vitals

### 11.3 로깅
- 서버 로그 (Winston, Pino)
- 로그 레벨 (error, warn, info, debug)
- 로그 저장 (파일, 클라우드)

### 11.4 알림
- 에러 발생 시 이메일/Slack 알림
- 서버 다운타임 알림

## 12. 환경 변수

### 12.1 필수 환경 변수
```env
# 데이터베이스
DATABASE_URL=postgresql://user:pass@host:5432/db

# JWT
JWT_SECRET=your-secret-key
JWT_EXPIRES_IN=1h
REFRESH_TOKEN_EXPIRES_IN=7d

# SMTP
SMTP_HOST=smtp.proton.me
SMTP_USER=noah8.technologies@proton.me
SMTP_PASS=your-password
HIRE_TO_EMAIL=noah8.technologies@proton.me

# OAuth
OAUTH_GOOGLE_CLIENT_ID=your-client-id
OAUTH_GOOGLE_CLIENT_SECRET=your-secret
OAUTH_GITHUB_CLIENT_ID=your-client-id
OAUTH_GITHUB_CLIENT_SECRET=your-secret

# 파일 스토리지
AWS_S3_BUCKET=your-bucket
AWS_ACCESS_KEY_ID=your-key
AWS_SECRET_ACCESS_KEY=your-secret
CLOUDINARY_CLOUD_NAME=your-cloud
CLOUDINARY_API_KEY=your-key
CLOUDINARY_API_SECRET=your-secret

# 외부 API
ALPHA_VANTAGE_API_KEY=your-key
EXCHANGE_RATE_API_KEY=your-key
MAPBOX_API_TOKEN=your-token

# 테마
DEFAULT_COUNTRY_THEME=kr
DEFAULT_CITY=seoul

# 기타
NODE_ENV=development
BASE_URL=http://localhost:3000
```

## 13. 브라우저 지원
- **Chrome**: 최신 2개 버전
- **Firefox**: 최신 2개 버전
- **Safari**: 최신 2개 버전
- **Edge**: 최신 2개 버전
- **모바일**: iOS Safari, Chrome (Android)

## 14. 접근성 (a11y)
- WCAG 2.1 AA 준수
- 키보드 네비게이션
- 스크린 리더 지원
- ARIA 레이블
- 색상 대비

## 15. SEO
- 메타 태그 (title, description)
- Open Graph
- Twitter Card
- Schema.org 마크업
- Sitemap.xml
- robots.txt
- 정적 페이지 SSR/SSG

## 16. 향후 개선 사항
- GraphQL API (Apollo Server)
- WebSocket (실시간 기능)
- PWA (오프라인 지원)
- 서비스 워커
- Micro-frontend (모듈 분리)
- 다국어 i18n 완전 지원
- A/B 테스팅 플랫폼
- 머신러닝 통합 (추천 시스템)
- Kubernetes 배포 (스케일링)
