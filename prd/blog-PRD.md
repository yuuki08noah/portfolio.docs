# Blog PRD — 블로그

## 1. 개요
블로그 섹션은 사용자가 글을 작성하고 공유할 수 있는 개인 블로그 기능을 제공하며, 여행, 개발, 독서 등 다양한 주제의 콘텐츠를 관리합니다.

## 2. 핵심 기능

### 2.0 프로젝트 블로그 (Project-Linked Blog)
- **목적**: 각 프로젝트에 연동된 전용 블로그 폴더 제공 및 Velog 연동
- **특징**
  - 프로젝트마다 독립적인 블로그 폴더
  - 트러블슈팅은 여러 개의 개별 파일로 관리
  - 기술문서, 개발일지 등 구조화된 문서 관리
  - 프로젝트 페이지에서 직접 접근 가능
  - Velog 글과 연동하여 좋아요/댓글 수 표시
- **폴더 구조**
  ```
  /blog/projects/{project-slug}/
    ├── index.md                       (프로젝트 개요)
    ├── troubleshooting/               (트러블 슈팅 폴더)
    │   ├── 01-state-management.md
    │   ├── 02-api-integration.md
    │   ├── 03-performance-issue.md
    │   └── ...
    ├── technical/                     (기술 문서 폴더)
    │   ├── architecture.md
    │   ├── api-design.md
    │   └── ...
    ├── devlog/                        (개발 일지 폴더)
    │   ├── week-01.md
    │   ├── week-02.md
    │   └── ...
    └── references/                    (참고 자료)
        └── ...
  ```
- **연동 방식**
  1. **프로젝트 Description**: "자세히 보기" 버튼으로 블로그 리다이렉트
  2. **사이드바**: 프로젝트 상세 페이지에 문서 목록 사이드바
  3. **탭 UI**: 프로젝트 내부에서 탭으로 문서 전환
- **UI 요소**
  - 프로젝트 카드: "Read Docs" 버튼
  - 프로젝트 상세: 좌측 사이드바에 문서 네비게이션 (폴더별 그룹화)
  - Breadcrumb: Portfolio > Projects > {Project} > {Category} > {Document}
  - 각 문서마다 Velog 링크 및 통계 표시
- **데이터 모델**
  ```typescript
  interface ProjectBlog {
    projectId: string
    projectSlug: string
    documents: ProjectDocument[]
    velogIntegration?: VelogIntegration
  }

  interface ProjectDocument {
    id: string
    projectId: string
    category: 'overview' | 'troubleshooting' | 'technical' | 'devlog' | 'references'
    title: string
    slug: string
    content: string
    order: number
    isPublished: boolean
    velogUrl?: string
    velogPostId?: string
    createdAt: string
    updatedAt: string
  }

  interface VelogIntegration {
    username: string
    posts: VelogPost[]
  }

  interface VelogPost {
    documentId: string
    velogPostId: string
    velogUrl: string
    title: string
    likes: number
    comments: number
    views?: number
    lastSyncedAt: string
  }
  ```

#### 2.0.1 Velog 연동 기능
- **목적**: 프로젝트 블로그 글을 Velog에도 게시하고 통계 동기화
- **기능**
  - 문서 작성 시 Velog 자동 게시 옵션
  - Velog 글의 좋아요 수, 댓글 수 실시간 표시
  - Velog 원문 링크 제공
  - 주기적 통계 동기화 (크론 작업)
- **동기화 항목**
  - 좋아요 수 (likes)
  - 댓글 수 (comments)
  - 조회수 (views, 가능한 경우)
  - 마지막 동기화 시간
- **UI 표시**
  - 문서 목록: Velog 아이콘 + 좋아요/댓글 수 뱃지
  - 문서 상단: "Velog에서 보기" 버튼
  - 통계 카드: 좋아요 수, 댓글 수, 최근 업데이트 시간
- **API 연동**
  - Velog RSS/GraphQL API 활용
  - 통계 캐싱 (1시간 단위 갱신)
- **데이터 모델 확장**
  ```typescript
  interface DocumentVelogStats {
    documentId: string
    velogUrl: string
    likes: number
    comments: number
    views: number
    lastFetchedAt: string
    isSynced: boolean
  }
  ```

### 2.1 글 작성 (Post Writing)
- **목적**: 마크다운 기반 블로그 글 작성
- **구성 요소**
  - 제목
  - 부제목 (선택적)
  - 본문 (마크다운 에디터)
  - 커버 이미지
  - 요약/발췌
  - 태그
  - 카테고리
  - 공개/비공개 설정
  - 예약 발행
- **데이터 모델**
  ```typescript
  interface BlogPost {
    id: string
    authorId: string
    title: string
    subtitle?: string
    slug: string
    content: string
    excerpt?: string
    coverImage?: string
    tags: string[]
    category?: string
    status: 'draft' | 'published' | 'archived'
    publishedAt?: string
    scheduledAt?: string
    isPublic: boolean
    views: number
    createdAt: string
    updatedAt: string
  }
  ```

### 2.2 글 목록 (Post List)
- **목적**: 블로그 글 목록 조회
- **구성 요소**
  - 그리드/리스트 뷰
  - 카드 형태 (커버 이미지, 제목, 요약)
  - 필터링 (카테고리, 태그, 상태)
  - 정렬 (최신순, 인기순, 조회수순)
  - 검색
  - 페이지네이션
- **뷰 모드**
  - 카드 그리드 (3열)
  - 리스트 뷰 (상세 정보)
  - 타임라인 뷰 (날짜 기준)

### 2.3 글 상세 (Post Detail)
- **목적**: 블로그 글 전체 내용 표시
- **구성 요소**
  - 제목 및 메타 정보 (작성일, 수정일, 조회수)
  - 커버 이미지
  - 본문 (마크다운 렌더링)
  - 태그 및 카테고리
  - 공유 버튼 (Twitter, Facebook, LinkedIn)
  - 댓글 섹션 (선택적)
  - 관련 글 추천
  - 이전/다음 글 네비게이션
  - 목차 (Table of Contents)
  - 읽기 시간 표시

### 2.4 마크다운 에디터
- **목적**: 직관적인 글 작성 환경
- **기능**
  - 실시간 미리보기 (분할 화면)
  - 마크다운 문법 지원
  - 이미지 업로드 (드래그 앤 드롭)
  - 코드 블록 하이라이팅
  - 이모지 지원
  - 자동 저장
  - 단축키 지원
  - 워드 카운트
- **라이브러리**: Toast UI Editor, Monaco Editor, Tiptap

### 2.5 카테고리 관리
- **목적**: 글 분류 체계 관리
- **구성 요소**
  - 카테고리 생성/편집/삭제
  - 계층 구조 지원 (선택적)
  - 카테고리별 글 수 표시
  - 카테고리 아이콘/색상
- **데이터 모델**
  ```typescript
  interface Category {
    id: string
    name: string
    slug: string
    description?: string
    color?: string
    icon?: string
    parentId?: string
    postCount: number
  }
  ```

### 2.6 태그 시스템
- **목적**: 글에 태그를 붙여 검색 및 필터링
- **기능**
  - 자동 완성 태그 입력
  - 태그 클라우드
  - 태그별 글 목록
  - 인기 태그
- **데이터 모델**
  ```typescript
  interface Tag {
    id: string
    name: string
    slug: string
    postCount: number
    usageCount: number
  }
  ```

### 2.7 초안 관리 (Drafts)
- **목적**: 작성 중인 글 관리
- **기능**
  - 자동 저장
  - 초안 목록
  - 초안 복원
  - 버전 히스토리 (선택적)

### 2.8 검색 (Search)
- **목적**: 블로그 글 검색
- **기능**
  - 제목, 본문 검색
  - 태그, 카테고리 검색
  - 전문 검색 (Full-text search)
  - 검색 결과 하이라이트
- **구현**: Algolia, ElasticSearch, 또는 단순 필터링

### 2.9 통계 (Statistics)
- **목적**: 블로그 성과 분석
- **표시 항목**
  - 총 글 수
  - 총 조회수
  - 인기 글 Top 10
  - 월별 글 작성 수
  - 카테고리/태그 분포
  - 평균 읽기 시간

### 2.10 RSS 피드
- **목적**: RSS 구독자를 위한 피드 제공
- **기능**
  - RSS 2.0 표준
  - Atom 피드
  - 전체 글/카테고리별 피드

## 3. 페이지 구조
- `/blog` (Blog Home): 블로그 메인 (최신 글)
- `/blog/post/:slug` (Post Detail): 글 상세
- `/blog/write` (Write Post): 글 작성
- `/blog/edit/:id` (Edit Post): 글 편집
- `/blog/category/:slug` (Category): 카테고리별 글 목록
- `/blog/tag/:slug` (Tag): 태그별 글 목록
- `/blog/drafts` (Drafts): 초안 목록
- `/blog/stats` (Statistics): 블로그 통계
- `/blog/projects/:projectSlug` (Project Blog): 프로젝트 블로그 홈
- `/blog/projects/:projectSlug/:category` (Category Docs): 카테고리별 문서 목록
  - `/blog/projects/:projectSlug/troubleshooting`: 트러블슈팅 목록
  - `/blog/projects/:projectSlug/technical`: 기술 문서 목록
  - `/blog/projects/:projectSlug/devlog`: 개발 일지 목록
- `/blog/projects/:projectSlug/:category/:slug` (Project Doc): 프로젝트 문서 상세

## 4. UI/UX 가이드라인
- **톤**: 깔끔하고 읽기 편한; 콘텐츠 중심
- **타이포그래피**: 가독성 높은 폰트, 적절한 줄 간격
- **레이아웃**: 최대 너비 제한 (720px ~ 800px 본문)
- **이미지**: 반응형, 지연 로딩
- **코드 블록**: 문법 하이라이팅, 복사 버튼
- **다크 모드**: 읽기 편한 다크 테마

## 5. 컴포넌트 목록
- `BlogHome.vue`: 블로그 메인
- `PostList.vue`: 글 목록
- `PostCard.vue`: 글 카드
- `PostDetail.vue`: 글 상세
- `MarkdownEditor.vue`: 마크다운 에디터
- `MarkdownRenderer.vue`: 마크다운 렌더러
- `CategoryList.vue`: 카테고리 목록
- `TagCloud.vue`: 태그 클라우드
- `BlogSearch.vue`: 검색
- `BlogStats.vue`: 통계
- `TableOfContents.vue`: 목차
- `ShareButtons.vue`: 공유 버튼
- `RelatedPosts.vue`: 관련 글
- `ProjectBlogHome.vue`: 프로젝트 블로그 홈
- `ProjectDocsSidebar.vue`: 프로젝트 문서 사이드바 (카테고리별 그룹화)
- `ProjectDocViewer.vue`: 프로젝트 문서 뷰어
- `VelogStatsCard.vue`: Velog 통계 카드 (좋아요, 댓글, 조회수)
- `VelogLinkButton.vue`: Velog 원문 링크 버튼
- `DocumentListItem.vue`: 문서 목록 아이템 (Velog 뱃지 포함)

## 6. Composables
- `useBlog.ts`: 블로그 글 관리
  - `fetchPosts()`
  - `fetchPost()`
  - `createPost()`
  - `updatePost()`
  - `deletePost()`
  - `publishPost()`
- `useProjectBlog.ts`: 프로젝트 블로그 관리
  - `fetchProjectDocs(projectSlug, category?)`
  - `fetchProjectDoc(projectSlug, category, slug)`
  - `createProjectDoc()`
  - `updateProjectDoc()`
  - `deleteProjectDoc()`
- `useVelogIntegration.ts`: Velog 연동 관리
  - `syncVelogStats(documentId)`
  - `syncAllVelogStats(projectSlug)`
  - `fetchVelogPost(velogUrl)`
  - `publishToVelog(documentId)`
  - `getVelogStats(documentId)`
- `useMarkdown.ts`: 마크다운 처리
  - `renderMarkdown()`
  - `extractToc()`
  - `calculateReadingTime()`

## 7. API 엔드포인트
### Posts
- `GET /api/blog/posts`: 글 목록 조회
- `GET /api/blog/posts/:slug`: 글 상세 조회
- `POST /api/blog/posts`: 새 글 작성
- `PUT /api/blog/posts/:id`: 글 수정
- `DELETE /api/blog/posts/:id`: 글 삭제
- `POST /api/blog/posts/:id/publish`: 글 발행
- `POST /api/blog/posts/:id/view`: 조회수 증가

### Categories
- `GET /api/blog/categories`: 카테고리 목록
- `POST /api/blog/categories`: 카테고리 생성
- `PUT /api/blog/categories/:id`: 카테고리 수정
- `DELETE /api/blog/categories/:id`: 카테고리 삭제

### Tags
- `GET /api/blog/tags`: 태그 목록
- `GET /api/blog/tags/popular`: 인기 태그

### Search
- `GET /api/blog/search?q=query`: 검색

### Stats
- `GET /api/blog/stats`: 통계

### Feed
- `GET /api/blog/feed/rss`: RSS 피드
- `GET /api/blog/feed/atom`: Atom 피드

### Project Blog
- `GET /api/blog/projects/:projectSlug`: 프로젝트 블로그 문서 목록
- `GET /api/blog/projects/:projectSlug/:category`: 카테고리별 문서 목록
- `GET /api/blog/projects/:projectSlug/:category/:slug`: 프로젝트 문서 조회
- `POST /api/blog/projects/:projectSlug/docs`: 프로젝트 문서 생성
- `PUT /api/blog/projects/:projectSlug/docs/:docId`: 프로젝트 문서 수정
- `DELETE /api/blog/projects/:projectSlug/docs/:docId`: 프로젝트 문서 삭제

### Velog Integration
- `GET /api/velog/stats/:documentId`: 문서의 Velog 통계 조회
- `POST /api/velog/sync/:documentId`: 특정 문서의 Velog 통계 동기화
- `POST /api/velog/sync/project/:projectSlug`: 프로젝트 전체 문서 통계 동기화
- `POST /api/velog/publish/:documentId`: 문서를 Velog에 게시
- `GET /api/velog/posts/:username`: 사용자의 Velog 글 목록 조회

## 8. 마크다운 지원 문법
- 헤딩 (H1 ~ H6)
- 강조 (Bold, Italic, Strikethrough)
- 리스트 (Ordered, Unordered)
- 링크, 이미지
- 코드 블록 (언어 지정)
- 인용구
- 테이블
- 체크박스
- 각주 (선택적)
- 수식 (선택적, KaTeX)
- 다이어그램 (선택적, Mermaid)

## 9. SEO 최적화
- 메타 태그 (title, description, keywords)
- Open Graph 태그
- Twitter Card
- Schema.org 마크업 (Article)
- Canonical URL
- Sitemap 생성
- robots.txt

## 10. 이미지 관리
- 업로드: 에디터 내 드래그 앤 드롭
- 저장: 클라우드 스토리지 (S3, Cloudinary)
- 최적화: 자동 리사이징, WebP 변환
- CDN 배포

## 11. 코드 하이라이팅
- 라이브러리: Prism.js, Highlight.js
- 지원 언어: JavaScript, TypeScript, Python, Go, Rust 등
- 테마: 라이트/다크 모드별 테마
- 복사 버튼

## 12. 공유 기능
- 소셜 미디어 공유
  - Twitter
  - Facebook
  - LinkedIn
  - Reddit
- 링크 복사
- 이메일 공유
- QR 코드 생성 (선택적)

## 13. 댓글 (선택적)
- 통합: Disqus, Utterances (GitHub Issues), Giscus (GitHub Discussions)
- 자체 구현 (향후)

## 14. 읽기 경험
- 읽기 진행률 표시
- 읽기 시간 표시
- 폰트 크기 조절
- 다크 모드 토글
- 인쇄 최적화 스타일

## 15. 보안
- XSS 방지 (마크다운 새니타이제이션)
- HTML 삽입 제한
- 이미지 URL 검증
- Rate limiting (글 작성)

## 16. 성능
- 마크다운 렌더링 캐싱
- 이미지 지연 로딩
- 코드 스플리팅
- SSR/SSG 고려

## 17. 접근성
- 시맨틱 HTML
- 이미지 alt 텍스트
- ARIA 레이블
- 키보드 네비게이션
- 스크린 리더 지원

## 18. 향후 개선 사항
- 시리즈/시퀀스 기능 (연재)
- 북마크/즐겨찾기
- 독자 프로필
- 좋아요/반응
- 뉴스레터 구독
- AMP 페이지
- PWA 지원
- 오프라인 읽기
- 다국어 콘텐츠
- 공동 작성자
- 버전 관리
- A/B 테스팅 (제목, 커버)
- 분석 통합 (Google Analytics, Plausible)
