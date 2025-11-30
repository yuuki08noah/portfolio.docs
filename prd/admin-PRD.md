# Admin PRD — 관리자 콘솔

## 1. 개요
관리자 콘솔은 플랫폼 운영자가 유저, 게시글, 신고, 권한, 시스템 설정을 통합 관리하는 백오피스입니다. 운영 효율과 보안, 감사 추적성을 강화하는 것이 목표입니다.

## 2. 역할/권한 모델
- **Super Admin**: 모든 권한, 역할/권한 정책 변경 가능
- **Content Admin**: 게시글/댓글/미디어 관리, 신고 처리
- **User Admin**: 유저 관리, 제재, 인증/복구 지원
- **Viewer**: 읽기 전용 대시보드 접근

## 3. 핵심 기능

### 3.1 대시보드
- 주요 KPI 카드: 신규 가입자 수, 활성 유저 수, 게시글/댓글 생성 수, 신고 처리 대기 건
- 최근 활동: 최근 제재, 최근 게시글 승인/거절, 최근 로그인 이력
- 빠른 액션: 유저 검색, 신고 큐 바로가기, 게시글 검수 큐

### 3.2 유저 관리
- **목적**: 가입/활동 유저의 조회, 상태 변경, 제재 관리
- **주요 기능**
  - 검색/필터: 이메일/닉네임, 가입일, 상태(활성/정지/탈퇴 요청), 역할, 신고 횟수
  - 상세 조회: 기본 정보, 로그인 이력, 기기/세션, 활동 로그, 신고 내역, 작성 콘텐츠
  - 상태 관리: 활성/정지/영구 차단, 제한 기간 설정, 해제 기록 남기기
  - 역할/권한 변경: 역할 할당, 커스텀 권한 토글
  - 인증/보안: 비밀번호 초기화 토큰 발행, 이메일 재인증 트리거, 2FA 상태 조회
  - 데이터 요청 처리: 데이터 내보내기/삭제 요청 승인 여부 기록
- **데이터 모델**
  ```typescript
  interface AdminUserView {
    id: string
    email: string
    nickname: string
    roles: RoleId[]
    status: 'active' | 'suspended' | 'banned' | 'pendingDeletion'
    strikeCount: number
    createdAt: string
    lastLoginAt?: string
    lastActiveAt?: string
  }

  interface UserDisciplinaryAction {
    id: string
    userId: string
    type: 'suspend' | 'ban' | 'warning' | 'unsuspend'
    reason: string
    createdBy: string // admin id
    startsAt: string
    endsAt?: string
  }
  ```

### 3.3 게시글/콘텐츠 관리
- **목적**: 게시글, 댓글, 미디어의 품질/정책 준수 관리
- **주요 기능**
  - 콘텐츠 큐: 최신/신고/보류 콘텐츠 리스트, 상태별 필터
  - 조치: 숨김, 비공개 전환, 수정 요청, 삭제, 승인
  - 메타 관리: 카테고리/태그 수정, 대표 이미지 교체
  - 버전/이력: 수정 이력 열람, 원문 보기
  - 배치 액션: 다중 선택 후 일괄 승인/삭제
- **데이터 모델**
  ```typescript
  interface AdminPostView {
    id: string
    authorId: string
    title: string
    status: 'published' | 'hidden' | 'pending' | 'removed'
    flagged: boolean
    tags: string[]
    category?: string
    createdAt: string
    updatedAt: string
  }
  ```

### 3.4 신고/모더레이션
- **목적**: 유저 신고 처리 및 정책 집행
- **주요 기능**
  - 신고 큐: 신고 대상(유저/게시글/댓글), 사유, 누적 신고 수, 증빙 미디어
  - 워크플로우: 접수 → 조사 → 결정(기각/경고/정지/삭제)
  - SLA: 처리 기한 표시, 지연 알림
  - 자동 정책: 신고 횟수 임계치 시 자동 숨김, 동일 IP/기기 패턴 감지
- **데이터 모델**
  ```typescript
  interface ModerationCase {
    id: string
    targetType: 'user' | 'post' | 'comment'
    targetId: string
    status: 'open' | 'inReview' | 'resolved' | 'dismissed'
    reason: string
    reporterIds: string[]
    decision?: 'dismiss' | 'warn' | 'suspend' | 'remove'
    decidedBy?: string // admin id
    decidedAt?: string
  }
  ```

### 3.5 권한/역할 관리
- 역할 생성/수정/삭제, 권한 스코프 토글 (읽기, 생성, 업데이트, 삭제, 승격)
- 역할-유저 매핑, 대량 할당
- 권한 변경 이력 감사 로그 기록
- 최소 권한 원칙 안내 배너 및 위험 경고
- **데이터 모델**
  ```typescript
  type Permission =
    | 'user:read' | 'user:update' | 'user:ban'
    | 'post:read' | 'post:moderate'
    | 'comment:moderate'
    | 'role:manage'
    | 'system:settings'

  interface Role {
    id: string
    name: string
    permissions: Permission[]
    description?: string
  }
  ```

### 3.6 감사 로그 & 모니터링
- 모든 관리자 액션 기록 (누가, 언제, 무엇을, 이전/이후 값)
- 필터/검색: 액션 유형, 대상 리소스, 관리자, 기간
- 내보내기: CSV/JSON
- 알림: 고위험 액션(권한 변경, 계정 삭제)은 알림/이메일 발송
- **데이터 모델**
  ```typescript
  interface AuditLog {
    id: string
    actorId: string // admin id
    action: string
    resourceType: 'user' | 'post' | 'comment' | 'role' | 'system'
    resourceId: string
    metadata?: Record<string, unknown>
    createdAt: string
  }
  ```

### 3.7 관리자 계정 생성/온보딩
- **목적**: 신규 관리자 계정을 안전하게 생성하고 초기 설정을 강제
- **주요 기능**
  - 초대 기반 생성: 이메일 초대 발송, 초대 만료(예: 72시간), 재발송
  - 승인 워크플로우: 최소 2인 승인(요청자 외), Super Admin만 최종 승인 가능
  - 역할 지정: 기본 역할 선택, 커스텀 권한 사전 검토
  - 초기 보안 강제: 임시 비밀번호 만료, 최초 로그인 시 비밀번호 재설정 + 2FA 등록 필수
  - 계정 상태 관리: 활성/보류/거절/비활성, 사유 기록
  - 생성/승인/거절 이력 감사 로그 자동 기록
- **데이터 모델**
  ```typescript
  interface AdminAccount {
    id: string
    email: string
    roles: RoleId[]
    status: 'pending' | 'active' | 'rejected' | 'disabled'
    invitedBy: string // admin id
    approvedBy?: string[] // admin ids
    inviteExpiresAt: string
    lastLoginAt?: string
  }
  ```

### 3.8 시스템 설정 (옵션)
- 피처 플래그 토글
- 이메일 템플릿 관리
- 캐시 무효화, 큐 재처리 트리거
- 유지보수 모드 전환 및 배너 설정

## 4. 페이지 구조
- `/admin` 대시보드
- `/admin/users` 리스트/검색
- `/admin/users/:id` 상세/조치
- `/admin/posts` 콘텐츠 큐
- `/admin/posts/:id` 게시글 상세
- `/admin/moderation` 신고 큐/사례 상세
- `/admin/roles` 역할/권한 관리
- `/admin/audit` 감사 로그
- `/admin/settings` 시스템 설정

## 5. UI/UX 가이드라인
- **안전장치**: 고위험 액션 전 2차 확인 모달, 이유 입력 필수
- **가시성**: 상태 배지 색상 구분, SLA 남은 시간 뱃지
- **검색성**: 다중 필터, 저장된 뷰, 테이블 컬럼 커스터마이즈
- **피드백**: 토스트/배너, 실시간 검증, 비동기 처리 스피너
- **접근성**: 키보드 네비게이션, 명확한 포커스, 스크린리더 레이블

## 6. 컴포넌트 목록
- `AdminLayout.vue`: 공통 레이아웃/네비게이션
- `DashboardCards.vue`: KPI 카드
- `UserTable.vue`, `UserDetailDrawer.vue`, `UserActionModal.vue`
- `PostReviewTable.vue`, `PostDetailPanel.vue`
- `ModerationQueue.vue`, `ModerationCaseDetail.vue`
- `RoleManager.vue`, `PermissionSelector.vue`
- `AuditLogTable.vue`, `AuditFilterBar.vue`
- 공통: `ConfirmDangerModal.vue`, `StatusBadge.vue`, `FilterBar.vue`, `DataExportButton.vue`

## 7. Composables / Store
- `useAdminUsers.ts`: 조회/필터, 상태 변경, 역할 업데이트
- `useAdminPosts.ts`: 콘텐츠 조회, 숨김/삭제/승인 처리
- `useModeration.ts`: 신고 큐, 결정 기록
- `useRoles.ts`: 역할 CRUD, 권한 매핑
- `useAudit.ts`: 감사 로그 조회/필터/내보내기
- 상태 동기화를 위해 서버 페이징/쿼리 캐싱 고려 (예: `useQuery` 패턴)

## 8. API 엔드포인트 (예시)
- `GET /api/admin/dashboard/metrics`
- `POST /api/admin/accounts/invite` (body: email, roleIds)
- `POST /api/admin/accounts/:id/approve` (body: approverId, note)
- `POST /api/admin/accounts/:id/reject` (body: reason)
- `PUT /api/admin/accounts/:id/status` (body: status, reason)
- `GET /api/admin/users` (query: search, status, role, date range)
- `GET /api/admin/users/:id`
- `PUT /api/admin/users/:id/status` (body: status, reason, duration)
- `PUT /api/admin/users/:id/roles` (body: roleIds)
- `POST /api/admin/users/:id/reset-password`
- `GET /api/admin/posts` (query: status, flagged, author, date)
- `PUT /api/admin/posts/:id` (body: status, category, tags, note)
- `DELETE /api/admin/posts/:id`
- `GET /api/admin/moderation` (query: status)
- `PUT /api/admin/moderation/:id/decision` (body: decision, reason)
- `GET /api/admin/roles`
- `POST /api/admin/roles`, `PUT /api/admin/roles/:id`, `DELETE /api/admin/roles/:id`
- `GET /api/admin/audit` (query: actor, resourceType, date range)

## 9. 유효성/비즈니스 규칙
- 관리자 계정 생성은 초대 기반, 조직 이메일 도메인만 허용, 초대 만료 필수
- 관리자 생성/승인은 2인 승인 필요(요청자 제외), 승인/거절 사유 10~200자
- 관리자 최초 로그인 시 비밀번호 교체 + 2FA 등록 완료 전까지 다른 페이지 접근 제한
- 역할 변경/제재 시 사유 필수, 10~200자
- 정지 기간 최대 365일, 영구 정지는 `endsAt` 없음
- 삭제/차단 시 관련 액션 감사 로그 필수
- 일괄 액션 선택 시 최대 100건 제한
- 필터 입력 검증 (날짜 범위 역전 금지, 검색어 길이 제한)

## 10. 보안
- 관리자 계정 생성/승인/비활성화는 모두 감사 로그 기록 + 알림 발송
- 관리자 로그인은 2FA 필수, 새 기기/위치 로그인 시 재인증
- 관리자 인증 강화: 2FA 필수, 세션 타임아웃, IP/기기 바인딩 옵션
- RBAC 적용 및 서버 측 검증 (프론트 가드에 의존하지 않음)
- 감사 로그 불변성(append-only), 타임스탬프 서명 옵션
- 민감 데이터 마스킹 (이메일 일부, IP 마스킹)
- 속도 제한: 제재/승인/삭제 API에 rate limit 및 CSRF 방어

## 11. 성능/운영
- 서버 페이징 및 정렬, 인덱스 설계 필요 (email/status/createdAt)
- 장기 요청(내보내기/대량 처리)은 비동기 큐 처리, 진행 상태 폴링
- 테이블 가상 스크롤, 컬럼 지연 로딩
- 장애 대응: 주요 액션 실패 시 재시도/롤백 메시지 노출

## 12. 로그/모니터링 지표
- MTTM/MTTR for 신고 처리
- 제재 후 재신고 비율
- 오탐/기각율
- 관리자 액션 성공/실패율
- 대시보드 지연 시간, API 응답 p90/p99

## 13. 향후 개선
- 정책 엔진 도입 (규칙 기반 자동 조치)
- 위험 점수 기반 우선순위 큐
- AI 기반 콘텐츠 분류/요약으로 검수 가속
- 사용자 리스팅 세그먼트 저장/자동화
- 실시간 협업(코멘트/멘션)으로 조사 협업 지원
