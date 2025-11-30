# User PRD — 유저

## 1. 개요

유저 섹션은 사용자 프로필 관리, 설정, 계정 정보를 다루며, 개인화된 사용자 경험을 제공합니다.

## 2. 핵심 기능

### 2.1 프로필 관리 (Profile Management)

- **목적**: 사용자 정보 조회 및 편집
- **구성 요소**
  - 프로필 사진
  - 이름
  - 이메일 (읽기 전용, 변경은 별도 플로우)
  - 자기소개
  - 연락처 정보
  - 소셜 링크 (GitHub, LinkedIn, Twitter 등)
  - 위치 정보 (선택적)
  - 웹사이트 URL
- **데이터 모델**

  ```typescript
  interface UserProfile {
    id: string
    email: string
    name: string
    bio?: string
    avatar?: string
    phone?: string
    location?: {
      country?: string
      city?: string
    }
    socialLinks?: {
      github?: string
      linkedin?: string
      twitter?: string
      website?: string
    }
    createdAt: string
    updatedAt: string
  }
  ```

### 2.2 계정 설정 (Account Settings)

- **목적**: 계정 관련 설정 관리
- **구성 요소**
  - 비밀번호 변경
  - 이메일 변경 (인증 필요)
  - 2단계 인증 (선택적)
  - 로그인 기록
  - 활성 세션 관리
  - 계정 삭제
- **데이터 모델**

  ```typescript
  interface AccountSettings {
    userId: string
    twoFactorEnabled: boolean
    emailNotifications: boolean
    lastPasswordChange?: string
  }

  interface LoginHistory {
    id: string
    userId: string
    timestamp: string
    ipAddress: string
    userAgent: string
    location?: string
    success: boolean
  }

  interface ActiveSession {
    id: string
    userId: string
    device: string
    browser: string
    ipAddress: string
    lastActive: string
    current: boolean
  }
  ```

### 2.3 사용자 환경 설정 (Preferences)

- **목적**: 개인화된 사용자 경험
- **구성 요소**
  - 테마 (국가/도시 선택)
  - 다크 모드
  - 언어 (한국어/영어)
  - 기본 통화
  - 타임존
  - 날짜 형식
  - 알림 설정
- **데이터 모델**

  ```typescript
  interface UserPreferences {
    userId: string
    theme: {
      country: string
      city?: string
      darkMode: boolean
    }
    locale: 'ko' | 'en'
    currency: string
    timezone: string
    dateFormat: 'YYYY-MM-DD' | 'MM/DD/YYYY' | 'DD/MM/YYYY'
    notifications: {
      email: boolean
      push: boolean
      budgetAlerts: boolean
      travelReminders: boolean
      stockAlerts: boolean
    }
  }
  ```

### 2.4 알림 설정 (Notification Settings)

- **목적**: 알림 수신 방법 및 항목 제어
- **구성 요소**
  - 이메일 알림 on/off
  - 푸시 알림 on/off (향후)
  - 알림 카테고리별 설정
    - 예산 경고
    - 여행 알림
    - 주식 가격 변동
    - 독서 목표 달성
  - 알림 시간대 설정

### 2.5 프라이버시 설정 (Privacy Settings)

- **목적**: 데이터 프라이버시 제어
- **구성 요소**
  - 프로필 공개 범위
  - 여행 일기 공개/비공개
  - 재무 데이터 표시 제어
  - 데이터 내보내기
  - 계정 삭제
- **데이터 모델**

  ```typescript
  interface PrivacySettings {
    userId: string
    profileVisibility: 'public' | 'private'
    showFinancialData: boolean
    showTravelDiary: boolean
    dataExportRequested?: string
    accountDeletionScheduled?: string
  }
  ```

### 2.6 프로필 사진 업로드

- **목적**: 프로필 이미지 관리
- **기능**
  - 이미지 업로드 (드래그 앤 드롭, 파일 선택)
  - 이미지 크롭/리사이즈
  - 미리보기
  - 삭제
- **제한**
  - 최대 파일 크기: 5MB
  - 지원 형식: JPG, PNG, WebP
  - 최소 해상도: 200x200px

### 2.7 이메일 변경

- **목적**: 이메일 주소 변경
- **흐름**
  1. 새 이메일 입력
  2. 현재 비밀번호 확인
  3. 새 이메일로 인증 링크 발송
  4. 링크 클릭으로 변경 완료
  5. 기존 이메일로 변경 알림

### 2.8 비밀번호 변경

- **목적**: 비밀번호 업데이트
- **흐름**
  1. 현재 비밀번호 입력
  2. 새 비밀번호 입력 (강도 검증)
  3. 새 비밀번호 확인
  4. 변경 완료 후 이메일 알림

### 2.9 계정 삭제

- **목적**: 계정 영구 삭제
- **흐름**
  1. 삭제 요청
  2. 비밀번호 재확인
  3. 경고 및 안내
  4. 유예 기간 (7일 ~ 30일)
  5. 유예 기간 후 영구 삭제
- **데이터 처리**
  - 개인 정보 완전 삭제
  - 익명화된 통계는 보존 (선택적)
  - 삭제 전 데이터 백업 제공

### 2.10 관리자 유저 관리 (Admin User Management)

- **목적**: 관리자가 시스템 사용자를 관리
- **기능**
  - **사용자 목록 조회**: 이름, 이메일, 역할, 상태 표시
  - **사용자 초대/생성**: 이메일로 초대 또는 직접 생성
  - **사용자 수정**: 역할(Admin, Editor, Viewer) 및 상태(Active, Inactive) 변경
  - **사용자 삭제**: 계정 삭제
- **데이터 모델**

  ```typescript
  interface AdminUserView {
    id: string
    name: string
    email: string
    role: 'Admin' | 'Editor' | 'Viewer'
    status: 'Active' | 'Inactive' | 'Pending'
    lastLogin?: string
    createdAt: string
  }
  ```

- **API 엔드포인트**
  - `GET /api/users`: 사용자 목록 조회
  - `POST /api/users`: 사용자 생성/초대
  - `PUT /api/users/:id`: 사용자 정보 수정
  - `DELETE /api/users/:id`: 사용자 삭제

## 3. 페이지 구조

- `/user/profile` (Profile): 프로필 조회
- `/user/profile/edit` (Edit Profile): 프로필 편집
- `/user/settings` (Settings): 설정 대시보드
- `/user/settings/account` (Account Settings): 계정 설정
- `/user/settings/preferences` (Preferences): 환경 설정
- `/user/settings/notifications` (Notifications): 알림 설정
- `/user/settings/privacy` (Privacy): 프라이버시 설정
- `/user/settings/security` (Security): 보안 설정

## 4. UI/UX 가이드라인

- **톤**: 친근하고 직관적; 명확한 안내
- **레이아웃**: 사이드바 네비게이션 (설정), 폼 기반 편집
- **피드백**: 저장 성공/실패 토스트, 실시간 유효성 검증
- **접근성**: 폼 레이블, 키보드 네비게이션
- **프라이버시**: 민감한 정보는 마스킹 (이메일, 전화번호)

## 5. 컴포넌트 목록

- `UserProfile.vue`: 프로필 조회
- `ProfileEditForm.vue`: 프로필 편집 폼
- `AvatarUpload.vue`: 프로필 사진 업로드
- `AccountSettings.vue`: 계정 설정
- `PasswordChangeForm.vue`: 비밀번호 변경 폼
- `EmailChangeForm.vue`: 이메일 변경 폼
- `PreferencesForm.vue`: 환경 설정 폼
- `NotificationSettings.vue`: 알림 설정
- `PrivacySettings.vue`: 프라이버시 설정
- `LoginHistory.vue`: 로그인 기록
- `ActiveSessions.vue`: 활성 세션 관리
- `DeleteAccountModal.vue`: 계정 삭제 모달

## 6. Composables

- `useUser.ts`: 사용자 정보 및 메서드
  - `fetchProfile()`
  - `updateProfile()`
  - `uploadAvatar()`
  - `changePassword()`
  - `changeEmail()`
  - `deleteAccount()`
  - `currentUser`
- `useUserPreferences.ts`: 사용자 환경 설정
  - `fetchPreferences()`
  - `updatePreferences()`
  - `preferences`

## 7. API 엔드포인트

### Profile

- `GET /api/user/profile`: 프로필 조회
- `PUT /api/user/profile`: 프로필 업데이트
- `POST /api/user/avatar`: 프로필 사진 업로드
- `DELETE /api/user/avatar`: 프로필 사진 삭제

### Account

- `PUT /api/user/password`: 비밀번호 변경
- `POST /api/user/email/change`: 이메일 변경 요청
- `POST /api/user/email/verify`: 이메일 변경 확인
- `GET /api/user/login-history`: 로그인 기록 조회
- `GET /api/user/sessions`: 활성 세션 조회
- `DELETE /api/user/sessions/:id`: 세션 종료
- `POST /api/user/delete`: 계정 삭제 요청
- `DELETE /api/user/delete/confirm`: 계정 삭제 확인

### Preferences

- `GET /api/user/preferences`: 환경 설정 조회
- `PUT /api/user/preferences`: 환경 설정 업데이트

### Privacy

- `GET /api/user/privacy`: 프라이버시 설정 조회
- `PUT /api/user/privacy`: 프라이버시 설정 업데이트
- `POST /api/user/data-export`: 데이터 내보내기 요청

## 8. 유효성 검증

- **이름**: 1-50자
- **자기소개**: 최대 500자
- **전화번호**: 국제 형식 검증
- **URL**: 유효한 URL 형식
- **비밀번호**: 최소 8자, 복잡도 요구사항

## 9. 보안

- 비밀번호 변경 시 현재 비밀번호 확인
- 이메일 변경 시 인증 필요
- 민감한 작업 전 재인증
- 세션 관리 및 로그아웃
- HTTPS 전송

## 10. 파일 업로드

- **프로필 사진**
  - 클라우드 스토리지 (S3, Cloudinary)
  - 자동 리사이징 (썸네일 생성)
  - 포맷 최적화 (WebP)
  - CDN 배포

## 11. 데이터 내보내기

- **지원 형식**: JSON, CSV
- **포함 데이터**
  - 프로필 정보
  - 설정
  - 여행 일기
  - 독서 기록
  - 재무 데이터 (선택적)
- **처리**: 비동기 생성, 이메일 링크 발송

## 12. 알림

- 프로필 업데이트 성공
- 비밀번호 변경 성공
- 이메일 변경 요청
- 새 기기 로그인
- 계정 삭제 예정

## 13. 에러 처리

- **에러 코드**
  - `USER001`: 사용자 찾을 수 없음
  - `USER002`: 잘못된 비밀번호
  - `USER003`: 이메일 이미 사용 중
  - `USER004`: 파일 크기 초과
  - `USER005`: 권한 없음

## 14. 캐싱

- 프로필 정보 캐싱 (클라이언트)
- 환경 설정 LocalStorage 저장
- 프로필 사진 CDN 캐싱

## 15. 향후 개선 사항

- 2단계 인증 (2FA)
- 소셜 계정 연결/해제
- 프로필 공개 페이지
- 사용자 배지/업적 시스템
- 커스텀 테마 생성
- 데이터 사용량 통계
- 활동 로그 조회
- 백업 이메일 추가
- 보안 질문 설정
- 비밀번호 없는 로그인 (Magic Link)
- 생체 인증 연동
