# Portfolio PRD — 포트폴리오, 수상, 고용하기

## 1. 개요
포트폴리오 섹션은 사용자의 프로젝트, 수상 경력을 여행 테마("A Journey to Myself")로 표현하고, 채용 담당자가 인터뷰를 예약할 수 있는 "고용하기" 기능을 제공합니다.

## 2. 핵심 기능

### 2.1 프로젝트 (Projects)
- **목적**: 완료한 프로젝트를 포트폴리오로 표현
- **구성 요소**
  - Itinerary (여정): 프로젝트의 주요 기능 목록
  - Souvenirs (기념품): 스크린샷 및 결과물 이미지
  - Route (경로): 사용한 기술 스택
  - Map Pins (지도 핀): 데모/레포지토리 링크
  - **Blog Folder**: 각 프로젝트마다 전용 블로그 폴더
    - 트러블 슈팅 문서 (여러 개)
    - 프로젝트 설명 문서
    - 기술 문서 (여러 개)
    - 개발 일지 (여러 개)
    - Velog 연동 및 통계 표시
- **데이터 모델**
  ```typescript
  interface PortfolioProject {
    id: string
    title: string
    description: string
    itinerary?: string[]
    souvenirs?: string[]
    stack: string[]
    links: {
      demo?: string
      repo?: string
    }
    blogFolder?: string // 블로그 폴더 경로
    date?: string
  }
  ```

#### 2.1.1 프로젝트 블로그 연동
- **목적**: 각 프로젝트의 상세 문서를 블로그 형태로 제공 및 Velog 연동
- **블로그 폴더 구조**
  ```
  /blog/projects/{project-slug}/
    ├── index.md                       (프로젝트 개요)
    ├── troubleshooting/               (트러블 슈팅 - 여러 파일)
    │   ├── 01-state-management.md
    │   ├── 02-api-integration.md
    │   └── 03-performance-issue.md
    ├── technical/                     (기술 문서 - 여러 파일)
    │   ├── architecture.md
    │   └── api-design.md
    ├── devlog/                        (개발 일지 - 여러 파일)
    │   ├── week-01.md
    │   └── week-02.md
    └── references/                    (참고 자료)
  ```
- **접근 방법**
  1. **Description 링크**: 프로젝트 설명에서 블로그로 바로 리다이렉트
  2. **사이드바**: 프로젝트 상세 페이지에서 관련 문서 사이드바 표시 (카테고리별 그룹화)
  3. **탭 UI**: 프로젝트 페이지 내 탭으로 문서 전환
- **UI 요소**
  - 프로젝트 카드에 "Read Docs" / "문서 보기" 버튼
  - 사이드바에 문서 목록 (카테고리별 그룹화: 트러블슈팅, 기술문서, 개발일지)
  - Breadcrumb: Home > Projects > {Project} > {Category} > {Document}
  - 각 문서에 Velog 링크 및 통계 (좋아요, 댓글) 표시
- **Velog 연동**
  - 문서 상단에 "Velog에서 보기" 버튼
  - Velog 통계 카드: 좋아요 수, 댓글 수, 조회수
  - 문서 목록에 Velog 아이콘 및 통계 뱃지
  - 주기적 통계 동기화 (1시간마다)
- **데이터 모델 확장**
  ```typescript
  interface ProjectBlogPost {
    id: string
    projectId: string
    category: 'overview' | 'troubleshooting' | 'technical' | 'devlog' | 'references'
    title: string
    slug: string
    content: string
    order: number
    velogUrl?: string
    velogPostId?: string
    velogStats?: {
      likes: number
      comments: number
      views: number
      lastSyncedAt: string
    }
    createdAt: string
    updatedAt: string
  }
  ```

### 2.2 수상 경력 (Awards)
- **목적**: 받은 상과 성취를 여행 스탬프/배지로 표현
- **구성 요소**
  - 수상명
  - 수여 기관
  - 수상 날짜
  - 설명
  - 배지/스탬프 이미지
- **데이터 모델**
  ```typescript
  interface Award {
    id: string
    title: string
    organization: string
    date: string
    description?: string
    badge?: string
  }
  ```

### 2.2 고용하기 (Hire Me / Book an Interview)
- **목적**: 채용 담당자가 인터뷰를 예약하고 이메일 전송
- **폼 필드**
  - 이름 (필수)
  - 회사명 (선택)
  - 이메일 (필수)
  - 메시지 (선택)
  - 일정 선택 (날짜/시간, 타임존 인식)
- **처리 흐름**
  1. 클라이언트 측 유효성 검사
  2. POST `/api/hire`
  3. 서버에서 SMTP를 통해 `noah8.technologies@proton.me`로 이메일 전송
  4. 성공/실패 피드백 표시
- **데이터 모델**
  ```typescript
  interface HireRequest {
    name: string
    company?: string
    email: string
    message?: string
    scheduleISO: string
  }
  ```

## 3. 페이지 구조
- `/` (Home/Hero): 여행 테마 소개
- `/profile` (Traveler Profile): 개인 정보, 스킬, 가치관
- `/projects` (Projects): 프로젝트 그리드 카드
- `/projects/:slug` (Project Detail): 프로젝트 상세 및 블로그 문서
- `/projects/:slug/docs` (Project Docs Home): 프로젝트 문서 홈 (전체 목록)
- `/projects/:slug/docs/:category` (Category Docs): 카테고리별 문서 목록
  - `/projects/:slug/docs/troubleshooting`: 트러블슈팅 목록
  - `/projects/:slug/docs/technical`: 기술 문서 목록
  - `/projects/:slug/docs/devlog`: 개발 일지 목록
- `/projects/:slug/docs/:category/:docSlug` (Doc Detail): 문서 상세 (Velog 통계 포함)
- `/awards` (Awards): 수상 경력 갤러리
- `/hire` (Book an Interview): 인터뷰 예약 폼

## 4. UI/UX 가이드라인
- **톤**: 도움이 되고 초대하는 여행 가이드; 간결하고 친절
- **시각적 모티프**: 지도, 스탬프, 티켓, 여행 배지
- **레이아웃**: 반응형 플렉스/그리드; 히어로와 타임라인이 잘 확장되도록
- **접근성**: 시맨틱 HTML, 포커스 상태, AA 대비
- **성능**: 지연 로딩, 이미지 최적화 (WebP/AVIF)

## 5. 컴포넌트 목록
- `HeroBanner.vue`: 메인 히어로 섹션
- `ProjectCard.vue`: 프로젝트 카드
- `ProjectDetail.vue`: 프로젝트 상세 페이지
- `ProjectDocsHome.vue`: 프로젝트 문서 홈 (전체 목록)
- `ProjectDocsSidebar.vue`: 프로젝트 문서 사이드바 (카테고리별 그룹화)
- `ProjectDocsViewer.vue`: 프로젝트 문서 뷰어
- `DocCategoryList.vue`: 문서 카테고리 목록
- `DocListItem.vue`: 문서 목록 아이템 (Velog 뱃지 포함)
- `VelogStatsCard.vue`: Velog 통계 카드
- `VelogLinkButton.vue`: Velog 원문 링크 버튼
- `AwardBadge.vue`: 수상 배지
- `InterviewForm.vue`: 고용하기 폼
- `CompassBar.vue`: 외부 링크 (GitHub, LinkedIn)
- `HeaderNav.vue`: 네비게이션

## 6. API 엔드포인트
- `POST /api/hire`: 인터뷰 예약 요청 처리 및 이메일 전송
- `GET /api/projects/:slug`: 프로젝트 상세 조회
- `GET /api/projects/:slug/docs`: 프로젝트 관련 문서 전체 목록
- `GET /api/projects/:slug/docs/:category`: 카테고리별 문서 목록
- `GET /api/projects/:slug/docs/:category/:docSlug`: 특정 문서 내용 조회
- `GET /api/projects/:slug/velog-stats`: 프로젝트의 모든 Velog 통계 조회
- `POST /api/projects/:slug/sync-velog`: 프로젝트의 Velog 통계 동기화

## 7. 환경 변수
- `SMTP_HOST`: SMTP 서버 호스트
- `SMTP_USER`: SMTP 사용자명
- `SMTP_PASS`: SMTP 비밀번호
- `HIRE_TO_EMAIL`: 수신자 이메일 (`noah8.technologies@proton.me`)
- `VELOG_USERNAME`: Velog 사용자명
- `VELOG_API_KEY`: Velog API 키 (있는 경우)
- `VELOG_SYNC_INTERVAL`: Velog 통계 동기화 주기 (기본값: 3600초 / 1시간)

## 8. 성공 지표
- 방문자가 이력서, 포트폴리오, 외부 링크를 2-3 클릭 내에 찾을 수 있음
- "고용하기" 폼 제출 성공률 높음
- 페이지 로드 시간 < 2초 (데스크톱)
- 접근성 WCAG AA 준수

## 9. 향후 개선 사항
- 인터랙티브 여행 지도 또는 애니메이션
- 다국어 지원 (한국어/영어)
- 다크 모드
- 프로젝트 필터링 및 검색 기능
