# Auth PRD — 인증/인가

## 1. 개요
인증/인가 시스템은 사용자 로그인, 회원가입, 권한 관리를 담당하며, 보안과 사용자 경험을 균형있게 제공합니다.

## 2. 핵심 기능

### 2.1 회원가입 (Sign Up)
- **목적**: 새로운 사용자 계정 생성
- **구성 요소**
  - 이메일 기반 가입
  - 소셜 로그인 (Google, GitHub, 선택적)
  - 비밀번호 강도 검증
  - 이메일 인증
  - 약관 동의
- **데이터 모델**
  ```typescript
  interface SignUpRequest {
    email: string
    password: string
    name: string
    agreeToTerms: boolean
    agreeToPrivacy: boolean
  }

  interface User {
    id: string
    profile: string
    name: string
    email: boolean
    password: string
    company: string
    position: string
    createdAt: number
    updatedAt: number 
    role: 'user' | 'admin'
  }
  ```
- **유효성 검증**
  - 이메일 형식 검증
  - 비밀번호 최소 8자, 대소문자/숫자/특수문자 포함
  - 이메일 중복 체크
  - 약관 동의 필수

### 2.2 로그인 (Sign In)
- **목적**: 기존 사용자 인증
- **구성 요소**
  - 이메일/비밀번호 로그인
  - 소셜 로그인
  - "Remember Me" 옵션
  - 세션 관리
- **데이터 모델**
  ```typescript
  interface SignInRequest {
    email: string
    password: string
    rememberMe?: boolean
  }

  interface AuthSession {
    isAuthenticated: boolean
    user?: {
      id: string
      email: string
      name: string
    }
    accessToken?: string
    refreshToken?: string
    expiresAt?: number
  }
  ```
- **보안**
  - bcrypt 해시 비밀번호
  - JWT 토큰 기반 인증
  - HTTPS 전송
  - CSRF 보호

### 2.3 로그아웃 (Sign Out)
- **목적**: 사용자 세션 종료
- **기능**
  - 클라이언트 세션 클리어
  - 서버 세션 무효화 (선택적)
  - 리프레시 토큰 폐기
  - 로그인 페이지로 리다이렉트

### 2.4 비밀번호 재설정 (Password Reset)
- **목적**: 비밀번호 분실 시 복구
- **흐름**
  1. 이메일 입력
  2. 재설정 링크 이메일 발송
  3. 링크 클릭 (토큰 검증)
  4. 새 비밀번호 설정
- **데이터 모델**
  ```typescript
  interface PasswordResetRequest {
    email: string
  }

  interface PasswordResetToken {
    token: string
    userId: string
    expiresAt: number
    used: boolean
  }

  interface PasswordResetConfirm {
    token: string
    newPassword: string
  }
  ```

### 2.5 이메일 인증 (Email Verification)
- **목적**: 이메일 소유권 확인
- **흐름**
  1. 회원가입 후 인증 이메일 발송
  2. 사용자가 링크 클릭
  3. 토큰 검증 및 계정 활성화
- **데이터 모델**
  ```typescript
  interface EmailVerificationToken {
    token: string
    userId: string
    expiresAt: number
    verified: boolean
  }
  ```

### 2.6 권한 관리 (Authorization)
- **목적**: 사용자 역할 및 권한 제어
- **역할 (Roles)**
  - `guest`: 비로그인 사용자 (읽기 전용)
  - `user`: 일반 사용자 (개인 데이터 CRUD)
  - `admin`: 관리자 (모든 권한)
- **권한 (Permissions)**
  - `read:public`: 공개 콘텐츠 읽기
  - `write:own`: 본인 데이터 쓰기
  - `delete:own`: 본인 데이터 삭제
  - `admin:all`: 모든 작업
- **데이터 모델**
  ```typescript
  interface Role {
    id: string
    name: 'guest' | 'user' | 'admin'
    permissions: Permission[]
  }

  interface Permission {
    resource: string
    action: 'read' | 'write' | 'delete'
    scope: 'public' | 'own' | 'all'
  }

  interface UserRole {
    userId: string
    role: Role
  }
  ```

### 2.7 소셜 로그인 (OAuth)
- **목적**: 간편한 소셜 계정 연동
- **지원 제공자**
  - Google
  - GitHub
  - (선택적) LinkedIn
- **흐름**
  1. OAuth 제공자로 리다이렉트
  2. 사용자 인증 및 동의
  3. 콜백으로 돌아옴 (인가 코드)
  4. 토큰 교환
  5. 사용자 정보 가져오기
  6. 계정 생성 또는 로그인

### 2.8 세션 관리
- **목적**: 사용자 로그인 상태 유지
- **전략**
  - **MVP**: LocalStorage + JWT (클라이언트 측)
  - **향후**: HttpOnly 쿠키 + 서버 세션
- **토큰**
  - Access Token: 짧은 유효기간 (15분 ~ 1시간)
  - Refresh Token: 긴 유효기간 (7일 ~ 30일)
- **자동 갱신**
  - Access Token 만료 시 Refresh Token으로 갱신
  - Refresh Token 만료 시 재로그인 요구

## 3. 페이지 구조
- `/auth/signin` (Sign In): 로그인 페이지
- `/auth/signup` (Sign Up): 회원가입 페이지
- `/auth/forgot-password` (Forgot Password): 비밀번호 재설정 요청
- `/auth/reset-password` (Reset Password): 비밀번호 재설정 (토큰)
- `/auth/verify-email` (Verify Email): 이메일 인증 (토큰)
- `/auth/callback` (OAuth Callback): 소셜 로그인 콜백

## 4. UI/UX 가이드라인
- **톤**: 신뢰할 수 있고 안전한; 명확한 안내
- **레이아웃**: 중앙 정렬 폼, 간결한 디자인
- **폼 피드백**: 실시간 유효성 검증, 명확한 에러 메시지
- **접근성**: 키보드 네비게이션, 스크린 리더 지원
- **보안 표시**: HTTPS 자물쇠 아이콘, "안전한 로그인" 문구

## 5. 컴포넌트 목록
- `SignInForm.vue`: 로그인 폼
- `SignUpForm.vue`: 회원가입 폼
- `ForgotPasswordForm.vue`: 비밀번호 재설정 요청 폼
- `ResetPasswordForm.vue`: 비밀번호 재설정 폼
- `SocialLoginButtons.vue`: 소셜 로그인 버튼
- `AuthGuard.vue`: 인증 가드 (라우터 보호)
- `PasswordStrengthMeter.vue`: 비밀번호 강도 표시
- `EmailVerificationBanner.vue`: 이메일 인증 안내 배너

## 6. Composables
- `useAuth.ts`: 인증 상태 및 메서드
  - `login()`
  - `logout()`
  - `signup()`
  - `resetPassword()`
  - `refreshToken()`
  - `isAuthenticated`
  - `currentUser`
- `useAuthGuard.ts`: 라우터 가드
  - `requireAuth()`
  - `requireGuest()`
  - `requireRole()`

## 7. API 엔드포인트
- `POST /api/auth/signup`: 회원가입
- `POST /api/auth/signin`: 로그인
- `POST /api/auth/signout`: 로그아웃
- `POST /api/auth/refresh`: 토큰 갱신
- `POST /api/auth/forgot-password`: 비밀번호 재설정 요청
- `POST /api/auth/reset-password`: 비밀번호 재설정
- `POST /api/auth/verify-email`: 이메일 인증
- `GET /api/auth/me`: 현재 사용자 정보
- `GET /api/auth/oauth/:provider`: OAuth 시작
- `GET /api/auth/oauth/:provider/callback`: OAuth 콜백

## 8. 보안 요구사항
- **비밀번호**
  - bcrypt 해싱 (비용 팩터 10+)
  - 최소 8자, 복잡도 요구사항
  - 비밀번호 재사용 방지 (선택적)
- **토큰**
  - JWT 서명 (HS256 또는 RS256)
  - 짧은 만료 시간
  - Refresh Token 로테이션
- **전송**
  - HTTPS 필수
  - Secure, HttpOnly 쿠키 (프로덕션)
- **공격 방어**
  - Rate limiting (로그인 시도)
  - CSRF 토큰
  - SQL Injection 방지 (ORM 사용)
  - XSS 방지 (입력 새니타이제이션)
- **로깅**
  - 로그인 시도 기록
  - 의심스러운 활동 모니터링

## 9. 환경 변수
- `JWT_SECRET`: JWT 서명 비밀키
- `JWT_EXPIRES_IN`: Access Token 만료 시간 (예: "1h")
- `REFRESH_TOKEN_EXPIRES_IN`: Refresh Token 만료 시간 (예: "7d")
- `OAUTH_GOOGLE_CLIENT_ID`: Google OAuth 클라이언트 ID
- `OAUTH_GOOGLE_CLIENT_SECRET`: Google OAuth 비밀
- `OAUTH_GITHUB_CLIENT_ID`: GitHub OAuth 클라이언트 ID
- `OAUTH_GITHUB_CLIENT_SECRET`: GitHub OAuth 비밀
- `EMAIL_VERIFICATION_URL`: 이메일 인증 기본 URL

## 10. 에러 처리
- **에러 코드**
  - `AUTH001`: 잘못된 자격증명
  - `AUTH002`: 이메일 이미 존재
  - `AUTH003`: 토큰 만료
  - `AUTH004`: 토큰 유효하지 않음
  - `AUTH005`: 이메일 미인증
  - `AUTH006`: 권한 없음
- **사용자 메시지**
  - 명확하고 도움이 되는 에러 메시지
  - 해결 방법 제시
  - 기술적 세부사항 숨김

## 11. 라우터 보호
- **Public Routes**: 인증 불필요
  - `/`, `/auth/*`
- **Protected Routes**: 인증 필요
  - `/cash/*`, `/travel/diary/*`, `/reading/*`
- **Admin Routes**: 관리자 권한 필요
  - `/admin/*`

## 12. 이메일 템플릿
- 환영 이메일 (회원가입)
- 이메일 인증
- 비밀번호 재설정
- 로그인 알림 (새 기기)

## 13. 테스트
- 회원가입 플로우
- 로그인/로그아웃
- 비밀번호 재설정
- 이메일 인증
- 토큰 갱신
- 권한 체크
- 에러 케이스

## 14. 향후 개선 사항
- 2단계 인증 (2FA/MFA)
- 생체 인증 (WebAuthn)
- 소셜 계정 연결/해제
- 로그인 기록 조회
- 세션 관리 (다중 디바이스)
- 계정 삭제
- 프로필 편집
- 비밀번호 변경
- 의심스러운 로그인 알림
- IP 기반 지역 제한 (선택적)
