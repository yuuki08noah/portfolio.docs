# Conventions PRD — 개발 컨벤션 및 코드 스타일

## 1. 프로젝트 구조

### 1.1 프론트엔드 (Nuxt 3)
```
frontend/
├─ .nuxt/                 # Nuxt 빌드 출력 (자동 생성, 무시됨)
├─ app/
│  └─ router.options.ts   # 라우터 옵션
├─ assets/                # 정적 에셋 (빌드 시 처리됨)
│  ├─ css/
│  ├─ images/
│  └─ themes/
├─ components/            # Vue 컴포넌트
│  ├─ blog/               # 블로그 관련 컴포넌트
│  │  ├─ ProjectBlogHome.vue
│  │  ├─ ProjectDocsSidebar.vue
│  │  ├─ VelogStatsCard.vue
│  │  └─ ...
│  ├─ cash/               # 재무 관련 컴포넌트
│  │  ├─ ExpenseList.vue
│  │  ├─ ExpenseCategoryManager.vue
│  │  ├─ FixedExpenseList.vue
│  │  └─ ...
│  ├─ portfolio/          # 포트폴리오 관련 컴포넌트
│  │  ├─ ProjectDetail.vue
│  │  ├─ ProjectDocsSidebar.vue
│  │  └─ ...
│  ├─ travel/             # 여행 관련 컴포넌트
│  │  ├─ ItineraryTimeline.vue
│  │  ├─ TimeSlotGrid.vue
│  │  ├─ ActivityCard.vue
│  │  └─ ...
│  ├─ reading/            # 독서 관련 컴포넌트
│  ├─ user/               # 유저 관련 컴포넌트
│  ├─ theme/              # 테마 관련 컴포넌트
│  ├─ common/             # 공통 컴포넌트
│  └─ layout/             # 레이아웃 컴포넌트
├─ composables/           # 재사용 가능한 TypeScript 로직
│  ├─ useAuth.ts
│  ├─ useBlog.ts
│  ├─ useProjectBlog.ts
│  ├─ useVelogIntegration.ts
│  ├─ useCash.ts
│  ├─ useItinerary.ts
│  ├─ useTimeSlot.ts
│  ├─ useTheme.ts
│  └─ ...
├─ config/                # 설정 파일
│  └─ themes/
├─ layouts/               # 레이아웃
│  ├─ default.vue
│  ├─ auth.vue
│  └─ admin.vue
├─ middleware/            # 미들웨어 (라우트 가드)
│  ├─ auth.ts
│  └─ guest.ts
├─ pages/                 # 페이지 (자동 라우팅)
│  ├─ index.vue
│  ├─ auth/
│  ├─ blog/
│  │  └─ projects/
│  │     └─ [slug]/
│  │        └─ [category]/
│  ├─ cash/
│  │  └─ expenses/
│  │     ├─ fixed.vue
│  │     ├─ variable.vue
│  │     └─ categories.vue
│  ├─ portfolio/
│  │  └─ projects/
│  │     └─ [slug]/
│  │        └─ docs/
│  ├─ travel/
│  ├─ reading/
│  └─ user/
├─ plugins/               # 플러그인
├─ public/                # 정적 파일 (빌드 시 처리 안 됨)
│  ├─ favicon.ico
│  └─ robots.txt
├─ stores/                # Pinia 스토어 (선택적)
├─ types/                 # TypeScript 타입 정의
├─ utils/                 # 유틸리티 함수
├─ docs/                  # PRD 문서
├─ .env.example           # 환경 변수 예시
├─ .gitignore
├─ nuxt.config.ts         # Nuxt 설정
├─ package.json
├─ yarn.lock              # Yarn 락 파일
├─ tsconfig.json
└─ README.md
```

### 1.2 백엔드 (Ruby on Rails)
```
backend/
├─ app/
│  ├─ controllers/
│  │  └─ api/
│  │     └─ v1/
│  │        ├─ blog_posts_controller.rb
│  │        ├─ project_docs_controller.rb
│  │        ├─ expenses_controller.rb
│  │        ├─ expense_categories_controller.rb
│  │        ├─ travel_plans_controller.rb
│  │        ├─ velog_controller.rb
│  │        └─ ...
│  ├─ models/
│  │  ├─ blog_post.rb
│  │  ├─ project_document.rb
│  │  ├─ expense.rb
│  │  ├─ expense_category.rb
│  │  ├─ travel_plan.rb
│  │  ├─ itinerary_activity.rb
│  │  └─ ...
│  ├─ services/
│  │  ├─ velog_integration_service.rb
│  │  ├─ stock_price_service.rb
│  │  └─ ...
│  ├─ jobs/
│  │  ├─ velog_sync_job.rb
│  │  └─ ...
│  └─ serializers/
├─ config/
│  ├─ routes.rb
│  ├─ database.yml
│  └─ initializers/
├─ db/
│  ├─ migrate/
│  └─ schema.rb
├─ spec/                  # RSpec 테스트
├─ Gemfile
├─ Gemfile.lock
└─ README.md
```

## 2. 네이밍 규칙

### 2.1 프론트엔드 (JavaScript/TypeScript)
#### 파일 및 폴더
- **파일/폴더**: `kebab-case`
  - 예: `project-card.vue`, `project-list.vue`, `user-profile.ts`
- **컴포넌트 파일**: `PascalCase.vue` (권장)
  - 예: `ProjectCard.vue`, `ProjectList.vue`, `VelogStatsCard.vue`

#### 변수 및 함수
- **변수/함수**: `camelCase`
  - 예: `userName`, `fetchPosts`, `calculateTotal`, `timeSlotDuration`
- **상수**: `UPPER_SNAKE_CASE`
  - 예: `MAX_FILE_SIZE`, `API_BASE_URL`, `DEFAULT_THEME`

#### 클래스 및 컴포넌트
- **클래스/컴포넌트**: `PascalCase`
  - 예: `UserProfile`, `BlogPost`, `ThemeSelector`, `ExpenseCategory`

### 2.2 백엔드 (Ruby)
#### 파일 및 폴더
- **파일**: `snake_case.rb`
  - 예: `blog_post.rb`, `expense_category.rb`, `velog_integration_service.rb`
- **폴더**: `snake_case`
  - 예: `api/v1/`, `expense_categories/`

#### 변수 및 함수
- **변수/메서드**: `snake_case`
  - 예: `user_name`, `fetch_posts`, `calculate_total`, `time_slot_duration`
- **상수**: `SCREAMING_SNAKE_CASE`
  - 예: `MAX_FILE_SIZE`, `API_BASE_URL`, `DEFAULT_THEME`

#### 클래스 및 모델
- **클래스/모델**: `PascalCase`
  - 예: `UserProfile`, `BlogPost`, `ExpenseCategory`, `ItineraryActivity`
- **컨트롤러**: `PascalCase` + `Controller`
  - 예: `BlogPostsController`, `ExpenseCategoriesController`

### 2.3 테마 에셋 네이밍
- **국가 테마 에셋**: `country-<id>-<type>.<ext>`
  - 예: `country-kr-stamp.svg`, `country-jp-hero.jpg`
- **도시 테마 에셋**: `country-<countryId>-city-<cityId>-<type>.<ext>`
  - 예: `country-kr-city-seoul-stamp.svg`, `country-jp-city-tokyo-hero.jpg`
- **테마 설정 키**: 짧은 소문자 ID
  - 예: `kr`, `jp`, `us`, `seoul`, `busan`, `tokyo`

## 3. 코드 스타일

### 3.1 TypeScript
- **TypeScript 사용**: 모든 코드는 TypeScript로 작성
- **타입 명시**: 가능한 한 명시적 타입 지정
- **인터페이스 vs 타입**: 인터페이스 우선 (확장 가능)
- **any 금지**: `unknown` 또는 구체적인 타입 사용

### 3.2 모듈
- **ES Modules**: `import`/`export` 사용
- **전역 스코프 오염 방지**: IIFE나 모듈 스코프 사용
- **단일 책임 원칙**: 하나의 파일은 하나의 역할

### 3.3 함수
- **작은 함수**: 하나의 기능만 수행
- **순수 함수**: 가능한 한 사이드 이펙트 없이
- **명확한 네이밍**: 함수명이 동작을 설명

### 3.4 주석
- **"왜"에 집중**: 코드는 "무엇"과 "어떻게"를 표현, 주석은 "왜"를 설명
- **JSDoc**: 공개 API에는 JSDoc 작성
- **TODO/FIXME**: 필요 시 태그 사용

### 3.5 상수 추출
- **하드코딩 금지**: 테마 토큰, 설정값 등은 상수로 추출
- **설정 파일**: `config/` 폴더에 설정 관리

## 4. Git 커밋 컨벤션

### 4.1 Conventional Commits
- **형식**: `type(scope): subject`
- **타입**:
  - `feat`: 새로운 기능
  - `fix`: 버그 수정
  - `docs`: 문서 수정
  - `style`: 코드 스타일 (포맷팅, 세미콜론 등)
  - `refactor`: 리팩토링
  - `perf`: 성능 개선
  - `test`: 테스트 추가/수정
  - `chore`: 빌드, 설정 변경
  - `ci`: CI 설정 변경

### 4.2 스코프 예시
- **프론트엔드 기능 스코프**:
  - `feat(hero)`: 히어로 섹션
  - `feat(projects)`: 프로젝트/포트폴리오 기능
  - `feat(blog)`: 블로그 기능
  - `feat(project-docs)`: 프로젝트 문서 기능
  - `feat(velog)`: Velog 연동
  - `feat(cash)`: 재무 관리 기능
  - `feat(expenses)`: 지출 관리
  - `feat(travel)`: 여행 기능
  - `feat(itinerary)`: 여행 일정
  - `feat(reading)`: 독서 관련 기능
  - `feat(auth)`: 인증/인가 기능
  - `feat(user)`: 유저 프로필
- **백엔드 기능 스코프**:
  - `feat(api)`: API 엔드포인트
  - `feat(models)`: 모델/마이그레이션
  - `feat(services)`: 서비스 로직
  - `feat(jobs)`: 백그라운드 작업
- **테마 스코프**:
  - `style(theme)`: 일반 테마
  - `style(theme-kr)`: 한국 테마
  - `style(theme-jp)`: 일본 테마
  - `style(modern)`: 모던 디자인 적용
- **문서 스코프**:
  - `docs(prd)`: PRD 문서
  - `docs(readme)`: README

### 4.3 커밋 메시지 예시
```
feat(blog): add project blog folder structure
feat(velog): integrate velog stats sync
feat(expenses): add fixed/variable expense categories
feat(itinerary): implement time-based schedule editor
fix(auth): resolve JWT token refresh issue
docs(prd): update conventions with Rails backend
style(modern): apply glassmorphism design to cards
refactor(api): migrate to Rails REST endpoints
test(models): add RSpec tests for ExpenseCategory
```

## 5. 브랜치 전략

### 5.1 브랜치 모델
- **`main`**: 안정적인 프로덕션 브랜치 (배포 가능)
- **`dev`**: 개발 통합 브랜치
- **`feature/<slug>`**: 기능 개발 브랜치
  - 예: `feature/blog-editor`, `feature/theme-selector`
- **`fix/<slug>`**: 버그 수정 브랜치
  - 예: `fix/auth-token-expiry`, `fix/mobile-layout`
- **`hotfix/<slug>`**: 긴급 수정 브랜치 (main에서 분기)

### 5.2 워크플로우
1. `dev`에서 `feature` 브랜치 생성
2. 작업 완료 후 PR 생성
3. 코드 리뷰 및 테스트
4. `dev`로 머지
5. 주기적으로 `dev` → `main` 머지 (릴리스)

## 6. PR 및 코드 리뷰

### 6.1 PR 체크리스트
- [ ] 빌드 및 테스트 통과
- [ ] 린트 및 포맷 검증 통과
- [ ] 브라우저 수동 테스트 완료
- [ ] 코드 리뷰 완료
- [ ] 네이밍 및 가독성 확인
- [ ] 성능 및 접근성 고려
- [ ] PR 설명이 명확하고 상세함

### 6.2 PR 설명 템플릿
```markdown
## 변경 사항
- 무엇을 변경했는지 요약

## 이유
- 왜 이 변경이 필요한지

## 영향
- 어떤 부분에 영향을 미치는지

## 테스트
- 어떻게 테스트했는지

## 스크린샷 (선택적)
- UI 변경 시 스크린샷 첨부
```

## 7. 이슈 라벨
- `enhancement`: 기능 개선
- `bug`: 버그 수정
- `docs`: 문서 관련
- `performance`: 성능 개선
- `accessibility`: 접근성 개선
- `design`: 디자인 관련
- `refactor`: 리팩토링
- `question`: 질문
- `help wanted`: 도움 요청
- `good first issue`: 초보자 친화적

## 8. CSS/스타일링 가이드

### 8.1 모던 디자인 원칙
- **미니멀리즘**: 깔끔하고 불필요한 요소 제거
- **모던 베이스**: 모든 테마는 현대적 디자인 기반
- **반응형**: 모바일 우선 (Mobile-first)
- **Flexbox/Grid**: 현대적인 레이아웃 기법
- **여백 (Whitespace)**: 충분한 여백으로 가독성 향상

### 8.2 색상
- **모던 컬러 팔레트**: soft, muted tones 선호
- **그레이 스케일**: 적극 활용
- **포인트 컬러**: 절제된 사용
- **대비**: WCAG AA 기준 (4.5:1 이상)

### 8.3 타이포그래피
- **모던 폰트**: 산세리프 우선 (Inter, Poppins, Pretendard, SF Pro)
- **가독성**: 충분한 폰트 크기, 적절한 letter-spacing
- **제목**: 타이트한 line-height, 굵은 weight
- **본문**: line-height 1.6-1.8

### 8.4 이미지
- **여행 모티프**: 지도, 스탬프, 티켓
- **alt 텍스트**: 모든 이미지에 설명 추가 (접근성)
- **최적화**: WebP, AVIF 포맷 사용

### 8.5 테마
- **CSS 변수**: 테마 토큰 정의
  ```css
  :root[data-theme="kr"] {
    --color-primary: #1E3A8A;
    --color-accent: #F59E0B;
  }
  ```
- **도시 오버레이**: `[data-city="<id>"]`로 추가 변수 적용
- **하드코딩 금지**: 컴포넌트에서 색상 직접 사용 금지, 변수 사용

### 8.6 다크 모드
- **토글 지원**: 라이트/다크 모드 전환
- **자동 감지**: `prefers-color-scheme` 존중
- **충분한 대비**: 다크 모드에서도 AA 준수

## 9. 에셋 및 번들링

### 9.1 에셋 최적화
- **파일 크기 최소화**: 압축, 최적화
- **라이선스 확인**: 사용 가능한 에셋만 사용
- **지연 로딩**: 필요할 때만 로드

### 9.2 번들링
- **소스맵**: 개발 환경에서 활성화
- **미니피케이션**: 프로덕션 빌드에서 적용
- **캐싱 전략**: 해시 기반 파일명

## 10. 접근성 (Accessibility)

### 10.1 시맨틱 HTML
- `<header>`, `<nav>`, `<main>`, `<article>`, `<aside>`, `<footer>` 사용

### 10.2 키보드 네비게이션
- 모든 인터랙티브 요소 키보드로 접근 가능
- 탭 순서 논리적

### 10.3 ARIA
- 필요 시 `aria-label`, `aria-describedby` 사용
- 복잡한 컴포넌트에 역할 명시

### 10.4 색상 대비
- WCAG AA (4.5:1) 이상
- 색상만으로 정보 전달 금지

## 11. 성능

### 11.1 프론트엔드
- **코드 스플리팅**: 라우트별 청크
- **지연 로딩**: 이미지, 컴포넌트
- **캐싱**: 적극 활용

### 11.2 백엔드
- **쿼리 최적화**: N+1 문제 방지
- **인덱싱**: 자주 조회되는 필드
- **압축**: Gzip/Brotli

## 12. 보안

### 12.1 코드 보안
- **입력 검증**: 모든 사용자 입력 검증
- **XSS 방지**: 새니타이제이션
- **SQL Injection 방지**: ORM 사용
- **CSRF 보호**: 토큰 사용

### 12.2 민감 정보
- **환경 변수**: `.env` 파일 사용
- **비밀키 보호**: 소스 코드에 노출 금지
- `.gitignore`에 `.env` 추가

## 13. 테스트

### 13.1 프론트엔드 테스트
- **유닛 테스트**: Vitest
- **컴포넌트 테스트**: Vue Test Utils
- **E2E 테스트**: Playwright
- 목표 커버리지: 80% 이상

### 13.2 백엔드 테스트
- **유닛/통합 테스트**: RSpec
- **테스트 데이터**: FactoryBot + Faker
- **시스템 테스트**: Capybara
- **API 테스트**: RSpec Request Specs
- 목표 커버리지: 80% 이상

### 13.3 테스트 작성 원칙
- 주요 기능 테스트 필수
- 엣지 케이스 고려
- 테스트는 독립적이고 재현 가능해야 함
- Given-When-Then 패턴 사용 (RSpec)

## 14. 문서화

### 14.1 코드 문서화
- 복잡한 로직에는 주석
- 공개 API에는 JSDoc
- README에 사용법 명시

### 14.2 PRD 문서
- 기능별 PRD 작성 및 유지보수
- 변경 사항 반영

## 15. 린트 및 포맷

### 15.1 도구
- **ESLint**: 코드 품질
- **Prettier**: 코드 포맷
- **Husky**: Git 훅
- **lint-staged**: 커밋 전 린트

### 15.2 실행
**프론트엔드:**
```bash
yarn lint           # ESLint 실행
yarn format         # Prettier 실행
yarn type-check     # TypeScript 타입 체크
```

**백엔드:**
```bash
bundle exec rubocop              # RuboCop 실행
bundle exec rubocop -a           # 자동 수정
bundle exec rspec                # RSpec 테스트 실행
rails db:migrate                 # 마이그레이션 실행
```

## 16. 향후 개선 사항
- Monorepo 구조 (Turborepo, Nx)
- Storybook (컴포넌트 문서화)
- Visual Regression Testing
- 자동화된 성능 모니터링